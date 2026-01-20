# Spielablauf
## Grundlegender Ablauf
* Es läuft ein Timer beim Start der Runde ab (X Sekunden)
* Bei erfolgreichem Servieren einer Bestellung bekommt man X Coins und etvl. plus X Sekunden
* Die Kunden geben eine Bewertung ab, nachdem sie ihre Bestellung erhalten haben, bzw. ihre max. Wartezeit abgelaufen ist
  * Die Kundenbewertung geht von 0 (Wartezeit abgelaufen) bis X Sterne (Kunde in X Sekunden bedient)
* Bestellungen werden mit einem Randomizer erstellt
* Die Endbewertung der Runde wird aus der Anzahl an Coins und dem Durchschnitt der einzelnen Bewertungen berechnet

## KOOP
* Es können 2 Spieler im lokalen Koop spielen
* Es gibt keinen Splitscreen, die Spieler teilen sich die gleiche Ansicht
* Schwierigkeit erhöht sich, wenn 2 Spielermodus gespielt wird, z.B. über folgende Änderungen
  * weniger Gesamtzeit
  * mehr Bestellungen
  * komplexere Bestellungen
  * andere Berechnung der Gesamtbewertung

## Level
* Es gibt 2 Spielmodi
* Unendlichkeitsmodus
  * das Spiel geht bis der Gesamttimer abläuft
  * bei erfolgreicher Bestellung erhöht sich der Gesamttimer
  * mit fortlaufen des Levels wird das Spiel immer schwieriger
* Level basiert
  * es gibt Vordefinierte einzelne Level
  * mit jedem Level wird es schwieriger
  * jedes Level hat einzelne Bewertung
  * man benötigt eine bestimmte Mindestbewertung um das Level zu bestehen (wie bei Overcooked)

## Bestellungen
### Rezepte
* Werden randomisiert erstellt
* Komplexität richtet sich nach Level (LVL-basierter Spielmodus) bzw. Spoielzeit (unendlichkeitsmodus)
* Döner mit alles enthält: Brot, Fleisch, Tomate, Salat, Zwiebeln, Gurke, Soße
* es gibt folgende Einschränkungen bei der Anzahl
  * Brot (1)
  * Fleisch (1-2)
  * Tomate, Gurke  (0-3)
  * Salat, Soße, Zwiebeln (0-1)


### Zubereitung
* Fleisch kommt von einem Spieß
  * Spieß ist immer an, d.h. das Fleisch kann anbrennen wenn nicht mit dem Spieß interagiert wird
  * Fleisch benötigt X Sekunden um durch zu sein und brennt ab X Sekunden an
  * geschnittenes Fleisch kann zwischengelagert werden
* Gurke, Zwiebel und Salat werden an der jeweiligen Kochstation gelagert, müssen aber bevor sie auf den Döner gepackt werden können, an der Schneidestation geschnitten werden
* Brot muss immer als erstes auf den Teller gepackt werden
* Man kann auf einen Döner Zutaten drauf machen, aber nicht wieder entfernen, d.h. man muss einen Döner wegschmeißen oder zwischenlagern, wenn man ihn falsch zubereitet hat
* Teller müssen dem richtigen Kunden gegeben werden. Sie stehen vor dem Tresen in einer Schlange und haben jeweils ihre eigene "Annahmefläche"

# UI Darstellung
## Hauptmenü
* _todo_

## Spiele Ansicht
* Timer
* Coins
* Bestellungen
  * Liste von Icons der Zutaten + Anzahl der jeweiligen Zutat
  * Anzeige der Laune des Kunden, kein Timer sondern über Farbe (dunkel grün = sehr zufrienden, dunkel rot = sehr unzufrieden)


## Logik der Bestellungen
* Teller enthält leeres Order Objekt
* Wenn Ingredients auf den Teller gelegt werden, werden sie im Order Objekt in Fulfilled gepackt
* Kunden ennthalten beim Spawnen ein Order Objekt, welches die gewollten Ingredients in Required Ingredients enthält
* Der Koch kann den Teller auf dem Tresen in eine der 5 Zonen Packen, die jeweils einem Kunden zugeordnet sind.
* Wenn dort ein Kunde steht und ein voller Teller hingelegt weird, werden die Ingredients vom Teller mit denen vom Kunden verglichen