## Rendszerkövetelmények, fejlesztői környezet

A program operációs rendszertől független, futtatásához java virtuális környezet szükséges. Nincsenek speciális erőforrásigényei a szoftvernek, ugyanakkor ha több számítógépen szeretnénk használni, ismernünk kell a másik eszköz IP címét.

A fejlesztés java nyelven történt IntelliJ IDE fejlesztői környezet segítségével, a verziókövetéshez githubot használtunk. A fordításhoz 11-es verziójú java SDK-t alkalmaztunk. A grafikus felületet javax.swing osztály segítségével valósítottuk meg.

## Struktúra

A program főszála egy grafikus ablakot (Window class) hoz létre, mely tartalma kezdetben egy főmenü két gombbal. A velük történő interakió eseményvezértelt módon, az ActionListener interfész implementálásával történik. Az ablak kirajzolásához felüldefiniáltiuk a paint függényt, mely vagy a főmenüt, vagy a játék állásának megfelelő pályát rajzolja ki. A főszállal való kommunikáláshoz szemafort (CountDownLatch) használunk, hogy a kiválasztott játékmód szerint lehessen inicializálni a szervert vagy klienst, illetve a legenerálni a pályát.

A játék megjelenítéséhez egyetlen GameWindow objektumot használunk. Először a menüt rajzoljuk ki, ezt követően a választás alapján várakozunk a kliensre vagy a csatlakozás beviteli mezőjét jelenítjük meg. A játék kezdete után a repaint() metódussal megfelelő időközönként frissítjük a GameWindow tartalmát.

A főciklusban történik szerveroldalon a játék állásának frissítése a játékosok tevékenységei alapján. A hálózati kommunikáció megvalósításához szerver és kliens oldalt hoztunk létre. A szerver és a kliens közötti kommunikáció kétoldalú és Socket-ek segítségével lett megvalósítva. A szerver a játék elkezdéséhez először a kliens csatlakozására vár. Ezt követően a kliens megfelelő időközönként elküldi a szerver részére a játékos akcióját. A szerver elvégzi a számításokat és a pálya aktuális állapotát tartalmazó BufferedImage változót visszaküldi a kliensnek.
A kommunikáció során az adatok fogadása külön szálakon történik mindkét oldalon, a küldés a főszálban fut. A kliens a játékos akcióit bájtos formátumban küldi, míg a szerver a pálya képét küldi vissza.

A pálya különböző objektumokat tartalmaz, melyek viselkedése típusonként eltérő. A pálya létrehozásakor ezek kezdeti pozíciója és tulajdonságainak felkonfigurálása történik. Az egyes típusú objektumok külön-külön tömbben foglalnak helyet. A pálya frissítésekor ezen elemek közti interakciók szerint változnak meg bizonyos tulajdonságok, tűnnek el, vagy jelennek meg új objektumok (Update függvények). Az objektumok tartalmazzák a hozzájuk tartozó grafikus elemeket is, melyeket a játék indulásakor fájlokból olvas be a program. Az animált grafikus elemekhez egy-egy képből kivágott részeket használunk fel.

A robbanás fejlesztése során hibás működést tapasztaltunk a játékossal való interakció esetén. A játékos egyidejűleg több mezővel is érintkezhet. Ha a robbanás több olyan mezőre kiterjed amivel érintkezik a játékos, akkor a játékostól több életerőt vesz le a robbanás. A hiba megoldására minden Explosion objektumban külön-külön eltároltuk a hozzájuk tartozó robbanás középpont mező koordinátáit, a Player osztályban pedig felvettünk egy Explosion objektumokat tartalmazó ArrayList típusú változót. A listában eltároljuk, hogy milyen középpontú robbanások sebezték már meg a játékost. Amikor a játékossal érintkező robbanás objektumot találunk, akkor megvizsgáljuk a robbanás középpont alapján, hogy az adott robbanás megsebezte-e már a játékost.

// TODO //
objektumok közti kapcsolat: bomba - explosion<br/>
player collision<br/>
kód, implementációs szabványok (ún. kódolási szabályok, egyéni konvenciók), döntések;

tesztesetek, azaz milyen (jellegzetes) bemeneti adatokra, milyen eredménnyel „válaszol” a program;

## Fejlesztési lehetőségek:
* UDP protokoll használata a jelenlegi TCP socketek helyett
* A bomba ne lehessen átjárható, mert így túl nehezen megnyerhető a játék (ez nem volt specifikálva)
* Több, mint két játékos játszhassa
// **** //