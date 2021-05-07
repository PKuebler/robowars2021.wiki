# Welcome to the robowars2021 wiki!

## Voreinstellungen:
### Online-PvP:
Zeile 253: twoLocalPlayers = False

Ein Spieler muss in Zeile 251: host = True setzen, einer False

Der Host muss das Spiel zuerst starten, der Guest muss nach Start beitreten. Beide Spieler müssen die identische SessionID eingeben, aber einen unterschiedlichen Namen setzen.

### Local PvP:
Zeile 253: twoLocalPlayers = True
Beide Spieler ziehen abwechselnd (die anderen Spieler sollten bei der Befehlseingabe nicht zugucken..)

## Bedienung:
Beide Seiten geben gleichzeitig (online) bzw. hintereinander (local) einen Befehl ein. Sobald beide einen Befehl gesetzt haben, wird dieser abgearbeitet und die nächste Runde startet.

Befehle können Bewegung oder ein Schuss sein. Zum Umschalten muss Space gedrückt werden. Der Mauszeiger zeigt an, welcher Modus aktiv ist und ob eine Bewegung erlaubt ist. Das Ziel der Bewegung bzw. das Zielfeld des Schusses werden dann mit Mausklick gesetzt.

![](https://user-images.githubusercontent.com/41514567/117504035-223d8b00-af82-11eb-9881-5c56b3796a6d.jpg)

## ToDo:
* Mehr als ein Roboter pro Seite
* Roboter- und Waffentypen
* Gelände, Assets
* Koop-Modus gegen Computergegner
* UI