# Benchmark – Autómosó Check

## Cél

A benchmark azt vizsgálja, hogyan támogatják a digitális szolgáltatások az autómosók vagy más helyszínek keresését, az adatok áttekintését és a döntést segítő visszajelzések értelmezését.

## Vizsgált megoldások

| Szolgáltatás | Szerep | Vizsgálati alap |
|---|---|---|
| Google Maps | Általános helykereső és értékelő | Saját webes feladatvégrehajtás, képernyőképek |
| IMO Car Wash | Autómosó-hálózati telephelykereső | Saját webes feladatvégrehajtás, képernyőképek |
| Carwash Finder | Autómosó-specifikus kereső | App Store-leírás és közzétett képernyőkép |
| Budicheck | Közvetett UX-referencia | Hivatalos weboldalon bemutatott funkciók |
| Self Car Washes | Önkiszolgáló autómosó-kereső | Google Play-leírás |
| ISTOBAL Smartwash | Technológiai referencia | Hivatalos termék- és szolgáltatásleírás |

A Google Maps és az IMO esetében a vizsgálat asztali webes felületen történt. A Carwash Finder, a Budicheck, a Self Car Washes és az ISTOBAL elemzése a nyilvánosan elérhető leírásokra és bemutatóanyagokra épül; ezeknél nem áll rendelkezésre teljes, saját feladatvégrehajtás.

## Összehasonlítás

| Szempont | Google Maps | IMO Car Wash | Carwash Finder |
|---|---|---|---|
| Keresés | Szöveges, térképes | Település / irányítószám | Térkép és távolság szerinti lista |
| Helyadatok | Cím, fotók, általános adatok | Cím, nyitvatartás, szolgáltatások | Cím, felszereltség |
| Értékelés | Közösségi vélemények | A vizsgált weboldalon márkaszintű visszajelzések | Közösségi szavazatok |
| Autómosó-specifikus szűrés | Korlátozott | Korlátozott | A leírás nem részletezi |
| Ár és fizetés | Nem egységes adatmezők | Nem összehasonlítható formában | A leírás nem részletezi |
| Aktuális működés / várakozás | A vizsgált adatlap nem ad részletes gépállapotot | Nem látható egységes aktuális státusz | A leírás nem említ valós idejű adatot |
| Navigáció | Beépített | Térképes telephelyadatok | Külső navigáció |

## Google Maps

**Vizsgált feladat:** autómosó keresése Budapest XI. kerületében, a MOL kézi autómosó adatlapjának és értékeléseinek megnyitása.

**Megfigyelt folyamat:** a már betöltött találati listából a hely kiválasztása, az értékelések megnyitása, a rendezési lehetőség megnyitása, majd rendezés a legalacsonyabb értékelések szerint. **Rögzített interakció: 4 kattintás**, a betöltött találati listától számítva.

<p align="center"><img src="img/01-google-maps-01-talalati-lista.PNG" alt="Google Maps – találati lista és térkép" width="860"></p>
<p align="center"><img src="img/01-google-maps-02-adatlap.PNG" alt="Google Maps – autómosó-adatlap" width="860"></p>
<p align="center"><img src="img/01-google-maps-03-velemenyek.PNG" alt="Google Maps – értékelések" width="860"></p>
<p align="center"><img src="img/01-google-maps-04-negativ-velemenyek.PNG" alt="Google Maps – alacsony értékelésű vélemények" width="720"></p>

**Erősségek:** térkép és lista együtt, részletes helyadatlap, kereshető és rendezhető értékelések.

**Korlátok:** nincs egységes autómosó-felszereltségi adatstruktúra; a fizetési módok és programárak nem hasonlíthatók össze strukturáltan.

A vizsgált MOL kézi autómosó adatlapján két visszajelzés konkrét szolgáltatási problémát emelt ki:

> „A magasnyomású programnak akkora a víz nyomása, mint más mosók vizes programjának kb.”

> „A kézi kefe önmagában sem alkalmas arra, amire való lenne.”

**Átvehető minta:** térképes és listás keresés, fotókkal kiegészített adatlap, részletes vélemények.

## IMO Car Wash

**Vizsgált feladat:** a Hamzsabégi úti telephely megkeresése és adatlapjának megnyitása.

**Megfigyelt folyamat:** főmenü → keresés → település/cím megadása → találatok → telephely adatlapja. **Rögzített interakció: 5 kattintás**, a weboldal főoldalától számítva.

<p align="center"><img src="img/02-imo-car-wash-02-menu.PNG" alt="IMO Car Wash – oldalmenü" width="860"></p>
<p align="center"><img src="img/02-imo-car-wash-03-kereso-kepernyo.PNG" alt="IMO Car Wash – keresőképernyő" width="860"></p>
<p align="center"><img src="img/02-imo-car-wash-04-keresesi-talalat.PNG" alt="IMO Car Wash – keresési találatok" width="860"></p>
<p align="center"><img src="img/02-imo-car-wash-01-hamzsa-adatlap.PNG" alt="IMO Car Wash – Hamzsabégi úti telephely" width="860"></p>
<p align="center"><img src="img/02-imo-car-wash-05-velemenyek.PNG" alt="IMO Car Wash – véleményoldal" width="860"></p>

**A vizsgált telephely adatlapján:** cím, nyitvatartás, fénykép és szolgáltatáslista (például automosás, kézi előmosás, viaszkezelés, alvázmosás, szárítás és porszívó).

**Erősségek:** egyszerű telephelykeresés, térképes és listás találatok, strukturált szolgáltatáslista.

**Korlátok:** a vizsgált felületen nem láthatók részletes felszereltségi szűrők, egységes ár- és fizetési adatok vagy telephelyenkénti, kategóriás értékelések.

**Átvehető minta:** egyszerű helykeresés, térkép és lista összekapcsolása, jól tagolt telephely-adatlap.

## Carwash Finder

A Carwash Finder autómosó-specifikus mobilalkalmazás. Az App Store leírása interaktív térképet, távolság szerinti listát, címet, felszereltségi adatokat, közösségi adatjavítást és külső navigációt említ.

**A leírás alapján rekonstruált folyamat:** térkép megnyitása → közeli hely kiválasztása → felszereltség megtekintése → közösségi visszajelzés áttekintése → külső útvonaltervezés.

![Carwash Finder](../01-idea/img/05-carwash-finder.PNG)

**Erősségek:** autómosó-specifikus adatmodell, közelség szerinti lista, közösségi adatpontosítás.

**Korlátok:** a közzétett leírás nem mutat részletes ár- és fizetési összehasonlítást, valós idejű várakozási időt vagy berendezéshiba-jelzést. A folyamat nem saját, telepített alkalmazásban végzett tesztből származik.

**Átvehető minta:** autómosó-specifikus térkép és lista, felszereltségi adatok, közösségi adatjavítás.

## Kiegészítő UX-referencia: Budicheck

A Budicheck közösségi illemhely-kereső; az autómosó-kereséshez az értékelési skála, a LIVE állapotjelzés és a helyalapú gyorskeresés ad adaptálható mintát. A képernyőképek a hivatalos weboldal funkcióbemutatóiból származnak.

<p align="center">
  <img src="img/03-budicheck-01-ertekelo-csuszka-1-pont.PNG" alt="Budicheck – 1/10 értékelés" width="31%">
  <img src="img/03-budicheck-02-ertekelo-csuszka-5-pont.PNG" alt="Budicheck – 5/10 értékelés" width="31%">
  <img src="img/03-budicheck-03-ertekelo-csuszka-10-pont.PNG" alt="Budicheck – 10/10 értékelés" width="31%">
</p>
<p align="center"><img src="img/03-budicheck-web-04-live.PNG" alt="Budicheck – LIVE állapotjelzés" width="860"></p>
<p align="center"><img src="img/03-budicheck-web-05-sos-gyorskereses.PNG" alt="Budicheck – SOS gyorskeresés" width="860"></p>
<p align="center"><img src="img/03-budicheck-web-06-mukodes.PNG" alt="Budicheck – működési folyamat" width="860"></p>

**Átvehető minta:** vizuálisan egyértelmű pontozás, szöveges minősítés, időhöz kötött állapotjelzés és gyors helykeresés.

## További piaci és technológiai referenciák

| Szolgáltatás | Megfigyelt megoldás | Relevancia |
|---|---|---|
| Self Car Washes | Önkiszolgáló mosók térképe, távolság, nyitvatartás, mosóállások száma és külső navigáció | Közvetlen, önkiszolgáló mosókra fókuszáló minta |
| ISTOBAL Smartwash | Berendezésállapot, működési adatok, riasztások és távoli felügyelet | Technológiai referencia; nem független keresőplatform |

## Tervezési következtetések

Az Autómosó Check megkülönböztető értéke a térképes keresés és az autómosó-specifikus adatmodell összekapcsolása. A fő tervezési fókusz:

- Egységes felszereltségi és programadatok.
- Ár- és fizetési információk összehasonlítható megjelenítése.
- Kategóriánkénti minőségértékelés.
- Helyszínhez kötött, időbélyeggel ellátott állapotjelzések.
- Külső navigáció és vendégként is használható keresés.

## Források

- [Google Maps](https://maps.google.com/)
- [IMO Car Wash – Magyarország](https://www.imocarwash.com/hu/)
- [IMO Car Wash HU – App Store](https://apps.apple.com/hu/app/imo-car-wash-hu/id1517435537?platform=iphone&see-all=reviews)
- [Carwash Finder – App Store](https://apps.apple.com/hu/app/carwash-finder-car-wash-map/id6760556666)
- [Budicheck – hivatalos weboldal](https://budicheck.app/)
- [Budicheck – Google Play](https://play.google.com/store/apps/details?id=hu.budicheck.app)
- [Self Car Washes – Google Play](https://play.google.com/store/apps/details?id=com.selfcarwashes.app)
- [ISTOBAL Smartwash](https://istobal.com/uk/smartwash-22)
- [ISTOBAL – csatlakoztathatóság](https://istobal.com/hu/csatlakoztathatosag)