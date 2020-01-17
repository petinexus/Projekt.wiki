# Raspberry Pi
<img src="https://cdn.sparkfun.com//assets/parts/1/4/0/2/2/15447-Raspberry_Pi_4_Model_B__4_GB_-01.jpg" width="300" height="300" />

A kis málna PC az otthoni barkácsolás és fejlesztők körében méltán népszerű, mert nagyon sok segédanyag, illetve megoldási
ötlet található az interneten hozzá. A Raspberry Pi egy bankkártya méretű, egyetlen áramköri lapra integrált BCM2835 alapú 
mikrovezérlő.

## Előnyei:
* nagy memória - a legújabb modell esetén akár 4 GB
* Linux operációs rendszer
* sok I/O kivezetés 
* kis energia igény
* képernyő csatlakoztatási lehetőség - a legújabb modell esetén Micro HDMI porton
* egyszerű debug

## Hátrány:
* a projekt jellegéhez képest magas ár

# Arduino
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/300px-Arduino_Uno_-_R3.jpg"/>

Az Arduino egy szabad szoftveres, nyílt forráskódú elektronikai fejlesztőplatform, arra tervezve, 
hogy a különböző projektekben az elektronikus eszközök könnyebben hozzáférhetőek, kezelhetőek legyenek. 
Széleskörűen elérhető, hiszen olcsó, könnyen beszerezhető, egyszerűen programozható, és csatlakoztatható más eszközökhöz.

Az Arduino lapok elérhetőek kereskedelmi forgalomban kapható, előre összeszerelt, vagy otthon összeszerelhető alkatrészcsomagként. Mivel nyílt forráskódú a hardver is, bárki készíthet magának saját változatot is belőle,
vagy az eredetivel kompatibilis klónt.

## Előnyei:
* könnyen tanulható programozási nyelv - esetünkben C++
* sok internetes anyag
* sok szenzor
* kicsi helyigény
* kis fogyasztás
## Hátrány:
* memória mérete

# ESP8266
A választásunk az ESP8266-ra épülő NodeMCU-ra esett, amely lényegében minden paraméterrel rendelkezik az első 2 mikrovezérlő tulajdonságai közül, ellenben jóval költséghatékonyabb megoldást tud nyújtani.
## Arduino és ESP8266 összehasonlítása
| | Arduino | ESP8266 |
| --- | --- | --- |
| CPU frekvencia | 16Mhz | 80/160Mhz |
| Architektúra | 8bit AVR | 32bit RISC |
| Tápfeszültség | 5V | 3,3V |
| RAM | 2kByte | 64kByte |
| Flash | 32kByte | 1-4Mbyte |
| Digital IO lábak | 14 | 8-16 |
| Analóg lábak | 6 | 1 10 bites |
| Wi-Fi | nincs | van |

A mikrovezérlőről bővebben a Hardver részben.