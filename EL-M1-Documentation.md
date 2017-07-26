**M1 content:**

**Player mozgás:**
* Player 4 (8) irányú mozgás
* Alap irány inputoknál Walk.
* Ha nincs input Idle.
* Futásnál sebességet növelünk ami addig tart amíg a Run button le van nyomva (az animáció is csak eddig tart)
* Roll inputra a karakter gurul és kényszerítetten abba az irányba amerre éppen utoljára mozgott, vagy amerre épp mozgott. * A Roll-t nem lehet megszakítani az adott távolságot kényszerűen megteszi a karakter. A Invanurable frame-eket nem implementáljuk M1-ben.

**Animációk:**

* Az animációk 2 irányúak (nem látjuka karakter hátát felfelé mozgásnál és az arcát lefelé mozgásnál). Ebben a formában elegendő csak 1 riget és animációt megcsinálni és azt tükrözni.
* Animációk (inputok):

Idle (Nincs input)
Walk (Vectorral konfigurált nem gombbal a gamepad controllerek miatt)
Run (Vector + Run Button konfigurálva billentyűzetre és Gamepadra)
Attack1 (Fire1 button)
Attack2 (combo: Fire 1 után Fire1)
Attack3 (Fire2 button)
Attack4 (combo: Fire1 után Fire2)
Roll (Roll button)

**Animációk logikája:**

* A támadási animációk, ha egyszer elindultak, már nem lehet megszakítani őket.
* A Roll ha el lett indítva nem lehet megszakítani
* Támadást és Roll-t lehet indítani Idle/Wal/ és Run- ból is. 

**Player Stamina rendszer:**

* M1 ből kimarad. A sprintre és rollra nem számolunk staminát egyelőre

**Player Health rendszer:**

* M1 ből kimarad. Nincs mi megsebezze.

**Training dummy:**

* Training dummy-nak egy egyszerű Health rendszere lesz. Csak sebzéseket kap és ilyenkor lejátszunk egy animációt (Training Dummy Hit), amit egy következő támadás újraindít.
* A Training Dummy-ra számolunk sebzést, a sebzést a kard változója adja, a sebzés mértéke a kard tulajdonsága.
* A sebzés mértékét egy lebegő, majd eltűnő számmal írjuk ki a Training Dummy főlé.

**Sebzés:**

* A sebzés rendszer több változóból áll:

célpont védelmi értéke
célpontok egy adott szörny testrészei
különböző testrészek többet/kevesebbet sérülnek

* Adott fegyver, adott támadáshoz különböző sebzés érték tartozik (különböző combok, Attack1,2,3,4)
* Random Number Generator variálja egy kis tartományon belül asebzés mértékét
* Kritikus sebzések illetve kritikus „kudarc” sebzések.
* M1-ben csak egy fix szám lesz a különböző támadásokhoz.
* A sebzés számát valahol tárolni kell. Lehet a fegyver és az adja tovább a támadásokra, de lehet a támadásokhoz kötött és a különböző fegyverek szorozzák fel vagy le azt.

**Kamera mozgás:**

* A kamera követi a Playert egy kevés smooth delay-el. 
* Bizonyos támadások (kombók második támadása) esetén implementálható egy kamere remegés.

**Ütközések:**

* Mozgás:

A Training Dummy-n nem lehet átsétálni átmozogni.
 
Bizonyos részek „alatt” A Roll-al való átmozgást engedjük, de ez későbbi logikai felépítés kérdése M1 ben nem implementáljuk.

* Támadás:

A támadási animációk a dummy-n áthatolnak és teljesen végbe mennek.

A collision két tagjának találkozásakor egy effektet implementálunk. Ez egy pillanatnyi 1-2 ideig tartó „akadás”. (Ha ennek az implementálása nem megoldható akkor más effektel helyettesítjük)

Ha a támadás egyszer megvalósított egy ütközést akkor az animáció végéig bármivel is találkozik a modell többet nem sebezhet. (tesztelhető két egymáshoz közel helyezett Training Dummy-val). Első körben el szeretnénk kerülni hogy a hosszú, robosztus fegyverek a játékost olyan előnyhöz juttassák, amellyel konstans sebezni tud több testrész is. Ezt később megengedhetjük de csak redukcióval sebezheti az első collision után érintett részeket.

**M1 out of scope:**
* Running attack (animáció és logika)
* Hangok (Free hangokkal dolgozunk ha M1-ben implementáljuk)
* Egy nagyon egyszerű menü egy start gombbal.
* futás végén kis csúszás animációval (animáció + logika)
* effektek mint az árnyék és por a lépéseknél csúszásoknál (animációkba rakjuk?)
