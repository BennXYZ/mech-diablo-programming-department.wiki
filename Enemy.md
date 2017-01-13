Generell
-
- Wenn der [Player](https://github.com/BennXYZ/mech-diablo-programming-department/wiki/Player) zu nah ran kommt: dreht sich zum Spieler und bewegt sich auf ihn zu
- verliert wieder interesse, wenn sich Spieler distanziert
- besitzt Leben, die von Projektilen der Spieler Schaden nehmen
- schießt Projektile in Blickrichtung, wenn Aggro (Projektil despawnt bei Treffer)
- können unterschiedliche Verhalten aufweisen (siehe Gegner-Typen)
- besitzen eine Healthbar direkt über sich

Enemy-Typen
-
Crawler
-
- laufen auf den Spieler zu
- dashen Spieler, wenn eine bestimmte Reichtweite (hohes Cooldown)
- führen Nahkampf-Angriffe aus

Mosquito
-
- fliegen auf Spieler zu (Model als über dem Boden)
- Mittlere Range -> Schussangriffe (ungefähr so wie im Prototypen)
- gehen hin und wieder nah ran für einen Nahkampf-Angriff, der bei erfolgreicher Ausführung ein wenig Leben regeneriert.

Mantis
-
- halten ungefähr den selben Abstand bei (distanzieren sich also auch wieder)
- Wenn Spieler zu nah ran geht: führt Nahkampfangriffe aus (wenn über hälfte der Leben hoher Cooldown)
- besitzt ein Feld um sich herum, dass die stärke der Projektile der Enemies in dem Feld verstärkt.
- wenn unter die hälfte der Leben ändert er seine Taktik:
- Geht auf Ziel zu, priorisiert hierbei Enemies
- wenn das Ziel Enemy ist: führt einen One-Shot-Nahkampfangriff aus, der den Mantis heilt.
- ansonsten gewöhnlicher Nahkampfangriff




Nice to have:
- Random Movement während nicht beim Spieler (am besten innerhalb eines bestimmten Radius)
- Schwarmintelligenz (Gegner alarmieren sich gegenseitig sobald einer den Player entdeckt)