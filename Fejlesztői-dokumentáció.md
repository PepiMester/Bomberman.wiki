A program operációs rendszertől független, futtatásához java virtuális környezet szükséges. Nincsenek speciális erőforrásigényei a szoftvernek, ugyanakkor ha több számítógépen szeretnénk használni, ismernünk kell a másik eszköz IP címét.

A fejlesztés java nyelven történt IntelliJ IDE fejlesztői környezet segítségével, a verziókövetéshez githubot használtunk. A fordításhoz 11-es verziójú java SDK-t használtunk.
 
fejlesztői környezet leírása: a választott programnyelv(ek), és verziószáma(i); eljáráskönyvtárak, unitok (azaz a szükséges „programdarabok” fájljai);

az algoritmusok és az adatok (típusok, osztályok, programkonstansok) leírása, ezek kapcsolata. Döntések, más lehetőségek, érvek, magyarázatok;

kód, implementációs szabványok (ún. kódolási szabályok, egyéni konvenciók), döntések;

tesztesetek, azaz milyen (jellegzetes) bemeneti adatokra, milyen eredménnyel „válaszol” a program;

fejlesztési lehetőségek;


A robbanás fejlesztése során hibás működést tapasztaltunk a játékossal való interakció esetén. A játékos egyidejűleg több mezővel is érintkezhet. Ha a robbanás több olyan mezőre kiterjed amivel érintkezik a játékos, akkor a játékostól több életerőt vesz le a robbanás. A hiba megoldására minden Explosion objektumban külön-külön eltároltuk a hozzájuk tartozó robbanás középpont mező koordinátáit, a Player osztályban pedig felvettünk egy Explosion objektumokat tartalmazó ArrayList típusú változót. A listában eltároljuk, hogy milyen középpontú robbanások sebezték már meg a játékost. Amikor a játékossal érintkező robbanás objektumot találunk, akkor megvizsgáljuk a robbanás középpont alapján, hogy az adott robbanás megsebezte-e már a játékost.

A hálózati kommunikáció megvalósításához szerver és kliens oldalt hoztunk létre. A szerver és a kliens közötti kommunikáció kétoldalú és Socket-ek segítségével lett megvalósítva. A szerver a játék elkezdéséhez először a kliens csatlakozására vár. Ezt követően a kliens megfelelő időközönként elküldi a szerver részére a játékos akcióját. A szerver elvégzi a számításokat és a pálya aktuális állapotát tartalmazó BufferedImage változót visszaküldi a kliensnek.

A játék megjelenítéséhez egyetlen GameWindow objektumot használunk. Először a menüt rajzoljuk ki, ezt követően a választás alapján várakozunk a kliensre vagy a csatlakozás beviteli mezőjét jelenítjük meg. A játék kezdete után a repaint() metódussal megfelelő időközönként frissítjük a GameWindow tartalmát.