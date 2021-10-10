Welcome to the Penzvalogato-es-szamlalo wiki!
Koncepció: 

Egy olyan pénzszámláló gépet terveztem, amely megszámolja és kiválogatja fajták szerint a magyar pénzérméket.
Az adagolás manuális, a számlálás a leeső pénzérmék áthaladnak egy-egy fénysorompón, minden fajta pénzérmének külön leesőnyílás van és külön fénysorompó, ami ha áthalad rajta a pénz, jelet ad és a program megfelelő része lefut. 

Funkciók: 
  * Számolja a teljes benne lévő összeget.
  * Számolja a pénzérmék darabszámát külön-külön is.
  * Az erre kijelölt gomb megnyomásakor kiírja, hogy milyen adat szerepel a kijelzőn és a megfelelő mennyiséget is. 
      Pl: Teljes összeg: 5265 Ft; 5 forintos: 10 db
  * Az erre kijelölt gombbal, az éppen kiírt mennyiséget nullázni lehet
      Amennyiben nem a teljes összeget akarjuk kivenni, lehetőség van a különböző fajták nullázására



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


Sajnos a teszt során kiderült, hogy ha simán van bekötve akkor minden féle jelet ad véletlen szerűen, így megoldás után kellett néznem, ami a jeladó kábelbe beépített 5K-s ellenállás lett. Így már megfelelően működik!

2021-10-09

A mai napon összeraktam a mechanikus részeit a terveimnek. A vázát és a belső válogató mechanizmust tisztán kartonpapírból építettem, ebbe kerültek bele az érzékelők és a hátulján lévő dobozba szerkesztem majd bele az alaplapot és az alaplapon lévő kijelzőt, amin az output adatok megjelnnek majd. Ezen van 4 darab gomb, amik a funkciógombok lesznek, amelyek megnyomásával elérhető a kívánt akció a gép részéről. 

2021-10-10

Mivel a Magyar Nemzeti Bank honlapja szerint 0,9 mm a különbség a 200Ft és az 50 Ft-os között, sajnos az eredeti elgondolással nem tudom megoldani a válogatást, így a biztos megoldást választom, külön kell beledobni a 200-s érmét és az 50 forintos érmét.
A többi érme válogatása a nagyobb különbségek miatt remekül működik.


  `
