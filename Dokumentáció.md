# Dokumentáció

## Bevezetés

Az alkalmazás készítése három jól elválasztható részre bomlott. A webalkalmazás backend része Java nyelven íródott, Spring Boot keretrendszer használatával, az adatokat az ehhez kapcsolódó MySQL adatbázisban tároljuk. A backend részét képezi a CAFF fájlokat először `.ppm`, majd `.gif` kiterjesztésű fájlokká alakító natív parser, mely C++ nyelven készült, a programból készült `.exe` fájlt hívja a Java kód. A felhasználói felületet biztosító frontend rész React használatával készült, TypeScript nyelven. Az alkalmazás böngészőből fut.

## Szerver

Ahogy a bevezetőben elhangzott, a backend Java nyelven készült, Spring használatával. A kód az ennek megfelelő konvenciókat követve szervezett, nagy hangsúlyt fektetve a megszokott projektstruktúra megtartására és a clean code alapelvek betartására. A publikus függvényekhez Javadoc készült a könnyebb érthetőség érdekében, a végpontokat pedig a megfelelő OpenAPI annotációkkal láttuk el.

Az alkalmazás szerver része a felhasználói felület nélkül is kipróbálható, a gyökérmappában található [`caffbrowser.postman_collection.json`](https://github.com/kulcsii/CAFFparser/blob/main/caffbrowser.postman_collection.json) fájlt importálhatjuk Postmanbe, melyben minden beállítás alapértelmezetten rendelkezésünkre áll. Az alkalmazás indítását és a `login` végpont meghívását követően minden funkciót kipróbálhatunk, a bejelentkezett felhasználónk ugyanis adminisztrátori jogosultságokkal bír.

### API dokumentáció

A végpontok dokumentációja kétféleképpen készült el. A fejlesztés során aktívan használtuk az OpenAPI-t, így az ehhez tartozó Swagger UI kézenfekvő megoldás a végpontfunkciók ellenőrzésére. A Swagger felület az alkalmazás indítását követően az [`/api/public/swagger.html`](http://localhost:8080/api/public/swagger.html) címen érhető el, de indítás nélkül is látható a projekt [`swagger.pdf`](https://github.com/kulcsii/CAFFparser/blob/main/images/swagger.pdf) fájljában.

A másik, részletesebb, példákkal illusztrált dokumentáció elérhető a [nyilvános Postman dokumentációban](https://documenter.getpostman.com/view/12230104/UVJhDaAC), de PDF formában megtalálható a projekt könyvtárában is, a gyökérmappában [`api-documentation.pdf`](https://github.com/kulcsii/CAFFparser/blob/main/api-documentation.pdf) néven. A fájl letöltést követően kereshető és másolható, így a parancssori példákat is kipróbálhatjuk.

### Adatbázis-struktúra

Az adatok tárolására MySQL adatbázist használtunk, az adatok struktúráját az alfejezet végén látható ábra mutatja.

A felhasználókezelést a `USER` és `ROLE` táblák valósítják meg. Neve utal rá, hogy a felhasználókat a `USER` táblában tároljuk, mindenkihez tartozik az azonosító mellett egy kötelező, egyedi felhasználónév, egy a táblában hashelve tárolt jelszó, illetve opcionális név és e-mail cím. A felhasználó jogosultságait külön táblában tároljuk, nyitva tartva a kaput egy esetleges későbbi, ezt érintő funkció könnyű implementálásához (például ha szeretnénk tárolni azt is, mikor, vagy ki adta a jogosultságot).

A `ROLE` táblában egyelőre az azonosító mellett csak a felhasználó azonosítója szerepel, illetve a hozzákapcsolt jogosultság enum neve. Alkalmazásunkban egyelőre csak adminisztrátori és moderátori jogosultságot adhatunk, de ezek közül is csak előbbit használtuk. Kényelmes megoldás további jogosultságok hozzáadására, de új funkciók is segítségül hívhatják a struktúrát, ilyen lehet például az, ha valakit lenémítunk - ezt is tárolhatjuk jogosultságként.

A képek böngészéséhez és hozzászóláshoz kapcsolódó két tábla az `IMAGE` és a `COMMENT`. Előbbiben tároljuk a feltöltött CAFF fájlok eléréséhez szükséges információt, ugyanis az `IMAGE_UUID` mezőben tárolt azonosítóval megtalálhatjuk a fájlrendszerben a keresett fájlt. Emellett tároljuk a képet feltöltő felhasználó azonosítóját, és a fájlban található metaadatokat is, amit egy CAFF fájl feltöltésekor töltünk ki, mivel ezen adatokat az oldalon meg kell jelenítenünk.

Az előbb leírt táblához szorosan kapcsolódik a `COMMENT` tábla, ebben tároljuk a képekhez fűzött hozzászólásokat. A hozzászóló felhasználó és a véleményezett kép mellett mindössze a hozzászólás tartalmát tároljuk, de ezt könnyedén kiegészíthetjük új mezőkkel, mint például a hozzászólás ideje, vagy válaszfunkció implementálása.

![DB UML Diagram](https://github.com/kulcsii/CAFFparser/blob/main/images/db.uml.svg)

### Autentikáció

Kiemelendő az alkalmazás felhasználókezelése. A bejelentkezés felhasználónévvel és jelszóval történik, a sikeres bejelentkezés megerősítéséhez pedig a ma használt legelterjedtebb és legmodernebb technológiát, a JWT token alapú azonosítást használtuk, kiegészítve a rendkívül hasznos biztonsági funkcióval, az access token melletti refresh tokennel.

Az autentikáció során a felhasználó azonosítására Bearer tokent használunk, azaz a request Authorization headerjében küldjük az azonosítást szolgáló tokent. Az access token élettartama szándékosan lehet rövid, hiszen a refresh tokennel kiegészülve hosszabban is bejelentkezve maradhatunk, úgy, hogy az adataink biztonságban vannak. Az access tokenben egyelőre csak a felhasználó nicknevét és jogosultságait tároljuk, ám ez tetszés szerint bővíthető.

A lehető legjobb biztonság érdekében a Spring Securityt használtuk, ezt írtuk át úgy, hogy a saját adatbázisunkat használja. Az ehhez kapcsolódó osztályok a projekt `security` mappájában vannak, illetve a `SecurityConfig` osztályban.

### Autorizáció

Az alkalmazás teljesíti azt az elvárást, miszerint bizonyos felhasználók adminisztrátori jogkörrel kell rendelkezzenek. Minden általános jogkörű felhasználó csak a saját adatait módosíthatja, a saját nevében tölthet fel képet vagy szólhat hozzá a képekhez, illetve törölheti ezeket, ám az adminisztrátor képes arra, hogy bárki más adatait módosítsa, képeit vagy hozzászólásait törölje, sőt, a hozzászólásokba még bele is szerkeszthet. További előnye az adminisztrátoroknak, hogy rájuk nem vonatkozik a képenkénti maximum 1 hozzászólás.

További funkció lehet, hogy az adminisztrátor képes más felhasználók előléptetésére, akár adminisztrátorrá, akár moderátorrá. Újabb funkció lehet a moderátori rang jogkörének meghatározása, így lehetnének felhasználók, akik bár nem nyúlhatnak bele más felhasználók adataiba és feltöltéseibe, de törölhetnék a nem odaillő kommenteket. Ehhez kapcsolódhat egy tiltási lehetőség, amolyan 1. szint alatti szint, a tiltott felhasználók nézegethetik a galériát, de nem tölthetnek fel saját képet és nem szólhatnak hozzá egyik képhez sem.

Az alkalmazás készítése során a fent leírt részletek teljesítésekor kiemelt figyelemmel jártunk el, az üzleti logikában szerveroldalon is validálunk minden kérést, így nem történhet meg az, hogy felhasználói felületi validáció ellenére valamilyen rosszakaró kikerüli a frontendet.

### Megbízhatóság

A jelszavakat a korábban említett módon természetesen hashelve tároljuk az adatbázisban, így az üzemeltetők se látják azokat, és a jelszavak ellopása lehetetlen. Az adatfolyamot TLS segítségével titkosítottuk. Ezenfelül a szerver képes HTTPS biztosítására, self-signed certificationnel. Az autentikációhoz használt tokeneket a session storage-ban, illetve a local storage-ban tároljuk, nem cookie-ként.

### Kódminőség

A statikus kódelemzéshez SonarCloudot használtunk. Az első verzió kiadásakor 60 feletti code smellt talált a program, a duplikációval nem volt probléma. Ezt sikerült leszorítani mindössze egyetlen jelzésre (6 helyen), ám az alkalmazásunk struktúrája miatt ezt jobbnak láttuk benne hagyni. A bal oldali képen az első vizsgálat eredménye látszik, jobb oldalon pedig a beadott kód elemzése.

![SonarCloud vizsgálat](https://github.com/kulcsii/CAFFparser/blob/main/images/sonarcloud.png)

A jelzés szerint érdemes lett volna a NativeParserUtil osztályban található értékeket kivezetni konfiguráció fájlba, ám az osztály szándékosan nem alkalmazáskomponens, így képtelen a konfigurációból olvasni, továbbra is beégetett stringeket használtunk. Ami a biztonsággal kapcsolatos két jelzést illeti, az egyik a CSRF-fel kapcsolatos, mely a konfigurációban állítható, ám az if bracket ellenére is hibának jelezte a Sonar, a másik pedig a CORS beállításra egy hasonló, konfigurálható, kezelt eset. Mindkettőt elég biztonságosnak láttuk a kódban, így ezt is bennehagytuk.

### Integrációs tesztek

A működés tesztelésekor a követelményekkel összhangban az integrációs tesztekre helyeztük a hangsúlyt. A projekt átfogó tesztelése remekül vizsgálja a kód viselkedését is, illetve az azon eszközölt változások után keletkező új hibák is hamar előkerülnek. A GitHubon beállítottuk, hogy minden egyes mainre való push, vagy mainbe történő pull request esetén fussanak le a tesztek, és csak sikeresség esetén kerülhessen be a kód a működő programba. A helyes dokumentáció érdekében a teszteket annotációkkal láttuk el, a tesztelési konvenciókat pedig az olvashatóság érdekében betartottuk.

A tesztek az `src/java/test` mappában találhatók, a tesztekhez szükséges segédosztályok és konfigurációs osztályok az itt található `util` mappába kerültek. Az öt Controller minden metódusának helyes működését teszteltük, a hozzájuk tartozó gyakran előkerülő negatív ágakkal egyetemben. A sikeres tesztekhez kikapcsoltuk az autentikációhoz szükséges filtereket, illetve mockolni kellett az alkalmazás statikus osztályait, a ContextUtilt és a NativeParserUtilt.

Az összes teszt helyes lefutása megtekinthető az [`integration-tests.html`](https://github.com/kulcsii/CAFFparser/blob/main/images/integration-tests.html) fájlban.

A tesztlefedettséget JaCoCo programmal mértük, a SonarCloudba bekötve kényelmes megoldásnak bizonyult. Célunk az volt, hogy az összes Controller minden metódusát lefedjük, illetve a Service-ek azon metódusait, melyekhez nem fűződik adminisztrátori jog. Ezt maradéktalanul el is értük, mindössze a refresh token végpont és az adminisztrátori validációkat hagytuk ki.

![JaCoCo vizsgálat](https://github.com/kulcsii/CAFFparser/blob/main/images/jacoco.png)

## Natív parser

A natív parsert teljesítménymegfontolásokból C++ nyelven készítettük el, melynek során nagy hangsúlyt fektettünk a C++ coding standard-ek betartására, a változók elnevezésére és a program struktúrájának kialakítására. A `.h` fájlok tartalmazzák a függvény szignatúrákat és a különböző, adatokat tároló osztályokat (pl.: `ciff` és `caff` osztály, amelyben a technikai adatokat tároljuk), a `.cpp` fájlok pedig magát az implementációt. A program két bementet vár:
1. Egy útvonalat, amely megadja, hogy az input kép hol található.
2. Egy fájlnevet, amely megadja az input kép nevét (kizárólag a nevét várja, így a `3.caff` fájlnál elég `3`-at megadni argumentumként).

A változók típusát a leíró "szabvány"-nak megfelelően alakítottuk ki, ezáltal különböztethetünk meg 1, 2 és 8 bájtos típusokat is. Azért, hogy a különböző platformoknál ne legyenek eltérések, ezért az egyszerű `int` típus helyett `uint8`, `uint16` és `uint64` típusokat használtunk, így ezek méretét nem befolyásolja, hogy mondjuk 32 vagy 64 bites rendszeren futtatjuk. A program a teljes fájlt beolvassa egy bufferként, amit lépésről-lépésre dolgoz fel a parseolás során. A bemenetek bufferből való beolvasására egy `parse_int_byte` segédfüggvényt alkalmazunk. Ha a feldolgozandó fájl minden szempontból helyes, akkor az RGB pixel információkból `.ppm` kimeneti képeket generálunk, míg a metaadatokat egy `.json` fájlba sorosítjuk.

### Hibakezelés

A natív parser fejlesztése során ügyeltünk arra, hogy kezeljük a felmerülő hibákat. Ezek közül kiemelendő két eset:
- *A fájl nem található vagy nem megnyitható:* Ha a hivatkozott input/output fájlok megnyitása során bármilyen probléma történik, akkor egy hibaüzenettel ellátott exception segítségével tájékoztatjuk a felhasználót és a folyamat megszakad.
- *Invalid CAFF formátumú képet próbálnak feltölteni:* Nyilvánvalóan nem szeretnénk elfogadni olyan képeket, amik akár minimálisan is eltérnek a definiált "szabvány"-tól. Ez alatt gondolhatunk olyanra, hogy kimarad néhány kötelező header, vagy be tudjuk olvasni a létrehozó nevét, viszont a header, ami a hosszúságát tartalmazza nem egyezik stb. Az ilyen eseteknek kitüntetett figyelmet szenteltünk és megpróbáltuk a lehetséges problémákat minél nagyobb számban kezelni. Ha ilyen történik, akkor egy hibaüzenettel ellátott exception segítségével tájékoztatjuk a felhasználót és a folyamat megszakad. 

### Memóriakezelés

Mivel a parser C++ nyelven lett implementálva, így a memóriakezelésről is nekünk kell gondoskodnunk, azaz mi nekünk kell lefoglalni, valamit felszabadítani. A fejlesztés során ezeket a szempontokat is szem előtt tartottuk, így `delete` parancsok és desktruktorok segítségével felszabadítjuk a lefoglalt helyet használat után. Ennek ellenőrzése a Valgrind nevű dinamikus ellenőrzőt használtuk, amelyet a CLion segítségével futtattunk. Mivel a fejlesztés Windowson történt, így ahhoz, hogy ezt futtatni tudjuk, fel kellett vennünk egy WSL (Windows Subsystem for Linux) futtatót is.

### Használati útmutató

Amennyiben a natív parsert szeretnénk az elkészült weboldal nélkül kipróbálni, arra is lehetőségünk van. Ehhez készítettünk egy [használati útmutató](https://github.com/kulcsii/CAFFparser/tree/main/caff-browser-native-parser#readme)t, amely részletesen leírja annak használatát.

### Natív parser integrálása a Spring backendbe

A legnagyobb kihívást a parser beintegrálása okozta. Itt több megközelítéssel is próbálkozunk, többek között `Process`, `ProcessBuilder`, `JNI` (Java Native Interface), és `JNA` (Java Native Access) segítségével, viszont mindegyik működésre bírásánál akadtak problémák. A fő probléma az volt, hogy nem mindegyik csapattag gépén kaptunk hibaüzeneteket, aminek hiányába nem tudtuk debugolni, hogy mi lehet a probléma. Végül a `ProcessBuilder` segítségével oldottuk meg a feladatot, amely a generált `.exe` fájlt futtatva készíti el a kimeneti `.ppm` képeket. A `.ppm` fájlokból való `.gif` fájl generálást már Java kódból valósítottuk meg.

## Kliens

A kliens, azaz a frontend rész TypeScript nyelven íródott, React keretrendszert használva. A kód szervezésekor az ennek megfelelő konvenciókat követtük, a komponenseket a lehető legjobban elkülönítettük, a backendhez kapcsolódó service-eket külön könyvtárban helyeztük el.

### Felhasználói felület

A felhasználói felületről készült képernyőképek megtekinthetők az [`/images/ui`](https://github.com/kulcsii/CAFFparser/tree/main/images/ui) mappában.

Az oldal kinézetének megalkotásakor törekedtünk a modern, letisztult kinézetre, így a világos és sötét szín mellett egy sötétebb vörös árnyalatot használtunk. Betűtípusunk egyszerű, jól olvasható. A fejlécen baloldalon logó látható, jobb oldalon az elérhető oldalak, ez folyamatosan a kijelentkezés, illetve bejelentkezés esetén a saját profilunk, annak híján pedig a bejelentkező felület, vagy a regisztrációs oldal. A lábléc illeszkedik a fejléc stílusához, ebben megjelenik csapatunk neve, és egy alkalmazásinformációra mutató link, ez a GitHub odlalunkra mutat.

A felhasználó [bejelentkezés](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/1-login.png) híján a [regisztráció](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/8-register.png) és a belépés közül választhat. Bejelentkezést követően a [galéria](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/2-gallery.png) nézetre érkezünk, a bal felső sarokban található logóra kattintva mindig ide jutunk. A galériában egyszere 8 képet láthatunk táblázatos elrendezésben, a jobb alsó sarokban lapozhatunk az oldalak között. Képesek vagyunk készítőre és címre [szűrni](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/3-filter.png), minden karakter leütése után frissül az oldal. A galériában megjelenik a képek mellett 
a hozzászólások száma, a kép címe és a feltöltő neve. Egerünket a képekre húzva animációt láthatunk, illetve kattintás után új oldalra jutunk, ahol láthatjuk a [kép részletes adatait](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/4-details.png). Ezen a felületen hozzá is szólhatunk a képhez, [általános felhasználóként](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/9-nonadmin.png) maximum egyszer, adminként akárhányszor. Saját hozzászólásunkat [szerkeszteni és törölni](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/5-editing.png) is tudjuk, az adminisztrátor bárkiét képes módosítani. Lehetőségünk van a kép letöltésére is akár a részletek oldalról, akár a [galériából](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/11-download.png).

A galéria nézetből elnavigálhatunk a [saját profil](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/6-profile.png)unkra, itt látjuk a saját adatainkat. Az itt látható gombra kattintva egy [módosító oldalra](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/7-update.png) navigálunk, itt változtathatjuk meg a nevünket és az email címünket. A profil oldal alján található a [jelszó megváltoztatása](https://github.com/kulcsii/CAFFparser/blob/main/images/ui/10-password.png) doboz, itt értelemszerűen új jelszót írhatunk be magunknak.

### Service-ek és komponensek

A backendre bekötött OpenAPI segítségével a frontenden a service-ek többsége generált volt, illetve valamennyi modellt is a struktúrát leíró JSON-ből generáltunk, ezeket az [`src/services/openapi`](https://github.com/kulcsii/CAFFparser/tree/main/caff-browser-frontend/src/services/openapi) mappában találjuk meg.

Néhány service-t a különlegessége miatt saját kézzel kellett megírni, ilyen volt például a LoginService, vagy a TokenService. Utóbbi felelős a helyes autentikációért és autorizációért frontend oldalról, interceptort használva ellenőrizzük az access tokent, illetve annak lejárása esetén a refresh token segítségével megkísérelünk új access tokent kérni, ebből a folyamatból a felhasználó semmit nem vesz észre ennek az osztálynak köszönhetően.

A komponenseket az alkalmazás nézeteinek feleltettük meg, illetve a gyakran előforduló elemeket természetesen külön komponensbe szerveztük.