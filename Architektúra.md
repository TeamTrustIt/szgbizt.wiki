## **Bevezetés**  

A házi feladat célja egy open source alkalmazás elkészítése, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell megvalósítani, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia.

A felhasználó a böngészőt használva érheti el a klienst, amely Angular (Typescript) frontend keretrendszerrel kerül megvalósításra. A kliens a backend által kínált Rest API interfészen kommunikál a backenddel. A kliens kéréseit a backend feldolgozza és válaszol rájuk, mely válaszokat a kliens megjelenít a felhasználónak. A Backendet Java Springgel készítünk el és a CAFF fájlfeldolgozás pedig C++ nyelven történik.

A tervezés során kiemelt figyelmet fordítunk a rendszer biztonsági követelményeire. A biztonsági követelmények és a szükséges biztonsági funkcionalitások meghatározásához a threat modeling eljárást használjuk



## **Követelmények**

Az online áruház fejlesztésének első lépése a funkcionális és biztonsági követelmények meghatározása. A biztonsági követelmények meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk. Az architektúrra terveket UML diagramok forḿájában dokumentáljuk, használva az UMLsec kiterjesztést.

### **Funkcionális követelmények**

A rendszerrel szemben támasztott követelméynek egy részét a feladat kiírás már meghatározta számunkra. A további követelményeket aszerint állítottuk össze, hogy a rendszerünkben miként különül el egy felhasználó és egy adminisztrátor szerepkörei szerint, illetve, hogy ők miként lépnek interakcióba a rendszerrel. Ezek közül a legfontosabb felhasználói szcenáriókat az 1. ábra foglalja össze. A meghatározott funkcionális követelmények a következők:

- Felhasználóknak kell tudni regisztrálni és belépni
- Felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
- Felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
- Felhasználó tudja a saját felhasználói adatait módosítani
- Felhasználó tudja a fiókját törölni
- A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni (CAFF fájlokat, megjegyzéseket)
- Az adminisztrátor be tud lépni.
- Az adminisztrátor törölhet felhasználót



**![1.ábra - UML diagramok - a rendszer felhasználása](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra1.PNG)**
_1.ábra - UML diagramok - a rendszer felhasználása_



### **Biztonsági követelmények és célok**

A funkcionális követelmények ismeretében a rendszert és környezetét a 2. ábrán szemléltetett módon tudjuk felvázolni. A webshopot egyszerű felhasználók és adminisztrátorok használhatják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. A rendszer működéséhez szükségünk van a felhasználók adatainak, valamint a feltöltött CAFF fájlok és a hozzájuk kapcsolódó hozzászólások eltárolásához. Az eltárolt adatok között kapcsolatot kell biztosítanunk: a felhasználókat össze kell tudnunk kötni a hozzájuk tartozó CAFF fájlokkal, és a CAFF fájlokat a hozzájuk tartozó hozzászólásokkal.



A webshopot, mint szoftvert, biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz a következő követelményeket határoztuk meg:

- Bizalmasság
  - Személyes adatok 
  - Jelszó tárolás úgy, hogy az adminisztrátorok számára se legyen megtekinthető
- Integritás
  - Felhasználók csak saját adataikat módosíthatják
  - Felhasználók csak a saját fiókjukat törölhetik
  - Az adminisztratorok minden felhasználó hozzászólását szerkeszthetik, törölhetik
  - Az adminisztrátorok minden felhasználó CAFF fájlját törölhetik
  - Az adminisztrátorok törölhetnek felhasználókat
  - Csak CAFF fájlt lehet feltölteni.
- Elérhetőség
  - Felhasználók bármikor el tudják érni az oldalt, CAFF fájlt feltölteni/letölteni, keresni ezek között, hozzászólást írni, adataikat módosítani
  - Adminisztrátorok bármikor tudnak az oldalon módosításokat végezni
- Autentikáció
  - A felhasználók csak bejelentkezés után használhatják a webshopot
  - Felhasználói fiókot minden felhasználó magának tud létrehozni
- Autorizáció
  - A felhasználó törlése szerepkörhöz között
  - Admin bárkit törölhet
  - Más felhasználók CAFF fájljainak és megjegyzéseinek módosítása és törlése admin szerepkörhöz kötött
- Auditálás
  - Felhasználók tevékenységeit naplózni kell
  - Adminisztrátorok tevékenységeit naplózni kell

![2.ábra - Rendszer és környezete](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra2.PNG)
_2.ábra - Rendszer és környezete_



### **Threat assesment**

A threat assesment az assetek és assetekre leselkedő veszélyek azonosításából áll össze. A veszélyek megállapításához a STRIDE keretrendszer nyújt segítséget.
A felhasználók és adminisztrátorok felhasználói eset diagrammjai kiegészülnek további use-case-ekkel, a biztonsági követelmények kielégítése érdekében:

![3.ábra - Felhasználóhoz és Adminhoz köthető Use-case-ek](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra3.png)
_3.ábra - Felhasználóhoz és Adminhoz köthető Use-case-ek_


#### **Assetek azonosítása** 

A Threat, Risk, Vulnerability Analysis során háromfajta assetet különítünk el:

- emberi asset - felhasználók és adminisztrátorok
- fizikai asset - hardver elemek 
- logikai asset - adatok és információk tárolása és feldolgozása

A szoftver üzemeltetéséhez szükségünk lesz egy számítógépre, amin a szervert futtatjuk. Mivel a beadandó feladat esetén nem számítunk nagy felhasználói terhelésre, ezért egy a szoftvert futtatni képes gép elegendő számunkra. Ez képezi a rendszerünk fizikai assetjét.

A logikai assetteink alakulása a következő. A távoli rendszer elérés miatt úgy döntöttünk a rendszer felhasználói felületét böngészőben fogjuk megjeleníteni. Mivel minden tevékenységünk bejelentkezéshez kötött szükségünk lesz egy autentikációt megvalósító komponensre. Ennek a komponennsnek szüksége van a felhasználók adataira, amit egy adatbázisban fogunk tárolni. A felhasználóknak biztosítani kell, hogy ezen adataikat megnézhessék, és szükség esetén módosíthassák. A CAFF fájlok kezelésére szükségünk van két további logikai assetre: a CAFF fájlokat és a hozzájuk tartozó hozzászólásokat tárolnunk kell egy adatbázisban, valamint biztosítanunk kell a CAFF fájlok keresését, le és feltöltését, és felhasználókkal való összekapcsolását. Erre egy külön komponenst vezetünk be. Mivel a rendszerben egyszerre vannak jelen felhasználók és adminisztrátorok, és az adminisztrátoroknak nagyobb a hatásköre, így egy olyan komponensre is szükségünk lesz, ami felügyeli, hogy milyen user milyen feladatokat hajthat vége. Mivel ennek a komponensnek is szüksége van a felhasználói adatokra, így ezt és az autentikációs komponenset egy nagyobb komponens foglalja össze és ő biztosítja a kapcsolatot a webszerverrel.

A leírtak alapján két emberi assetre van szükségünk: a felhasználókra és az adminisztrátorokra.

A fenti felhasználó és adminisztrátor use-case diagrammját, és a részletezett asseteket összefoglaló adatfolyam diagramot a következő 4. ábra szemlélteti:

![4.ábra - A rendszer adatfolyam diagramja](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra4.png)

_4.ábra - A rendszer adatfolyam diagramja_


#### **Támadó modell kidolgozás**

A támadó modell kidolgozása során a STRIDE keretrendszert használtuk fel. Ennek elemeit és az adatfolyam diagrammot figyelembe véve meghatározhatunk különböző abuse case-eket:

- Megszemélyesítés (spoofing) 
- Hamisítás (tampering)
- Tevékenység letagadás (repudiation)
- Információ szivárgás (information disclosure)
  - Adatbázis támadás (pl. SQL injection)
- Szolgáltatás-megtagadás (denial of service)
  - Fizikai támadás (Fizikai sérülés)
- Jogosultság szint emelés (elevation of privilege) 

Megszemélyesítéssel kapcsolatban veszélyforrásnak tekinthetők mind a felhasználók és mind az adminisztrátorok. Ekkor a támadó megkísérel egy másik user nevében műveletek végrehajtani. Ide tartoznak az olyan rendszer elleni támadások is, amikor valamelyik belső komponenst próbálják megszemélyesíteni. Erre különös figyelmet érdemes fordítani a CAFF parser és a backend többi részét képező komponens között, mivel ezek valamilyen külső úton kommunikálnak egymással, illetve az adatbázis -  rendszer kapcsolatok között. Az itt megemlítendő abuse case-k például:
- Támadó megpróbál hozzáférni más felhasználó személyes adataihoz
- Támadó megpróbálja törölni más felhasználó személyes adatait
- Támadó megpróbálja módosítani más felhasználó személyes adatait
- Támadó megpróbálja törölni más felhasználó hozzászólását
- Támadó megpróbálja módosítani más felhasználó hozzászólását
- Támadó megpróbálja törölni más felhasználó CAFF fájlját
- Támadó megpróbálja megszemélyesíteni a CAFF parser-t, hogy fals adatot adjon vissza válaszban

Hamisítással kapcsolatos veszélyforrások azok, amikor a belső komponenseket, adattárakat, és adatfolyamatokat éri támadás. Ezeket a folyamatok sokféleképpen támadhatók, például az implementációs sérülékenységeket kihasználva.
- Az adattárak kompromittálása esetén hamis adatok helyezhetők el az adatbázisban, pl.: személyes adatok, hozzászólás, CAFF fájl megváltoztatása
- Adatfolyamok esetében a komponensek közötti kérés/válasz manipulálható pl.: CAFF parser és a rendszer között, autentikáció esetén

Meg kell gátolnunk a tevékenység letagadását is. Ez különösen fontos az adminisztrátorok esetében, akik jelentős károkat képesek okozni a jogosultságaikkal visszaélve. Például jogtalanul törölhetnek felhasználókat, CAFF fájlokat, hozzászólásokat. Ez ugyan úgy érinti az alap felhasználókat is, de náluk kevesebb letagadásból adódó veszély áll fenn.

Információ szivárgással kapcsolatban meg kell előznünk, hogy a támadók hozzáférjenek az adatbázisunkban tárolt adatokhoz (például SQL injection módján), vagy olyan adatokhoz amik a belső működésre utalnak. Figyelnünk kell arra is, hogy a komponensek közötti kommunikáció ne legyen elérhető a támadó számára.

Szolgáltatás megtagadás alapú veszélyforrások azok, amikor a támadó az alkalmazás elérését akadályozza. Ide tartozó abuse case-k például:
- Támadó megpróbál túlterhelni egy rendszer erőforrást: mint a CPU, RAM, hálózat, háttértár
- Támadó megpróbál túlterhelni egy komponens pl.: sok kérés küldésével

Jogosultsági szint emelés esetén arra kell felkészülnünk, hogy a felhasználók ne szerezhessenek adminisztrátori jogosultságokat. 


### **Szükséges biztonsági funkcionalitások**

A biztonsági követelmények kielégítéséhez különböző biztonsági funckionalitásokat tervezünk meg a későbbi implementációhoz.

A webshop használatához autentikációt kell megvalósítanunk. Mivel a tervezett rendszerrel böngészőn keresztül léphetnek interakcióba a userek, így a jelszó alapú autentikációt válaszottuk.

A userekhez kétféle szerepkört tudunk meghatározni: felhasználó és adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó userek számára elérhetők, így a tevékenység elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e azt végrehajtani. Ehhez szerep alapú autorizációs mechanizmust kell implementálunk.

Az adminisztrátorok tevékenységét nem korlátozzák a biztonsági követelmények: hozzáférhetnek felhasználói adatokhoz, CAFF fájlokhoz, és hozzászólásokhoz. Az elszámolhatóság érdekében minden felhasználó és adminisztrátor tevékenységét naplózzuk.

A userek személyes adatait és az autentikációhoz szükséges jelszót védenünk kell a szivárgás és illetéktelen hozzáférés ellen. Ehhez a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk. A felhasználói fiókok biztonságához a következő jelszó policy-t határoztuk meg: kis és nagybetűket is tartalmazó, legalább 8 karakter hosszú.

### **Fontosabb biztonsági mechanizmusok**

A korábban részletezett támadások elleni védelem érdekében, a webshopot több különböző biztonsági mechanizmussal látjuk el. Ezek többsége a fenti szöveg részekben is megtalálható, de a teljesség kedvéért explicit leírásra kerülnek:
- Autentikáció, hitelesítés jelszóval
- Autorizáció, elkülönülő jogosultsági szerepkörök
- Inputok normalizálása/kanonizálása, filterezése, validálása
- Outputok neutralizálása, escaping
- Naplózás
- Személyes adatok titkosítása, jelszó policy
- Szervergép biztonságos üzemeltetése, fizikai védelme, vírusvédelme


## **Architektúra tervek**

A funkcionális és biztonsági követelmények meghatározása után elkezdhetünk foglalkozni a webshop rendszer megtervezésével. A rendszer struktúráját komponens diagramon keresztül mutatjuk be, viselkedési elvárásait pedig szekvencia diagramokon keresztül.

### **Rendszer struktúrája**

A rendszerünk több komponensből áll és 12 interfészt nyújt a felhasználók számára:

* *Felhasználói fiók létrehozása:* Ezen az interfészen keresztül tudnak a felhasználók saját fiókot regisztrálni maguknak

* *Felhasználói fiók törlése:* A felhasználók és az adminisztrátorok ezen az interfészen keresztül tudják a felhasználói fiókot törölni

* *Bejelentkezés:* Ezen az interfészen keresztül tudnak az adminisztrátorok és a felhasználók belépni

* *Felhasználói adat módosítása*: A felhasználók ezen az interfészen keresztül tudják személyes adataikat módosítani

* *Felhasználói adat lekérdezése:* Egy-egy felhasználó adatait lehet lekérni ezen az interfészen keresztül

* *CAFF fájl feltöltése:* Ezen az interfészen keresztül tud a felhasználó CAFF típusú fájlt feltölteni

* *CAFF fájl letöltése:* Ezen az interfészen keresztül tud a felhasználó CAFF típusú fájlt letölteni

* *CAFF fájl törlése:* Ezen az interfészen keresztül tud a felhasználó CAFF típusú fájlt törölni

* *CAFF fájl keresés:* Ezen az interfészen keresztül tud a felhasználó CAFF típusú fájlt keresni

* *CAFF fájl és hozzászólások megjelenítése:* Ezen az interfészen keresztül tud a felhasználó CAFF típusú fájlt és a hozzájuk tartozó hozzászólásokat megjeleníteni

* *Hozzászólás írása:* Ezen az interfészen keresztül tud a felhasználó hozzászólásokat írni CAFF fájlokhoz

* *Hozzászólás törlése:* Ezen az interfészen keresztül tudja a felhasználó a saját hozzászólását törölni



A felhasználók belépési és személyes adatait a felhasználói adatbázisban tároljuk. A CAFF fájlok és hozzájuk tartozó hozzászólások egy másik elkülönített adatbázisban lesznek tárolva. Mindkettő adatbázishoz tartozó adatok kezeléséhez egy-egy különálló logikai komponens tartozik. Mindkét logikai komponens naplózza az elvégzett tevékenységeket.
A CAFF fájlok kezelését továbbá a CAFF parser logikai komponens végzi. 
Mivel a rendszerben több funkció is szerepkörhöz kötött, így egy olyan komponensre is szükségünk van, ami dönt az egyes tevékenységek engedélyezéséről, illetve tiltásáról. Mivel ennek a komponensnek is szüksége van a felhasználói adatokra, így ezt és az autentikációs komponenset egy nagyobb AA komponens foglalja össze.

A rendszer komponens diagramján feltüntettük a biztonsági követelményeket, UMLsec segítségével. A rendszerben kritikus fontosságú erőforrások az adatbázisok és a napló, ezért ezeket <<critical>> sztereotípiával láttuk el. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függőségüket az erőforrásoktól. Ezeken sztereotípiákkal jelezzük a biztosítandó biztonsági követelményeket. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

![5.ábra - Komponens diagram UMLsec kiterjesztéssel](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra5.png)
_5.ábra - Komponens diagram UMLsec kiterjesztéssel_


### **A rendszer viselkedése**

A rendszer viselkedésének tervezéséhez a use-case-ek alapján készültek el a szekvencia diagramok. A rendszerünkben a következő szekvencia diagramok kerültek megvalósításra:

#### **Szekvencia diagramok:**

- ##### Felhasználói fiók létrehozása

A felhasználói fiók létrehozásának folyamata a 6. ábrán látható. A felhasználó az adatai megadásával - név, felhasználónév, jelszó, email - elküld egy regisztrálási kérést a felhasználói adatkezelőnek. A felhasználói adatkezelő ellenőrzi, hogy a felhasználó létezik-e már. Ha létezik, “Sikertelen regisztráció” hibát küld vissza, egyébként pedig létrehoz egy új felhasználót, majd sikeresen visszatér “Sikeres regisztráció” üzenettel. Közben a háttérben naplózási munkát végez.

![*6.ábra - Szekvencia diagram felhasználói fiók létrehozásáról*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra6.png)
_6.ábra - Szekvencia diagram felhasználói fiók létrehozásáról_


- ##### Bejelentkezés

A bejelentkezés folyamata a 7. ábrán látható. A felhasználó vagy admin a felhasználónevét és jelszavát elküldi, a felhasználói adatkezelő pedig validálja ezeket a bejelentkezési adatokat. Amennyiben az adatok helyesek, egy autentikációs tokent kér az AA komponenstől. Az AA komponens legenerálja ezt a tokent és visszaküldi, ezzel sikeresen megtörtént a bejelentkezés is. Amennyiben nem valid adatok lettek beküldve, “Sikertelen bejelentkezés” hibával jelez. Háttérben a naplózás folyamatosan aktív.

![*7.ábra - Szekvencia diagram a bejelentkezésről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra7.PNG)
_7.ábra - Szekvencia diagram a bejelentkezésről_



- ##### Felhasználói fiók törlése

A felhasználói fiók törlése a 8.ábrán látható. A felhasználótól vagy admintól érkezik egy felhasználói fiók törlésére vonatkozó kérés, a felhasználói azonosítót és az autentikációs tokent megadva. Elsőként a token validálása történik meg az AA komponens segítségével, amennyiben ez érvényes és a szerepkörök is ellenőrizve lettek, visszaküld egy választ. A felhasználói adatkezelő admin esetében elvégzi a fiók törlését, felhasználónál még ellenőrzi, hogy a saját fiókját szándékozik kitörölni. Amennyiben igen, kitörli a fiókot, egyébként meg “Sikertelen kérés” hibával tér vissza.
Ha a token validálása nem volt sikeres, szintén “Sikertelen kérés” hibával tér vissza. Háttérben a naplózás folyamatosan aktív.

![*8.ábra - Szekvencia diagram felhasználói fiók törléséről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra8.PNG)
_8.ábra - Szekvencia diagram felhasználói fiók törléséről_



- ##### Felhasználói adat módosítás

A felhasználói adat módosítás a 9. ábrán látható. A felhasználó vagy admin felől érkezik egy adatmódosítási kérés, a felhasználói azonosítót és az autentikációs tokent megadva, illetve, hogy melyik adatot szeretné módosítani. 
Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket. Admin esetében sikeresen a felhasználói adatkezelő elvégzi a módosításokat, felhasználónál még ellenőrzi, hogy a saját fiókjában szeretne módosítani. Amennyiben igen, sikeresen módosítja az adatokat, egyébként meg “Sikertelen kérés” hibával tér vissza.
Ha a token validálása nem volt sikeres, szintén “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*9.ábra - Szekvencia diagram felhasználói adat módosításáról*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra9.PNG)
_9.ábra - Szekvencia diagram felhasználói adat módosításáról_



- ##### Felhasználói adat lekérdezése

A felhasználói adat lekérdezése a 10. ábrán látható. A felhasználó felől érkezik egy adatlekérdezési kérés, a felhasználói azonosítót és az autentikációs tokent megadva.
Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket. A felhasználói adatkezelő ellenőrzi, hogy a felhasználó létezik-e. Amennyiben igen, sikeresen lekéri az adatokat, egyébként meg “Felhasználó nem létezik” hibával tér vissza.
Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*10.ábra - Szekvencia diagram felhasználói adat lekérdezésről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra10.PNG)
_10.ábra - Szekvencia diagram felhasználói adat lekérdezésről_



- ##### CAFF feltöltés - név kötelező

CAFF fájl feltöltése a 11. ábrán látható. A felhasználótól érkező kérésben a fájl és az autentikációs token találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ezután a CAFF parser feldolgozza a fájlt. Ha ez a művelet is sikeres volt, akkor a CAFF és hozzászólás adatkezelő még ellenőrzi, hogy lett-e név megadva a fájlhoz. Ha igen, sikeres a feltöltés, egyébként meg “CAFF parse hiba”-val térünk vissza. 
Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*11.ábra - Szekvencia diagram CAFF fájl feltöltéséről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra11.PNG)
_11.ábra - Szekvencia diagram CAFF fájl feltöltéséről_



- ##### CAFF letöltés

CAFF fájl letöltése a 12. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója és az autentikációs token találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő lekéri és visszaadja a CAFF fájlt. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*12.ábra - Szekvencia diagram CAFF fájl letöltéséről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra12.PNG)
_12.ábra - Szekvencia diagram CAFF fájl letöltéséről_



- ##### CAFF törlés

CAFF fájl törlése a 13. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója és az autentikációs token találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő törli a CAFF fájlt és “Sikeres kérés” válasszal tér vissza. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*13.ábra - Szekvencia diagram CAFF fájl törléséről*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra13.PNG)
_13.ábra - Szekvencia diagram CAFF fájl törléséről_



- ##### CAFF keresés név szerint

CAFF fájl keresése a 14. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója és az autentikációs token találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő megkeresi név alapján a CAFF fájlt és visszaadja a keresési találatot. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*14.ábra - Szekvencia diagram CAFF fájl keresése*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra14.PNG)
_14.ábra - Szekvencia diagram CAFF fájl keresése_



- ##### CAFF és hozzászólás megjelenítés

CAFF fájl és hozzászólások megjelenítése a 15. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója és az autentikációs token találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő lekéri a CAFF fájlt, majd a hozzászólásokat is és visszaadja ezeket. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*15.ábra - Szekvencia diagram CAFF és hozzászólások megjelenítésére*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra15.PNG)
_15.ábra - Szekvencia diagram CAFF és hozzászólások megjelenítésére*_



- ##### CAFF megjegyzés írás

CAFF fájlhoz hozzászólás írása a 16. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója, az autentikációs token és a hozzászólás tartalma találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő menti a hozzászólást az adott CAFF fájl-hoz, majd “Sikeres kérés” üzenettel tér vissza. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. 
Háttérben a naplózás folyamatosan aktív.

![*16.ábra - Szekvencia diagram CAFF fájl megjegyzés írásához*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra16.PNG)
_16.ábra - Szekvencia diagram CAFF fájl megjegyzés írásához_



- ##### CAFF megjegyzés törlés

CAFF megjegyzés törlés a 17. ábrán látható. A felhasználótól érkező kérésben a fájl azonosítója, az autentikációs token és a hozzászólás azonosítója találhatóak. Elsőként a token validálása történik, amennyiben az megfelelő, az AA komponens ellenőrzi még a szerepköröket és visszaküldi a választ a CAFF és hozzászólás adatkezelőnek. Ha ez a művelet sikeres volt, akkor a CAFF és hozzászólás adatkezelő törli a hozzászólást az adott CAFF fájl-ról, majd “Sikeres kérés” üzenettel tér vissza. Ha a token validálása nem volt sikeres, “Sikertelen kérés” hibával tér vissza. Háttérben a naplózás folyamatosan aktív.

![*17.ábra - Szekvencia diagram CAFF megjegyzés törlésére*](https://raw.githubusercontent.com/TeamTrustIt/szgbizt/main/images/abra17.PNG)
_17.ábra - Szekvencia diagram CAFF megjegyzés törlésére_



## **Teszttervek**

### **C++ Komponens**

A CAFF Parser biztonsági teszteléséhez két eszközt fogunk főképpen használni, melyek a Valgrind, valamint az AFL fuzzer. A Valgrind, egy memória analizáló eszköz, melynek a célja, hogy kiszűrjük a lehetséges memóriaszivárgásokat. Ezek mellett az AFL fuzzer segítségével azt fogjuk vizsgálni, hogy hogyan viselkedik az alkalmazásunk esetlegesen nem várt bemenetekre. A cél az, hogy a helyes CAFF fájlok esetén azok megjelenítésre kerüljenek, azonban a helytelenek esetén csak térjenek vissza egy hibával, de az alkalmazás ugyanúgy fusson tovább.

### **Backend**

- #### **Funkcionális tesztelés:**

Az alkalmazás funkcionális tesztelését elsősorban JUnit tesztekkel kívánjuk lefedni. Ezt követően az backend teljes / funkciónkénti elkészülését követően manuális teszteléssel, a teszteseteket dokumentálva. A projekt és a csapat haladását figyelembe véve, amennyiben időben és erőforrásban belefér, end to end tesztelés is megvalósításra kerülhet.

- #### **Biztonsági tesztelés:**

A Backend teszteléséhez a Spotbugs eszközt fogjuk igénybe venni. Ez egy statikus kódelemző szoftver, melynek a segítségével a kód analizálásán keresztül megtudhatjuk azt, hogy vannak-e bugok a kódunkban, legyen szó akár injection sérülékenységekről, adatbázis sérülékenységekről vagy egyéb biztonsági problémákról.



### **Frontend**

Mivel webes alkalmazásról van szó, ezért a funkcióit UI tesztekkel fogjuk ellenőrizni. Statikus kód analízist a SonarQube segítségével végzünk.



### **Alkalmazás**

Az alkalmazás elkészülésekor penetrációs tesztelést is fogunk végezni a Burp Suite program segítségével, annak érdekében, hogy az eddig elkerült hibákat esetlegesen felfedezzük.

Ilyenek lehetnek például: Injection, Autentikációs problémák, Access Control problémák, XSS

## **Coding standards**

Mivel a statikus kódanalízis során a SonarQube-ot használjuk, így az ott definiált alap standardokat használjuk a fejlesztés alatt. A különböző nyelvekhez tartozó standardokról a következő oldalakon található részletes leírás:
- Java: https://rules.sonarsource.com/java
- Typescript: https://rules.sonarsource.com/typescript
- C++: https://rules.sonarsource.com/cpp

