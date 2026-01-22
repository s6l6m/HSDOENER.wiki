# Einleitung 
Dieses Wiki dient als zentrale technische Dokumentation für unser Projekt. Es dokumentiert nicht nur den finalen Stand der Entwicklung, sondern beleuchtet primär den Entstehungsprozess der einzelnen Systemkomponenten. Jedes Teammitglied gibt hier detaillierte Einblicke in die technische Umsetzung seiner Verantwortungsbereiche. Es ist jeder Abschnitt mit dem Namen des entsprechenden Verfassers gekennzeichnet.

# Kunden, Warteschlange, Theke [Leonard]
Das Kunden-System ist verantwortlich für die Simulation von Kunden, die in den Döner-Laden kommen, Bestellungen aufgeben und auf ihr Essen warten. Kunden bewegen sich in einer Warteschlange, haben unterschiedliche Erscheinungen und verlassen den Laden, wenn ihre Bestellungen fertig sind oder die Zeit abläuft.  
Jeder Kunde besitzt eine eigene Bewegungsgeschwindigkeit, eine Zielposition und einen Bewegungsstatus. Kunden bewegen sich zu vorgegebenen Positionen (zum Tresen oder Ausgang). Die Methode move_to(pos) setzt das Ziel, und der Kunde bewegt sich darauf zu. Während der Bewegung und beim Erreichen bestimmter Punkte werden Signale ausgesendet, etwa wenn der Kunde die Szene verlässt oder am Ausgang ankommt. Diese Signale können genutzt werden, um weitere Spielereignisse auszulösen.
Die visuelle Darstellung des Charakters erfolgt über ein AnimatedSprite2D, dessen Erscheinungsbild zur Laufzeit dynamisch angepasst werden kann. Hierfür ermöglicht die Methode set_skin_frames() das Laden unterschiedlicher SpriteFrames sowie das Abspielen der entsprechenden Animationen.
Insgesamt stehen 10 verschiedene Sprite-Sheets zur Verfügung, die Animationen für alle vier Bewegungsrichtungen (links, rechts, oben, unten) beinhalten. Die Basis-Assets wurden ursprünglich mit dem (Vitruvian Studio Character Editor) erstellt. Da dieser die Grafiken jedoch nativ nur in einer Auflösung von 64 Pixeln ausgibt, wurden sie anschließend mittels Photoshop hochskaliert. Die finalen Texturen liegen als Ressourcen vor, um eine performante Einbindung während des Spielablaufs zu gewährleisten.
<img width="1024" height="512" alt="customer-animation-2" src="https://github.com/user-attachments/assets/5cd8b9ad-52b0-47a0-871b-7ac446d60588" />  
Kunden werden im Spiel nicht einzeln, sondern als Gruppe verwaltet. Die Verwaltung übernimmt ein spezieller Manager (CustomerManager), der für das Erzeugen, Platzieren und Entfernen der Kunden zuständig ist. Der Manager sorgt dafür, dass immer eine bestimmte Anzahl von Kunden im Spiel aktiv ist und neue Kunden nachrücken, sobald Plätze frei werden. Die Warteschlange der Kunden ist ein zentrales Element: Kunden werden an definierten Positionen vor dem Tresen aufgereiht. Jeder Kunde erhält beim Erscheinen eine Position in dieser Warteschlange. Die Reihenfolge bestimmt, welcher Kunde als nächstes bedient werden kann. Sobald ein Kunde bedient wurde und die Szene verlässt, rücken die übrigen Kunden in der Warteschlange automatisch nach. Der Teil des Tresens vor dem ein Kunde steht wird in seiner Farbe markiert, damit der Spieler die Bestellung dem Kunden zuordnen kann. Die Verwaltung der Warteschlange erfolgt über eine Liste oder ein Array, in dem die aktiven Kundenobjekte gespeichert sind. Der Manager aktualisiert die Positionen der Kunden, wenn sich die Warteschlange verändert. Dadurch bleibt die Reihenfolge immer konsistent, und es ist klar, welcher Kunde als nächstes an der Reihe ist.  
Das Kundensystem könnte erweitert werden, indem weitere Sprite Sheets hinzugefügt werden. Ausserdem könnte die alten verbessert werden indem diagonale Animationen hinzugefügt werden (z.B. right_top, wenn der Kunde nach oben rechts läuft). Zudem können idle Animationen hinzugefügt werden, da der Zustand aktuell nur aus einem Frame besteht.
# Bestellungen & Bewertung [Leonard]
Das Bestellungs-System regelt, welche Zutaten ein Kunde verlangt, wie diese gesammelt und übergeben werden, und wie die Bewertung und Belohnung abläuft.  
**1. Order-Objekt: Struktur und Erstellung**  
Jede Bestellung wird durch ein eigenes Order-Objekt repräsentiert, das in order.gd definiert ist (class_name Order). Die wichtigsten Felder sind:
•	required_ingredients: Ein Array von Ingredient-Objekten, das die vom Kunden gewünschten Zutaten enthält.
•	fulfilled_ingredients: Ein Array, das im Spielverlauf mit den tatsächlich gelieferten Zutaten gefüllt wird.
•	fulfilled_freshness_data: Ein Array von Dictionaries, das Frische-Informationen zu den gelieferten Zutaten speichert.
•	creation_time, price, time_limit: Metadaten zur Bestellung.
Das Order-Objekt wird beim Erzeugen eines neuen Kunden in Customer_manager.gd erstellt und dem Kunden zugewiesen. Die Initialisierung erfolgt meist über eine Hilfsmethode des OrderManagers (order_manager.gd), die die Zutaten, den Preis und das Zeitlimit festlegt.  
**2. Zutaten sammeln und kombinieren**  
Der Spieler sammelt Zutaten als einzelne Items, die als eigene Objekte (z. B. IngredientEntity in ingredient_entity.gd) im Spiel existieren. Diese Items werden zunächst im Spielerobjekt gehalten (siehe player.gd, Feld held_item_entity).
Der Spieler kann Zutaten auf einem Teller (PlateEntity, z. B. scenes/items/plate_entity.gd) ablegen. Das Dönerbrot selbst ist ein Objekt (z. B. DonerEntity in doner_entity.gd), das ein Array von Zutaten enthält. Der Teller dient als Sammelstelle, auf der Zutaten zu einem vollständigen Gericht zusammengefügt werden, bevor sie an den Kunden übergeben werden.  
**3. Übergabe an die Bestellung**   
Erst wenn der Spieler das fertige Gericht (z. B. einen Döner mit allen Zutaten) an den Kunden übergibt, werden die enthaltenen Zutaten aus dem Teller- oder Döner-Objekt entnommen und in die fulfilled_ingredients-Liste der Order eingetragen (order.gd).  
**4. Bewertung und Scoring**   # 
Nach der Übergabe prüft das Order-Objekt, wie gut die Bestellung erfüllt wurde. Die Bewertung erfolgt in order.gd, in den Methoden:
* evaluate_freshness(): Berechnung wie viele Zutaten sind korrekt, falsch oder fehlend sind
* evaluate_freshness(): Berechnung der durchschnittlichen Frische der gelieferten Zutaten
* _evaluate_time_left(): Berechnen den verbleibenden Zeit bis zum Ablauf des Zeitlimits
Diese Teilbewertungen werden normalisiert und gewichtet zu einem Gesamtscore kombiniert. Der Scoring Manager (scoring_manager.gd) berechnet daraus das Münz-Delta (Belohnung oder Abzug) und sendet ein Signal mit dem Ergebnis (order_evaluated). Die Bewertung und das Ergebnis werden im Spiel z. B. für die Anzeige von Münzen und das Levelziel verwendet.

   
# Stationen (Stations)
# Items und Zutaten (Ingredients/Items) [Leon, Leonard]
## Frische der Zutaten [Leonard]
**1. Ursprung und Speicherung der Frische**  
Jede Zutat im Spiel ist ein IngredientEntity ([ingredient_entity.gd](vscode-file://vscode-app/c:/Users/leona/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).
Beim Erzeugen einer Zutat wird der Zeitpunkt (creation_time) gespeichert. Für Gemüse gibt es zusätzlich das Feld freshness_duration, das angibt, wie lange die Zutat frisch bleibt.
Die Methode get_freshness() berechnet die Frische einer Zutat dynamisch:    
* Für Brot und Fleisch wird immer 1.0 (voll frisch) zurückgegeben.  
* Für Gemüse wird ein Wert zwischen 0 (Freshness_duration abgelaufen) und 1 (voll frisch) berechnet.  
**2. Übertragung der Frische in den Döner**  
Wenn eine Zutat zu einem Döner (DonerEntity) hinzugefügt wird, wird ein Dictionary mit ingredient, creation_time und is_vegetable in das Array ingredient_freshness_data geschrieben.
So speichert der Döner für jede enthaltene Zutat die relevanten Frische-Daten.  
3. Übergabe an die Bestellung  
Beim Servieren (serving_slot.gd) werden die Arrays ingredients und ingredient_freshness_data des Döner-Objekts in die Felder fulfilled_ingredients und fulfilled_freshness_data der Order (order.gd) kopiert.  
4. Bewertung der Frische  
Die Methode evaluate_freshness() in order.gd prüft für jede gelieferte Zutat:  
Ist sie Gemüse? Dann wird die Frische aus der gespeicherten creation_time und der aktuellen Zeit berechnet (mit einer festen Dauer von 60 s für die Bewertung).  
Die Frische aller Gemüse-Zutaten wird gemittelt. Gibt es kein Gemüse, gilt die Frische als 1.0.
# Spieler (Player)
# Level-Management
# Game Loop
# UI und Menüs
# Audio
# Map, Tileset