# A szoftver
### Header-ök include-olása, globális változók létrehozása
```C++
#include <ESP8266WiFi.h>
#include <WiFiClient.h>
#include <ESP8266WebServer.h>
#include <DHT.h>
#include <Wire.h>  
#include <NTPClient.h>
#include <WiFiUdp.h>
#include "SSD1306Wire.h" 
#include "Gsender.h"
#include <ESP8266HTTPClient.h>

SSD1306Wire display(0x3c, 12, 14); 
DHT dht(2, DHT22);

const char* ssid     = "Redmi";
const char* password = "12345678";

ESP8266WebServer server(80);
String webString = "";  
String webMessage = "";
String s = "";
String t = "";
String h = "";
String al = "ON";
String foabiztonsag="3r05v3d3l3m";

int C = 1;
String cs = "1";
int beho = 20;
int ba = 0;
int bb = 0;
int ti = 0;

String email = "roland.borbely12@gmail.com"; 
int aktime = 10;

const long utcOffsetInSeconds = 3600;
WiFiUDP ntpUDP;
NTPClient timeClient(ntpUDP, "pool.ntp.org", utcOffsetInSeconds);
int akt = -1;
int aktsql = -1;
```
 
### setup()
A setup() függvény tartalmazza a változók, konstansok deklarálását,
kezdőbeállításokat. Csak egyszer hajtódik végre a program futása közben.

Esetünkben az alábbiak szerint néz ki:
```c++
void setup() {
  Serial.begin(115200);
  Serial.println();
  Serial.println();

  pinMode(4, OUTPUT);
  digitalWrite(4, LOW);
  pinMode(13, INPUT);
  pinMode(15, INPUT);

  display.init();
  display.flipScreenVertically();
  display.setFont(ArialMT_Plain_10);
  dht.begin();
  delay(10);
```
Ebben a részben történik meg a kivezetések, illetve a kijelző inicializálása.
```C++
  WiFi.disconnect();
  IPAddress ip(192, 168, 43, 120);   
  IPAddress gateway(192, 168, 43, 1);   
  IPAddress subnet(255, 255, 255, 0);  
  IPAddress dns(8, 8, 8, 8); 
  WiFi.begin(ssid, password);
  WiFi.config(ip, gateway, subnet, dns); 
 
  WiFi.mode(WIFI_STA);
   
  while (WiFi.status() != WL_CONNECTED) 
    delay(500);
  ```
A fenti részben történik a WiFi kapcsolat beállítása.
```C++
  server.on("/", handle_root);
  server.on("/submit", handle_submit);
  server.begin();
  
  Gsender *gsender = Gsender::Instance();  
  String subject = "Indulas";
  gsender->Subject(subject)->Send("roland.borbely12@gmail.com", "elindult");

  timeClient.begin();
}
```
A setup() maradék része a funkciók bemutatásának során lesz elemezve.

### loop()
A loop() függvény a program törzse, ez mindaddig végrehajtódik, amíg le nem áll a program futása.

```c++
void loop(){
  timeClient.update();
   delay(250);

   bb = digitalRead(13);
   if (bb == HIGH) 
     beho = beho + 1;
    
   ba = digitalRead(15);
   if (ba == HIGH)
     beho = beho - 1;
```
A loop() ezen részén történik az eszközön található 2 gomb beolvasása, valamint kezelése.
```C++    
   String behot = String(beho);
   cs = String(C);
   h = String(dht.readHumidity(), 1);
   t = String(dht.readTemperature(), 1);
   ti = dht.readTemperature();
  ```
A DHT szenzoron keresztül beolvasásra kerül a hőmérséklet, és a páratartalom.
```C++
   display.clear();
   display.setTextAlignment(TEXT_ALIGN_LEFT);
   display.setFont(ArialMT_Plain_16);
   display.drawString(0, 0, "P:");
   display.drawString(25, 0, h);
   display.drawString(0, 15, "H:");
   display.drawString(25, 15, t);
   display.drawString(0, 30, "Bh:");
   display.drawString(25, 30, behot);
   display.drawString(0, 45, "Hi:");
   display.drawString(25, 45, cs);
   display.setFont(ArialMT_Plain_24);
```
A DHT22 által beolvasott értékek kiírása az eszközön található kijelzőre.
```C++
   if(ti <= beho)
   {
     al = "ON";
     display.drawString(70, 20, "ON");
     digitalWrite(4, LOW);
   }else if((ti+C+1) >= beho){
     al = "OFF";
     display.drawString(70, 20, "OFF");
     digitalWrite(4, HIGH);
    }
   display.display();
```
Kazán ki-, illetve bekapcsolása, ha eléri az adott értékeket a hőmérséklet.
```C++
   if(aktime == 60){
      if(timeClient.getMinutes()%60 == 0 && timeClient.getMinutes() != akt){
         akt = timeClient.getMinutes();
         Gsender *gsender = Gsender::Instance();  
         String subject = "ESP8266 értesítés - 1 perc";
        gsender->Subject(subject)->Send(email, "Az aktuális hőmérséklet: "+t+" °C, a páratartalom: "+h+" %.");
        }
   }

   if(aktime == 30){
      if(timeClient.getMinutes()%30 == 0 && timeClient.getMinutes() != akt){
         akt = timeClient.getMinutes();
         Gsender *gsender = Gsender::Instance();  
         String subject = "ESP8266 értesítés - 30 perc";
         gsender->Subject(subject)->Send(email, "Az aktuális hőmérséklet: "+t+" °C, a páratartalom: "+h+" %.");
      }
   }

   if(aktime == 10){
      if(timeClient.getMinutes()%10 == 0 && timeClient.getMinutes() != akt){
         akt = timeClient.getMinutes();
         Gsender *gsender = Gsender::Instance();  
         String subject = "ESP8266 értesítés - 10 perc";
         gsender->Subject(subject)->Send(email, "Az aktuális hőmérséklet: "+t+" °C, a páratartalom: "+h+" %.");
         }
    }

   if(timeClient.getMinutes() % 1 == 0 && timeClient.getMinutes() != aktsql){
      aktsql=timeClient.getMinutes();
      HTTPClient http;
      http.begin("http://192.168.43.34/post.php");
      http.addHeader("Content-Type", "application/x-www-form-urlencoded");
      String data = "foabiztonsag=" + foabiztonsag + "&temperature=" + t + " °C" + "&humidity=" + h + "%";
      http.POST(data);
      http.end();
   }

    delay(10);
    server.handleClient();
}

```

## A funkciók megvalósításához használt kódok
### Webes felület
A webes felület kialakítása teljes mértékben a program által történik, egy setter függvényben:
```c++
using namespace std;
int main()
{
  cout<<"a kod helye";
  return 0;
}
```
Ezen felül kell hozzá két kezelő függvény is:
```c++
void handle_root() {
  webMessage = "";
  setHTML();
  server.send(200, "text/html", webString);            

  delay(100);
}
```
```c++
void handle_submit() {

  webMessage = "";

  if (server.args() > 0 ) {
    for ( uint8_t i = 0; i < server.args(); i++ ) {

      if (server.argName(i) == "hofok") {

        if (server.arg(i) != "")
        {
          if (server.arg(i).toInt() >= -10 && server.arg(i).toInt() <= 50 )
            beho = server.arg(i).toInt();
          else
            webMessage += "-10 <= H&ocircm&eacuters&eacuteklet be <= 50<br>";
        }
        else
          webMessage += "Sz&aacutemnak kell lennie!<br>";
      }

      if (server.argName(i) == "hiszti") {

        if (server.arg(i) != "")
        {
          if (server.arg(i).toInt() >= 0 && server.arg(i).toInt() <= 10 )
            C = server.arg(i).toInt();
          else
            webMessage += "0 <= Hiszter&eacutezis <= 10<br>";

        }
        else
          webMessage += "Sz&aacutemnak kell lennie!<br>";
      }
 
    }
  }
```
### E-mail küldés
Az eszközünk képes e-mailt küldeni, egy felhasználó által megadott címre, a felhasználó által kiválasztott időközönként.
```c++
using namespace std;
int main()
{
  cout<<"a kod helye";
  return 0;
}
```
### SQL tárolás
