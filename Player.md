Allgemeines
-
- Multiplayer funktionalität
- besitzt jeweils eine Klasse mit 2 Skills und 2 Waffen. LB und LT führen die Angriffe der linken Waffe aus, RB und RT die der rechten Waffe.
- Wenn ein neuer Spieler in einem laufenden Game beitritt wird ihm eine zufällige Klasse und entsprechend 2 zufällige Waffen hinzugefügt
- Jeder Player besitzt einen individuellen Lifepool
- Alle Player teilen sich einen sekundären Healthpool
- Wenn ein Spieler von einem Projektil eines Enemies getroffen wird, despawnt das Projektil und er verliert anhand der Stärke des Projektils Leben
- Friendly Fire ist ausgeschaltet. Spieler-Projektile schaden einander nicht und fliegen durch andere Spieler durch.
- Wenn ein Spieler keine Leben mehr hat wird der Input für 4 Sekunden negiert und  er wird von Gegnern ignoriert. Inerhalb der 4 Sekunden laden sich die Leben des Spieler aus und der doppelte Wert wird aus dem sekundären Healthpool ab (nicht möglich falls leer => Spieler komplett außer Gefecht gesetzt)
- Unter jedem Spieler befindet sich ein Kreis mit einem Pfeil, der einem die genaue Blickrichtung anzeigt.

Steuerung
-
- Mit Controller Steuerbar
- Bewegrichtung wird mit dem linken Analog-Stick durchgeführt, unabhängig von der Blickrichtung (Stick nach oben bewegt einen immer nach oben)
- Rechter Analogstick steuert Blickrichtung des Spielers (falls R. Analogstick nicht genutzt: Blickrichtung durch linker Analogstick)
- durch Drücken von X heilt sich der Spieler um einen Wert direkt und zieht den selben Wert aus dem sekundären Healthpool ab (nicht möglich falls leer)
- Durch das Drücken von A führt der Spieler einen kurzen Dash in Lauf-Richtung aus (NICHT Ziel-Richtung)
- Auf Y und B besitzen sich Klassenabhängige Skills.


Beta-kontent
-
- Tank Klasse mit erhöhten Leben und niedriger Geschwindigkeit
- Minigun mit hoher Feuerrate und niedrigem Schaden, welche Als Sekundärangriff einen Nahkampf-Angriff besitzt
- Granatenwerfer, der ein von der Physik beeinflusstes Objekt abfeuert, welches nach ca 2 Sekunden explodiert und Flächenschaden anrichtet
- Skill 1: erzeugt für ca 4 Sekunden ein Schild in Blickrichtung, dass Schaden aus dieser Richtung abfängt.
- Skill 2: Stomp: erzeugt kurzzeitig ein Feld um sich herum, dass alle Enemies betäubt


- Später 2 Klassen die jeweils für jede Hand eine von 2 Waffen auswählen können.

am besten mit [XInput](https://github.com/speps/XInputDotNet) auseinander setzen


Nice to Have:
- Besitzt Physik -> kann sich auch auf verschiedenen Höhen bewegen.