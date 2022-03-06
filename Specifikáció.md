A projekt célja egy klasszikus Bomberman játék létrehozása. A játék valós idejű, egyidejűleg 2 személy játszhatja hálózati kapcsolaton keresztül. Gép által vezérelt ellenfelek a játékban nincsenek, a játékmenet játékos-játékos elleni. A grafikus megjelenítés felülnézetes 2 dimenziós. A pálya négyzet alakú mezőkre van osztva, melyeken fel- és fel nem robbantható akadályok találhatóak. A játékosok egy-egy karaktert irányítanak. A karakterekkel fel-le, illetve jobbra-balra lehet mozogni, valamint bombát lehet letenni. A bomba meghatározott idő után felrobban, a robbanás vízszintesen és függőlegesen terjed. A robbanás csak korlátozott számú felrobbantható akadályon keresztül tud terjedni. A robbanás nem pillanatszerű, hanem bizonyos ideig tart, a játékosokat a hatóidő végéig sebzi. A robbanás 1 életet vesz le a játékosoktól, a felrobbantható akadályok egyből megsemmisülnek. 

A felrobbantható akadályok bomba robbantás hatására megsemmisülnek és meghatározott eséllyel power-up kerül a helyükre. A játékban több fajta power-up található, melyek mindegyike meghatározott eséllyel bukkan fel egy felrobbantható akadály helyén. A power-up felvehető, ha a játékos azzal azonos mezőre érkezik. Több azonos power-up hatása összegződik. A power-up bombával szintén felrobbantható, illetve meghatározott időn belül eltűnik. A power-up a megjelenése után kis ideig nem felrobbantható. A nem felrobbantható akadályok a pályán előre meghatározott mezőkön vannak elhelyezve, a felrobbantható akadályok véletlenszerűen jelennek meg a pálya egyes részein. A játékban több pálya közül választhatunk, melyek mérete és a rajtuk található felrobbanthatatlan akadályok száma és elhelyezése eltérő.

A játékban található power-up ok listája:
* Bomba robbanás hatótáv növelés
* Mozgási sebesség növelés
* Egyidejűleg letehető bombák számának növelése
* Egyidejűleg felrobbantható akadályok száma
* Életerő növelés

A játékosok a pálya átellenes sarkaiban kezdik a játékot. A bomba hatótávolsága kezdetben 1 mező, az egyidejűleg letehető bombák száma 1 és az egyidejűleg felrobbantható akadályok száma szintén 1. A játékosok 2 élettel kezdenek. Egy mérkőzés addig tart, amíg valamelyik játékos életereje el nem éri a 0-t.

**Tesztesetek**
* A játékosok mozgása helyesen működik
* A bombák robbanása megfelelő
* Minden power-up helyesen működik
* Az egyik játékos akciója a másik játékos képernyőjén is helyesen jelenik meg
* A pálya azonos módon generálódik a játékosoknál
* A játékban futási idejű hiba nélkül végigjátszható egy mérkőzés

