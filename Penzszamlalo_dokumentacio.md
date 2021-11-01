Pénzszámláló és válogató fejlesztői dokumentáció.

Felhasznált hardverek:

## Raspberry Pi 3 A+
A műszaki leírása az alábbi linken megtekinthető: https://malnapc.hu/raspberry-pi-3-model-a-plus

## Joy-it RB-LCD-16x2 Kijelzőmodul
A műszaki leírása az alábbi linken megtekinthető: https://www.conrad.hu/p/joy-it-rb-lcd-16x2-kijelzomodul-56-cm-222-coll-16-x-2-pixel-alkalmas-raspberry-pi-1070528

## A2167 INFRA LED-ES FÉNYSOROMPÓ
A műszaki leírása az alábbi linken megtekinthető: https://malnapc.hu/a2167-infra-led-es-fenysorompo

Tervezés:

A projekt tervezésénél a rendelkezéseimre álló erőforrásokra igyekeztem hagyatkozni, amik nem mindig a legmegfelelőbb alapot biztosították a kivitelezésnél. A legjobb megoldást egy ilyen gép megteremtéséhez egy 3D nyomtató szolgáltatná, ami megfelelő precizitással tudná létrehozni a szükséges üregeket, furatokat, azok pozícióját és a kimart nútokat is, minimális utómunkával lehetne tized milliméter pontossággal lemunkálni, ami a szerkezet megbízhatóságát nagyban növelné. 3D nyomtató híján, a külső borítást kartonpapírból készítettem, ami igazából nem is nagyon számít a pontosságot illetően, a csúszó-válogató lapot az első prototípusnál ugyancsak kartonból készítettem, a végleges verziónál viszont rétegelt lemezből, ami nagyobb pontossággal munkálható meg, így az érmék könnyebben csúsznak rajta és nagyobb valószínűséggel esnek le a megfelelő helyen. 

A kezdeti nehézségek ott kezdődtek, hogy nem tudtam eldönteni, milyen raspberry lenne a legmegfelelőbb a projekthez. Mire úgy döntöttem, hogy a 4-st veszem meg, ami igaz, hogy 4 ezer forinttal drágább, de teljesítményben körül-belül kétszerese, addigra az egész piacon hiánycikké vált, így kénytelen voltam a specifikációban leírt raspberry 3 A+ -s verziót megvenni, mert a következő tudású már többszörösébe került volna, és a tudása már számomra nem volt szükséges. 

A második probléma, hogy eredetileg nyomógombokkal akartam megoldani, viszont nincs olyan érzékeny nyomógomb a piacon, amit az ötforintos le tudna nyomni, így másik megoldást kellett választanom. A nyomásérzékelőket elvetettem, megint a kicsi súly miatt és így jutottam el a fénysorompóig, aminek a leírásában 2ms szerepel érzékelési időnek, így elég érzékeny ahhoz, hogy az előtte elhaladó érme hatására jelet adjon. 

Internetről összerendeltem a szükséges fizikai eszközöket és elkezdhettem a kivitelezést.

Több problémával is szembesültem már a legelején:

* Az fénysorompó véletlenszerű jelet adott
* Az érzékelő az általam megírt kód hatására, fél másodperces reakcióidőt produkált így nem érzékelte az érméket. 
* Az érzékelők elé kellett terelnem az érméket, mert le tudott esni úgy, hogy a lézernyalábot nem szakította meg.
* A kijelzőre azt írták, hogy csatlakozás után üzemkész, de nem írt ki semmit a kódomra
* A kartonból készült válogató nem volt elég pontos és strapabíró

Az összeszereléssel nem volt különösebb gond, megnéztem, melyik pin mit csinál és ennek megfelelően összedugtam őket és első körben úgy nézett ki minden megfelelően működik, de pár bootolás után nem volt hajlandó elindulni a PI, de cserébe tűzveszélyes szinten melegedett a közepe, valahogyan sikerülhetett egy zárlatot csinálnom benne, de garanciális csere után újra nekiállhattam a munkának. 

A bekötési rajz ezen a linken található meg: https://fv2-1.failiem.lv/thumb_show.php?i=xk2zk2d37&view

Igyekeztem a lehető legkevesebb pinből megoldani a feladatot, így a földet összekötöttem egybe és csak egy pint foglalkoztat, az áram rákötésnél külön vettem a fénysorompók adóit és vevőit és külön 5V feszültségre kötöttem, a jeladó kábel pedig értelemszerűen minden érzékelőnek külön-külön kell csatlakoznia az alaplaphoz.

Megcsináltam a vázát a projektnek ideiglenesen beépítettem a fénysorompókat és el is kezdtem tesztelni egy általam írt programmal. Sajnos a tapasztalat az volt, mivel azzal a kóddal a beállításokat nem végeztem el, csak az érzékelésre voltam kíváncsi. Így derült ki, hogy véletlenszerűen nagyon sok jelet ad. Például adott 5 igaz jelet, 4 hamis jelet utána 8 igaz jelet 6 hamis jelet és így tovább. Ezek után beforrasztottam egy megfelelő ellenállást a kimenet és a föld kábel közé, ami megoldotta a véletlenszerű jeladást, de előjött a következő probléma, nagyon lassú az érzékelés. 

Keresgéltem egy kicsit a neten és megtaláltam, hogyan kell magát az érzékelőt megfelelően beállítani, mind GPIO szempontból, mind azt, hogy digitális jelet ad és azt is fogadjon. Így már minden egyes érmét érzékelt megfelelően, amelyik átesett a fénysorompó nyalábján, de volt olyan is, mivel a tároló rekeszek szélesek és sok hely maradt az adó és vevő mellett, egy kúpos csúszdával odatereltem a két jeladó közé az érméket. 

Ezután a következő kardinális probléma volt, hogy habár a leírásban az szerepelt, hogy az LCD kijelző csatlakoztatás után üzemkész, ami valóban igaz is, de kideríteni azt, hogy melyik pinek szükségesek a vezérléséhez már nem kötötték az orromra, így annak is utána kellett mélységekben keresnem, hogy a kijelző hogyan és hova csatlakozik, ezután egy kis kódolás következett és élet került a kimenetbe is. 

Minél többet használtam a tesztek során a válogató lapot, amin csúsztak az érmét, annál nagyobb bizonyosságot nyert az, hogy ennek a kivitelezéséhez más anyagot kell választanom, mert a karton nem bírja. Rétegelt lemezből készítettem el a sokkal pontosabb és strapabíróbb második verzióját, ami megfelelően működik.





A fejlesztői dokumentáció tartalmazza a feladat kidolgozása során felmerülő összes részletet. (tervezési fázis, felmerülő problémák, áramköri rajzok, felhasznált elemek, hardver specifikációk, szoftver specifikációk, rendszerkövetelmények, a fejlesztett kódok részletezése, képek a kész projektről, stb.)
A felhasználói útmutató/dokumentáció tartalmazza mindazokat az információklat, melyek szükségesek a modell beüzemeléséhez és rendeltetésszerű használatához egy laikus felhasználó számára.
A dokumentációkat a repository Wiki szekciójában kell elkészíteni. A formázáshoz pedig Markdown szintakszisokat kell alkalmazni. Ehhez nyújthat induló segítséget az alábbi oldal: Markdown Cheat Sheet


