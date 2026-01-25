# Einleitung
Dieses Wiki dient als zentrale technische Dokumentation für unser Projekt. Es dokumentiert nicht nur den finalen Stand der Entwicklung, sondern beleuchtet primär den Entstehungsprozess der einzelnen Systemkomponenten. Jedes Teammitglied gibt hier detaillierte Einblicke in die technische Umsetzung seiner Verantwortungsbereiche. Es ist jeder Abschnitt mit dem Namen des entsprechenden Verfassers gekennzeichnet.


# Kunden, Warteschlange, Theke [Leonard]
Das Kunden-System ist verantwortlich für die Simulation von Kunden, die in den Döner-Laden kommen, Bestellungen aufgeben und auf ihr Essen warten. Kunden bewegen sich in einer Warteschlange, haben unterschiedliche Erscheinungen und verlassen den Laden, wenn ihre Bestellungen fertig sind oder die Zeit abläuft.
Jeder Kunde besitzt eine eigene Bewegungsgeschwindigkeit, eine Zielposition und einen Bewegungsstatus. Kunden bewegen sich zu vorgegebenen Positionen (zum Tresen oder Ausgang). Die Methode move_to(pos) setzt das Ziel, und der Kunde bewegt sich darauf zu. Während der Bewegung und beim Erreichen bestimmter Punkte werden Signale ausgesendet, etwa wenn der Kunde die Szene verlässt oder am Ausgang ankommt. Diese Signale können genutzt werden, um weitere Spielereignisse auszulösen.
Die visuelle Darstellung des Charakters erfolgt über ein AnimatedSprite2D, dessen Erscheinungsbild zur Laufzeit dynamisch angepasst werden kann. Hierfür ermöglicht die Methode set_skin_frames() das Laden unterschiedlicher SpriteFrames sowie das Abspielen der entsprechenden Animationen.
Insgesamt stehen 10 verschiedene Sprite-Sheets zur Verfügung, die Animationen für alle vier Bewegungsrichtungen (links, rechts, oben, unten) beinhalten. Die Basis-Assets wurden ursprünglich mit dem (Vitruvian Studio Character Editor) erstellt. Da dieser die Grafiken jedoch nativ nur in einer Auflösung von 64 Pixeln ausgibt, wurden sie anschließend mittels Photoshop hochskaliert. Die finalen Texturen liegen als Ressourcen vor, um eine performante Einbindung während des Spielablaufs zu gewährleisten.
<img width="1024" height="512" alt="customer-animation-2" src="https://github.com/user-attachments/assets/5cd8b9ad-52b0-47a0-871b-7ac446d60588" />
```gdscript
func _update_animation(direction: Vector2) -> void:
    if not animated_sprite:
        return

    if direction == Vector2.ZERO:
        animated_sprite.play("idle")
        return

    # Winkel in Grad umrechnen (0° = rechts, 90° = unten, -90° = oben, 180° = links)
    var degrees = rad_to_deg(direction.normalized().angle())

    var animation_name: String
    if degrees >= -45.0 and degrees < 45.0:
        animation_name = "right"
    elif degrees >= 45.0 and degrees < 135.0:
        animation_name = "down"
    elif degrees >= 135.0 or degrees < -135.0:
        animation_name = "left"
    else:  # degrees >= -135.0 and degrees < -45.0
        animation_name = "up"

    if animated_sprite.animation != animation_name:
        animated_sprite.play(animation_name)
```
Kunden werden im Spiel nicht einzeln, sondern als Gruppe verwaltet. Die Verwaltung übernimmt ein spezieller Manager (CustomerManager), der für das Erzeugen, Platzieren und Entfernen der Kunden zuständig ist. Der Manager sorgt dafür, dass immer eine bestimmte Anzahl von Kunden im Spiel aktiv ist und neue Kunden nachrücken, sobald Plätze frei werden. Die Warteschlange der Kunden ist ein zentrales Element: Kunden werden an definierten Positionen vor dem Tresen aufgereiht. Jeder Kunde erhält beim Erscheinen eine Position in dieser Warteschlange. Die Reihenfolge bestimmt, welcher Kunde als nächstes bedient werden kann. Sobald ein Kunde bedient wurde und die Szene verlässt, rücken die übrigen Kunden in der Warteschlange automatisch nach. Der Teil des Tresens vor dem ein Kunde steht wird in seiner Farbe markiert, damit der Spieler die Bestellung dem Kunden zuordnen kann. Die Verwaltung der Warteschlange erfolgt über eine Liste oder ein Array, in dem die aktiven Kundenobjekte gespeichert sind. Der Manager aktualisiert die Positionen der Kunden, wenn sich die Warteschlange verändert. Dadurch bleibt die Reihenfolge immer konsistent, und es ist klar, welcher Kunde als nächstes an der Reihe ist.
<img width="523" height="516" alt="image" src="https://github.com/user-attachments/assets/20af8a86-8321-4cb6-983a-6c8f35ccaee3" />
### Ausblick
Das Kundensystem könnte erweitert werden, indem weitere Sprite Sheets hinzugefügt werden. Ausserdem könnte die alten verbessert werden indem diagonale Animationen hinzugefügt werden (z.B. right_top, wenn der Kunde nach oben rechts läuft). Zudem können idle Animationen hinzugefügt werden, da der Zustand aktuell nur aus einem Frame besteht.
# Bestellungen & Bewertung [Leonard]
Das Bestellungs-System regelt, welche Zutaten ein Kunde verlangt, wie diese gesammelt und übergeben werden, und wie die Bewertung und Belohnung abläuft.

## 1. Order-Objekt: Struktur und Erstellung
### Datenstruktur
Jede Bestellung wird durch ein Order-Objekt repräsentiert, das in order.gd definiert ist:

```gdscript

class_name Order

extends Resource



@export var required_ingredients: Array[Ingredient] = []

var fulfilled_ingredients: Array[Ingredient] = []

## Gespeicherte Frische-Daten der erfüllten Zutaten (Dictionary-Array)

var fulfilled_freshness_data: Array[Dictionary] = []

@export var creation_time: int = 0

@export var price: int = 0

@export var time_limit: int = 0



var customer: Customer

var time_remaining: float = 0.0

```



**Feld-Bedeutung**:

-  **required_ingredients**: Array von `Ingredient`-Objekten, das die vom Kunden gewünschten Zutaten definiert

-  **fulfilled_ingredients**: Wird beim Servieren mit den tatsächlich gelieferten Zutaten gefüllt

-  **fulfilled_freshness_data**: Speichert Frische-Informationen zu jeder gelieferten Zutat

-  **creation_time**: Spielzeit (in Sekunden) als Referenzpunkt für Zeitevaluierung

-  **price**: Basis-Münzwert, wird mit Score multipliziert

-  **time_limit**: Gesamtzeit in Sekunden, die zum Erfüllen verfügbar ist



### Order-Erstellung

Orders werden in order_manager.gd erstellt:

```gdscript

func create_doner_order(customer: Customer, difficulty: Level.Difficulty) -> Order:
    var ingredients : Array[Ingredient]
    var price: int
    var time_limit: int

    price = 0
    time_limit = 0
    match difficulty:
        Level.Difficulty.EASY:
            ingredients = doener_generator.generate_small_doner()
            for i in ingredients:
                price += 1
                time_limit += 12
        Level.Difficulty.MEDIUM:
            ingredients = doener_generator.generate_mid_doner()
            for i in ingredients:
                price += 1
                time_limit += 10
        Level.Difficulty.HARD:
            ingredients = doener_generator.generate_big_doner()
            for i in ingredients:
                price += 1
                time_limit += 8

    var order := Order.new(
        ingredients,
        price,
        time_manager.play_time,
        time_limit,
    )

    order.customer = customer
    orders.append(order)

    order_added.emit(order, complete_order)
    return order
```



**Zeitberechnung**:

- Jede Zutat kostet Basiszeit (12s EASY, 10s MEDIUM, 8s HARD)

- Ein Döner mit 5 Zutaten hat auf EASY: 5 × 12 = 60 Sekunden Zeit



### Zutaten-Generator



Zutaten werden dynamisch durch doener-generator.gd generiert. Es Gibt 3 Funktionen, jeweils für die 3 Schwierigkeiten.

```gdscript
func generate_small_doner() -> Array[Ingredient]:
    var ingredients: Array[Ingredient] = []

    # --- Brot (genau 1) ---
    ingredients.append(brot)

    # --- Fleisch (1) ---
    ingredients.append(fleisch)

    # --- Tomate (0–1) ---
    var tomate_count := randi_range(0, 1)
    for i in tomate_count:
        ingredients.append(tomate)

    # --- Gurke (0–1) ---
    var gurke_count := randi_range(0, 1)
    for i in gurke_count:
        ingredients.append(gurke)

    # --- Salat (0–1) ---
    var salat_count := randi_range(0, 1)
    for i in salat_count:
        ingredients.append(salat)

    # --- Soße (0–1) ---
    var sosse_count := randi_range(0, 1)
    for i in sosse_count:
        ingredients.append(sosse)

    # --- Zwiebeln (0–1) ---
    var zwiebel_count := randi_range(0, 1)
    for i in zwiebel_count:
        ingredients.append(zwiebel)

    print("[DoenerGenerator] Order created:", ingredients.map(func(i): return i.name))
    return ingredients
```

**2. Zutaten sammeln und kombinieren**
Der Spieler sammelt Zutaten als einzelne Items, die als eigene Objekte (z. B. IngredientEntity in ingredient_entity.gd) im Spiel existieren. Diese Items werden zunächst im Spielerobjekt gehalten (siehe player.gd, Feld held_item_entity).
Der Spieler kann Zutaten auf einem Teller (PlateEntity, z. B. scenes/items/plate_entity.gd) ablegen. Das Dönerbrot selbst ist ein Objekt (z. B. DonerEntity in doner_entity.gd), das ein Array von Zutaten enthält. Der Teller dient als Sammelstelle, auf der Zutaten zu einem vollständigen Gericht zusammengefügt werden, bevor sie an den Kunden übergeben werden.
**3. Übergabe an die Bestellung**
Erst wenn der Spieler das fertige Gericht (z. B. einen Döner mit allen Zutaten) an den Kunden übergibt, werden die enthaltenen Zutaten aus dem Teller- oder Döner-Objekt entnommen und in die fulfilled_ingredients-Liste der Order eingetragen (order.gd).
**4. Bewertung und Scoring**
Nach der Übergabe prüft das Order-Objekt, wie gut die Bestellung erfüllt wurde. Die Bewertung erfolgt in order.gd, in den Methoden:
* evaluate_freshness(): Berechnung wie viele Zutaten sind korrekt, falsch oder fehlend sind
* evaluate_freshness(): Berechnung der durchschnittlichen Frische der gelieferten Zutaten
* evaluate_time_left(): Berechnung der verbleibenden Zeit bis zum Ablauf des Zeitlimits

Diese Teilbewertungen werden normalisiert und gewichtet zu einem Gesamtscore kombiniert. Der Scoring Manager (scoring_manager.gd) berechnet daraus das Münz-Delta (Belohnung oder Abzug) und sendet ein Signal mit dem Ergebnis (order_evaluated). Die Bewertung und das Ergebnis werden im Spiel z. B. für die Anzeige von Münzen und das Levelziel verwendet.




# Items und Zutaten (Ingredients/Items) [Leon, Leonard]

## Frische der Zutaten [Leonard]
Das Frische-System bewirkt, dass Gemüse-Zutaten (Tomate, Gurke, Salat, Zwiebel) mit der Zeit verderben, nachdem sie vom Spieler aufgehoben werden. Dies simuliert realistisches Gameplay, bei dem Spieler schnell arbeiten müssen, um hochwertige Döner zu servieren.
Nur Gemüse verdirbt. Brot und Fleisch haben immer 100% Frische.
### Ablauf
#### 1. Zutat aufheben, Zeitstempel setzen
Wenn ein Spieler eine Zutat von einer Arbeitsstation aufnimmt, wird sofort ein Zeitstempel gespeichert:



```gdscript

# scenes/items/ingredient_entity.gd

var creation_time: int = 0 # Millisekunden seit Spielstart



func _ready() -> void:

creation_time = Time.get_ticks_msec() # Zeitstempel speichern

```



**creation_time** = Der exakte Moment, in dem die Zutat aufgehoben wird.
#### 2. Zutat in Döner legen (DonerEntity)
Wenn eine Zutat zu einem Döner (DonerEntity) hinzugefügt wird, wird ein Dictionary mit ingredient, creation_time und is_vegetable in das Array ingredient_freshness_data geschrieben.
So speichert der Döner für jede enthaltene Zutat die relevanten Frische-Daten.



```gdscript

# scenes/items/doner_entity.gd

ingredient_freshness_data.append({

"ingredient": ingredient_entity.ingredient,

"creation_time": ingredient_entity.creation_time,

"is_vegetable": ingredient_entity.is_vegetable()

})

```
#### 3. Bestellung bewerten (Order.evaluate_freshness())



Wenn der Döner dem Kunden gegeben wird, wird die Frische berechnet:



```gdscript

# scripts/order.gd

func evaluate_freshness() -> float:

for data in fulfilled_freshness_data:

if data.is_vegetable:

var elapsed_sec: float = (Time.get_ticks_msec() - data.creation_time) / 1000.0
var freshness: float = clamp(1.0 - (elapsed_sec / 60.0), 0.0, 1.0)

```



**Formel**:
<img width="268" height="50" alt="image" src="https://github.com/user-attachments/assets/559a3e5a-6578-4cd5-acfc-ef4f8ac6d224" />
 - es wird normalisierter Wert zurückgegeben, damit er in den Gesamtscore einfliessen kann

### Probleme & To-Dos

* Fehlende Anzeige: Der Spieler sieht aktuell nicht, ob Gemüse alt ist. Geplant ist eine optische Änderung (z. B. Gemüse verfärbt sich dunkel/braun).

* Feste Werte: Die 120 Sekunden sind aktuell fest im Code ("hardcoded"). Das sollte später vom Schwierigkeitsgrad oder der Größe der Bestellung abhängen.

## Döner-Zutaten-Layering System [Leonard]
Das Döner-Layering-System in HSDOENER ist ein zweischichtiges System, das logische Zutaten-Daten mit visueller Darstellung verbindet. Die `ingredients`-Liste enthält die logischen Daten. Die Layer-Sprites werden dynamisch aktiviert/deaktiviert basierend auf der Ingredienten-Liste.

**Datei:** scenes/items/doner_entity.tscn

  

```

DonerEntity (Node2D, z_index=60)

├── Plate (Sprite2D) ......................... Teller

├── Base (Sprite2D, scale=0.666) ............ Döner-Basis

└── Ingredients (Node2D, scale=0.666)

├── brot_unten_1 (Sprite2D)

├── fleisch_1, fleisch_2 (Sprite2D)

├── tomate_1, tomate_2, tomate_3 (Sprite2D)

├── salat_1, salat_2, salat_3 (Sprite2D)

├── zwiebel_1, zwiebel_2, zwiebel_3 (Sprite2D)

├── gurke_1, gurke_2, gurke_3 (Sprite2D)

├── brot_oben_1 (Sprite2D)

└── sosse_1 (Sprite2D)

```

  

**Z-Order (von hinten nach vorne):**

1.  `_brot_unten` - Unteres Brot (Basis)

2.  `_fleisch_layers[]` - Fleisch-Schichten

3.  `_tomate_layers[]` - Tomaten

4.  `_salat_layers[]` - Salat

5.  `_zwiebel_layers[]` - Zwiebeln

6.  `_gurke_layers[]` - Gurken

7.  `_sosse` - Soße

8.  `_brot_oben` - Oberes Brot (Deckel)

  

### Layer-Sprites

  

Die Layer-Sprites werden in `_ready()` erstellt:

  

```gdscript

func _build_doner_layers() -> void:

# Brot

_brot_unten = _create_layer_sprite("brot_unten_1",

preload("res://assets/food/doener/brot-hinten.png"))

# Fleisch (2 Layer)

_fleisch_layers.append(_create_layer_sprite("fleisch_1",

preload("res://assets/food/doener/fleisch.png")))

_fleisch_layers.append(_create_layer_sprite("fleisch_2",

preload("res://assets/food/doener/fleisch-2.png")))

# Tomate (3 Layer)

_tomate_layers.append(_create_layer_sprite("tomate_1",

preload("res://assets/food/doener/tomate-1.png")))

_tomate_layers.append(_create_layer_sprite("tomate_2",

preload("res://assets/food/doener/tomate-2.png")))

_tomate_layers.append(_create_layer_sprite("tomate_3",

preload("res://assets/food/doener/tomate-3.png")))

# ... weitere Layer ...

_brot_oben = _create_layer_sprite("brot_oben_1",

preload("res://assets/food/doener/brot-oben.png"))

_sosse = _create_layer_sprite("sosse_1",

preload("res://assets/food/doener/sosse.png"))

```

  
### Layer-Erstellung (Asset-Pipeline)

  

Die visuellen Layer wurden durch einen strukturierten Design-Prozess erstellt:

  

1.  **Komposition in Photoshop:** Alle Layer-Komponenten wurden in einer Photoshop-Datei kombiniert, um die Überlagering (Occlusion) der Zutaten zu visualisieren und die optimale Platzierung jedes Layers zu bestimmen.

  

2.  **Export:** Jede Layer-Ebene wurde einzeln als PNG-Datei exportiert (z.B. `fleisch.png`, `tomate-1.png`, `salat-2.png`).

  

3.  **Organisation:** Die PNG-Dateien werden zentral in `assets/food/doener/` gespeichert und via `preload()` in der `_build_doner_layers()`-Methode referenziert.

  

  

## Datenfluss

  

### Von Logical zu Visual

  

```

Spieler platziert Zutat

↓

Player.pick_up_item(IngredientEntity)

↓

DonerEntity.add_ingredient(IngredientEntity)

↓

Validierung (Vorbereitung, Brot-Regel)

↓

ingredients.append(ingredient)

ingredient_freshness_data.append({...})

IngredientEntity.queue_free()

↓

_apply_doner_layers()

↓

```

  

### Visualisierungs-Prozess: `_apply_doner_layers()`

  

```gdscript

func _apply_doner_layers() -> void:

_hide_all_layers()

# Zähle Zutaten pro Typ

var counts: Dictionary = {}

for ing in ingredients:

var key := _render_key_for_item_id(ing.item_id)

counts[key] = int(counts.get(key, 0)) + 1

# Aktiviere Brot wenn vorhanden

if counts.has("brot"):

_brot_unten.visible = true

_brot_oben.visible = true

# Aktiviere Layer basierend auf Anzahl

_set_layers_visible(_fleisch_layers, int(counts.get("fleisch", 0)))

_set_layers_visible(_tomate_layers, int(counts.get("tomate", 0)))

_set_layers_visible(_salat_layers, int(counts.get("salat", 0)))

_set_layers_visible(_zwiebel_layers, int(counts.get("zwiebel", 0)))

_set_layers_visible(_gurke_layers, int(counts.get("gurke", 0)))

# Soße wenn vorhanden

if int(counts.get("sosse", 0)) > 0:

_sosse.visible = true

```

  

### Mapping: `_render_key_for_item_id()`

  

Konvertiert `item_id` in Render-Schlüssel:

  

```gdscript

func _render_key_for_item_id(id: StringName) -> StringName:

match id:

&"brot": return &"brot"

&"fleisch": return &"fleisch"

&"fleisch_burnt": return &"fleisch" # Verbranntes Fleisch = selbes Visuals

&"tomate": return &"tomate"

&"gurke": return &"gurke"

&"salat": return &"salat"

&"zwiebel": return &"zwiebel"

&"sosse": return &"sosse"

_: return &""

```

  

### Layer-Sichtbarkeit: `_set_layers_visible()`

  

```gdscript

func _set_layers_visible(layers: Array[Sprite2D], amount: int) -> void:

# Beispiel: amount=2, layers.size()=3

# → Layer 0 und 1 werden visible, 2 bleibt hidden

var limit: int = mini(amount, layers.size())

for i in range(limit):

layers[i].visible = true

```

**Beispiel:**

```

ingredients: [brot, fleisch, fleisch, tomate]

  

counts = {

"brot": 1,

"fleisch": 2,

"tomate": 1

}

  

Ergebnis:

├── brot_unten: visible = true

├── brot_oben: visible = true

├── fleisch_1: visible = true ✓

├── fleisch_2: visible = true ✓

├── fleisch_3: hidden

├── tomate_1: visible = true ✓

├── tomate_2: hidden

├── tomate_3: hidden

└── sosse: hidden

```
---

# Stationen (Stations)
### Sprites [Leonard]
Die Erstellung der visuellen Assets für die Stationen erfolgte in einem mehrstufigen Prozess:

1. Konzeption & KI-Generierung: Zunächst wurde mittels KI eine grafische Vorlage erstellt, die als gestalterische Basis diente.

2. Post-Processing (Photoshop): Die Rohvorlage wurde in Photoshop nachbearbeitet. Dabei wurde das Bild auf die Zielauflösung skaliert, Pixelfehler wurden korrigiert und die Details für den In-Game-Einsatz geschärft. Das Resultat ist das Base-Sprite (Default-Station).
Modulares Layer-System: Um die verschiedenen Stationen (z. B. Schneidestation, Tomatenbox) zu erstellen, wurde ein Ebenen-Modell verwendet. Alle Stationen nutzen das identische Base-Sprite als Fundament. Die spezifischen Funktionen werden durch zusätzliche Overlays dargestellt.

<img width="128" height="128" alt="Gurke" src="https://github.com/user-attachments/assets/753bd209-b987-4a71-9c0c-336f5bc086da" />
<img width="128" height="128" alt="Salat" src="https://github.com/user-attachments/assets/d4a2e08e-eaef-466a-9a2e-7a00aefd0f16" />
<img width="128" height="128" alt="Sosse" src="https://github.com/user-attachments/assets/58ceda9d-d6b7-41a7-984a-d1f778f38685" />
<img width="128" height="128" alt="workstation_up" src="https://github.com/user-attachments/assets/5695656e-d951-4c14-85ba-ecaf7f108bb4"/>
Dieser Workflow bietet gegenüber traditionellen Methoden erhebliche strategische Vorteile. Zunächst ist dieser Prozess signifikant schneller als das manuelle Pixeln jedes einzelnen Assets von Grund auf, was die Entwicklungszeit drastisch verkürzt. Zudem senkt er die Einstiegshürde für das Projektteam: Er ermöglicht es, hochwertige visuelle Ergebnisse zu erzielen, ohne dass tiefgreifende künstlerische Begabung oder langjährige Erfahrung in der Pixel-Art erforderlich sind. Ein weiterer entscheidender Faktor ist die Rechtssicherheit. Da sämtliche Assets auf Basis eigener KI-Generierungen und anschließender manueller Modifikationen erstellt wurden, entfällt die Gefahr von Urheberrechtsverletzungen, da keine fremden Assets aus dem Internet bezogen werden müssen.

## Visual Effects - Stationen [Salah]

Die Stationen wurden mit visuellen Effekten erweitert, um das Gameplay-Feedback zu verbessern und das Spielerlebnis immersiver zu gestalten.

### Dönerspieß (DonerStation) [Salah]

#### Rotations-Animation

Der Dönerspieß rotiert kontinuierlich mit zwei Zuständen:
- `rotate_normal`: Normales, gares Fleisch
- `rotate_burnt`: Verbranntes Fleisch (nach Ablauf des Burn-Timers)

#### Cook Pulse Animation

Während des Garens pulsiert die Farbe des Spießes zwischen warmen Tönen:

```gdscript
func _start_cook_pulse() -> void:
    if not doner_sprite or (cook_tween and cook_tween.is_running()):
        return

    cook_tween = create_tween().set_loops()
    cook_tween.tween_property(doner_sprite, "modulate", Color(1.0, 0.85, 0.65), 0.5) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
    cook_tween.tween_property(doner_sprite, "modulate", Color(1.0, 0.92, 0.8), 0.5) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)

func _stop_cook_pulse() -> void:
    if cook_tween and cook_tween.is_valid():
        cook_tween.kill()
        cook_tween = null
```


#### Partikel-Systeme [Salah]

- **SteamParticles**: Dampf über dem Spieß
  - Normale Farbe: `Color(1, 1, 1, 0.35)` (weißer Dampf)
  - Bei Verbrennung: `Color(0.25, 0.22, 0.22, 0.5)` (dunkler Rauch)
- **FireParticles**: Feuer unter dem Spieß

```gdscript
func _set_steam(emitting: bool, color: Color) -> void:
    if steam_particles:
        steam_particles.emitting = emitting
        steam_particles.color = color
```

#### Richtungsunterstützung [Salah]

Der Spieß rotiert sich kontinuierlich. Alle visuellen Elemente (Sprite, Steam, Fire) werden entsprechend rotiert und positioniert:

```gdscript
func _update_doner_direction() -> void:
    match direction:
        Direction.UP:
            base_pos = Vector2(0, -59)
            doner_sprite.rotation_degrees = 0
            steam_pos = Vector2(0, -90)
            fire_pos = Vector2(0, -20)
            steam_particles.direction = Vector2(0, -1)
        Direction.RIGHT:
            base_pos = Vector2(-32, -55)
            doner_sprite.rotation_degrees = -90
            steam_pos = Vector2(-60, -55)
            fire_pos = Vector2(-25, -40)
            steam_particles.direction = Vector2(-1, 0)
        # ... DOWN und LEFT analog
```

#### Visueller Zustand bei Verbrennung [Salah]

```gdscript
func _update_visual_state() -> void:
    _stop_cook_pulse()

    if burn_level == 0:
        _start_cook_pulse()
        doner_sprite.play("rotate_normal")
        _set_steam(true, Color(1, 1, 1, 0.35))
    else:
        doner_sprite.modulate = Color(0.45, 0.35, 0.35)
        doner_sprite.play("rotate_burnt")
        _set_steam(true, Color(0.25, 0.22, 0.22, 0.5))
```

### Schneidestation (CuttingStation) [Salah]

#### Ingredient Shake [Salah]

Während des Schneidens wackelt die Zutat horizontal:

```gdscript
const SHAKE_AMPLITUDE := 2.0
const SHAKE_DURATION := 0.04

func _start_ingredient_shake() -> void:
    if not stored_ingredient or not food:
        return

    _kill_tween(_ingredient_shake_tween)
    _ingredient_shake_tween = create_tween().set_loops()

    var base_x := food.position.x
    _ingredient_shake_tween.tween_property(food, "position:x", base_x + SHAKE_AMPLITUDE, SHAKE_DURATION)
    _ingredient_shake_tween.tween_property(food, "position:x", base_x - SHAKE_AMPLITUDE, SHAKE_DURATION)

func _stop_ingredient_shake() -> void:
    _kill_tween(_ingredient_shake_tween)
    _ingredient_shake_tween = null
    if food:
        food.position.x = 0
```

#### Steam Particles [Salah]

Dampf steigt während des Schneidens auf:

```gdscript
func _set_steam(emitting: bool) -> void:
    if steam_particles:
        steam_particles.emitting = emitting

func _set_effects(active: bool) -> void:
    _set_steam(active)
    if active:
        _start_ingredient_shake()
    else:
        _stop_ingredient_shake()
```

#### Progress Bar

Eine Fortschrittsanzeige zeigt den Schneidfortschritt an und verschwindet automatisch bei 0%:

```gdscript
func _update_cutting(delta: float) -> void:
    progress_bar.visible = cutting_progress > 0.0

    if not cutting:
        if cutting_progress > 0.0:
            cutting_progress -= delta / 2  # Langsames Zurücksetzen
            progress_bar.value = (cutting_progress / CUTTING_DURATION) * 100
    else:
        if cutting_progress < CUTTING_DURATION:
            cutting_progress += delta
            progress_bar.value = (cutting_progress / CUTTING_DURATION) * 100
        else:
            _finish_cut()
```

---

# Spieler (Player) [Salah]

Das Spieler-System ist das zentrale Gameplay-Element und ermöglicht die Steuerung des Kochs durch einen oder zwei Spieler gleichzeitig.

## Architektur

Die `Player`-Klasse erweitert `CharacterBody2D` und implementiert ein vollständiges Bewegungs-, Interaktions- und Item-Handling-System.

```
Player (CharacterBody2D)
├── State Machine (FREE, CARRYING, INTERACTING, CUTTING, DISABLED)
├── Input System (Zwei-Spieler-Unterstützung)
├── Item Management (Zelda-Style Overhead)
├── Animation System (8-Richtungen)
└── Station Interaction System
```

## State Machine [Salah]

Der Spieler durchläuft verschiedene Zustände:
- **FREE**: Normale Bewegung möglich
- **CARRYING**: Spieler trägt ein Item
- **INTERACTING**: Spieler interagiert mit einer Station
- **CUTTING**: Spieler schneidet gerade (z.B. am Dönerspieß)
- **DISABLED**: Eingaben deaktiviert (z.B. während Pausen)

```gdscript
enum State { FREE, CARRYING, INTERACTING, CUTTING, DISABLED }

func set_state(new_state: State) -> void:
    if current_state == new_state:
        return
    var old := current_state
    current_state = new_state

    # Cutting Animation starten/stoppen
    if new_state == State.CUTTING:
        _start_cutting_animation()
    elif old == State.CUTTING:
        _stop_cutting_animation()

    state_changed.emit(old, new_state)
```

**Zustandsdiagramm:**
```
[FREE] ──pickup──> [CARRYING]
   │                    │
   │<───drop────────────┘
   │
   └──interact_b──> [CUTTING] ──finish/release──> [FREE]

[DISABLED] - Pausiert alle Eingaben
```

## Zwei-Spieler Input-Mapping [Salam]

Das System unterstützt zwei Spieler mit unterschiedlichen Eingabegeräten:

| Spieler | Bewegung | Interaktion A | Interaktion B |
|---------|----------|---------------|---------------|
| 1 | WASD | E | C |
| 2 | Pfeiltasten | Enter | Backspace |

```gdscript
const INPUT_MAP := {
    PlayerNumber.ONE: {
        InputAction.MOVE: {
            "right": "move_right_p1",
            "left":  "move_left_p1",
            "down":  "move_down_p1",
            "up":    "move_up_p1",
        },
        InputAction.INTERACT_A: "interact_a_p1",
        InputAction.INTERACT_B: "interact_b_p1",
    },
    PlayerNumber.TWO: {
        InputAction.MOVE: {
            "right": "move_right_p2",
            "left":  "move_left_p2",
            "down":  "move_down_p2",
            "up":    "move_up_p2",
        },
        InputAction.INTERACT_A: "interact_a_p2",
        InputAction.INTERACT_B: "interact_b_p2",
    }
}
```

### Dynamisches Controller/Keyboard Icon-Switching [Salam]

Das System erkennt automatisch, ob der Spieler Tastatur oder Controller verwendet und passt die angezeigten Icons entsprechend an:

```gdscript
func _input(event: InputEvent) -> void:
    var game_state := GameState.get_or_create_state()
    var device_name = InputEventHelper.get_device_name(event)
    if device_name != game_state.last_device_used[player_number] and _input_is_from_player(event) == player_number:
        game_state.last_device_used[player_number] = device_name
        GlobalState.save()
        _update_interaction_buttons()
```

## Zelda-Style Item Holding [Salah]

Items werden über dem Kopf des Spielers angezeigt mit einer sanften Bobbing-Animation während der Bewegung. Ein weißer, abgerundeter Hintergrund-Bubble umrahmt das gehaltene Item.

```gdscript
func _start_bobbing() -> void:
    is_bobbing = true
    _kill_tween(bobbing_tween)
    bobbing_tween = create_tween().set_loops()

    const BOB_AMPLITUDE := 2.0
    const BOB_DURATION := 0.25
    var up_pos := base_held_item_offset + Vector2(0, -BOB_AMPLITUDE)
    var down_pos := base_held_item_offset + Vector2(0, BOB_AMPLITUDE)

    bobbing_tween.tween_property(held_item_anchor, "position", up_pos, BOB_DURATION / 2) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
    bobbing_tween.tween_property(held_item_anchor, "position", down_pos, BOB_DURATION / 2) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)

func _stop_bobbing() -> void:
    is_bobbing = false
    _kill_tween(bobbing_tween)

    var return_tween := create_tween()
    return_tween.tween_property(held_item_anchor, "position", base_held_item_offset, 0.15) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_OUT)
```

### Automatisches Zutaten-Kombinieren [Leonard]

Wenn der Spieler bereits einen Döner hält und eine Zutat aufnimmt, wird diese automatisch zum Döner hinzugefügt:

```gdscript
func pick_up_item(item: ItemEntity) -> bool:
    # Special case: Döner + Ingredient = automatisches Hinzufügen
    if held_item_entity is DonerEntity and item is IngredientEntity:
        var doner := held_item_entity as DonerEntity
        var ingredient_entity := item as IngredientEntity
        if doner.add_ingredient(ingredient_entity):
            return true
        return false

    # Symmetrisch: Ingredient + Döner
    if held_item_entity is IngredientEntity and item is DonerEntity:
        var ingredient_entity := held_item_entity as IngredientEntity
        var doner := item as DonerEntity
        if doner.add_ingredient(ingredient_entity):
            held_item_entity = doner
            doner.attach_to(held_item_anchor)
            doner.visible = true
            item_background.visible = true
            return true
        return false
    # ... normale Aufnahme-Logik
}
```

## 8-Richtungen Animation [Salah]

Die Bewegungsanimation unterstützt 8 Richtungen für flüssigere Darstellung:

```gdscript
func _get_run_animation(dir: Vector2) -> String:
    var degrees = rad_to_deg(dir.normalized().angle())

    if degrees >= -22.5 and degrees < 22.5:
        return "run_right"
    elif degrees >= 22.5 and degrees < 67.5:
        return "run_down_right"
    elif degrees >= 67.5 and degrees < 112.5:
        return "run_down"
    elif degrees >= 112.5 and degrees < 157.5:
        return "run_down_left"
    elif degrees >= 157.5 or degrees < -157.5:
        return "run_left"
    elif degrees >= -157.5 and degrees < -112.5:
        return "run_up_left"
    elif degrees >= -112.5 and degrees < -67.5:
        return "run_up"
    elif degrees >= -67.5 and degrees < -22.5:
        return "run_up_right"
    return "run_up_right"
```

### Richtungsabhängige Idle-Animation [Salah]

Beim Stehenbleiben wird je nach letzter Blickrichtung die passende Idle-Animation gewählt:

```gdscript
func _update_animation(direction: Vector2) -> void:
    var anim: String
    if direction == Vector2.ZERO:
        # Idle: wähle basierend auf letzter Bewegungsrichtung
        anim = "idleBackView" if facing_dir.y < 0 else "idle"
    else:
        anim = _get_run_animation(direction)

    if sprite.animation != anim:
        sprite.play(anim)
```

## Cutting Animation [Salah]

Während des Schneidens wird eine rhythmische Animation abgespielt:

```gdscript
func _start_cutting_animation() -> void:
    _kill_tween(cutting_tween)
    cutting_tween = create_tween().set_loops()
    var base_pos := sprite.position

    # Wind-up (hoch)
    cutting_tween.tween_property(sprite, "position:y", base_pos.y - 1.5, 0.12) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)

    # Chop down
    cutting_tween.tween_property(sprite, "position:y", base_pos.y + 2.0, 0.08) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)

    # Horizontal shake
    cutting_tween.tween_property(sprite, "position:x", base_pos.x + 0.8, 0.03) \
        .set_trans(Tween.TRANS_SINE)
    cutting_tween.tween_property(sprite, "position:x", base_pos.x - 0.8, 0.03) \
        .set_trans(Tween.TRANS_SINE)
    cutting_tween.tween_property(sprite, "position:x", base_pos.x, 0.03) \
        .set_trans(Tween.TRANS_SINE)

    # Return to base
    cutting_tween.tween_property(sprite, "position:y", base_pos.y, 0.14) \
        .set_trans(Tween.TRANS_SINE).set_ease(Tween.EASE_IN_OUT)
```

## Sprites [Salah]

Es stehen 6 verschiedene Spieler-Skins zur Auswahl, jeweils in 128px Auflösung. Die Sprite-Frames werden über das Character Selection System geladen.

---

# Frühe Order/NPC Implementierung [Salah]

Im November 2025 wurde die erste Version des Bestellungssystems implementiert, die später von Leonard erweitert wurde. Diese frühe Arbeit legte den Grundstein für das ausgereiftere System.

## Order Queue System [Salah]

Die grundlegende Warteschlangen-Logik für Bestellungen wurde implementiert:
- Bestellungen werden in einer Queue verwaltet
- Kunden werden der Reihe nach bedient
- System zur Validierung von korrekten/falschen Bestellungen

## Serve Correct/Wrong Logik [Salah]

Ein System zur Überprüfung, ob eine Bestellung korrekt erfüllt wurde:
- Vergleich der gelieferten Zutaten mit den bestellten
- Feedback an den Spieler (richtig/falsch)
- Grundlage für das spätere Bewertungssystem

## Logik-Trennung [Salah]

Die Spiellogik wurde in separate Manager-Klassen aufgeteilt:
- **Bessere Code-Organisation**: Jeder Manager hat eine klare Verantwortung
- **Unabhängige Weiterentwicklung**: Teams können parallel an verschiedenen Systemen arbeiten
- **Grundlage für GameManager**: Die spätere zentrale Spielsteuerung baut auf dieser Trennung auf

Diese frühe Architekturentscheidung ermöglichte die modulare Struktur des finalen Spiels mit separaten Managern für Zeit, Bestellungen, Kunden und Bewertung.

---

# Level-Management
# Game Loop

---

# UI und Menüs [Salah]

## Character Selection Menu [Salah]

Das Charakterauswahlsystem ermöglicht es beiden Spielern, vor Spielbeginn ihren Koch-Charakter auszuwählen. Das System ist inspiriert vom Mortal Kombat Auswahlbildschirm mit simultaner Spielerauswahl.

### UI-Struktur

Das Character Selection Menu besteht aus folgenden Hauptkomponenten:

```
CharacterSelectMenu (Control)
├── P1CharacterGrid (GridContainer)    # Charakter-Buttons für Spieler 1
├── P2CharacterGrid (GridContainer)    # Charakter-Buttons für Spieler 2
├── P1Portrait / P2Portrait            # Große Vorschau des gewählten Charakters
├── P1NameLabel / P2NameLabel          # Name des gewählten Charakters
├── P1ReadyLabel / P2ReadyLabel        # "Bereit!" Anzeige
├── StartButton                        # Spiel starten
├── Navigation Hints                   # Dynamische Button-Icons
└── CharacterSelectionManager          # Logik-Manager
```

### CharacterSelectMenu Logik [Salah]

Die Hauptklasse verwaltet den gesamten Auswahlprozess:

```gdscript
class_name CharacterSelectMenu
extends Control

signal selection_complete

# UI references
@onready var p1_grid: GridContainer = %P1CharacterGrid
@onready var p2_grid: GridContainer = %P2CharacterGrid
@onready var p1_ready_label: Label = %P1ReadyLabel
@onready var p2_ready_label: Label = %P2ReadyLabel
@onready var start_button: Button = %StartButton
@onready var p1_portrait: TextureRect = %P1Portrait
@onready var p2_portrait: TextureRect = %P2Portrait

# State
var players_ready = { Player.PlayerNumber.ONE: false, Player.PlayerNumber.TWO: false }
var focus_index := { Player.PlayerNumber.ONE: 0, Player.PlayerNumber.TWO: 0 }
```

### Dynamische Grid-Erstellung [Salah]

Die Charakter-Buttons werden dynamisch aus der CharacterDatabase erstellt:

```gdscript
func _create_character_grids() -> void:
    assert(selection_manager)
    assert(selection_manager.character_database)

    var characters = selection_manager.character_database.get_all_characters()

    for player in Player.PlayerNumber.values():
        buttons[player].clear()

    for character in characters:
        _add_character_button(Player.PlayerNumber.ONE, p1_grid, character)
        _add_character_button(Player.PlayerNumber.TWO, p2_grid, character)

func _add_character_button(player: Player.PlayerNumber, grid: GridContainer, character) -> void:
    var btn: CharacterButton = character_button.instantiate()
    btn.setup(character)
    btn.focus_mode = Control.FOCUS_ALL
    btn.pressed.connect(_on_character_selected.bind(player, character.character_id))
    grid.add_child(btn)
    buttons[player].append(btn)
```

### Simultane Spieler-Navigation [Salah]

Beide Spieler können gleichzeitig und unabhängig navigieren:

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if not visible:
        return

    # Spieler 1 Navigation
    if event.is_action_pressed("move_left_p1"):
        _navigate(Player.PlayerNumber.ONE, -1)
    elif event.is_action_pressed("move_right_p1"):
        _navigate(Player.PlayerNumber.ONE, +1)
    elif event.is_action_pressed("interact_a_p1"):
        _confirm(Player.PlayerNumber.ONE)

    # Spieler 2 Navigation
    elif event.is_action_pressed("move_left_p2"):
        _navigate(Player.PlayerNumber.TWO, -1)
    elif event.is_action_pressed("move_right_p2"):
        _navigate(Player.PlayerNumber.TWO, +1)
    elif event.is_action_pressed("interact_a_p2"):
        _confirm(Player.PlayerNumber.TWO)

    # Spiel starten wenn beide bereit
    elif event.is_action_pressed("start_game") and players_ready[Player.PlayerNumber.ONE] and players_ready[Player.PlayerNumber.TWO]:
        _on_start_pressed()

func _navigate(player: Player.PlayerNumber, direction: int) -> void:
    if buttons[player].is_empty():
        return

    focus_index[player] = wrapi(
        focus_index[player] + direction,
        0,
        buttons[player].size()
    )

    _update_focus(player)
```

### CharacterButton mit Spieler-Fokus [Salah]

Jeder Button zeigt visuell an, welcher Spieler ihn fokussiert:

```gdscript
@tool
extends TextureButton
class_name CharacterButton

@export var p1_focus_color := Color(0.3, 0.6, 1.0, 0.35)   # Blau für P1
@export var p2_focus_color := Color(1.0, 0.3, 0.3, 0.35)   # Rot für P2
@export var mouse_focus_color := Color(1.1, 1.1, 1.1, 0.15)

var p1_focused := false
var p2_focused := false

func set_player_focus(player: Player.PlayerNumber, enabled: bool) -> void:
    match player:
        Player.PlayerNumber.ONE:
            p1_focused = enabled
        Player.PlayerNumber.TWO:
            p2_focused = enabled
    _update_background()

func _update_background() -> void:
    var color_to_use: Color = Color.TRANSPARENT
    var show_background: bool = false

    if p1_focused and p2_focused:
        # Beide Spieler auf gleichem Charakter = Mischfarbe
        color_to_use = p1_focus_color.lerp(p2_focus_color, 0.5)
        show_background = true
    elif p1_focused:
        color_to_use = p1_focus_color
        show_background = true
    elif p2_focused:
        color_to_use = p2_focus_color
        show_background = true

    background.visible = show_background
    if show_background:
        background.color = color_to_use
```

### Dynamische Button-Icons [Salah]

Die Steuerungshinweise passen sich automatisch an das verwendete Eingabegerät an:

```gdscript
func _update_buttons_texture() -> void:
    var game_state := GameState.get_or_create_state()

    # Spieler 1 Icons
    %P1NavigationHintButtonLeft.texture = $InputIconMapper.get_icon(
        $InputIconMapper.get_event_for_device(
            Player.INPUT_MAP[Player.PlayerNumber.ONE][Player.InputAction.MOVE].left,
            game_state.last_device_used[Player.PlayerNumber.ONE]
        )
    )
    %P1NavigationHintButtonRight.texture = $InputIconMapper.get_icon(
        $InputIconMapper.get_event_for_device(
            Player.INPUT_MAP[Player.PlayerNumber.ONE][Player.InputAction.MOVE].right,
            game_state.last_device_used[Player.PlayerNumber.ONE]
        )
    )
    %P1SelectionHintButton.texture = $InputIconMapper.get_icon(
        $InputIconMapper.get_event_for_device(
            Player.INPUT_MAP[Player.PlayerNumber.ONE][Player.InputAction.INTERACT_A],
            game_state.last_device_used[Player.PlayerNumber.ONE]
        )
    )

    # Spieler 2 Icons analog...

    # Start-Button Icon
    %StartHintButton.texture = $InputIconMapper.get_icon(
        $InputIconMapper.get_event_for_device("start_game", $InputIconMapper.last_joypad_device)
    )
```

### UI-Status Updates [Salah]

Die UI aktualisiert sich basierend auf dem Auswahlstatus:

```gdscript
func _update_ui() -> void:
    _update_player_ui(Player.PlayerNumber.ONE)
    _update_player_ui(Player.PlayerNumber.TWO)

    var both_ready: bool = players_ready[Player.PlayerNumber.ONE] and players_ready[Player.PlayerNumber.TWO]
    start_button.disabled = not both_ready
    start_button.text = "SPIEL STARTEN" if both_ready else "Warte auf " + _waiting_players()

func _update_player_ui(player: Player.PlayerNumber) -> void:
    var game_state := GameState.get_or_create_state()
    var character = %CharacterSelectionManager.get_character_for_player(game_state, player)
    if not character:
        return

    if player == Player.PlayerNumber.ONE:
        p1_portrait.texture = character.portrait
        p1_name_label.text = character.display_name
        p1_ready_label.visible = players_ready[player]
    else:
        p2_portrait.texture = character.portrait
        p2_name_label.text = character.display_name
        p2_ready_label.visible = players_ready[player]

func _waiting_players() -> String:
    var list := []
    if not players_ready[Player.PlayerNumber.ONE]: list.append("P1")
    if not players_ready[Player.PlayerNumber.TWO]: list.append("P2")
    return " & ".join(list)
```

### Bedienungsübersicht

| Spieler | Navigation | Auswahl bestätigen | Spiel starten |
|---------|------------|-------------------|---------------|
| 1 | A / D | E | Leertaste |
| 2 | ← / → | Enter | Leertaste |

Beide Spieler können gleichzeitig ihren Charakter auswählen. Der Start-Button wird erst aktiv, wenn beide Spieler gewählt haben.

---

## Character Selection System - Datenarchitektur [Salah]

Das Charakterauswahlsystem verwendet eine ressourcenbasierte Architektur für maximale Flexibilität.

### 1. CharacterData (Resource) [Salah]

Speichert die Daten eines einzelnen Charakters:

```gdscript
class_name CharacterData
extends Resource

## Eindeutige ID für Matching
@export var character_id: StringName = ""

## Anzeigename im UI
@export var display_name: String = ""

## Portrait für Selection-Screen (128x128px empfohlen)
@export var portrait: Texture2D

## Sprite-Frames für Gameplay
@export var sprite_frames: SpriteFrames

## Optional: Beschreibung
@export_multiline var description: String = ""
```

### 2. CharacterDatabase (Resource) [Salah]

Verwaltet alle verfügbaren Charaktere:

```gdscript
class_name CharacterDatabase
extends Resource

## Alle verfügbaren Charaktere
@export var characters: Array[CharacterData] = []

## Charakter per ID finden
func get_character(character_id: StringName) -> CharacterData:
    for character in characters:
        if character.character_id == character_id:
            return character
    return null

## Alle Charaktere zurückgeben (für zukünftige Unlock-Logik)
func get_all_characters() -> Array[CharacterData]:
    return characters
```

### 3. CharacterSelectionManager [Salah]

Verwaltet die aktuelle Auswahl während der Session und persistiert sie im GameState:

```gdscript
extends Node
class_name CharacterSelectionManager

signal selection_changed(player_number: int, character_id: StringName)

@export var character_database: CharacterDatabase

func _ready() -> void:
    assert(character_database)
    var game_state := GameState.get_or_create_state()
    if character_database:
        game_state.character_database = character_database
        GlobalState.save()

func select_character(player_number: Player.PlayerNumber, character_id: StringName) -> void:
    if character_database.get_character(character_id):
        var game_state := GameState.get_or_create_state()
        game_state.character_selections[player_number] = character_id
        selection_changed.emit(player_number, character_id)
    else:
        push_warning("Character ID not found: %s" % character_id)

static func get_sprite_frames_for_player(game_state: GameState, player_number: Player.PlayerNumber) -> SpriteFrames:
    var character_id = game_state.character_selections.get(player_number)
    var character = game_state.character_database.get_character(character_id)
    return character.sprite_frames if character else null
```

### Verfügbare Charaktere [Salah]

Es stehen 6 verschiedene Koch-Charaktere zur Auswahl:
- Chef One
- Chef Two
- Chef Three
- Chef Four
- Chef Five
- Chef Six

Jeder Charakter hat eigene Sprite-Frames für alle Animationen (idle, idleBackView, run_up, run_down, run_left, run_right, run_up_left, run_up_right, run_down_left, run_down_right).

---

# Branding & Logo [Salah]

## HSDöner Logo-Integration [Salah]

Das gesamte visuelle Branding des Spiels wurde durch ein einheitliches Logo-System ersetzt, das das Godot-Standard-Logo durch das HSDöner-Branding ersetzt.

### Änderungen

| Bereich | Beschreibung |
|---------|--------------|
| **App-Icon** | `icon.png` ersetzt (1280x1280 px HSDöner Logo) |
| **Opening Screen** | Logo in Splash Screen integriert |
| **Hauptmenü** | LogoTexture Node hinzugefügt, ersetzt Text-Label |

### Asset-Struktur

Die Logo-Assets befinden sich in einer eigenen Struktur:

```
assets/branding/logo/
├── logo.png                    # Haupt-Logo (App-Icon)
├── hsdoener_splash.png         # Opening Screen Splash
└── hsdoener_menu_logo.png      # Hauptmenü Logo
```

### Integration

Das Logo wird an folgenden Stellen verwendet:
- **Opening Scene**: Wird beim Spielstart als Splash Screen angezeigt
- **Hauptmenü**: Ersetzt das ursprüngliche Text-Label durch eine Textur
- **App-Icon**: Wird als Anwendungssymbol in der Taskleiste und auf dem Desktop angezeigt

---

# Audio
# Map, Tileset
