A projekt célja egy klasszikus Bomberman játék létrehozása. A játék valós idejű, egyidejűleg 2 személy játszhatja hálózati kapcsolaton keresztül. A hálózati kapcsolat megvalósítására definiálunk egy szerver és egy kliens oldalt. A játék elején kiválasztható, hogy melyik játékos lesz a szerver, a másik játékos hozzá csatlakozik. A szerver oldalon a játék teljes aktuális állása eltárolásra kerül, a kliens oldal csak az akcióját küldi el a szervernek. A szerver a kliens akciója és szerver oldali játékos akciója alapján frissíti a játék állapotát, amit a kliensnek is visszaküld.

Gép által vezérelt ellenfelek a játékban nincsenek, a játékmenet játékos-játékos elleni. A grafikus megjelenítés felülnézetes 2 dimenziós. A pálya négyzet alakú mezőkre van osztva, melyeken fel- és fel nem robbantható akadályok találhatóak. A játékosok egy-egy karaktert irányítanak. A karakterekkel fel-le, illetve jobbra-balra lehet mozogni, valamint bombát lehet letenni. A bomba 3 másodperc után felrobban, a robbanás vízszintesen és függőlegesen terjed. A bomba robbanás hatótávolsága kezdetben 1 mező. A robbanás csak korlátozott számú felrobbantható akadályon keresztül tud terjedni, ami kezdetben 1 akadály. A robbanás nem pillanatszerű, hanem fél másodpercig tart, a játékosokat a hatóidő végéig sebzi. A robbanás 1 életet vesz le a játékosoktól, a felrobbantható akadályok egyből megsemmisülnek. 

A felrobbantható akadályok bomba robbantás hatására megsemmisülnek és 30% eséllyel power-up kerül a helyükre. A játékban több fajta power-up található, amelyek az alábbi listában láthatók:

A játékban található power-up ok listája:
* Bomba robbanás hatótáv növelés
* Mozgási sebesség növelés (max. kezdeti sebesség x3)
* Egyidejűleg letehető bombák számának növelése (max. 3)
* Egyidejűleg felrobbantható akadályok száma
* Életerő növelés (max. 4)

A power-up felvehető, ha a játékos azzal azonos mezőre érkezik. Több azonos power-up hatása összegződik. A power-up bombával szintén felrobbantható, de sosem tűnik el magától. A power-up a megjelenése után 1 másodpercig nem felrobbantható. A nem felrobbantható akadályok a pályán előre meghatározott mezőkön vannak elhelyezve, a felrobbantható akadályok véletlenszerűen jelennek meg a pálya egyes részein, de a játékosok kezdeti pozíciójához nem lehetnek 2 mezőnél kisebb távolságra. A játékban több pálya közül választhatunk, melyek mérete és a rajtuk található felrobbanthatatlan akadályok száma és elhelyezése eltérő.

A játékosok a pálya átellenes sarkaiban kezdik a játékot. A bomba hatótávolsága kezdetben 1 mező, az egyidejűleg letehető bombák száma 1. A robbanás nem tud kezdetben felrobbantható akadályokon keresztül hatolni, az egyidejűleg felrobbantható akadályok száma 1. A játékosok 2 élettel kezdenek. Egy mérkőzés addig tart, amíg valamelyik játékos életereje el nem éri a 0-t.

**Tesztesetek**
* A játékosok mozgása helyesen működik (a lenyomott iránnyal megegyező elmozdulás, mindkét játékos képernyőjén azonos a mozgás, játékos akadálynak vagy a pálya szélének ütközve megáll)
* A bombák robbanása megfelelő (időzítéseknek és az összegyűjtött power-up-oknak megfelelő robbanás, sebzi a játékost, nem felrobbantható akadályokban nem tesz kárt)
* Minden power-up helyesen működik (nincs erősödés a maximumon túl, hozzáadódik a jelenlegi értékekhez)
* Az egyik játékos akciója a másik játékos képernyőjén is helyesen jelenik meg
* A pálya azonos módon generálódik a játékosoknál
* A játékban futási idejű hiba nélkül végigjátszható egy mérkőzés

