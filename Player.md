Must have:
- Mit Controller Steuerbar
- ID, mit der Erkennbar ist, um welchen Spieler es sich handelt (1-4)
- erkennt anhand der ID, welcher Controller verwendet werden soll
- Bewegrichtung wird mit dem linken Analog-Stick durchgeführt, unabhängig von der Blickrichtung (Stick nach oben bewegt einen immer nach oben)
- Rechter Analogstick steuert Blickrichtung des Spielers (falls R. Analogstick nicht genutzt: Blickrichtung durch linker Analogstick)
- er braucht Leben (sagen wir mach 10)
- durch Drücken von rechter Schultertaste wird ein Projektil in Blickrichtung abgefeuert (Despawngt bei Treffer)
- Wenn ein Spieler von einem Projektil eines Enemies getroffen wird, despawngt das Projektil und er verliert ein Leben (evtl mit Lukas und Fabian auseinander setzen)

am besten mit [XInput](https://github.com/speps/XInputDotNet) auseinander setzen


Nice to Have:
- Besitzt Physik -> kann sich auch auf verschiedenen Höhen bewegen.