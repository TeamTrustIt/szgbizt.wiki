## A rendszer felépítése és felhasznált technológiák

A projektünk egy webes alkalmazás, a felhasználók a böngészőt használva érhetik el a klienst, amely Angular (Typescript) frontend keretrendszerrel került megvalósításra. A kliens a backend által kínált Rest API interfészen kommunikál a szerverrel. A kliens kéréseit a backend feldolgozza és visszaad JSON formájú üzeneteket, melyeket a kliens megjelenít a felhasználóknak. A szerver a felhasználók adatait és a CAFF fájlhoz tartozó metaadatokat tárolja. A backend Java Spring technológiával készült, a CAFF fájlfeldolgozás pedig C++ nyelven történik.

## Fontosabb funkciók - kinézet

#### Funkcionális követelmények:

- Felhasználóknak kell tudni regisztrálni és belépni
- Felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
- Felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
- Felhasználó tudja a saját felhasználói adatait módosítani
- Felhasználó tudja a fiókját törölni
- A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat törölni (CAFF fájlokat, megjegyzéseket)
- Az adminisztrátor be tud lépni
- Az adminisztrátor törölhet felhasználót

### Megvalósítás

##### Regisztráció 

A felhasználó egy egyedi felhasználónévvel, email címmel és jelszó megadásával regisztrálhat. Minden mező kitöltése kötelező, különben az oldal üzenetet dob fel. Felhasználó név legalább 4 karakter hosszúságú kell legyen, és tartalmazhat számot, illetve betűket. A jelszó policy pedig a 8 karakter hosszúság, és csak betűt tartalmazhat.
Figyelmeztető üzenetet kapunk akkor is, ha a 2 jelszó nem egyezik, ha nem valid email címet adunk meg, vagy ha olyan felhasználó névvel regisztrálnánk, ami már létezik. 
Ha minden mező rendben van, akkor a regisztráció sikeres, átnavigál minket az oldal a bejelentkeztető felületre.

![image](https://user-images.githubusercontent.com/61664782/205315197-9cc7180e-3600-417e-bb8d-d1b2c28641df.png)


##### Bejelentkezés:

A felhasználó a korábban regisztrált felhasználónévvel és jelszóval tud belépni. Szintén minden mező kitöltése kötelező, különben az oldal üzenetet dob fel. Ha nem megfelelő adatokat adunk meg, az oldal figyelmeztet minket, és nem enged belépni. Sikeres bejelentkezés után a kezdőoldalra navigál minket az alkalmazás.

![image](https://user-images.githubusercontent.com/61664782/205315067-2a0b2cea-8e44-4b06-abb6-62965bdeaaed.png)



##### Kezdőképernyő:

Itt található az összes felhasználók által feltöltött CAFF objektum. Lehetőség van keresni a CAFF-ok között, illetve rákattintva adott CAFF-ra, átnavigál az oldal a részletes nézetére.

![image](https://user-images.githubusercontent.com/61664782/205374059-3b86397e-0af3-4a61-beeb-bb1740ac3904.png)




##### Részletes nézet:

Itt található az adott CAFF minden adata, vagyis hogy ki töltötte fel, mikor, milyen leírást adott hozzá és hogy mennyibe kerül. A kép mellett komment hozzáadására is lehetőség van. A felhasználó a saját kommentjét törölni is tudja bármelyik CAFF-nál. 
Admin jogosultságú felhasználó bárki CAFF-ját és hozzászólását is tudja törölni ezen a nézeten.
Itt van lehetőség a CAFF-ot megvenni is, a vásárlás gombra rákattintva az oldal megkérdezi, hogy biztos le akarjuk-e tölteni, ha igen, akkor feldobja, hogy melyik mappába szeretnénk az eszközünkre elmenteni.

![image](https://user-images.githubusercontent.com/61664782/205373193-31dfc2c5-ad61-4390-8916-a41abda75f12.png)



##### Felhasználói fiók:

A felhasználó át tud navigálni a saját fiókjának beállításaihoz, ahol tudja módosítani a felhasználó nevét (amennyiben továbbra is egy még nem regisztrált nevet ad meg, különben az oldal jelez), email címét és jelszavát. 
A jelszó módosításához meg kell adni a jelenlegi jelszavunkat, ezáltal az oldal biztosítja, hogy más ne tudja módosítani azt. 
Lehetőség van törölni is az egész felhasználói fiókot, ilyenkor a weboldal rákérdez, hogy biztos szeretnénk-e megtenni.
Ezen az oldalon látható még a felhasználó által feltöltött CAFF-ok, itt van lehetősége törölnie ezeket, illetve újat feltölteni. Törléskor az oldal rákérdez, hogy valóban törölni szeretné-e.

![image](https://user-images.githubusercontent.com/61664782/205315659-286d7b9c-cf28-4bc8-94b9-15946669d516.png)



##### CAFF feltöltés:

A felhasználó a saját gépéről ki tud választani egy CAFF fájlt, amit fel szeretne tölteni, továbbá meg kell adnia kötelezően egy nevet és egy leírást is hozzá. 

![image](https://user-images.githubusercontent.com/61664782/205454391-fcdab13e-f4e6-4966-a5f8-1ba0adcf4b44.png)



##### Felhasználók törlése:

Admin jogosultságú felhasználónak lehetősége van bármelyik felhasználót törölnie, ehhez egy külön oldalt biztosítunk, ahol az összes regisztrált felhasználó megjelenik egy listában. Mindegyik mellett megjelenik egy törlés gomb, amire rákattintva, törlődik az adott felhasználó.

![image](https://user-images.githubusercontent.com/61664782/205373051-18fd1049-fa84-4be8-81a8-9e16d2a9d379.png)



##### Üzenetek az oldaltól:

![image](https://user-images.githubusercontent.com/61664782/205373345-07bc29cd-dec8-4bf6-963d-61dd02e396f2.png)

![image](https://user-images.githubusercontent.com/61664782/205373417-1adb4a3f-c75a-488f-84a3-d944f529e8ec.png)

![image](https://user-images.githubusercontent.com/61664782/205491419-e8025723-8581-48df-8303-3a31019675ce.png)

![image](https://user-images.githubusercontent.com/61664782/205491436-f574707c-9c84-4ef3-905c-14c42dd12c1e.png)

![image](https://user-images.githubusercontent.com/61664782/205373712-c78d7988-7fb4-43ef-a8d1-f9cd2fbedc2c.png)

![image](https://user-images.githubusercontent.com/61664782/205373625-297a88e0-3c16-4bc6-b80f-946169f60c86.png)

![image](https://user-images.githubusercontent.com/61664782/205373282-51561267-c75b-4102-9457-b9d0ba49c861.png)

![image](https://user-images.githubusercontent.com/61664782/205373534-c4b576b0-bf90-4553-aa5d-ba990ceeeb13.png)

![image](https://user-images.githubusercontent.com/61664782/205373729-057bafdf-cf25-4c0c-b629-31feed6bd4f7.png)

![image](https://user-images.githubusercontent.com/61664782/205376650-e8e435be-1bca-4924-9944-9e0bfccaa1cd.png)

![image](https://user-images.githubusercontent.com/61664782/205376740-3d83eddd-01d3-4261-ac14-f206d23be500.png)





## Szerver

#### Szerver felépítése:

A backendünk Java Spring Boot technológiával készült. Az adatok perzisztens tárolásához PostgreSql-t használunk. Két adatbázist hoztunk létre, az egyik a security, a másik a shop. A security felelős az alkalmazás biztonsággal kapcsolatos, míg a shop a vásárlási folyamatokhoz szükséges adatok tárolásaiért.
Külön kontroller osztályok állnak rendelkezésre csak az admin, user, illetve mind a két típus számára használható funckiók elérésére (felhasználók, admin feladatok, illetve CAFF fájlok és kommentek kezelésére is). A kliens-szerver közti adatátvitelhez DTO osztályokat vezettünk be. A hatékonyabb működés érdekében specifikáltuk azok tartalmát, hogy elkerüljök a szükségtelen adatok utaztatását a hálózaton. 

##### Végpontok:

Base route: /api/v1/secu-shop  

- Security:
  -  POST		 /login    		
  -  POST		 /registration
  -  POST         /logout


- User:
  - GET  		  /users/{userId}  		
  - DELETE  	/users/{userId}	
  - DELETE      /comments/{commentId}
  - DELETE     /caff-data/{caffDataId}	


- Secu-shop (felhasználók számára elérhető végpontok, akár user / admin szerepkör):
  - GET            /caff-data 
  - GET  	  	/caff-data /{caffDataId}  			
  - GET  		  /caff-data/{caffDataId}/caff
  - POST		  /caff-data			
  - DELETE	  /caff-data/{caffDataId}		
  - GET            /images/{filename}
  - POST 		/caff-data/{caffDataId}/comments		
  - PATCH      /users/{userId}/password
  - PATCH      /users/{userId}/profile	


- Admin:
  - GET			/admin/users	
  - GET			/admin/users/{userId}		
  - DELETE     /admin/users/{userId}   		
  - DELETE	 /admin/caff-data/{caffDataId}		
  - DELETE	 /admin/comments/{commentId}	
 

##### Swagger:

A szerverről egy Swagger HTML oldal is készült, ami tartalmazza a végpontokat és adatmodelleket is a könnyebb átláthatóság kedvéért. Ezen a linken érthető el a teljes nézet, amennyiben alkalmazásunk fut a háttérben: http://localhost:8080/swagger-ui/index.html#/

![image](https://user-images.githubusercontent.com/61664782/205374734-771a8436-d09b-4422-81cc-cbe0f7c1a20b.png)


##### Entitások a backenden:

![image](https://user-images.githubusercontent.com/61664782/205488070-da249123-f6f5-4334-a9e5-6ab64a21aede.png)


##### DTO-k:
![image](https://user-images.githubusercontent.com/61664782/205488075-7bc7d68a-272d-4780-a026-91dd89ead70a.png)



##### Requests:

![image](https://user-images.githubusercontent.com/61664782/205488091-e822e8c2-28a2-48a8-b26a-090ebead0a68.png)



##### Adatbázis sémák:

###### Shop
![image](https://user-images.githubusercontent.com/61664782/205449611-69fccb95-e60f-4d56-8848-91c0e06ae1ff.png)

###### Security
![image](https://user-images.githubusercontent.com/61664782/205449619-ef04f3ba-d273-4254-8289-a9567b94dbfc.png)


#### Szerver biztonsága:

A szerver a CIA és az AAA biztonsági követelményeinek megfelel:

- Bizalmasság:

  - A jelszó tárolása titkosítva történik, tehát még admin jogosultságú felhasználó sem férhet hozzá annak tartalmához.

- Integritás: 

  Belépéskor a szerver visszaad egy JWT tokent, ami felhasználóhoz kötött és tartalmazza, hogy admin jogosultságú a felhasználó vagy sem, tehát a következő biztonsági funkcionalitásokat szolgálja ki: 

  - A felhasználók csak saját adataikat módosíthatják belépés után
  - Felhasználók csak a saját fiókjukat törölhetik belépés után
  - Az adminisztrátorok minden felhasználó hozzászólását, törölhetik
  - Az adminisztrátorok minden felhasználó CAFF fájlját törölhetik
  - Az adminisztrátorok törölhetnek felhasználókat
  - Csak CAFF típusú fájlt lehet feltölteni

- Elérhetőség:

  - Felhasználók a szerver indítása után internet kapcsolattal el tudják érni az oldalt, ezáltal CAFF fájlt feltölteni/letölteni is tud, keresni ezek között, illetve hozzászólást írni, adataikat módosítani
  - Adminisztrátorok tudnak az oldalon módosításokat végezni

- Autentikáció:

  - A felhasználók csak bejelentkezés után használhatják a webshopot
  - Felhasználói fiókot minden felhasználó magának tud létrehozni

- Authorizáció:

  - A felhasználó törlése szerepkörhöz között - csak saját magát tudja törölni a felhasználó, illetve adminisztrátor bárkit
  - Más felhasználók CAFF fájljainak és megjegyzéseinek törlése admin szerepkörhöz kötött

- Auditálás: 

  - Felhasználók tevékenységei napló fájlba vannak elmentve
  - Adminisztrátorok tevékenységei napló fájlba vannak elmentve

#### Támadó modell elleni védekezés

Az architektúra dokumentációjában említett abuse case-k ellen -   vagyis, hogy a támadó a egy másik felhasználó nevében próbál meg műveleteket végrehajtani - jelszó alapú authentikációt vezettünk be, azaz minden felhasználó csak a saját adataihoz fér hozzá, csak azokat tudja módosítani, törölni. 
Ezenkívül két féle szerepkör lett bevezetve, sima felhasználó és admin jogosultságú, ezt minden felhasználó bejelentkezésekor figyeljük és mindenki csak a saját felelősségi köréhez tartozó tevékenységeket végezheti el. 
Mivel az adminisztrátorok tevékenységeit  nem korlátozzák a biztonsági követelmények, ezért minden esetben napló fájlba mentjük el, hogy milyen műveleteket hajtottak végre, így visszakövethetőek lesznek.
Az adatokat illetéktelenek hozzáférése ellen védenünk kell, ezért a jelszavakat biztonságosan tároljuk és jelszó policy-t vezettünk be: kis és nagybetűket is tartalmazó, legalább 8 karakter hosszúaknak kell lenniük, valamint további megkötések kerültek meghatározásra egyéb bementi paraméterek esetén.

##### Fontosabb biztonsági mechanizmusok:

Összegezve tehát a támadások elleni védelem érdekében ezekkel a biztonsági mechanizmusokkal láttuk el a webshopot:

- Autentikáció, hitelesítés jelszóval
- Autorizáció, elkülönülő jogosultsági szerepkörök
- Egyedi felhasználónév - jelszó párossal lehet csak regisztrálni
- Kötelező mezők kitöltésénél az oldal jelez, ha nem történt meg a kitöltés
- Inputok validálása
- A belépéskor visszakapott JWT token-nek lejárati ideje van, ennek lejárta után az oldal kijelentkezteti a felhasználót
- Naplózás
- Személyes adatok titkosítása, jelszó policy
- Frontend route-okat az AdminGuard és AuthGuard védi
- Authentikációs token-t Bearer header-ben utaztatjuk


## Tesztelés

#### Funkcionális tesztek - JUnit tesztek

Az alkalmazás backend funkcionalitásait Junit tesztekkel igyekeztünk lehetőségek szerint minél inkább lefedni. A tesztesetek írása során törekedtünk a minél nagyobb kódlefedettség, a szélsőséges esetek elérésére is, így megközelítőleg 100 db teszteset készült el.

#### Manuális tesztelés

A backend által szolgált végpontok mindegyike Postman hívások segítségével végig lett tesztelve.   
A backend és frontend elkészülése, majd azok összekapcsolása után sor került az alkalmazás felhasználói tesztelésére, mely során az elkészült komponensek egészét felületen keresztül használtuk. Itt igyekeztünk a felhasználó szemszögével megközelíteni az egyes folyamatokat és azok levezetését. Az esetlegesen kieső hibákat pedig ennek megfelelően egyeztettük, javítottuk.

### Biztonsági tesztelés

A teljes rendszer biztonsági teszteléséhez két eszközt használtunk, melyek a Spotbugs és a Burp Suite voltak.

### Spotbugs

A Spotbugs egy statikus kódelemző szoftver Java környezethez. Ennek az eszköznek a segítségével a backend tesztelését végeztük.

**Előkészületek**

Az eszköz használatához szükség volt a backend buildelésére, annak érdekében, hogy az állomány elemezhető lehessen a szoftver segítségével. A kiadott virtuális gépen futattuk a tesztet és kapcsoltuk hozzá a forráskódot, hogy az eszköz összekösse a hibákat a hibás sorokkal.

**Eredmények**

Egyetlen olyan hibát kaptunk, amivel foglalkozni kellett, ezt az alábbi képen látható:

<img width="1272" alt="Képernyőfotó 2022-12-04 - 18 32 11" src="https://user-images.githubusercontent.com/61835324/205506186-c1b25863-f86d-4cc8-b81b-a59a9eb548e2.png">

A hiba javításra került, ezek után az eszköz nem jelzett több magas veszélyességű problémát.

### Burp Suite

A Burp Suite segítségével webalkalmazások biztonsági tesztelését tudjuk végezni.

**Előkészületek**

A teszteléshez szükség volt a backend és frontend elindítására, valamint a szoftver letöltésére és megfelelő feltelepítésére és felkonfigurálására. Megfigyelt URL tartományoknak a `http://localhost:4200`, valamint a `http:localhost:8080` lett beállítva annak érdekében, hogy a szerver, valamint a kliens oldalról érkező üzeneteket is tudjuk monitorozni/megváltoztatni.

**Eredmények**

A tesztelés során elsősorban az SQL Injection és XSS sérülékenységek kerültek előtérbe, azonban egyiket sem sikerült sikeresen végrehajtani, így az alkalmazás biztonságosnak bizonyult ezeken a területeken. Minden bemenet szűrve volt, valamint az adatok nem voltak módosíthatóak a HTTP üzenetekben sem, ezzel megkerülhetetlenné téve a kliens oldalon felállított bemenetre vonatkozó szabályokat.  

## Oldal elérése

### Frontend

Futtatni kell az `ng serve` parancsot a fejlesztői kiszolgálóhoz. Ezután a `http://localhost:4200/` címre navigálva megjelenik a webalkalmazás. A backend-del való kommunikációhoz az enviroment.ts fájlban szükséges lehet módosítani a backend elérési útvonalát.

### Backend

A backend futtatásához szükséges a **JDK 11**, illetve a **Gradle** projektépítő eszköz. Ezen felül ajánlott **Windows** operációs rendszeren futtatni. 

#### Parser

Az alkalmazás alapértelmezetten tartalmazza a parsert, de a futtatásához szükség van a következőre: **GNU C++ Compiler** *(G++)*.

*Comment: Ha esetleg nem futna, próbáljuk meg újratelepíteni a parsert az adott makefile-ból. Ez abban az esetben fordulhat elő, ha a jelenleg használt parse fájl más processzor típus által lett lebuildelve, mint ami jelenleg használatos.*

#### Adatbázis

1. Hozzon létre két adatbázist **security**, **shop** néven. A **security** felelős az alkalmazás biztonsággal kapcsolatos folyamatok adatainak, míg a **shop** a vásárlási folyamatok adatainak tárolásáért.
2. Módosítsa az adatbázis kapcsolat létrehozásához szükséges beállításokat az **application.properties** fájlban, ha szükséges.
3. Futtassa a **create_table.sql** fájl tartalmát az egyes adatbázisokhoz az alkalmazás futtatásához szükséges táblák létrehozásához.