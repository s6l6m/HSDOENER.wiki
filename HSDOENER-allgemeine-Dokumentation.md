# Spielablauf
## Grundlegender Ablauf
* Es läuft ein Timer beim Start der Runde ab (X Sekunden)
* Bei erfolgreichem Servieren einer Bestellung bekommt man X Coins und etvl. plus X Sekunden
* Die Kunden geben eine Bewertung ab, nachdem sie ihre Bestellung erhalten haben, bzw. ihre max. Wartezeit abgelaufen ist
  * Die Kundenbewertung geht von 0 (Wartezeit abgelaufen) bis X Sterne (Kunde in X Sekunden bedient)
* Bestellungen werden mit einem Randomizer erstellt mit sinnvollen Limits (z.B. Döner mit max. 3 Tomaten)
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
_* Es gibt 2 Spielmodi_
_* Unendlichkeitsmodus_
  _* das Spiel geht bis der Gesamttimer abläuft_
  _* bei erfolgreicher Bestellung erhöht sich der Gesamttimer_
  _* mit fortlaufen des Levels wird das Spiel immer schwieriger_
_* Level basiert_
  _* es gibt Vordefinierte einzelne Level_
  _* mit jedem Level wird es schwieriger_
  _* jedes Level hat einzelne Bewertung_
  _* man benötigt eine bestimmte Mindestbewertung um das Level zu bestehen (wie bei Overcooked)_


# UI Darstellung
## Hauptmenü
* todo

## Spiele Ansicht
* Timer
* Coins
* Bestellungen
  * Liste von Icons der Zutaten + Anzahl der jeweiligen Zutat
  * Anzeige der Laune des Kunden, kein Timer sondern über Farbe (dunkel grün = sehr zufrienden, dunkel rot = sehr unzufrieden)