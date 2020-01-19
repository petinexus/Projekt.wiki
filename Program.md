# A szoftver
Egy ESP8266 szoftvere alapvetően 2 függvényből áll: setup() és loop(). 
### setup()
A setup() függvény tartalmazza a változók, konstansok deklarálását,
kezdőbeállításokat. Csak egyszer hajtódik végre a program futása közben.

Esetünkben az alábbiak szerint néz ki:
```c++
using namespace std;
int main() {
cout<<"a kod helye";
return 0;
}

```

### loop()
A loop() függvény a program törzse ez mindaddig végrehajtódik amíg le
nem áll a program futása.
```c++
using namespace std;
int main() {
cout<<"a kod helye";
return 0;
}

```

A 2 alap függvényen kívül a különböző funkciók megvalósításához is szükségünk volt függvények használatára.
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
### to be continued