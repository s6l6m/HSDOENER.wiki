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
Der Spieler sammelt Zutaten als einzelne Items, die als eigene Objekte (z. B. IngredientEntity in ingredient_entity.gd) im Spiel existieren. Diese Items werden zunächst im Spielerobjekt gehalten (siehe player.gd, Feld held_item_entity).
Der Spieler kann Zutaten auf einem Teller (PlateEntity, z. B. scenes/items/plate_entity.gd) ablegen. Das Dönerbrot selbst ist ein Objekt (z. B. DonerEntity in doner_entity.gd), das ein Array von Zutaten enthält. Der Teller dient als Sammelstelle, auf der Zutaten zu einem vollständigen Gericht zusammengefügt werden, bevor sie an den Kunden übergeben werden.  
**3. Übergabe an die Bestellung**   
Erst wenn der Spieler das fertige Gericht (z. B. einen Döner mit allen Zutaten) an den Kunden übergibt, werden die enthaltenen Zutaten aus dem Teller- oder Döner-Objekt entnommen und in die fulfilled_ingredients-Liste der Order eingetragen (order.gd).  
**4. Bewertung und Scoring**   
Nach der Übergabe prüft das Order-Objekt, wie gut die Bestellung erfüllt wurde. Die Bewertung erfolgt in order.gd, in den Methoden:
* evaluate_freshness(): Berechnung wie viele Zutaten sind korrekt, falsch oder fehlend sind
* evaluate_freshness(): Berechnung der durchschnittlichen Frische der gelieferten Zutaten
* evaluate_time_left(): Berechnung der verbleibenden Zeit bis zum Ablauf des Zeitlimits

Diese Teilbewertungen werden normalisiert und gewichtet zu einem Gesamtscore kombiniert. Der Scoring Manager (scoring_manager.gd) berechnet daraus das Münz-Delta (Belohnung oder Abzug) und sendet ein Signal mit dem Ergebnis (order_evaluated). Die Bewertung und das Ergebnis werden im Spiel z. B. für die Anzeige von Münzen und das Levelziel verwendet.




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

# Spieler (Player)
# Level-Management
# Game Loop
# UI und Menüs
# Audio
# Map, Tileset