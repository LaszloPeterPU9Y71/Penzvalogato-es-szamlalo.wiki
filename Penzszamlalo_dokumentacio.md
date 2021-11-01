Pénzszámláló és válogató fejlesztői dokumentáció.

## Felhasznált hardverek:

### Raspberry Pi 3 A+
A műszaki leírása az alábbi linken megtekinthető: https://malnapc.hu/raspberry-pi-3-model-a-plus

### Joy-it RB-LCD-16x2 Kijelzőmodul
A műszaki leírása az alábbi linken megtekinthető: https://www.conrad.hu/p/joy-it-rb-lcd-16x2-kijelzomodul-56-cm-222-coll-16-x-2-pixel-alkalmas-raspberry-pi-1070528

### A2167 INFRA LED-ES FÉNYSOROMPÓ
A műszaki leírása az alábbi linken megtekinthető: https://malnapc.hu/a2167-infra-led-es-fenysorompo

## Tervezés:

A projekt tervezésénél a rendelkezéseimre álló erőforrásokra igyekeztem hagyatkozni, amik nem mindig a legmegfelelőbb alapot biztosították a kivitelezésnél. A legjobb megoldást egy ilyen gép megteremtéséhez egy 3D nyomtató szolgáltatná, ami megfelelő precizitással tudná létrehozni a szükséges üregeket, furatokat, azok pozícióját és a kimart nútokat is, minimális utómunkával lehetne tized milliméter pontossággal lemunkálni, ami a szerkezet megbízhatóságát nagyban növelné. 3D nyomtató híján, a külső borítást kartonpapírból készítettem, ami igazából nem is nagyon számít a pontosságot illetően, a csúszó-válogató lapot az első prototípusnál ugyancsak kartonból készítettem, a végleges verziónál viszont rétegelt lemezből, ami nagyobb pontossággal munkálható meg, így az érmék könnyebben csúsznak rajta és nagyobb valószínűséggel esnek le a megfelelő helyen. 

A kezdeti nehézségek ott kezdődtek, hogy nem tudtam eldönteni, milyen raspberry lenne a legmegfelelőbb a projekthez. Mire úgy döntöttem, hogy a 4-st veszem meg, ami igaz, hogy 4 ezer forinttal drágább, de teljesítményben körül-belül kétszerese, addigra az egész piacon hiánycikké vált, így kénytelen voltam a specifikációban leírt raspberry 3 A+ -s verziót megvenni, mert a következő tudású már többszörösébe került volna, és a tudása már számomra nem volt szükséges. 

A második probléma, hogy eredetileg nyomógombokkal akartam megoldani, viszont nincs olyan érzékeny nyomógomb a piacon, amit az ötforintos le tudna nyomni, így másik megoldást kellett választanom. A nyomásérzékelőket elvetettem, megint a kicsi súly miatt és így jutottam el a fénysorompóig, aminek a leírásában 2ms szerepel érzékelési időnek, így elég érzékeny ahhoz, hogy az előtte elhaladó érme hatására jelet adjon. 

Internetről összerendeltem a szükséges fizikai eszközöket és elkezdhettem a kivitelezést.

# Több problémával is szembesültem már a legelején:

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

Ezután a következő kardinális probléma volt, hogy habár a leírásban az szerepelt, hogy az LCD kijelző csatlakoztatás után üzemkész, ami valóban igaz is, de kideríteni azt, hogy melyik pinek szükségesek a vezérléséhez már nem kötötték az orromra, így annak is utána kellett mélységekben keresnem, hogy a kijelző hogyan és hova csatlakozik, ezután egy kis kódolás következett és élet került a kimenetbe is. Végül csak munkára bírtam, az első felirat amit kiírt nem volt szalonképes, de a program indulásakor már így néz ki a felirat: https://files.fm/thumb_show.php?i=5ke5nm7tq&view

Minél többet használtam a tesztek során a válogató lapot, amin csúsztak az érmét, annál nagyobb bizonyosságot nyert az, hogy ennek a kivitelezéséhez más anyagot kell választanom, mert a karton nem bírja. Rétegelt lemezből készítettem el a sokkal pontosabb és strapabíróbb második verzióját, ami megfelelően működik. Így néz ki a végleges verziója: https://files.fm/thumb_show.php?i=c3c9a6ztk&view


# A KÓD:

from Adafruit_CharLCD import Adafruit_CharLCD

import Adafruit_GPIO.PCF8574 as PCF

import RPi.GPIO as GPIO

import time

#Itt állítja be a program a kijelző be és kimeneti eszközeit.

LCD = PCF.PCF8574(address=0x27)

LCD.setup(5,0)

LCD.output(5,0)

lcd_rs = 4

lcd_en = 7

d4,d5,d6,d7 = 0,1,2,3

cols,lines = 16,2


#Itt állítja be a kapcsolók pinjeit a  program. 

SW1 = 4

SW2 = 16

SW3 = 10

SW4 = 9

#Mivel van beépített ellenállás a Raspberrynek, így meg tudjuk adni, hogy fel vagy le szeretnék húzni a kapcsolókat az ellenállással. BCM módot választottam,  talán a Board jobban átlátható, de a BCM-nél is ugyan úgy le kell ellenőrizni, hogy mi micsoda, csak a kódban szereplő számok mások, de a funkcionalitásukat tekintve ugyan úgy megfelelnek.

GPIO.setmode(GPIO.BCM)

GPIO.setup(SW1, GPIO.IN, pull_up_down = GPIO.PUD_UP)

GPIO.setup(SW2, GPIO.IN, pull_up_down = GPIO.PUD_UP)

GPIO.setup(SW3, GPIO.IN, pull_up_down = GPIO.PUD_UP)

GPIO.setup(SW4, GPIO.IN, pull_up_down = GPIO.PUD_UP)

lcd = Adafruit_CharLCD(lcd_rs, lcd_en, d4, d5, d6, d7,cols, lines, gpio=LCD)

lcd.clear()

lcd.message('Funkciok---->\n3-s gomb!')

#Beállítja a különböző címletekhez tartozó érzékelők melyik pineket használják.

ot = 21

szaz = 26

tiz = 19

husz = 13

otven = 6

ketszaz = 5


#Ez a kód fut le akkor, amikor valamelyik érzékelő jelet ad! Tulajdonképpen megnyitja a címlethez tartozó file-t a benne tárolt értékhez, ( ami a darabszámát jelenti a címletnek)  hozzáad egyed majd bezárja a file-t, kiírja hogy az adott címletből hány darab van és várja a következő jelet. ```

def break_beam_callback_ot(channel):
        if GPIO.input(ot):
            lcd.clear()
            with open('file5') as file:
                ot_db = file.read()
            temp = int(ot_db) + 1
            
            with open('file5', 'w') as file:
                file.write (str(temp)
            lcd.message('Otforintosok:\n')
            lcd.message(str(temp) + ' db')
def break_beam_callback_szaz(channel):
        if GPIO.input(szaz):
           lcd.clear()```
            with open('file100') as file:```
               szaz_db = file.read()```
            temp = int(szaz_db) + 1```
            
            with open('file100', 'w') as file:```
                file.write (str(temp))```
           lcd.message('Szazforintosok:\n')```
           lcd.message(str(temp) + ' db')```
def break_beam_callback_tiz(channel):```
        if GPIO.input(tiz):```
           lcd.clear()```
            ```with open('file10') as file:```
                ```tiz_db = file.read()```
            
            ```temp = int(tiz_db) + 1```
            
            ```with open('file10', 'w') as file:```
                ```file.write (str(temp))```
            ```lcd.message('Tizforintosok:\n')```
            ```lcd.message(str(temp) + ' db')```
```def break_beam_callback_husz(channel):```
        ```if GPIO.input(husz):```
            ```lcd.clear()```
            ```with open('file20') as file:```
                ```husz_db = file.read()```
            
            ```temp = int(husz_db) + 1```
            
            ```with open('file20', 'w') as file:```
                ```file.write (str(temp))```
            ```lcd.message('Huszforintosok:\n')```
            ```lcd.message(str(temp) + ' db')```
```def break_beam_callback_otven(channel):```
        ```if GPIO.input(otven):```
            ```lcd.clear()```
            ```with open('file50') as file:```
                ```otven_db = file.read()```
            
            ```temp = int(otven_db) + 1```
            
            ```with open('file50', 'w') as file:```
                ```file.write (str(temp))```
            ```lcd.message('Otvenforintosok:\n')```
            ```lcd.message(str(temp) + ' db')```
```def break_beam_callback_ketszaz(channel):```
        ```if GPIO.input(ketszaz):```
            ```lcd.clear()```
            ```with open('file200') as file:```
                ```ketszaz_db = file.read()```
            
            ```temp = int(ketszaz_db) + 1```
            
            ```with open('file200', 'w') as file:```
                ```file.write (str(temp))```
            ```lcd.message('Ketszazasok:\n')```
            ```lcd.message(str(temp) + 'db')```
            
```#Itt inicializáljuk az érzékelőket```

```GPIO.setmode(GPIO.BCM) ```
```GPIO.setup(ot, GPIO.IN, pull_up_down=GPIO.PUD_UP)```
```GPIO.setup(szaz, GPIO.IN, pull_up_down=GPIO.PUD_UP)```
```GPIO.setup(tiz, GPIO.IN, pull_up_down=GPIO.PUD_UP)```
```GPIO.setup(husz, GPIO.IN, pull_up_down=GPIO.PUD_UP)```
```GPIO.setup(otven, GPIO.IN, pull_up_down=GPIO.PUD_UP)```
```GPIO.setup(ketszaz, GPIO.IN, pull_up_down=GPIO.PUD_UP)```

```#Amikor valamelyik címletnél jelet ad az érzékelő, akkor a megfelelő címlet kódját meghívja és lefuttatja```

```GPIO.add_event_detect(ot, GPIO.BOTH, callback=break_beam_callback_ot)```
```GPIO.add_event_detect(szaz, GPIO.BOTH, callback=break_beam_callback_szaz)```
```GPIO.add_event_detect(tiz, GPIO.BOTH, callback=break_beam_callback_tiz) ```
```GPIO.add_event_detect(husz, GPIO.BOTH, callback=break_beam_callback_husz)        ```
```GPIO.add_event_detect(otven, GPIO.BOTH, callback=break_beam_callback_otven)```
```GPIO.add_event_detect(ketszaz, GPIO.BOTH, callback=break_beam_callback_ketszaz)```

```#Kapcsoló jelének kezdőértékének beállítása.```

```SW2_state = 0```
```SW3_state = 0```
```SW4_state = 0```

```try:```
    ```while True:```
        

```#Mindig a legkisebb cimlettol kezdje a lekerdezest!```
```#A 4-s gomb akkor is rakerdezzen a torlesre, ha kozben masik gombot nyomunk!```

        ```if GPIO.input(SW1) == GPIO.LOW:```
            ```SW4_state = 0```
            ```SW2_state = 0```
        ```if GPIO.input(SW2) == GPIO.LOW:```
            ```SW4_state = 0```
            ```SW1_state = 0```
        ```if GPIO.input(SW3) == GPIO.LOW:```
            ```SW1_state = 0```
            ```SW4_state = 0```
        ```if GPIO.input(SW4) == GPIO.LOW:```
            ```SW2_state = 0```
            


```#Teljes osszeg kiirasa - Az egyes gomb megnyomására lép be ebbe a részbe a program.  Megnyitja sorban a címletek filejait a bennük lévő értékeket a címlettel megszorozza és hozzáadja a teljes összeghez. A végén kiírja!```

        ```if GPIO.input(SW1) == GPIO.LOW:```
            ```osszeg = 0```
            ```lcd.clear()```
            ```with open('file5') as file:```
                ```osszeg += (int(file.read())*5)```
            ```with open('file10') as file:```
                ```osszeg += (int(file.read())*10)```
            ```with open('file20') as file:```
                ```osszeg += (int(file.read())*20)```
            ```with open('file50') as file:```
                ```osszeg += (int(file.read())*50)```
            ```with open('file100') as file:```
                ```osszeg += (int(file.read())*100)```
            ```with open('file200') as file:```
                ```osszeg += (int(file.read())*200)```
            ```lcd.message("Teljes osszeg: \n" + str(osszeg) + "HUF!")```



```#Kulon darabszam kiirasa - A kettes gomb megnyomására lép be ide a program, mivel az értéke nullára van állítva, ezért az ötforintosok darabszámát azonnal kiírja. Amennyiben megint megnyomjuk a kettes gombot, az SW2_state változóhoz hozzáad egyet és maradékosan osztja el hattal, ennek az értéke 2 lesz, ez kerül bele az SW2_state változóba. Amikor eléri a hatos számot és maradékosan osztja, akkor újra nulla kerül a változóba, így megint az otos számát írja ki és így meg ciklusosan körbe, amíg mások gombot nem nyomunk meg. ```

        ```if GPIO.input(SW2) == GPIO.LOW:```
            ```lcd.clear()```
            ```if (SW2_state == 0):```
                ```with open('file5') as file:```
                    ```lcd.message ('Otforintosok\n szama: ' + file.read() + 'db')```
                    ```time.sleep(0.5)```
            ```if (SW2_state == 1):```
                ```with open('file10') as file:```
                    ```lcd.message ('Tizforintosok\n szama: ' + file.read() + 'db')```
                    ```time.sleep(0.5)```
            ```if (SW2_state == 2):```
                ```with open('file20') as file:```
                    ```lcd.message ('Huszforintosok\n szama: ' + file.read() + 'db')```
                ```time.sleep(0.5)```
            ```if (SW2_state == 3):```
                ```with open('file50') as file:```
                    ```lcd.message ('Otvenforintosok\n szama: ' + file.read() + 'db')```
                ```time.sleep(0.5)```
            ```if (SW2_state == 4):```
                ```with open('file100') as file:```
                    ```lcd.message ('Szazforintosok\n szama: ' + file.read() + 'db')```
                ```time.sleep(0.5)```
            ```if (SW2_state == 5):```
                ```with open('file200') as file:```
                    ```lcd.message ('Ketszazasok\n szama: ' + file.read() + 'db')```
                ```time.sleep(0.5)```
            ```SW2_state = (SW2_state+1)%6```
            
 ```#Funkciok ismertetese! - Hármas gomb lenyomására kiírja, hogy a másik gombok milyen funkciókkal rendelkeznek. ```
 
        ```if GPIO.input(SW3) == GPIO.LOW:```
            ```lcd.clear()```
            ```i = 0```
            ```if (SW3_state == 0):```
                ```lcd.message('Teljes osszeg\n1-s gomb!')```
                ```time.sleep(0.5)```
            ```if (SW3_state == 1):```
                ```lcd.message('Ermek darabszama\n2-s gomb')```
                ```time.sleep(0.5)```
            ```if (SW3_state == 2):```
                ```lcd.message('Nullazas\n4-s gomb')```
                ```time.sleep(0.5)```
            ```if (SW3_state == 3):```
                ```lcd.message('Dobja be\naz ermeket')```
                ```time.sleep(0.5)```
            ```SW3_state = (SW3_state+1)%4```


```#Teljes osszeg nullazasa - Négyes gomb lenyomására rákérdez, hogy  valóban törölni szeretnénk-e az eddig bedobott darabszámokat és ezzel együtt a teljes összeget is. Amennyiben megint a 4-s gombot nyomjuk meg, végigmegy a program a címletekhez tartozó fileakon és nulla értéket ment el mindegyikbe.```

     if GPIO.input(SW4) == GPIO.LOW:
            lcd.clear()
            if (SW4_state == 0):
                lcd.message('Teljes osszeg\n nullazasa? I/N')
                time.sleep(0.5)
            if (SW4_state == 1):
                temp = 0
                with open('file5', 'w') as file:
                    file.write (str(temp))
                with open('file10', 'w') as file:
                    file.write (str(temp))
                with open('file20', 'w') as file:
                    file.write (str(temp))
                with open('file50', 'w') as file:
                    file.write (str(temp))
                with open('file100', 'w') as file:
                    file.write (str(temp))
                with open('file200', 'w') as file:
                    file.write (str(temp))
                    time.sleep(0.5)
                lcd.clear()
                lcd.message("Minden cimlet\n NULLAZVA")
                SW4_state = 0
            SW4_state = (SW4_state+1)%3
            
            
except KeyboardInterrupt:
    lcd.clear()
    GPIO.cleanup()

A végeredmény itt megtekinthető: https://files.fm/thumb_show.php?i=fvg7ahpqk&view



A fejlesztői dokumentáció tartalmazza a feladat kidolgozása során felmerülő összes részletet. (
 képek a kész projektről, stb.)
A felhasználói útmutató/dokumentáció tartalmazza mindazokat az információklat, melyek szükségesek a modell beüzemeléséhez és rendeltetésszerű használatához egy laikus felhasználó számára.
A dokumentációkat a repository Wiki szekciójában kell elkészíteni. A formázáshoz pedig Markdown szintakszisokat kell alkalmazni. Ehhez nyújthat induló segítséget az alábbi oldal: Markdown Cheat Sheet


