# Einleitung
Dieses Wiki dient als zentrale technische Dokumentation für unser Projekt. Es dokumentiert nicht nur den finalen Stand der Entwicklung, sondern beleuchtet primär den Entstehungsprozess der einzelnen Systemkomponenten. Jedes Teammitglied gibt hier detaillierte Einblicke in die technische Umsetzung seiner Verantwortungsbereiche. Es ist jeder Abschnitt mit dem Namen des entsprechenden Verfassers gekennzeichnet.


# GitHub Repository [Salam]
Um eine einheitliche und saubere Entwicklungsumgebung zu gewährleisten und die Qualität währen des gesamten Projektverlaufs sicherzustellen, wurde folgendes in der Repository implementiert:
- **Branch Protection ([Main Branch](https://github.com/s6l6m/HSDOENER/tree/main))**: Der Main-Branch wurde durch Regeln gesichert. Änderungen bzw. Commits können nicht direkt gepusht werden, sondern erfordern zwingend einen Pull Request.
- **Issue Management**: Falls nötig stellt der Einsatz von [Issue Template](https://github.com/s6l6m/HSDOENER/blob/main/.github/ISSUE_TEMPLATE/allgemein.md) stellt sicher, dass Issues/Tickets für die Abarbeitung strukturiert und nachvollziehbar sind.
Beispiel Issue:
	```
	Beschreibung:  
	CI Pipeline hinzufügen, um Builds in main nach Pull Requests zu erstellen.  
	Aufgaben:
	-   CI Pipeline erstellen
	-   Soll nur in main getriggert werden.
	Done-Wenn:  
	CI Pipeline funktioniert und ein Build getestet werden kann.
	```
- **Project Board**: Ein Project Board in GitHub dient als Tool, um den Status der Entwicklung für alle Mitglieder transparent zu machen und vereinfacht die Zuweisung von Issues/Tasks.
- **GitHub Actions** [Issues: [1](https://github.com/s6l6m/HSDOENER/issues/17)|[2](https://github.com/s6l6m/HSDOENER/issues/22)]: Um Fehler beim Export und Builds zu vermeiden und Plattformkompatiblität zu garantieren, wurden zwei Actions im Projekt erstellt:
	- [**Workflow 1 (*Pull Requests*)**](https://github.com/s6l6m/HSDOENER/blob/main/.github/workflows/test_build.yml):  Automatisierter Export-Versuch für alle Zielplattformen (Windows, Mac und Linux)
	- [**Workflow 2 (*Continuous Deployment*)**](https://github.com/s6l6m/HSDOENER/blob/main/.github/workflows/build.yml): Kompilierung des Projekts in Main-Branch und automatischer Upload der ausführbaren Dateien (Build Artifacts).
# Merge-Management [Salam]
Als **Merge Master** wurde der Integrationsprozess in den `main`-Branch gesteuert:
- **Conflict Resolution:** Manuelle Auflösung von Merge-Konflikten.
- **Pull Request Reviews:** Kontrolle der Code-Beiträge vor dem Merge, um die Einhaltung der Projektstandards sicherzustellen.
- **Code-Refactoring:** Bereinigung redundanter Logik und Optimierung der Skriptstruktur.
- **Einbindung:** Sicherstellung, dass neu hinzugefügte Elemente korrekt mit den bestehenden Komponenten einwandfrei funktionieren.
# Projekt-Architektur [Salam]
Im Projekt wurde ein etabliertes Plugin/Framework ([**Godot-Game-Template [MIT]**](https://github.com/Maaack/Godot-Game-Template)) verwendet. Die Entscheidung für dieses Template basiert auf folgenden strategischen Überlegungen:
- **Best Practices**: Das Plugin/Framework erzwingt eine saubere Trennung zwischen Login und UI, was den Lernprozess beschleunigt und auf best-practices ausrichtet.
- **Modularität**: Es ermöglicht eine modulate Entwicklung, bei der Kernkomponenten des Spiels unabhängig von Menüsystem programmiert werden kann.
- **Konfigurierbarkeit**: Man kann alle Teile des Frameworks konfigurieren und für eigene Bedürfnisse einstellen.

Durch die Integration des Frameworks wurden folgende Teile implementiert und für das Projekt angepasst:
- **Menüsysteme**: Ein Hauptmenü, Optionsmenü(Einstellungen) sowie ein Pause-Menü.
- **Globaler Scene-Loader**: Ein Mechanismus für den Übergang zwischen Szenen, der die erstellten Levels schnell und effizient laden kann.
- **Einstellungen**: Ein persistentes System zum Speichern und Laden von States und Benutzereinstellungen.
- **Globaler UI-Audio-player**: Eine Komponente, die fürs abspielen von Sounds bei Interaktionen mit UI. 

Im Projekt wurden *[`Singletons (Autoload)`](https://docs.godotengine.org/en/latest/tutorials/scripting/singletons_autoload.html)* genutzt, um globale Manager-Klassen zu erstellen. Diese sind projektweit verfügbar und ermöglichen eine saubere Kommunikation zwischen Szenen, ohne Abhängigkeiten hart zu verdrahten.
Folgende *Auto-loads* sind aus dem Framework eingebunden:
- **AppConfig**: Verwaltet zentrale Projekteinstellungen und persistente Daten.
- **SceneLoader**: Ermöglicht effiziente und schnelle Szenenübergänge.
- **ProjectMusicController**: Ein globaler Audioplayer für die Hintergrundmusik.
- **ProjectUISoundController**: Verknüpft Sounds zentral mit UI-Events (z. B. Button-Klicks).
<img width="794" height="auto" alt="Autoloads" src="https://github.com/user-attachments/assets/a220865b-ae06-4d73-9ac2-e688334fe7b0" />

# UI-Theme [Salam]
Ein zentraler Aspekt der UI ist eine konsistente visuelle Darstellung. Im Projekt wurde eine globale Theme-Resource [[`main.tres`](https://github.com/s6l6m/HSDOENER/blob/main/resources/themes/main.tres)] erstellt [Issue:[1](https://github.com/s6l6m/HSDOENER/issues/8)]. Dies bietet viele Vorteile in Godot:
1. **Konsistenz**: Alle UI-Komponenten im Projekt in jeder Szene benutzen automatisch demselben Design.
2. **Wartbarkeit**: Änderungen am Design müssen nur an einer Stelle vorgenommen werden und werden automatisch im gesamten Projekt übernommen.
3. **Skalierbar**: Neue UI-Komponenten und Varianten werden für zukünftige Features einfacher integriert.
<img width="1163" height="auto" alt="Theme" src="https://github.com/user-attachments/assets/449230a5-f2bb-421c-a166-3933295ed01c" />

Das UI-Design orientiert sich maßgeblich an der Ästhetik von ***Overcooked*** [[1]](https://www.gameuidatabase.com/gameData.php?id=496) [[2]](https://www.gameuidatabase.com/gameData.php?id=235). Ziel war eine intuitive und spielerische Benutzerführung [Issue:[1](https://github.com/s6l6m/HSDOENER/issues/5)|[2](https://github.com/s6l6m/HSDOENER/issues/8)|[3](https://github.com/s6l6m/HSDOENER/issues/37)].
- **Stil**: Menüs und Panels sind im **Papierformat** gestaltet, um eine organische und haptische Optik zu erzeugen.
- **Farbgebung**: Die Farben wurden für eine klare visuelle Hierarchie und intuitive Bedienbarkeit optimiert.
<img width="1915" height="auto" alt="Main Menu" src="https://github.com/user-attachments/assets/57ccd03c-db87-4aa0-8216-df2a378ba702" />

<img width="3148" height="auto" alt="Settings" src="https://github.com/user-attachments/assets/7cf8d41f-145b-4ed2-9789-a2eb43fbf395" />


# Audio [Salam]
Das Audiosystem ist modular aufgebaut und trennt strikt zwischen globalen UI-Sounds und dynamischen In-Game Effekten.
In [`default_bus_layout.tres`](https://github.com/s6l6m/HSDOENER/blob/main/default_bus_layout.tres) werden dedizierte Audio-Busse definiert, um die Lautstärke von Musik und Effekten unabhängig zu regeln:
- **Music Bus:** Gesteuert durch den `ProjectMusicController`
- **SFX Bus:** Verwendet für alle Soundeffekte, inklusive UI-Interaktionen via `ProjectUISoundController`.
<img width="447" height="auto" alt="Audio Lanes" src="https://github.com/user-attachments/assets/cbeba12f-171c-4700-839f-31cd3b20550c" />


Für das In-Game Audio-Effekten wurde ein spezialisierter [`AudioPlayerManager`](https://github.com/s6l6m/HSDOENER/blob/main/scripts/audio/audio_player_manager.tscn) entwickelt [Issue:[1](https://github.com/s6l6m/HSDOENER/issues/86)]. Im Gegensatz zu den globalen Autoloads wird dieser nur innerhalb der Spielszenen instanziiert. Dabei ist folgendes wichtig:
- **[AudioCue](https://github.com/s6l6m/HSDOENER/blob/main/scripts/audio/AudioCue.gd):** Eine eigene Ressourcen-Klasse, die Parameter wie `Lautstärke`,  `loop`, `unpausable` und den AudioStream bündelt. 
<img width="509" height="235" alt="AudioCue example" src="https://github.com/user-attachments/assets/6da93041-2984-4346-b131-c8a25c0b528a" />

- **Statische Instanz:** Der Manager nutzt ein **Singleton-Pattern** via `static var _instance`, das im `_ready`-Lifecycle zugewiesen wird. Dies ermöglicht einen einfachen Zugriff ohne die Notwendigkeit eines permanenten Autoloads.
- **Enum-basierte Steuerung:** Sounds werden über eine `AudioID` (Enum) aufgerufen. Dies verhindert Tippfehler bei Dateipfaden und macht den Code wartungsfreundlicher:
`AudioPlayerManager.play(AudioPlayerManager.AudioID.PLAYER_MOVE)` Beim Aufruf generiert der Manager automatisch einen `AudioStreamPlayer` und gibt diesen zurück. Einmalige Sounds werden nach dem Abspielen automatisch aus dem Speicher entfernt (`queue_free`). Loop-Sounds bleiben aktiv, bis sie explizit über ihre Referenz gestoppt werden `AudioPlayerManager.stop(audio_player_instance)`.
# State Management [Salam]
Im Projekt wird ein mehrstufiger State-Management-System verwendet:

**1. [PlayerConfig](https://github.com/s6l6m/HSDOENER/blob/main/addons/maaacks_game_template/base/nodes/config/player_config.gd)/[AppConfig](https://github.com/s6l6m/HSDOENER/blob/main/addons/maaacks_game_template/base/nodes/config/app_settings.gd)**:
Der Autoload `AppConfig` sorgt dafür, dass der globale `GameState` und `AppConfig` geladen bzw. erstellt werden. Die Klasse `AppConfig` steuert alle Einstellungen im Projekt (*Video, Audio und Input*). Die Klasse `PlayerConfig` dient als getter und setter für AppConfig und persistiert die aktuelle Konfiguration mit einer [`ConfigFile`](https://docs.godotengine.org/en/stable/classes/class_configfile.html) unter  `"user://player_config.cfg"`.

**2. [GameState](https://github.com/s6l6m/HSDOENER/blob/main/scripts/game_state.gd)**:
Der globale `GameState` fungiert als übergeordnete Instanz (Singleton) und speichert persistente Daten, die über einzelne Level hinaus Bestand haben. Es dient zur Verwaltung von globalen Variablen wie z.B. `Coins`, Statistiken und Benutzerpräferenzen gespeichert. Der `GameState` wird unter `"user://global_state.tres"` persistiert und kann überall in Game mit dem Aufruf `GameState.get_or_create_state()` geladen werden. Bei Änderungen der Variablen soll immer `GlobalState.save()` aufgerufen werden, damit die Änderungen auf der Festplatte persistiert werden. Ein Beispiel:

    var game_state := GameState.get_or_create_state()
	game_state.total_games_played += 1
	GlobalState.save()

Falls nötig kann dieser State unter `Einstellungen/Spiel/Spiel zurücksetzen` zurückgesetzt werden. Dabei wird die `reset()`-Methode unter `GameState` aufgerufen.

**3. [LevelState](https://github.com/s6l6m/HSDOENER/blob/main/scripts/level_state.gd)**:
Der `LevelState` ist spezifisch für die aktuelle Spielinstanz (die aktive Szene/Level) zuständig. Hier können z.B. `Coins`, `tutorials_read` Parameter gesetzt werden. Dieser State wird bei jedem Starten der Level mit `reset_level()`-Methode zurückgesetzt. Unter reset kann man beliebige Variablen zurücksetzen.

# Level-Architektur & Abstraktion [Salam]
Um die Erstellung neuer Inhalte einheitlich und fehlerfrei zu gestalten, basiert jedes Level auf einer abstrakten [Basis-Szene.](https://github.com/s6l6m/HSDOENER/blob/main/scenes/game_scene/levels/common/level.tscn) Diese Architektur nutzt ein **Manager-basiertes Node-System**, um Zuständigkeiten der Game-Login klar zu trennen. Alle Maps erben von einer zentralen Basis-Szene. Dies garantiert, dass grundlegende Funktionen sofort verfügbar sind:
- **UI-Layer:** Ein integrierter `CanvasLayer` verwaltet alle In-Game-Widgets (Time, Coins und Bestellungen) einheitlich.
- **Modularität:** Spielelemente wie Arbeitsstationen oder Spieler werden als Kinder dieser Szene hinzugefügt und werden dann von den Managern verwaltet.

Der Hauptknoten `Level` erbt von der Klasse [`Level`](https://github.com/s6l6m/HSDOENER/blob/main/scenes/game_scene/levels/common/level.gd). Diese Klasse lädt der `LevelState` und setzt diese zurück. Die Klasse sorgt für die Verwaltung des aktuellen Levels, ob der Gewinn-Bedingung erfüllt ist und setzt die passende Statistik im `GameState`. Beim Gewinn wird ein signal `level_won.emit()` oder beim Verlust `level_lost.emit()` getriggert. Dabei wird ein Popup angezeigt mit "Gewonnen" bzw. "Verloren". Wenn der Knoten `Level` eine nächste Szene/Map zugewiesen hat, so lädt er die nächste Szene, sonst wird das Spiel beendet.

Innerhalb der Level-Szene koordinieren spezialisierte Manager-Nodes den Spielfluss:
1. **AudioPlayerManager:** Steuert die Wiedergabe der positionsabhängigen `SFX`-Effekte innerhalb des Levels.
2. **TimeManager:** Verwaltet die Level-Zeit und Zeit-Statistiken. Die Zeit wird bei der Generierung von Bestellungen vom `OrderManager` festgelegt, damit später bei der Bewertung geguckt wird, wieviel die Zeitkriterium bestraft werden soll wenn man spät eine Bestellungen abgibt.
3. **OrderManager:** Generiert dynamisch Bestellungen und weist diese dem Kunden zu.
4. **CustomerManager:** Verantwortlich für das Spawnen der Kunden-NPCs und die Verwaltung der Warteschlangen-Logik.
5. **ScoringManager:** Wertet abgegebene Bestellungen aus.
6. **TutorialManager:** Steuert die Darstellung von Tutorials. Er prüft über den `LevelState`, ob Tutorials bereits gelesen wurden, und spielt diese sequenziell ab.
7. **GameManager (Zentrale Instanz):** Dient als "Mediator". Er verknüpft die Signale aller Manager mit den entsprechenden UI-Elementen und koordiniert den Gesamtzustand des Levels.

<img width="369" height="auto" alt="abstract level scene" src="https://github.com/user-attachments/assets/11bdd556-d2e2-438b-8842-93517b099073" />


# Map & Levelaufbau [Leon]

Die Map bildet die räumliche Grundlage des Gameplays und ist bewusst klar, modular und erweiterbar aufgebaut. Sie definiert primär **begehbare Flächen**, **visuelle Abgrenzungen** und **Levelgrenzen** über das Tileset.  
Interaktive Elemente wie **Stationen, CounterSlots und Spieler** sind fester Bestandteil der Level-Szene, werden jedoch **nicht über das Tileset**, sondern als **separate Szeneninstanzen** innerhalb des Levels platziert. Dadurch bleiben räumliche Struktur und Gameplay-Funktionalität klar voneinander getrennt.

<img width="252" height="auto" alt="Szenenaufbau Level" src="https://github.com/user-attachments/assets/8fb64b11-7c19-4692-903c-12ebc8165e31" />

## Tileset: bewusste Reduktion auf Grundelemente

Das verwendete Tileset ist absichtlich sehr minimal gehalten und besteht ausschließlich aus drei funktionalen Tile-Gruppen:

- **Boden-Tiles**
  - Küchenbereich: schwarz-weiße Fliesen
  - Ess-/Servicebereich: Holzboden  

- **Wand-Tiles (Innenwände)**
  - dienen der visuellen Trennung von Küche und Essbereich
  - haben keine Gameplay-Funktion, sondern strukturieren den Raum optisch

- **Außenbegrenzung / Wand-Querschnitt**
  - bildet die äußere Begrenzung der Map
  - markiert klar das Ende des Levels und verhindert das Verlassen des Spielfelds

Alle Tiles erfüllen ausschließlich **strukturelle und visuelle Aufgaben**. Es gibt keine „funktionalen“ Tiles für Stationen oder Gameplay-Logik.

<img width="514" height="auto" alt="tileset" src="https://github.com/user-attachments/assets/03049c75-3a93-4c48-be2c-9ab18dd6c201" />

## Trennung von Map und Gameplay-Objekten

Stationen, CounterSlots und andere interaktive Objekte sind **nicht Teil des Tilesets**, sondern eigenständige Szenen, die frei auf der Map platziert werden.

Diese Trennung wurde bewusst gewählt:
- Tiles definieren nur Raum, Laufwege und Grenzen
- Stationen bringen Gameplay-Funktionalität
- Änderungen am Level-Layout erfordern keine Änderungen an Stations- oder Player-Logik

Dadurch bleibt das System übersichtlich und leicht wartbar.

## Level-Vererbung & Wiederverwendbarkeit

Alle Maps erben von einer gemeinsamen `Level`-Basisszene.  
Diese enthält:
- grundlegende Level-Logik (z.B. Zeit, Schwierigkeitsgrad, Zieldefinition)
- Referenzen zu Playern, Managern und UI
- gemeinsame Setup-Logik

Neue Maps entstehen dadurch sehr einfach:
1. Neue Szene anlegen, die von `Level` erbt
2. Tilemap platzieren (Boden + Wände)
3. Stationen und CounterSlots positionieren

Gameplay-Logik muss dabei nicht neu implementiert werden, sondern wird automatisch übernommen.

## Stationen & Direction-System im Levelkontext

Da Stationen unabhängig vom Tileset platziert werden, müssen sie sich flexibel an unterschiedliche Positionen und Ausrichtungen anpassen.  
Hier kommt das **Direction-System** der Stationen zum Einsatz:

- Jede Station besitzt eine `direction` (UP, RIGHT, DOWN, LEFT)
- Die Direction bestimmt:
  - Sprite-Rotation
  - Offsets von Content-Ankern
  - Ausrichtung von Partikeleffekten

Dadurch können identische Stationsszenen:
- an Wänden
- in Ecken
- oder freistehend

verwendet werden, ohne zusätzliche Varianten oder Assets zu benötigen.  
Neue Maps lassen sich somit mit **minimalem Aufwand** variieren, obwohl sie auf denselben Stationen und demselben Tileset basieren.

## Designziel

Das Map-System verfolgt drei zentrale Ziele:

1. **Klarheit**  
   – klare visuelle Trennung von Küche, Essbereich und Außenraum

2. **Modularität**  
   – Tiles definieren Raum, Stationen definieren Gameplay

3. **Erweiterbarkeit**  
   – neue Level können schnell erstellt werden, ohne bestehende Systeme anzupassen

Diese Architektur ermöglicht es, mit wenigen Bausteinen eine Vielzahl unterschiedlicher Level-Layouts zu erstellen, ohne Komplexität oder Redundanz im Code zu erzeugen.

# In-Game UI-Widgets [Salam]
Die Benutzeroberfläche während des Gameplays besteht aus Widgets, die dynamisch auf den Spielverlauf reagieren und dem Spieler Feedback geben. Hier ebenfalls als Inspiration aus ***Overcooked*** [[1]](https://www.gameuidatabase.com/gameData.php?id=496) [[2]](https://www.gameuidatabase.com/gameData.php?id=235). Insgesamt gibt es drei Widgets [Issue:[1](https://github.com/s6l6m/HSDOENER/issues/36)|[2](https://github.com/s6l6m/HSDOENER/issues/65)]:
1. **TimerWidget:** Visualisiert die verbleibende Level-Zeit. Wenn die Zeit unter dem Wert `time_left_warning` sinkt, so pulst es mit der Farbe Rot.
<img width="189" height="auto" alt="time widget" src="https://github.com/user-attachments/assets/cb12043c-528e-488a-936f-255f28bf3890" />

2. **CoinsWidget:** Zeigt den aktuellen Stand von Coins des Spielers an. Bei Einnahmen pulsiert das Widget **grün**. Bei Abzügen (Strafen) oder fehlgeschlagenen Aktionen reagiert es mit einem **roten Pulsieren**. Das Ziel des Levels steht ebenfalls drauf.
<img width="124" height="auto" alt="coins widget" src="https://github.com/user-attachments/assets/caf49ec4-7d70-448e-be8a-a0efb031925f" />

3. **OrderWidget:** Das zentrale Element für das Gameplay, welches eine spezifische Bestellung repräsentiert. Das Ziel-Produkt sowie die dafür benötigten Zutaten werden hier angezeigt. Ebenfalls wird die übrige Zeit für die Bestellung in einer Progressbar dargestellt. Die maximal erreichbaren Coins bei einer perfekten Abgabe sind direkt auf der Karte sichtbar. Um die Übersicht zu behalten, wird die Hintergrundfarbe der Karte mit der **individuellen Farbe des Kunden** synchronisiert. Dies ermöglicht eine schnelle Zuordnung zwischen Bestellung und Kunden.

<img width="869" height="auto" alt="order widget" src="https://github.com/user-attachments/assets/707a4eb0-6eed-4930-8e00-614d64aab953" />

# Level-Auswahl & Schwierigkeitsgrad [Salam, Leonard]
Issues: [63](https://github.com/s6l6m/HSDOENER/issues/63), [33](https://github.com/s6l6m/HSDOENER/issues/33), [66](https://github.com/s6l6m/HSDOENER/issues/66)
Um den Wiederspielwert und die Progression zu fördern, wurde ein System zur Auswahl von Leveln und deren Schwierigkeit implementiert. Die Steuerung und Speicherung der Auswahl erfolgt zentral über den globalen **GameState** [Issue:[1](https://github.com/s6l6m/HSDOENER/issues/88)]:
-   **Level-Selektion:** Der Spieler wählt in einem dedizierten Menü das gewünschte Szenario aus. Die entsprechende Level-ID wird im `GameState` hinterlegt, damit der `SceneLoader` beim Start die korrekte Map lädt
-   **Schwierigkeitsgrade:** Es können verschiedene Stufen (z. B. Leicht, Mittel, Schwer) gewählt werden. Diese Auswahl beeinflusst globale Parameter wie:
    -   Die verfügbare **Gesamtzeit** im `TimeManager`.
    -   Die **Toleranzgrenzen** bei der Bewertung durch den `ScoringManager`.
    -   Die **Frequenz** der Bestellungen im `OrderManager`.
<img width="1916" height="auto" alt="Screenshot From 2026-01-25 21-48-54" src="https://github.com/user-attachments/assets/d30c1229-d9b6-4728-86b6-35c508fb4e30" />

# Kamera-Tracking [Salam]
Hier wurde [ein Skript](https://github.com/s6l6m/HSDOENER/blob/main/scripts/camera_movement.gd) zum Kamera hinzugefügt, womit die Kamera ihre Position dynamisch basierend auf den Spielern:
-   **Spieler-Array:** Das Skript verwaltet ein Array, in dem die Referenzen beider Spieler-Nodes hinterlegt sind.
-   **Mittelpunkt-Berechnung:** Die Kamera ermittelt in jedem Frame (`_physics_process`) den geometrischen Mittelpunkt zwischen beiden Spielern. Dies stellt sicher, dass beide Charaktere stets gleichmäßig im Bild zentriert sind.


# Kunden, Warteschlange & Theke [Leonard]

Issues:  [32](https://github.com/s6l6m/HSDOENER/issues/32), [45](https://github.com/s6l6m/HSDOENER/issues/45), [76](https://github.com/s6l6m/HSDOENER/issues/76), [62](https://github.com/s6l6m/HSDOENER/issues/62), [107](https://github.com/s6l6m/HSDOENER/issues/107)

## Systemübersicht

  

Das **Kundenverwaltungs-System** simuliert realistische Kundenströme in einem Döner-Restaurant:

  

- Kunden betreten den Laden und stellen sich in die **Warteschlange**

- Jeder Kunde erhält eine **zufällige Erscheinung** (Skin/Charakter)

- Sie bewegen sich zu vorgegebenen Positionen

- Die **Theke wird farblich markiert**, um Bestellungen Kunden zuzuordnen

- Kunden verlassen den Laden nach Bedienung oder bei Timeout

  

**Hauptkomponenten:**

-  `Customer` - Einzelne Kundeninstanz (Bewegung, Zustand, Visualisierung)

-  `CustomerManager` - Verwaltet Pool von aktiven Kunden

- Serving Slot - Verbindung von Player und Customer, Abgabe von Order
  

## 1. Customer-Klasse: Individuelle Kundenlogik

  

### Datenstruktur

  

Jeder Kunde speichert folgende Eigenschaften:

  

```gdscript

class_name Customer

  

var order: Order # Zugeordnete Bestellung

var queue_position: int # Position in Warteschlange (0 = vorne)

var movement_speed: float # Individuelle Bewegungsgeschwindigkeit

var current_position: Vector2 # Aktuelle Position

var target_position: Vector2 # Zielposition

var is_moving: bool # Bewegungsstatus

  

var appearance_index: int # Welcher Skin (0-9)

var tint_color: Color # Farbe für Theken-Markierung

```

  

### Bewegungssystem

  

#### `move_to(target: Vector2) -> void`

  

Setzt ein Bewegungsziel. Der Kunde bewegt sich automatisch hin:

  

```gdscript

func move_to(target: Vector2) -> void:

target_position = target

is_moving = true

  

func _physics_process(delta: float) -> void:

if not is_moving or current_position.distance_to(target_position) < 5.0:

is_moving = false

reached_target.emit()

return

var direction = (target_position - current_position).normalized()

current_position += direction * movement_speed * delta

_update_animation(direction)

```

  

#### Signale für Bewegungsereignisse

  

```gdscript

signal reached_target # Zielposition erreicht

signal reached_counter # Am Tresen angekommen

signal left_scene # Hat Laden verlassen

```

  

Diese Signale können von anderen Systemen (OrderManager, etc.) abonniert werden.

  

## 2. Visuelle Darstellung: Character Skins

  

### Asset-Pipeline

  

**Quellen der Sprites:**

1.  **Basis-Assets:** Erstellt mit dem *Vitruvian Studio Character Editor*

- Native Auflösung: 64×64 Pixel

- 10 verschiedene Character-Designs

  

2.  **Post-Processing:** Hochskalierung in Photoshop

- Vergrößerung auf spielbare Größe (typisch 128×128 oder höher)

- Erhalt der Pixelkunst-Ästhetik

  

3.  **Finale Speicherung:** Als Godot-Ressourcen (`SpriteFrames`)

- Ermöglicht performante Laufzeit-Nutzung

-  `scenes/resources/characters/` oder ähnlich

    
**Resultat:** Jeder Skin hat Animationen für 4 Bewegungsrichtungen (rechts, links, oben unten) mit jeweils 8 Frames

  

### Dynamisches Laden: `set_skin_frames(skin_index: int)`

  

```gdscript

func set_skin_frames(skin_index: int) -> void:

if skin_index < 0 or skin_index >= AVAILABLE_SKINS:

return

appearance_index = skin_index

var sprite_frames = preload("res://scenes/resources/characters/customer_%d.tres" % skin_index)

animated_sprite.sprite_frames = sprite_frames

animated_sprite.play("idle")

```

  

### Animation nach Bewegungsrichtung: `_update_animation()`

  

Der Bewegungsvektor wird in eine Richtung konvertiert → passende Animation wird gespielt:

  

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

else: # degrees >= -135.0 and degrees < -45.0

animation_name = "up"

  

if animated_sprite.animation != animation_name:

animated_sprite.play(animation_name)

```

  

**Logik:** Der Bewegungsvektor wird zu einem Winkel (`atan2`) konvertiert, dann in eine der 4 Richtungen kategorisiert.


  

## 3. CustomerManager: Gruppen-Verwaltung

  

### Aufgaben

  

Der `CustomerManager` orchestriert alle Kunden als Gruppe:

  

```gdscript

class_name CustomerManager extends Node

  

var active_customers: Array[Customer] = [] # Aktive Kunden in der Queue

var customer_pool: Array[Customer] = [] # Objekt-Pool (optional)

var max_customers: int = 6

  

func _process(delta: float) -> void:

# Spawn neuer Kunden wenn Platz frei

if active_customers.size() < max_customers:

spawn_customer()

# Update Positionen in Queue

_update_queue_positions()

```

  

### Kunde Spawnen

  

```gdscript

func spawn_customer() -> Customer:

var customer = customer_scene.instantiate()

# Zufällige Erscheinung

customer.set_skin_frames(randi() % 10)

# Zufällige Farbe für Theken-Markierung

customer.tint_color = Color.from_hsv(randf() * 360, 0.7, 0.9)

# In die erste Queue-Position

customer.queue_position = active_customers.size()

active_customers.append(customer)

# Signale verbinden

customer.left_scene.connect(_on_customer_left)

return customer

```

  

---

  

## 4. Queue-System: Warteschlange & Positionen

  

### Queue-Struktur & Szenen-Setup

  

Die Warteschlangen-Positionen werden **in der Szenen-Datei (.tscn) als Marker2D Nodes vordefiniert**:

  

```

Level.tscn

└── Map

└── CustomersMarkers (Node2D)

├── QueuePoint_0 (Marker2D) ← Position 0 

├── QueuePoint_1 (Marker2D) ← Position 1

├── QueuePoint_2 (Marker2D) ← Position 2

├── QueuePoint_3 (Marker2D) ← Position 3

├── QueuePoint_3 (Marker2D) ← Position 4

├── Spawn (Marker2D) ← Startposition (außerhalb)

└── Exit (Marker2D) ← Ausgangsposition

```

  

**Im Inspector des CustomerManager wird ein Array gesetzt:**

  

```gdscript

# Customer_Manager.gd

# Liste der Queue-Positionen (Position2D Nodes)
@export var queue_points: Array[NodePath]

# Ausgangspunkt für Kunden, die gehen
@export var exit_point: NodePath

@export var spawn_point: NodePath

```

  

Diese Nodes definieren die exakten **global_position** Koordinaten für die Queue.

  

### Spawning: `spawn_customer()`

  

Wenn ein neuer Kunde gespawnt wird:

  

```gdscript

func spawn_customer(game_difficulty: Level.Difficulty) -> void:

# 1. Prüfen, ob noch Platz in der Schlange ist

if customers.size() >= queue_points.size():

return # Queue ist voll, kein Platz mehr

# 2. Instanz erstellen

var new_customer: Customer = customer_scene.instantiate()

# 3. Zufällige Skin + Farbe

new_customer.set_skin_frames(customer_skins[current_skin_index])

new_customer.color = Color.from_hsv(randf() * 360, 0.7, 0.9)

# 4. Positionierung: Start außerhalb des Spielfeldes

var spawn_pos = get_node(spawn_point).global_position

new_customer.global_position = spawn_pos

# 5. Zur Szene hinzufügen

add_child(new_customer)

# 6. Bewegung zur aktuellen Queue-Position

# customers.size() ist der Index der ersten freien Queue-Stelle

var target_pos = get_node(queue_points[customers.size()]).global_position

new_customer.move_to(target_pos)

# 7. In interne Liste aufnehmen

customers.append(new_customer)

# 8. Bestellung generieren

var order = order_manager.create_doner_order(new_customer, game_difficulty)

new_customer.order = order

```

  

**Ablauf:**

```

spawn_customer() aufgerufen

↓

Kunde wird außerhalb gespawnt (Spawn-Position)

↓

Kunde bewegt sich zu freier Position (automatisch via move_to)

↓

Kunde wartet an seiner Queue-Position
```

  

### Kunden am Tresen: CounterSlot Integration

  

Die **ServingSlots** (Theken-Plätze) erkennen, welcher Kunde vor ihnen steht:

  

```gdscript

# serving_slot.gd (CounterSlot)

  

# Kunden-Erkennung via Area2D

@onready var interaction_area_customer: Area2D = $InteractionAreaCustomer

  

var active_customer: Customer # Der Kunde, der gerade bedient wird

var customers_in_area: Array[Customer] = [] # Alle Kunden in der Nähe

  

func _on_interaction_area_customer_body_entered(body: Node2D) -> void:

if body is not Customer:

return

# Kunde betritt den Bereich

customers_in_area.append(body)

active_customer = customers_in_area.back() # Letzter = nächster

update_visual()

  

func _on_interaction_area_customer_body_exited(body: Node2D) -> void:

if body is not Customer:

return

# Kunde verlässt den Bereich

customers_in_area.erase(body)

active_customer = customers_in_area.back() if customers_in_area else null

update_visual()

```

  

<img width="523" height="auto" alt="image" src="https://github.com/user-attachments/assets/20af8a86-8321-4cb6-983a-6c8f35ccaee3" />


  

### Abgeben: `interact_b()` (Playereingabe)

  

Wenn der Spieler einen Döner an einem ServingSlot abgibt:

  

```gdscript

# serving_slot.gd (CounterSlot)

  

func interact_b(_player: Player) -> void:

# Validierung: Ist ein Kunde da? Ist ein Döner da? Hat der Döner Zutaten?

if not active_customer or not stored_doner or stored_doner.ingredients.is_empty():

return

# GÜLTIG: Kopiere Zutaten in die Order

active_customer.order.fulfilled_ingredients = stored_doner.ingredients.duplicate()

active_customer.order.fulfilled_freshness_data = stored_doner.ingredient_freshness_data.duplicate()

# Bewertung durch OrderManager

order_manager.complete_order(active_customer.order)

# Döner entfernen

stored_doner.show_plate_visual = false

stored_doner.queue_free()

stored_doner = null

update_visual()

```

  

**Logik-Fluss:**

  

```

Spieler drückt (C) beim ServingSlot

↓

interact_b() wird aufgerufen

↓

Validierung:

- active_customer != null? ✓ Kunde steht vor Slot

- stored_doner != null? ✓ Teller hat Döner

- ingredients.size() > 0? ✓ Döner hat Zutaten

↓

Fulfillment:

- Zutaten in order.fulfilled_ingredients kopieren

- Frische-Daten speichern

↓

Scoring:

- order_manager.complete_order() → Vergleich mit required_ingredients

↓

Cleanup:

- Döner entfernen

- Slot visuell aktualisieren

↓

Nächster Kunde kann bedient werden

```

  




```

  

### Nachrutschen: Automatische Queue-Verwaltung

  

Wenn der OrderManager die Bestellung als komplett markiert, wird der Kunde entfernt:

  

```gdscript

# customer_manager.gd (Beispiel-Logik)

  

# Der Kunde verlässt die Szene (nach complete_order wurde aufgerufen)

func _on_order_completed(customer: Customer) -> void:

# Kunde aus der internen Liste entfernen

customers.erase(customer)

# Kunde bewegt sich zum Exit

customer.move_to(get_node(exit_point).global_position)

# Nach Erreichen des Exits: queue_free()

await customer.reached_target

customer.queue_free()

```

  

**Cascade-Effekt:**

  

```

Kunde 0 wird bedient & entfernt

↓

customers.size() sinkt von 3 auf 2

↓

Neuer Kunde kann spawnt werden (wenn < max_customers)

↓

Neuer Kunde wird zu QueuePoint_3 bewegt

↓

Queue bleibt gefüllt

```

## 5. Theken-Markierung: Color Coding

  

### Zweck

  

Der Spieler soll visuell sehen, welcher Döner zu welchem Kunden gehört:

  

```

[Theke]

▓▓▓ ░░░ ░░░ ░░░

Rot Blau Grün Gelb

↑

Kunde 0 hat rote Markierung

Der fertige Döner muss auf den roten Platz

```

  

### Implementierung

  

```gdscript

func set_customer_tint(customer: Customer) -> void:

# Theken-Sprite an Position des Kunden färben

var counter_slot = counter_positions[customer.queue_position]

counter_slot.modulate = customer.tint_color

# Order-Widget zeigt auch die Farbe

customer.order.display_color = customer.tint_color

```

  

Jeder Kunde hat eine eindeutige `tint_color`, die:

- Die Theken-Position färbt

- Im Order-Widget angezeigt wird
### Farbcodierung

  

Jeder Kunde hat eine eindeutige **color-Eigenschaft**. Der ServingSlot zeigt diese Farbe:

  

```gdscript

# serving_slot.gd (CounterSlot)

  

@onready var order_color: Sprite2D = $OrderColor

  

func update_visual() -> void:

content.visible = stored_doner != null

# Färbe den Slot nach dem Kunden

order_color.visible = active_customer != null

if active_customer:

order_color.self_modulate = active_customer.color
```
## 6. Lifecycle: Customer-Lebenszyklen

  



SPAWN

↓

set_skin_frames() + set_order()

↓

move_to(counter) → reaches_counter

↓

WAITING (Kunde steht am Tresen, hat Order)

↓

Spieler serviert Döner → order_fulfilled

↓

move_to(exit) → reached_target

↓

left_scene → queue_free()

↓

REMOVED

```

  

### Timeout-Mechanik

  

Kunden können ungeduldig werden, wenn zu lange gewartet wird:

  

```gdscript

func _process(delta: float) -> void:

wait_time += delta

if wait_time > order.time_limit:

print("Customer ungeduldig! Verlässt ohne Essen.")

leave_scene() # → left_scene Signal

GameState.increase_games_lost()

```

  

---

  

## 7. Asset-Pipeline: Charakter-Erstellung
### Workflow: Character Pipeline

 1. Vitruvian Studio Character Editor

-   Erstellung der grundlegenden Character-Designs.
    
-   Export der Animationen als **SpriteSheets** (im nativen Format 64×64px).
    

 2. Adobe Photoshop (Post-Production)

-   Import der SpriteSheets zur Nachbearbeitung.
    
-   **Upscaling:** Skalierung von 64px auf 128px.
    
-   **Interpolation:** Nutzung von "Nearest Neighbor" (Harte Kanten), um den scharfen Pixel-Look beizubehalten.
    
-   **Polishing:** Korrektur von Artefakten und Hinzufügen von feineren Details.
    
-   Export als finale PNG-Datei.
    

3. Godot Engine (Integration)

-   Import der PNG-Texturen in das Projektverzeichnis.
    
-   Erstellung von **SpriteFrames-Ressourcen** (.tres) für die Animationen.
    
-   Definition der Animations-Zyklen für alle vier Blickrichtungen.
    
-   Optimierung via **`preload()`**, um Ruckler beim Laden während der Laufzeit zu verhindern.

**Resultat:** 10 verschiedene Character-Designs, jeweils mit 4 Bewegungsrichtungen + Idle-Animation
## 8. Erweiterungsmöglichkeiten

 - Zusätzliche Skins
 - Diagonale Animationen (z.B. `right_down`)
 - Animierter `idle` State, Kunden schauen sich um, tippen mit Fuß, wirken ungeduldig etc.
-  Stimmungs-System: Kundenzufriedenheit sichtbar (Emoticons über Kopf)
-  Verschiedene Kundentypen: VIPs, in Eile, Große Gruppen, etc.
-  Dialog-System: Kunden sagen ihre Bestellung laut


## 1. Order-Objekt: Struktur und Erstellung
Issues: [73](https://github.com/s6l6m/HSDOENER/issues/73)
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
Issues: [78](https://github.com/s6l6m/HSDOENER/issues/78)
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
Issues: [33](https://github.com/s6l6m/HSDOENER/issues/33), [66](https://github.com/s6l6m/HSDOENER/issues/66), [91](https://github.com/s6l6m/HSDOENER/issues/91)




# Frische der Zutaten [Leonard]
Issues: [78](https://github.com/s6l6m/HSDOENER/issues/78), [116](https://github.com/s6l6m/HSDOENER/issues/116)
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
<img width="268" height="auto" alt="image" src="https://github.com/user-attachments/assets/559a3e5a-6578-4cd5-acfc-ef4f8ac6d224" />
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

## Ausrichtungslogik (Direction-System) [Leon]

Die Stationen existieren nur **einmal** als Szene und werden im Level je nach Platzierung „ausgerichtet“ (UP/RIGHT/DOWN/LEFT). Die Direction beeinflusst dabei **nur Darstellung & Offsets** (Sprites, Ankerpunkte, Partikel), nicht die eigentliche Interaktionslogik.

Typischer Ablauf:
- Station besitzt ein `direction`-Enum.
- Beim Start (oder nach Setzen der Direction) wird eine Update-Methode aufgerufen, die abhängig von der Direction:
  - Sprites rotiert,
  - Positions-Offsets setzt (z.B. Content/Effect-Anker),
  - Partikelrichtung anpasst.

**Beispiel (WorkStation):** Table-Sprite wird mit korrekter Ausrichtung gewählt, Inhalte der Station werden rotiert und versetzt

```gdscript
func update_direction() -> void:
	if collisionBoxLarge != null:
		collisionBoxLarge.disabled = true
	if collisionBoxSmall != null:
		collisionBoxSmall.disabled = true

	match direction:
		Direction.UP:
			if collisionBoxLarge != null:
				collisionBoxLarge.disabled = false
			content.position = Vector2(0, -40)
			content.rotation_degrees = 0
			rotatable.rotation_degrees = 0
			table_sprite.texture = sprite_up
			interactionArea.position = Vector2(0, -6)
	     # DOWN / LEFT / RIGHT analog...
```
Damit bleibt die Station-Logik identisch, aber die Darstellung passt sich an das Level-Layout an.

## Player-Interaktion mit Stationen [Leon]

Die Interaktion zwischen Player und Stationen ist **stationsgetrieben**: Der Player delegiert Eingaben an die aktuell aktive Station.  
Wichtig: Die Basisklasse `WorkStation` definiert eine **Standard-Schnittstelle**, aber **viele Unterklassen überschreiben** `interact()` und/oder `interact_b()` teilweise oder vollständig. 

---

### 1. Interaktionsbereich & Stations-Erkennung

Jede Station besitzt eine `InteractionArea` (`Area2D`), die den effektiven Interaktionsradius definiert. Betritt oder verlässt ein Player diesen Bereich, sendet die Station entsprechende Signale.

- `player_entered_station(player, station)`
- `player_exited_station(player, station)`

Der Player hört auf diese Signale und verwaltet intern:
- eine Liste aller Stationen in Reichweite (`stations_in_range`)
- eine aktuell aktive Station (`current_station`)

Stationen registrieren sich zusätzlich in der Gruppe `"stations"`, sodass der Player beim Initialisieren alle vorhandenen Stationen automatisch verbinden kann.  
Die Erkennung basiert ausschließlich auf Nähe, nicht auf Blickrichtung oder Bewegung.

```gdscript
func _on_interaction_area_body_entered(body: Node2D) -> void:
    if body.is_in_group("players"):
        player_entered_station.emit(body, self)

func _on_interaction_area_body_exited(body: Node2D) -> void:
    if body.is_in_group("players"):
        player_exited_station.emit(body, self)
```

---

### 2. Primäre Interaktionslogik (WorkStation): Ablegen, Aufnehmen, Kombinieren

Die Basisklasse `WorkStation` stellt eine **Default-Interaktion** über `interact(player)` bereit (Item ablegen/aufnehmen sowie Ingredient-Döner-Kombination).  
Diese Logik ist der „Fallback“, wird aber in vielen Stationen erweitert oder überschrieben (siehe unten).

**Kernausschnitt der Standardlogik:**

```gdscript
func interact(player: Player):
    var held := player.get_held_item()

    # 1. Fall: Station + Player haben beide etwas - Kombinationslogik
    if stored_item != null and held != null:
        if stored_item is DonerEntity and held is IngredientEntity:
            if (stored_item as DonerEntity).add_ingredient(held as IngredientEntity):
                player.drop_item()
                update_visual()
            return

        if held is DonerEntity and stored_item is IngredientEntity:
            if (held as DonerEntity).add_ingredient(stored_item as IngredientEntity):
                stored_item = null
                update_visual()
            return

    # 2. Fall: Station hat Item - Player nimmt auf
    if stored_item != null:
        if player.pick_up_item(stored_item):
            stored_item = null
            update_visual()
        return

    # 3. Fall: Player hat Item - Player gibt ab
    if held != null:
        stored_item = player.drop_item()
        if stored_item:
            stored_item.attach_to(content)
        update_visual()
```

**Wichtig:** Unterklassen nutzen dieses Verhalten oft als Basis, ersetzen es aber dort, wo eine Station eigene Regeln hat (z.B. Schneiden, Spawn, Reset, Progress).

---

### 3. Sekundäre Interaktionslogik (WorkStation): Stationsspezifische Aktionen

Für eine zweite Aktion (B-Taste) definiert `WorkStation` eine optionale Schnittstelle:

```gdscript
func interact_b(_player: Player):
    print("Nothing to do")

func supports_interact_b() -> bool:
    return false
```

Unterklassen, die eine B-Aktion anbieten, überschreiben typischerweise:

-   `supports_interact_b() -> true`
    
-   `interact_b(player)` (z.B. Schneiden starten, Produktion starten, Reset starten)
    

Der Player ruft `interact_b()` nur auf, wenn `supports_interact_b()` true liefert.

---

### 4. CuttingStation

Die `CuttingStation` überschreibt/ergänzt das Standardverhalten durch eine **zeitbasierte Schneidaktion**, die über B gestartet wird. Dabei wird der Player während der Aktion in `State.CUTTING` gesetzt (Bewegung + weitere Interaktionen gesperrt).

#### Start: `interact_b(player)`

-   Nur möglich, wenn ein Ingredient auf der Station liegt und noch nicht vorbereitet ist.
    
-   Aktiviert Effekte, setzt State und startet den Prozess.
    

```gdscript
func supports_interact_b() -> bool:
    return true

func interact_b(player: Player) -> void:
    if not stored_ingredient or stored_ingredient.is_prepared:
        return

    cutting = true
    _player_cutting = player
    player.set_state(Player.State.CUTTING)
    _set_effects(true)
```

#### Laufzeit: `_update_cutting()`

Die Station aktualisiert den Fortschritt kontinuierlich.  
Wichtig ist hier die UI/Feedback-Logik:

-   Progressbar ist sichtbar, solange Fortschritt > 0
    
-   Wenn nicht aktiv geschnitten wird, läuft der Fortschritt langsam zurück
    

```gdscript
func _update_cutting(delta: float) -> void:
    progress_bar.visible = cutting_progress > 0.0

    if not cutting:
        if cutting_progress > 0.0:
            cutting_progress -= delta / 2
            progress_bar.value = (cutting_progress / CUTTING_DURATION) * 100
    else:
        if cutting_progress < CUTTING_DURATION:
            cutting_progress += delta
            progress_bar.value = (cutting_progress / CUTTING_DURATION) * 100
        else:
            _finish_cut()
```

#### Abschluss: `_finish_cut()`

Beim Abschluss wird das Ingredient vorbereitet, Effekte werden gestoppt und der Player wird wieder freigegeben.

```gdscript
func _finish_cut() -> void:
    cutting = false
    cutting_progress = CUTTING_DURATION

    if stored_ingredient:
        stored_ingredient.set_prepared(true)

    _set_effects(false)

    if _player_cutting:
        _player_cutting.set_state(Player.State.FREE)
        _player_cutting = null`
```

Damit entsteht ein klarer, wiederholbarer Ablauf:

1.  Ingredient auf Station
    
2.  Schneiden starten
    
3.  warten bis Abschluss
    
4.  Ingredient aufnehmen/weiterverwenden

---

### 5. DonerStation

Die `DonerStation` ist eine Spezialstation mit eigenem Zustandsmodell und zwei zeitbasierten Aktionen. Sie verwaltet aktiv den Garzustand des Spießes und produziert daraus Items (Fleisch).

**Zentrale Sonderfälle der DonerStation:**
- **Zeitbasierte Aktionen**: sowohl Schneiden (B) als auch Reset bei burnt-Zustand (A) laufen über Progress/Timer und locken den Player
- **Zustandswechsel**: normal - burnt (inkl. abweichender Animation/Modulation/Particles)

---

#### Burn-Progress: Burn-Timer, Burn-Level und Zustandswechsel

Unabhängig von Player-Interaktionen läuft auf der DonerStation ein **Burn-Timer**, der den Garzustand steuert. Solange `timer_running == true`, wird der Timer in `_process(delta)` kontinuierlich aktualisiert.

- `burn_timer` zählt von `burn_time` herunter.
- Sobald der Timer abläuft (`burn_timer <= 0`), wechselt der Zustand auf **burnt** (`is_burnt = true`).
- Ab diesem Punkt ändern sich Visuals (Animation, Modulation, Steam-Farbe) und das produzierte Fleisch ist „burnt“

Im Code ist dieser Ablauf als separater Update-Schritt neben dem Cutting implementiert:

```gdscript
func _process(delta: float) -> void:
	_update_burn(delta)
	_update_cutting(delta)
```
Das Burn-Update folgt dem Prinzip:

-   Wenn der Timer läuft: `burn_timer -= delta`
    
-   Wenn der Timer abläuft: `is_burnt = true`
    
Dadurch entsteht ein klarer Zustandsautomat:

-   **normal** (`is_burnt == false`): Timer läuft, „guter“ Zustand
    
-   **burnt** (`is_burnt == true`): penalty state; Reset wird notwendig
    
Die A-Interaktion kann den Burn-Timer **zurücksetzen**, bevor der Zustand kippt. Sobald der Spieß aber burnt ist, ist ein zeitbasierter Reset nötig (siehe nächster Abschnitt).

---

#### A-Aktion: Reset / Zustandsbehandlung (normal vs. burnt)

Mit der A-Interaktion lässt sich der Dönerspieß drehen:

-   **Wenn der Spieß nicht verbrannt ist**:  
    Die Aktion dient als „Refresh“ des Burn-Timers (Timer wird sofort zurückgesetzt und der Zustand bleibt normal).
    
-   **Wenn der Spieß verbrannt ist**:  
    Dann startet ein **zeitbasierter Reset-Vorgang**, der den Player in `Player.State.CUTTING` setzt. Während dieses Resets sind Bewegung und weitere Interaktionen blockiert (analog zur Schneidestation), bis der Reset abgeschlossen ist.
    

Typisches Pattern (vereinfacht):

-   Guard: kein Start, wenn gerade `cutting` oder `resetting_burn` aktiv ist oder Player nicht frei ist
    
-   Start: `resetting_burn = true`, Progress auf 0, Player locken
    
-   Update: Progress steigt pro Frame
    
-   Finish: Burn-Status zurücksetzen, Player wieder freigeben, Visuals aktualisieren
    

```gdscript
func interact(player: Player) -> void:
	if resetting_burn or cutting or not player.can_move():
		return
	
	# If not burnt, reset immediately
	if not is_burnt:
		burn_timer = burn_time
		timer_running = true
		AudioPlayerManager.play(AudioPlayerManager.AudioID.PLAYER_PUT)
		return
	
	# If burnt, require reset duration (penalty)
	resetting_burn = true
	resetting_burn_progress = 0.0
	_player_cutting = player
	player.set_state(Player.State.CUTTING)
```

---

#### B-Aktion: Fleisch schneiden (Produktion)

Die B-Interaktion startet einen zeitbasierten „Cut“-Vorgang, der am Ende ein Fleisch-Ingredient ausgibt. Der Ablauf ist strukturell sehr ähnlich zur Schneid-Mechanik der `CuttingStation` (Progress + Player-Lock), unterscheidet sich aber in zwei wichtigen Punkten:

1.  **Gating vor Start:**  
    Die Station prüft vorab, ob der Player überhaupt Fleisch annehmen darf:
    
    -   Player hält **kein Item**, oder
        
    -   Player hält einen **Döner mit Brot** (Spezialfall: Fleisch kann dann direkt „verwaltet“ werden, ohne dass ein anderes Item verdrängt wird).
        
2.  **Ergebnis ist ein neues Item (Produktion):**  
    Nach Abschluss wird **ein neues IngredientEntity** erzeugt (Fleisch oder ggf. verbranntes Fleisch, abhängig vom Zustand) und dem Player direkt übergeben.

---

### 6. IngredientStations (z.B. TomatoStation)

IngredientStations überschreiben die Interaktion, weil sie nicht primär Items „lagern“, sondern die **Ingredients erzeugen**.  
Die A-Interaktion erzeugt ein neues `IngredientEntity` (Tomate, Gurke, Salat, …) und versucht es dem Player zu geben.

Hierbei wird darauf geachtet, dass bestimmte Ingredients noch in der `CuttingStation` "prepared" werden müssen, bevor man Sie einem Döner hinzufügen kann:

```gdscript
var held := player.get_held_item()

if held is DonerEntity and tomato_resource.cut_icon != null and not tomato_resource.is_prepared:
    print("Tomate muss erst geschnitten werden.")
    return
```

**Typischer Ausgabe-Ablauf:**

-   IngredientEntity instantiieren
    
-   Position/Attach setzen
    
-   Übergabe via `player.pick_up_item(entity)` versuchen
    
-   Falls Player voll: liegen lassen

## Visual Effects - Stationen [Salah]

> **Issues:** [#112](https://github.com/s6l6m/HSDOENER/issues/112), [#111](https://github.com/s6l6m/HSDOENER/issues/111), [#83](https://github.com/s6l6m/HSDOENER/issues/83)
> **Commits:** [`f858516`](https://github.com/s6l6m/HSDOENER/commit/f858516), [`4e90a71`](https://github.com/s6l6m/HSDOENER/commit/4e90a71), [`b24f2d7`](https://github.com/s6l6m/HSDOENER/commit/b24f2d7)

Die Stationen wurden mit visuellen Effekten erweitert, um das Gameplay-Feedback zu verbessern und das Spielerlebnis immersiver zu gestalten.

### Dönerspieß (DonerStation) [Salah]

> **Issue:** [#83 - dönerspieß sprite und skalierung](https://github.com/s6l6m/HSDOENER/issues/83), [#112 - Dönerspieß Interaktion verbessern](https://github.com/s6l6m/HSDOENER/issues/112)

#### Rotations-Animation

Die Dönerspieß-Sprites sind als Sprite-Sheets mit Rotations-Frames aufgebaut:

**Normal (8 Frames):**

<img width="512" height="auto" alt="Dönerspieß Normal Sprite Sheet" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/workstations/content/doner/rotation/doenerspiessnormal.png" />

**Verbrannt (8 Frames):**

<img width="512" height="auto" alt="Dönerspieß Verbrannt Sprite Sheet" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/workstations/content/doner/rotation/doenerspiessburnt.png" />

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

> **Issue:** [#111 - Schneiden animation/Wolke](https://github.com/s6l6m/HSDOENER/issues/111)
> **Commit:** [`4e90a71`](https://github.com/s6l6m/HSDOENER/commit/4e90a71)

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

# Spieler (Player) [Salah, Leon]

> **Issue:** [#60 - Klasse Player erstellen](https://github.com/s6l6m/HSDOENER/issues/60)
> **Commits:** [`bd3e927`](https://github.com/s6l6m/HSDOENER/commit/bd3e927), [`99e9a70`](https://github.com/s6l6m/HSDOENER/commit/99e9a70)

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


## Interaktions- & Pickup-System (Player) [Leon]

Der Player besitzt ein generisches Interaktionssystem, das vollständig über **Delegation** funktioniert: Der Player entscheidet nur *welche* Station aktiv ist und *wann* interagiert wird – die Station entscheidet *was* passiert. Zusätzlich verwaltet der Player ein eigenes Pickup-/Drop-System für Items inklusive Sonderfällen (z.B. automatisches Kombinieren in einen Döner).

---

### 1. Grundprinzip: aktive Station & Input-Delegation

Der Player führt zwei zentrale Datenstrukturen:

- `stations_in_range`: alle Stationen, deren InteractionArea aktuell überlappt
- `current_station`: die Station, an die Interaktionen weitergereicht werden

Beim Start verbindet der Player alle Stationen aus der Gruppe `"stations"` mit seinen Callbacks:

```gdscript
func _connect_stations() -> void:
	for station in get_tree().get_nodes_in_group("stations"):
		station.player_entered_station.connect(_on_player_entered_station)
		station.player_exited_station.connect(_on_player_exited_station)
```
Beim Betreten/Verlassen werden Stationen zur Liste hinzugefügt/entfernt und anschließend die aktive Station neu gewählt:

```gdscript
func _on_player_entered_station(player, station) -> void:
	if player != self: return
	stations_in_range.append(station)
	_update_current_station()

func _on_player_exited_station(player, station) -> void:
	if player != self: return
	stations_in_range.erase(station)
	_update_current_station()
```

Die aktive Station (`current_station`) wird so bestimmt, dass Interaktionen konsistent bleiben, auch wenn mehrere Stationen gleichzeitig in Reichweite sind (z.B. Priorisierung bestimmter Stationstypen wie CounterSlots).

---

### 2. Interaktions-Input: A/B

Die Eingabe wird in `_handle_interactions()` ausgewertet. Der Player führt dabei **keine stationsspezifische Logik** aus, sondern ruft Methoden auf der aktiven Station auf.

-   **A-Taste** → primäre Interaktion: `current_station.interact(self)`
    
-   **B-Taste** → sekundäre Interaktion (nur wenn unterstützt): `current_station.interact_b(self)`
    

Zusätzlich gilt: Interaktionen werden nur ausgeführt, wenn der Player „frei“ ist (siehe State-Abschnitt).

```gdscript
func _handle_interactions() -> void:
	if current_station == null:
		return
	if not can_move():
		return

	if Input.is_action_just_pressed(interact_a):
		current_station.interact(self)

	if Input.is_action_just_pressed(interact_b) and _station_supports_interact_b(current_station):
		current_station.interact_b(self)
```

---

### 3. Player-State als Sperre für Aktionen (FREE/CARRYING vs. CUTTING)

Der Player besitzt Zustände, die gezielt bestimmte Aktionen sperren. Für das Interaktionssystem ist relevant:

-   `FREE` / `CARRYING`: Interaktion und Bewegung sind erlaubt
    
-   `CUTTING`: Interaktion und Bewegung sind blockiert (z.B. während Schneiden/Reset an Stationen)
    

```gdscript
func can_move() -> bool:
	return current_state in [State.FREE, State.CARRYING]
```

Damit können Stationen zeitbasierte Aktionen sauber durchsetzen: Sobald eine Station den Player auf `CUTTING` setzt, kann der Spieler nicht „wegsteuern“ oder parallel andere Aktionen ausführen.

---

### 4. Item-Handling: Held Item, Pickup, Drop

Der Player kann genau **ein Item gleichzeitig halten**. Dieses wird in `held_item_entity` gespeichert und visuell am `held_item_anchor` über dem Player dargestellt (inkl. Bubble + Bobbing).

#### a) Item aufnehmen: `pick_up_item(item: ItemEntity) -> bool`

Beim Aufnehmen passieren drei Dinge:

1.  Validierung (darf der Player überhaupt etwas aufnehmen?)
    
2.  Sonderfall-Handling (siehe unten)
    
3.  Attach des Items an den `held_item_anchor` + UI-Update
    

```gdscript
func pick_up_item(item: ItemEntity) -> bool:
	if not item:
		return false

	# ... Special case: Döner + Ingredient = automatisches Hinzufügen
	
	# Default case
	if not held_item_entity:
		held_item_entity = item
		item.attach_to(held_item_anchor)
		item.visible = true
		item_background.visible = true
		item_picked_up.emit(item)
		set_state(State.CARRYING)
		return true

	return false
```

#### b) Sonderfall: Automatisches Zutaten-Kombinieren [Leonard]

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

#### c) Item ablegen: `drop_item() -> ItemEntity`

Beim Ablegen wird das aktuell gehaltene Item zurückgegeben, entkoppelt und der Player wird wieder „frei“.

```gdscript
func drop_item() -> ItemEntity:
	var item := held_item_entity
	held_item_entity = null
	item_background.visible = false
	set_state(State.FREE)
	return item
```

---

### 5. UI-Feedback: Interaktions-Icons abhängig von Station

Der Player blendet Interaktionshinweise ein, sobald `current_station` existiert:

-   A-Hint sichtbar, wenn eine Station aktiv ist
    
-   B-Hint sichtbar, wenn die Station `supports_interact_b()` anbietet
    

Das UI folgt somit exakt der tatsächlich verfügbaren Interaktion und reduziert Fehlversuche durch nicht vorhandene Aktionen.

## Zelda-Style Item Holding [Salah]

> **Issue:** [#99 - items holding ux ui](https://github.com/s6l6m/HSDOENER/issues/99)
> **Commit:** [`f06d0ad`](https://github.com/s6l6m/HSDOENER/commit/f06d0ad)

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

## 8-Richtungen Animation [Salah]

> **Issues:** [#79 - 8 directional Player Animation movement player 1](https://github.com/s6l6m/HSDOENER/issues/79), [#82 - 8 directional Player Animation movement player 2](https://github.com/s6l6m/HSDOENER/issues/82)
> **Commit:** [`99e9a70`](https://github.com/s6l6m/HSDOENER/commit/99e9a70)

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

> **Issue:** [#82 - 8 directional Player Animation movement player 2](https://github.com/s6l6m/HSDOENER/issues/82)
> **Commit:** [`73b1532`](https://github.com/s6l6m/HSDOENER/commit/73b1532)

Es stehen 6 verschiedene Spieler-Skins zur Auswahl, jeweils in 128px Auflösung. Die Sprite-Frames werden über das Character Selection System geladen.

### Sprite-Sheets (alle Animationen)

<img width="384" height="auto" alt="Player 1 Sprite Sheet" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/sprites/player%201.png" />
<img width="384" height="auto" alt="Player 2 Sprite Sheet" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/sprites/player%202.png" />

### Idle-Sprites (Vorschau)

<img width="128" height="auto" alt="Player 1 Idle" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/sprites/player1idle.png" />
<img width="128" height="auto" alt="Player 2 Idle" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/sprites/player2idle.png" />

# UI und Menüs [Salah]

> **Issue:** [#102 - Character Selection System Implementation](https://github.com/s6l6m/HSDOENER/issues/102)
> **Commit:** [`7c04c95`](https://github.com/s6l6m/HSDOENER/commit/7c04c95)

## Character Selection Menu [Salah]

Das Charakterauswahlsystem ermöglicht es beiden Spielern, vor Spielbeginn ihren Koch-Charakter auszuwählen. Das System ist inspiriert vom Mortal Kombat Auswahlbildschirm mit simultaner Spielerauswahl.


## Character Selection Menu UI [Salam]
- UI-Verbesserungen mit dynamische Anzeige der Interaktionsbuttons für die aktuelle Benutzer
- UI-Farben für jede Spieler
- Verbesserung der Grid-Layout Struktur

<img width="3146" height="auto" alt="Character Selection menu" src="https://github.com/user-attachments/assets/be84c9dc-8ba4-4235-af19-b1f2e83c67c5" />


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

> **Issue:** [#102 - Character Selection System Implementation](https://github.com/s6l6m/HSDOENER/issues/102)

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

<img width="96" height="96" alt="Chef One" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_one_portrait.png" />
<img width="96" height="96" alt="Chef Two" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_two_portrait.png" />
<img width="96" height="96" alt="Chef Three" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_three_portrait.png" />
<img width="96" height="96" alt="Chef Four" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_four_portrait.png" />
<img width="96" height="96" alt="Chef Five" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_five_portrait.png" />
<img width="96" height="96" alt="Chef Six" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/resources/characters/portraits/chef_six_portrait.png" />

Jeder Charakter hat eigene Sprite-Frames für alle Animationen (idle, idleBackView, run_up, run_down, run_left, run_right, run_up_left, run_up_right, run_down_left, run_down_right).

---

# Branding & Logo [Salah]

> **Issue:** [#30 - Game Logo](https://github.com/s6l6m/HSDOENER/issues/30)
> **Commit:** [`c99e10c`](https://github.com/s6l6m/HSDOENER/commit/c99e10c)

## HSDöner Logo-Integration [Salah]

<img width="256" height="256" alt="HSDöner Logo" src="https://raw.githubusercontent.com/s6l6m/HSDOENER/main/assets/branding/logo/logo.png" />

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

