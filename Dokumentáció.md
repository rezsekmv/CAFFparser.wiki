# Dokumentáció

## Bevezetés

Az alkalmazás készítése három jól elválasztható részre bomlott. A webalkalmazás backend része Java nyelven íródott, Spring Boot keretrendszer használatával, az adatokat az ehhez kapcsolódó MySQL adatbázisban tároljuk. A backend részét képezi a CAFf fájlokat először .ppm, majd .gif kiterjesztésű fájlokká alakító natív parser, mely C++ nyelven készült, a programból készült .exe fájlt hívja a Java kód. A felhasználói felületet biztosító frontend rész React használatával készült, TypeScript nyelven. Az alkalmazás böngészőből fut.

## Szerver

Ahogy a bevezetőben elhangzott, a backend Java nyelven készült, Spring használatával. A kód az ennek megfelelő konvenciókat követve szervezett, nagy hangsúlyt fektetve a megszokott projektstruktúra megtartására és a clean code alapelvek betartására. A publikus függvényekhez Javadoc készült a könnyebb érthetőség érdekében, a végpontokat pedig a megfelelő OpenAPI annotációkkal láttuk el.

Az alkalmazás szerver része a felhasználói felület nélkül is kipróbálható, a gyökérmappában található [`caffbrowser.postman_collection.json`](https://github.com/kulcsii/CAFFparser/blob/main/caffbrowser.postman_collection.json) fájlt importálhatjuk Postmanbe, melyben minden beállítás alapértelmezetten rendelkezésünkre áll. Az alkalmazás indítását és a `login` végpont meghívását követően minden funkciót kipróbálhatunk, a bejelentkezett felhasználónk ugyanis adminisztrátori jogosultságokkal bír.

### API dokumentáció

A végpontok dokumentációja kétféleképpen készült el. A fejlesztés során aktívan használtuk az OpenAPI-t, így az ehhez tartozó Swagger UI kézenfekvő megoldás a végpontfunkciók ellenőrzésére. A Swagger felület az alkalmazás indítását követően az [`/api/public/swagger.html`](http://localhost:8080/api/public/swagger.html) címen érhető el.

A másik, részletesebb, példákkal illusztrált dokumentáció elérhető a [nyilvános Postman dokumentációban](https://documenter.getpostman.com/view/12230104/UVJhDaAC), de PDF formában megtalálható a projekt könyvtárában is, a gyökérmappában [`api-documentation.pdf`](https://github.com/kulcsii/CAFFparser/blob/main/api-documentation.pdf) néven. A fájl letöltést követően kereshető és másolható, így a parancssori példákat is kipróbálhatjuk.

### Adatbázis-struktúra

Az adatok tárolására MySQL adatbázist használtunk, az adatok struktúráját az alfejezet végén látható ábra mutatja.

A felhasználókezelést a `USER` és `ROLE` táblák valósítják meg. Neve utal rá, hogy a felhasználókat a `USER` táblában tároljuk, mindenkihez tartozik az azonosító mellett egy kötelező, egyedi felhasználónév, egy a táblában hashelve tárolt jelszó, illetve opcionális név és e-mail cím. A felhasználó jogosultságait külön táblában tároljuk, nyitva tartva a kaput egy esetleges későbbi, ezt érintő funkció könnyű implementálásához (például ha szeretnénk tárolni azt is, mikor, vagy ki adta a jogosultságot).

A `ROLE` táblában egyelőre az azonosító mellett csak a felhasználó azonosítója szerepel, illetve a hozzákapcsolt jogosultság enum neve. Alkalmazásunkban egyelőre csak adminisztrátori és moderátori jogosultságot adhatunk, de ezek közül is csak előbbit használtuk. Kényelmes megoldás további jogosultságok hozzáadására, de új funkciók is segítségül hívhatják a struktúrát, ilyen lehet például az, ha valakit lenémítunk - ezt is tárolhatjuk jogosultságként.

A képek böngészéhez és hozzászóláshoz kapcsolódó két tábla az `IMAGE` és a `COMMENT`. Előbbiben tároljuk a feltöltött CAFF fájlok eléréséhez szükséges információt, ugyanis az `IMAGE_UUID` mezőben tárolt azonosítóval megtalálhatjuk a fájlrendszerben a keresett fájlt. Emellett tároljuk a képet feltöltő felhasználó azonosítóját, és a fájlban található metaadatokat is, amit egy CAFF fájl feltöltésekor töltünk ki, mivel ezen adatokat az oldalon meg kell jelenítenünk.

Az előbb leírt táblához szorosan kapcsolódik a `COMMENT` tábla, ebben tároljuk a képekhez fűzött hozzászólásokat. A hozzászóló felhasználó és a véleményezett kép mellett mindössze a hozzászólás tartalmát tároljuk, de ezt könnyedén kiegészíthetjük új mezőkkel, mint például a hozzászólás ideje, vagy válaszfunkció implementálása.

![DB UML Diagram](https://github.com/kulcsii/CAFFparser/blob/main/images/db.uml.svg)

### Autentikáció

Kiemelendő az applikáció felhasználókezelése. Ehhez a mai használt legelterjedtebb és legmodernebb technológiát, a JWT token alapú azonosítást használtuk, kiegészítve a rendkívül hasznos biztonsági funkcióval, az access token melletti refresh tokennel.

Az autentikáció során a felhasználó Bearer tokent használunk, azaz a request Authorization headerjében küldjük az azonosítást szolgáló tokent. Az access token élettartama szándékosan lehet rövid, hiszen a refresh tokennel kiegészülve hosszabban is bejelentkezve maradhatunk, úgy, hogy az adataink biztonságban vannak. Az access tokenben egyelőre csak a felhasználó nicknevét és jogosultságait tároljuk, ám ez tetszés szerint bővíthető.

A lehető legjobb biztonság érdekében a Spring Securityt használtuk, ezt írtuk át úgy, hogy a saját adatbázisunkat használja. Az ehhez kapcsolódó osztályok a projekt `security` mappájában vannak, illetve a `SecurityConfig` osztályban.

## Natív parser

// TODO

## Kliens

// TODO