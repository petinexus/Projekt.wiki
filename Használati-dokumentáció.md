# Használati dokumentáció
A hálózatra való csatlakozáshoz a kijelölt értékeket kell átírni az Arduino IDE-ben.
```c++
const char* ssid     = ""; //SSID 
const char* password = ""; //Jelszó 
```
Mivel az eszköz statikus IP címmel csatlakozik, azt is át kell állítani.
```c++
  IPAddress ip(192, 168, 43, 120);    // eszköz IP címe
  IPAddress gateway(192, 168, 43, 1);   // átjáró IP címe
  IPAddress subnet(255, 255, 255, 0);  // alhálózati maszk
```
Az email cím - amelyre az értesítés fog érkezni - beállítása itt történik.
```c++
String email = ""; //email cím
```
Miután feltöltöttük az eszközre a megváltoztatott fájlt, a kijelző melletti gombokkal lehet állítani a kívánt hőmérsékletet.
<img src="https://scontent.fbud3-1.fna.fbcdn.net/v/t1.15752-9/82599859_205715510567801_7486698231145955328_n.jpg?_nc_cat=100&_nc_oc=AQmYZCSuDZvzOLRtflzdTzHYd1ryVKVL-cE6hi0Q1Wj7bz03bgljFBmM9Kf3FFH_oIQ&_nc_ht=scontent.fbud3-1.fna&oh=8fbd980fec9b05a015fd8017a913f8ed&oe=5ED1B6A8" height = "200px"/> 

Illetve a webes felületen is megtehetjük ezt.


<img src="https://i.imgur.com/mYCmfZB.png" height = "400px"/>


A hiszterézist is a weboldalon lehet állítani, csak 0-tól nagyobb értéket fogadd el a mező.
Legördülő menüből lehet választani az email értesítés gyakoriságát 10, 30 perc és 1 órás opciók vannak.
Alatta lehet megváltoztatni, hogy milyen email címre érkezzen az értesítés.



Az SQL hivatkozásra kattintva a következő oldal jelenik meg.


<img src="https://i.imgur.com/7QUMoGn.png"  height = "400px" />