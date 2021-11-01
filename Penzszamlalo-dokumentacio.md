Welcome to the Penzvalogato-es-szamlalo wiki!
Koncepció: 

Egy olyan pénzszámláló gépet terveztem, amely megszámolja és kiválogatja fajták szerint a magyar pénzérméket.
Az adagolás manuális, a számlálás a leeső pénzérmék áthaladnak egy-egy fénysorompón, minden fajta pénzérmének külön leesőnyílás van és külön fénysorompó, ami ha áthalad rajta a pénz, jelet ad és a program megfelelő része lefut. 

Funkciók: 
  * Számolja a teljes benne lévő összeget.
  * Számolja a pénzérmék darabszámát külön-külön is.
  * Az erre kijelölt gomb megnyomásakor kiírja, hogy milyen adat szerepel a kijelzőn és a megfelelő mennyiséget is. 
      Pl: Teljes összeg: 5265 Ft; 5 forintos: 10 db
  * A teljes összeget nullázza az egyik funkciógomb

A gépezet kivitelezésénél már az első lépésnél hibát vétettem, olyan kapcsolókat rendeltem amelyek nem voltak alkalmasak a kis súlyok érzékelésére ezért rendeltem fénysorompókat. 
Az érzékelőkről sajnos nem sok dokumentációt találtam, ezért, hogy meg tudjam állapítani, hogy alapértelmezetten milyen jelet ad, bekötöttem és a következő kis programmal próbáltam megfejteni:

`import RPi.GPIO as GPIO`

`GPIO.setmod(GPIO.BOARD)`

`GPIO.setup(40,GPIO.IN)`

`input = GPIO.input(40)`


`while True:`

  `if (GPIO.input(40)):`

    `print("Adja a jelet")`

  `else: print("Valami közte van")`


Sajnos a teszt során kiderült, hogy ha simán van bekötve akkor minden féle jelet ad véletlen szerűen, így megoldás után kellett néznem, ami a jeladó kábelbe beépített 5K-s ellenállás lett volna, de mivel a raspberrynek van beépített ellenállása, így a szoftveres beállítások után néztem, de sajnos a problémámat nem tudtam maradéktalanul megoldani, de még nem adtam fel. 

2021-10-09

A mai napon összeraktam a mechanikus részeit a terveimnek. A vázát és a belső válogató mechanizmust tisztán kartonpapírból építettem, ebbe kerültek bele az érzékelők és a hátulján lévő dobozba szerkesztem majd bele az alaplapot és az alaplapon lévő kijelzőt, amin az output adatok megjelennek majd. Ezen van 4 darab gomb, amik a funkciógombok lesznek, amelyek megnyomásával elérhető a kívánt akció a gép részéről. 

2021-10-10

Mivel a Magyar Nemzeti Bank honlapja szerint 0,9 mm a különbség a 200Ft és az 50 Ft-os között, sajnos az eredeti elgondolással nem tudom megoldani a válogatást, így a biztos megoldást választom, külön kell beledobni a 200-s érmét és az 50 forintos érmét.
A többi érme válogatása a nagyobb különbségek miatt remekül működik.

2021-10-25  

2 hét hosszas kínlódás után és egy meghalt SD kártya helyett új beszerzése után, végre sikerült életet lehelnem a kicsi rádugható LCD kijelzőbe, aminek a típusa RB-LCD-16x2 és itt beszerezhető: https://www.conrad.hu/p/joy-it-rb-lcd-16x2-kijelzomodul-56-cm-222-coll-16-x-2-pixel-alkalmas-raspberry-pi-1070528
A feladat nehézségét a python programozás beli hiányosságaim okozták, amiket egész jól sikerült kikupálnom és az, hogy pontosan meg kellett tudnom, hogy a kijelző melyik pinről kapja az adatot és melyiken szolgáltatja azokat, ezek beállítása nem kevés energia és időbefektetésbe került, de végül sikerült.

Sajnos az első gyenge próbálkozásra az érzékelő az érzékelési sebességének töredékét tudta csak, a gyári specifikációja 2ms, de bőven tizedekben volt mérhető az érzékelése, ami túl lassú volt ahhoz, hogy az adó és vevő közt elhaladó érmét érzékelhesse. Ezt is beállításokkal sikerült kiküszöbölnöm, így már minden elhaladó érménél érzékel, így a két legnagyobb problémámat megoldottam, már csak a funkciók lekódolása van hátra.

2021-10-29
A kód nagy része megvan, 4 nyomógombból már 3-nak remekül működik a funkciója, a kód is gyarapodott bőven, valószínűleg sokkal szebben, gyorsabban meg lehetett volna oldani, de működik és teszi a dolgát. 
Még egy probléma lépett fel, mégpedig az, hogy a karton nem a tartósságáról híres, így már a mechanikus válogató lap a tesztek során már vétett hibákat, így azt kénytelen leszek megcsinálni az eredetei tervnek megfelelően valamiféle rétegelt lemezből, amit sokkal pontosabban meg lehet munkálni és a kopásállósága is megfelelő a beadandónak. 
A hétvégére a terv az, hogy befejezem az egészet, megcsinálom a lapot, rendesen bedobozolom a kábeleket, hogy igényesen nézzenek ki és kedden beviszem a munkahelyemre rendes nagy tesztre, ahol viszonylag sok érmével lehet nagy sorozatokban tesztelni a pontosságát és a kód hosszútávú működőképességét. 

2021.11.01

A hétvége eredménye az, hogy a válogató lapot rétegelt lemezből tized pontosan kimartam, így már megfelelően működik a válogatás. 
A gombok teendőit lekódoltam, kiválóan működnek
Az LC kijelző működése remek, bár a 2x16 karakter, az eléggé beszűkíti a lehetőségeket, de úgy gondolom kihoztam belőle a maximumot. 
Végül minden úgy működik ahogy elterveztem, így elkészítem a dokumentációt és kész :) 


  `
