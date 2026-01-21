# Einleitung 
Dieses Wiki dient als zentrale technische Dokumentation für unser Projekt. Es dokumentiert nicht nur den finalen Stand der Entwicklung, sondern beleuchtet primär den Entstehungsprozess der einzelnen Systemkomponenten. Jedes Teammitglied gibt hier detaillierte Einblicke in die technische Umsetzung seiner Verantwortungsbereiche. Es ist jeder Abschnitt mit dem Namen des entsprechenden Verfassers gekennzeichnet.

# Kunden [Leonard]
## Überblick
Das Kunden-System ist verantwortlich für die Simulation von Kunden, die in den Döner-Laden kommen, Bestellungen aufgeben und auf ihr Essen warten. Kunden bewegen sich in einer Warteschlange, haben unterschiedliche Erscheinungen und verlassen den Laden, wenn ihre Bestellungen fertig sind oder die Zeit abläuft.
**Customer.gd  **
* ist das Hauptskript für einzelne Kunden.
* Bewegung: Kunden können sich zu Zielpositionen bewegen (move_to() Methode)
* Animationen: Verwendet AnimatedSprite2D für verschiedene Zustände (idle, right, left, down, up)
* Bestellungen: Jedem Kunden wird eine Order zugewiesen
* Farbe: Zufällige RGB-Farbe für UI-Darstellung
* Signale:
  * customer_left: Wird ausgesendet, wenn der Kunde die Warteschlange verlässt
  * customer_arrived_exit: Wird ausgesendet, wenn der Kunde am Ausgang ankommt

**Customer.tscn**  
* Root Node: CharacterBody2D mit Skript
* CollisionShape2D: Rechteckige Kollisionsform
* AnimatedSprite2D: Enthält SpriteFrames mit Animationen:
* idle: Stehende Animation
* run_down, run_up, run_left, run_right: Laufrichtungen

Kunden sind eigenständige Spielfiguren, die als Customer-Objekte im Spiel erscheinen. Jeder Kunde besitzt eine eigene Bewegungsgeschwindigkeit, eine Zielposition und einen Bewegungsstatus. Kunden bewegen sich zu vorgegebenen Positionen (zum Tresen oder Ausgang). Die Methode move_to(pos) setzt das Ziel, und der Kunde bewegt sich darauf zu. Während der Bewegung und beim Erreichen bestimmter Punkte werden Signale ausgesendet, etwa wenn der Kunde die Szene verlässt oder am Ausgang ankommt. Diese Signale können genutzt werden, um weitere Spielereignisse auszulösen.
Die visuelle Darstellung erfolgt über ein AnimatedSprite2D, dessen Aussehen zur Laufzeit angepasst werden kann. Die Methode set_skin_frames() erlaubt es, verschiedene SpriteFrames zu laden und Animationen zu starten. Es gibt insgesamt 10 verschiedene Sprite Sheets, mit Animationen für die Bewegungsrichtungen links, rechts, oben & unten. Zusätzlich erhält jeder Kunde beim Erstellen eine zufällige Farbe.
<img width="1024" height="512" alt="customer-animation-2" src="https://github.com/user-attachments/assets/5cd8b9ad-52b0-47a0-871b-7ac446d60588" />
Kunden werden im Spiel nicht einzeln, sondern als Gruppe verwaltet. Die Verwaltung übernimmt ein spezieller Manager (CustomerManager), der für das Erzeugen, Platzieren und Entfernen der Kunden zuständig ist. Der Manager sorgt dafür, dass immer eine bestimmte Anzahl von Kunden im Spiel aktiv ist und neue Kunden nachrücken, sobald Plätze frei werden. Die Warteschlange der Kunden ist ein zentrales Element: Kunden werden an definierten Positionen vor dem Tresen aufgereiht. Jeder Kunde erhält beim Erscheinen eine Position in dieser Warteschlange. Die Reihenfolge bestimmt, welcher Kunde als nächstes bedient werden kann. Sobald ein Kunde bedient wurde und die Szene verlässt, rücken die übrigen Kunden in der Warteschlange automatisch nach. Der Teil des Tresens vor dem ein Kunde steht wird in seiner Farbe markiert, damit der Spieler die Bestellung dem Kunden zuordnen kann. Die Verwaltung der Warteschlange erfolgt über eine Liste oder ein Array, in dem die aktiven Kundenobjekte gespeichert sind. Der Manager aktualisiert die Positionen der Kunden, wenn sich die Warteschlange verändert. Dadurch bleibt die Reihenfolge immer konsistent, und es ist klar, welcher Kunde als nächstes an der Reihe ist.
Das Kundensystem könnte erweitert werden, indem weitere Sprite Sheets hinzugefügt werden. Ausserdem könnte die alten verbessert werden indem diagonale Animationen hinzugefügt werden (z.B. right_top, wenn der Kunde nach oben rechts läuft). Zudem können idle Animationen hinzugefügt werden, da der Zustand aktuell nur aus einem Frame besteht.


## Warteschlange

# Bestellungen (Orders)
# Stationen (Stations)
# Items und Zutaten (Ingredients/Items)
# Spieler (Player)
# Level-Management
# Game Loop
# UI und Menüs
# Audio
# Map, Tileset