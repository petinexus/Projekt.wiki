# A főegység - ESP8266
Az ESP8266 nagyon sok féle variációba létezik, ezek többé-kevésbé eltérnek egymástól, mint például láb számban, I/O portok számában, memória nagyságban, programozási módban. Ezek közül talán a legelterjedtebb az ESP-01 - ahogy a neve is sugallja ez a legelső modell. Azonban csak két szabadon használható kimenettel rendelkezik, ugyanakkor ez az egyetlen változat, ami elektronikai próbapanelen is használható. Kevés memóriája, miatt projektünkhöz nem annyira kézen fekvő. A másik népszerű modell az ESP-12E, kicsi, ugyanakkor tudásához képest nagy, 4MB flashel rendelkezik és sok kivezetés található meg rajta, emellett ára is baráti. De lábai közeli elhelyezkedései és USB csatlakozó hiánya miatt nehezen alkalmazható otthoni felhasználásra. 

Ezért választásunk egy fejlesztői modulra esett, amin megtalálható a lábak szabványos 2.54mm-es raszterméretű csatlakozókra való kivezetése, ebből a legelterjedtebb - a már korábban említett - NodeMCU és annak különböző generációi.

## NodeMCU
<img src="https://imgaz1.staticbg.com/thumb/large/oaupload/ser1/banggood/images/C2/29/95ffaac5-a811-4764-b724-631504e0d257.jpg" width="350" height="350"/> <img src="https://99tech.com.au/wp-content/uploads/esp-nodemcu-v1_pinouts_ll.jpg" width="350" height="350"/>

A projekthez a NodeMCU DEVKIT 1.0-t használjuk, amely 30 darab lábbal rendelkezik. Ezek közül 13 db GPIO kivezetés, amelyeket vezérelni, illetve adatok beolvasására lehet használni. A vezérlő rendelkezik egy saját AM117 DC-DC 800 mA típusú feszültségszabályozó egységgel, amely fix 3.3 V-ot állít elő az eszköz Wi-Fi-s egységének. 

Az eszközt a Vin porton kell megtáplálni 5 és 20 Volt közötti feszültséggel, így sokféle tápegységgel, széleskörűen működésre bírható. Esetünkben a tápegységről vettük le a feszültséget a relé modulnak, valamint a hőmérséklet szenzornak is, ezzel megkönnyítve az eszköz működését. Ezeken felül 2 darab GPIO portot használtunk fel, egyet a DHT22 adatainak beolvasására, egyet pedig a relé vezérlésére.

