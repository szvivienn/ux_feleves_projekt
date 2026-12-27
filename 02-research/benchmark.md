# Autómosó Check – Benchmark

## A kutatás célja és módszere

A benchmark célja annak feltárása, hogy a már létező digitális szolgáltatások hogyan támogatják a felhasználót egy hely megtalálásában, a helyszín adatainak megismerésében és a döntést segítő értékelések vagy állapotjelzések értelmezésében. Az elemzés az Autómosó Check keresési, adatlap- és értékelési funkcióinak megtervezéséhez ad kiindulópontot.

### Vizsgált szolgáltatások

1. **Google Maps** – általános helykeresés, autómosó-adatlapok és felhasználói értékelések.
2. **IMO Car Wash** – autómosó-hálózati telephelykeresés és szolgáltatásinformációk.
3. **Carwash Finder** – kifejezetten autómosók keresésére készült mobilalkalmazás, térképes kereséssel, távolság szerinti listával, felszereltségi adatokkal és közösségi adatjavítással.

A három szolgáltatás közvetlenül kapcsolódik az autómosó-kereséshez, de eltérő mélységben támogatja a döntést. A **Budicheck** külön, kiegészítő **közvetett UX-referenciaként** szerepel, mert nem autómosókat keres, hanem illemhelyeket; az egyszerű pontozás és az aktuális állapotjelzés mintái miatt érdemes megvizsgálni.
 
### Kiegészítő piaci és technológiai referenciák

A korábbi ötlet- és referenciadokumentumban két további megoldás is szerepelt, amelyeket kiegészítő desk researchként megtartok:

- **Self Car Washes:** közvetlen, önkiszolgáló autómosó-kereső; különösen releváns, mert a 13 válaszos Google Forms-összesítésben 12 válaszadó jelölt önkiszolgáló, magasnyomású mosót.
- **ISTOBAL Smartwash / ISTOBAL App:** gyártói ökoszisztéma az ISTOBAL-berendezésekhez; nem általános, több szolgáltatót összehasonlító kereső, de a gépállapot, a fizetés és a távoli vezérlés szempontjából kapcsolódó technológiai minta.

Ezek nem változtatják meg a fő, háromszereplős benchmark összehasonlító táblázatát; kiegészítő forrásként külön szerepelnek.


### Közös feladat és összehasonlítási szempontok

**Közös UX-feladat:** találj meg egy releváns helyet, nyisd meg a helyhez tartozó információkat, majd vizsgáld meg, milyen adatok és felhasználói visszajelzések segítik a döntést.

A feladat szolgáltatásonkénti tartalma:

- **Google Maps:** autómosó keresése Budapest XI. kerületében, a MOL kézi autómosó adatlapjának és értékeléseinek megtekintése.
- **IMO Car Wash:** a budapesti telephelyek közül a Hamzsabégi úti autómosó megkeresése és adatlapjának megnyitása.
- **Carwash Finder:** a közelben található autómosó keresése, egy találat adatainak megtekintése, majd a külső útvonaltervezés elindítása. A dokumentált elemzés az App Store leírásán és közzétett képernyőképein alapul; saját, telepített alkalmazásban végzett feladatmegfigyelés nem történt.
- **Budicheck:** a hivatalos weboldalon bemutatott helyértékelési, LIVE és SOS funkciók vizsgálata. Ez nem az alkalmazás teljes, tényleges használati tesztje.

A három fő benchmarkszolgáltatást az alábbi szempontok mentén vizsgáltam:

- keresés és térképes megjelenítés;
- találati lista és helyadatlap;
- a döntéshez szükséges információk elérhetősége;
- szűrési lehetőségek;
- értékelések, közösségi visszajelzések és aktuális állapotjelzések;
- a feladat elvégzéséhez szükséges interakciók, ahol azok ténylegesen megfigyelhetők voltak.

### Módszertani korlátok

A dokumentumban szereplő Google Maps- és IMO-képernyőképek a korábban rögzített **asztali webes nézeteket** mutatják, nem Chrome DevTools telefonos emulációban készültek. A Google Mapsnél a kattintásszámlálás a már betöltött találati listától indult, az IMO-nál a weboldal főoldalától. A két szám ezért nem tekinthető azonos kezdőállapotból származó, közvetlenül összehasonlítható mérésnek.

A Carwash Finder esetében a rendelkezésre álló információk az App Store leírásából és a projekt referenciái közé korábban elmentett áruházi képernyőképből származnak. A saját, telepített alkalmazásban végzett feladatvégrehajtás nem történt meg, ezért kattintásszámot és személyes használati megfigyelést nem állítok. Az App Store adatlapja iPhone-os alkalmazásként jelöli, a felsorolt nyelvek angol, francia és spanyol; magyar nyelv nem szerepel a felsorolásban.

A Budicheck képei a hivatalos weboldal funkcióbemutató oldalairól készültek. A képek a bemutatott megoldások elemzését teszik lehetővé, de nem igazolják a mobilalkalmazás teljes feladatfolyamatának tényleges tesztelését. Emiatt Budichecknél nem adok meg kattintásszámot.

**A 2. lépés státusza:** a harmadik közvetlen versenytárs bekerült a dokumentált desk researchbe, de a tanár által kért „képernyőkép minden lépésről” és az azonos feladat saját, tényleges végigpróbálása a Carwash Finder esetében még hiányzik. A benchmark ezért még nem tekinthető teljesen késznek.

Ezek a korlátok az eredmények értelmezésénél fontosak: a benchmark a rendelkezésre álló képernyőképeken és korábbi megfigyeléseken alapul, nem teljesen azonos körülmények között végrehajtott laboratóriumi összehasonlító teszt.

---

## Összehasonlító táblázat

| Vizsgálati szempont | Google Maps | IMO Car Wash | Carwash Finder | Budicheck – kiegészítő minta |
|---|---|---|---|---|
| Szolgáltatás jellege | Általános helykereső és értékelő felület | Autómosó-hálózati telephelykereső | Kifejezetten autómosó-kereső mobilalkalmazás | Közösségi illemhely-kereső és értékelő szolgáltatás |
| Keresés | Szöveges keresés | Település / irányítószám megadása | Interaktív térkép és távolság szerint rendezett lista | Helyalapú keresés az alkalmazás ismertetett funkciói között |
| Térkép és lista | Térkép és találati lista együtt | Térkép és telephelylista együtt | Térkép és távolság szerinti lista | Térképes helyszínmegjelenítés |
| Helyadatok | Alapadatok, fotók, értékelések és vélemények | Cím, nyitvatartás, telephelyfotó és szolgáltatáslista | Cím, felszereltségi adatok és közösségi szavazatok | Helypontozás és állapotjelzések |
| Közösségi funkció | Szöveges vélemények és fotók | A vizsgált weboldalon márkaszintű visszajelzések | Új hely hozzáadása, meglévő adat javításának javaslata | Közösségi értékelés és LIVE jelzés |
| Részletes autómosó-szűrés | Nem autómosó-specifikus | A vizsgált keresőben nem látható részletes felszereltség szerinti szűrés | A közzétett leírás nem részletez külön szűrőket | Nem értelmezhető |
| Ár és fizetés | Nem minden helyen strukturált | A vizsgált adatlap nem ad összehasonlítható ár- és fizetési táblát | A közzétett leírás nem említi | Nem értelmezhető |
| Aktuális működés / várakozás | Nyitvatartás és népszerű időszakok | Nyitvatartás | A közzétett leírás nem említ valós idejű hibastátuszt vagy várakozási időt | LIVE állapotjelzések |
| Navigáció | Google Maps útvonaltervezés | Térképes telephelyadatok | Apple Maps, Google Maps vagy Waze megnyitása | SOS-folyamatban útvonal-megjelenítés |
| Módszertani státusz | Korábban rögzített saját webes megfigyelés | Korábban rögzített saját webes megfigyelés | App Store leírás és korábban mentett áruházi képernyőkép; nem hands-on teszt | Hivatalos weboldali bemutató; nem teljes app-teszt |

**Közös feladat:** közeli autómosó megtalálása, adatainak megtekintése, majd a kiválasztott helyhez vezető útvonal megnyitása. A Google Maps és az IMO esetében a folyamatot korábban saját képernyőképekkel dokumentáltam. A Carwash Finder esetében csak a közzétett alkalmazásleírás alapján tudtam rekonstruálni a fő lépéseket, ezért a kattintásszámok összehasonlítása nem lehetséges.
---

## 1. Google Maps

### Vizsgált feladat

**Autómosó keresése Budapest XI. kerületében, a MOL kézi autómosó adatlapjának és értékeléseinek megtekintése.**

### A megfigyelt folyamat

A vizsgálat kiinduló állapota a már betöltött „autómosó, Budapest XI.” találati lista volt.

1. A MOL kézi autómosó kiválasztása a találati listából.
2. A hely adatlapján az értékelések megnyitása.
3. A véleményrendezési lehetőség megnyitása.
4. A vélemények rendezése a legalacsonyabb értékelések szerint.

**Rögzített interakciószám: 4 kattintás.** A keresőkifejezés beírása és a találati lista betöltése a mérés kezdőállapota előtt történt, ezért a szám nem a teljes keresés megkezdésétől számított érték.

### Képernyőképek

**1. ábra – Találati lista és térkép.** A térkép és a lista egyidejű megjelenítése segíti a közeli alternatívák áttekintését.

<p align="center"><img src="img/01-google-maps-01-talalati-lista.PNG" alt="Google Maps – találati lista és térkép" width="860"></p>

**2. ábra – A kiválasztott autómosó adatlapja.** Az adatlap a helyszín alapadatait és a kapcsolódó tartalmakat egy felületen gyűjti össze.

<p align="center"><img src="img/01-google-maps-02-adatlap.PNG" alt="Google Maps – MOL kézi autómosó adatlapja" width="860"></p>

**3. ábra – Értékelések és rendezés.** Az értékelési összesítő és a rendezési lehetőség támogatja a vélemények célzott áttekintését.

<p align="center"><img src="img/01-google-maps-03-velemenyek.PNG" alt="Google Maps – értékelések és rendezés" width="860"></p>

**4. ábra – Alacsony értékelésű vélemények.** A negatív visszajelzések konkrét szolgáltatási problémákra hívják fel a figyelmet.

<p align="center"><img src="img/01-google-maps-04-negativ-velemenyek.PNG" alt="Google Maps – alacsony értékelésű vélemények" width="720"></p>

### Ami jól működik

1. **Térkép és lista együttes használata:** a felhasználó egyszerre látja a földrajzi elhelyezkedést és a találatok listáját.
2. **Részletes helyadatlap:** a cím, a fényképek, az alapinformációk és a felhasználói vélemények egy helyen érhetők el.
3. **Kereshető és rendezhető értékelések:** a felhasználó nemcsak az összesített pontszámot, hanem az egyedi tapasztalatokat is áttekintheti.

### Hiányosságok az Autómosó Check szempontjából

1. **Nincs egységes autómosó-felszereltségi adatstruktúra:** például a porszívó, a meleg víz vagy az egyes mosóberendezések elérhetősége nem jelenik meg következetes, autómosókra szabott mezőként.
2. **A fizetési lehetőségek nem hasonlíthatók össze strukturáltan:** a készpénzes, bankkártyás és egyéb fizetési módok nem feltétlenül jelennek meg egységes mezőként minden helyszínnél.
3. **A vizsgált adatlap nem igazolja a helyszíni használatot:** a megtekintett felületen nem látható az Autómosó Check koncepciójában szereplő, tényleges helyszíni használathoz kötött értékelési ellenőrzés.

### Negatív helyszínértékelések

A vizsgált MOL kézi autómosó adatlapján szereplő két negatív felhasználói visszajelzés:

> „A magasnyomású programnak akkora a víz nyomása, mint más mosók vizes programjának kb.”

> „A kézi kefe önmagában sem alkalmas arra, amire való lenne.”

Ezek a Google Mapsen a konkrét autómosóhoz kapcsolódó **helyszínértékelések**, nem a Google Maps alkalmazás-áruházi értékelései. A szolgáltatás minőségével kapcsolatos felhasználói tapasztalatokat szemléltetik.

### Átvehető megoldások

- Térképes és listás találatok egyidejű megjelenítése.
- Fotókkal és alapadatokkal kiegészített, áttekinthető helyadatlap.
- Értékelések keresése és rendezése.

---

## 2. IMO Car Wash

### Vizsgált feladat

**Autómosó keresése Budapesten, a Hamzsabégi úti telephely megtalálása és adatlapjának megtekintése.**

### A megfigyelt folyamat

A vizsgálat az IMO Car Wash weboldalának főoldaláról indult.

1. A főmenü megnyitása.
2. A keresési lehetőség kiválasztása.
3. A keresési adatok – Budapest, illetve a megfelelő cím vagy irányítószám – megadása.
4. A keresés indítása és a találati lista áttekintése.
5. A Hamzsabégi úti telephely adatlapjának megnyitása.

**Rögzített interakciószám: 5 kattintás** a korábban megfigyelt útvonalon, a főoldaltól a telephely adatlapjáig.

### Képernyőképek

**5. ábra – Oldalmenü.** A telephelykeresés a főmenüből érhető el.

<p align="center"><img src="img/02-imo-car-wash-02-menu.PNG" alt="IMO Car Wash – oldalmenü" width="860"></p>

**6. ábra – Keresőfelület.** A keresés település vagy irányítószám megadásával indítható.

<p align="center"><img src="img/02-imo-car-wash-03-kereso-kepernyo.PNG" alt="IMO Car Wash – keresőképernyő" width="860"></p>

**7. ábra – Keresési találatok.** A találati lista a térképes megjelenítéssel együtt mutatja a telephelyeket.

<p align="center"><img src="img/02-imo-car-wash-04-keresesi-talalat.PNG" alt="IMO Car Wash – keresési találatok" width="860"></p>

**8. ábra – Hamzsabégi úti telephely adatlapja.** A kiválasztott helyszínnél fénykép, cím, nyitvatartás és szolgáltatáslista látható.

<p align="center"><img src="img/02-imo-car-wash-01-hamzsa-adatlap.PNG" alt="IMO Car Wash – Hamzsabégi úti telephely adatlapja" width="860"></p>

### A telephelyen megjelenített információk

**Cím:** 1113 Budapest, Hamzsabégi út 61.

**A megfigyelt nyitvatartás:**

- Hétfő–szombat: 07:00–19:00.
- Vasárnap: 08:00–19:00.

**A telephely adatlapján felsorolt szolgáltatások:**

- Ceramic XTR.
- Automosás.
- Kézi előmosás.
- Kímélő mosás.
- Viaszos kezelés.
- Alvázmosás.
- Szárítás.
- Porszívó.

### Vélemények és áruházi visszajelzések

Az IMO weboldalán külön véleményoldal jeleníti meg a rövid, márkaszintű szöveges ajánlásokat. A vizsgált felületen nem látható telephelyenkénti csillagos értékelési összesítő vagy kategóriánkénti pontozás.

**9. ábra – IMO véleményoldala.** A megjelenített visszajelzések márkaszintűek, nem a Hamzsabégi úti telephelyhez kötődnek.

<p align="center"><img src="img/02-imo-car-wash-05-velemenyek.PNG" alt="IMO Car Wash – márkaszintű véleményoldal" width="860"></p>

Az IMO Car Wash HU App Store-oldalán szereplő két negatív felhasználói visszajelzés:

> „a rendszamot meg nem tudom modositani.”  
> — Agota7493, 2025. január 27.

> „Ugrott az előre kifizetett mosás, 2-ra törlöm az appot amit minden mosónál hírdetnek”  
> — ckent72, 2025. február 3.

A visszajelzések a rendszám módosításának korlátozását, az előre megvásárolt mosások kezelését és az alkalmazás használati élményét érintik. **Az App Store szöveges nézetében az egyedi értékelések csillagszáma nem olvasható ki egyértelműen**, ezért a két idézet negatív áruházi véleményként azonosítható, de a pontos 1–2 csillagos besorolásuk ebből a nézetből nem igazolható. Az idézeteket ezért nem jelölöm bizonyítottan 1 vagy 2 csillagosnak.

### Ami jól működik

1. **Egyszerű telephelykeresés:** a felhasználó település vagy irányítószám megadásával kereshet.
2. **Térkép és lista összekapcsolása:** a találatok földrajzi elhelyezkedése és listája együtt áttekinthető.
3. **Részletes telephelyadatlap:** a fénykép, a nyitvatartás és a szolgáltatáslista segíti a tájékozódást.

### Hiányosságok az Autómosó Check szempontjából

1. **Korlátozott szolgáltatásszűrés:** a vizsgált keresési felületen nem láthatók részletes, például porszívó vagy meleg víz szerinti szűrők.
2. **Hiányzó ár- és fizetési részletek:** a telephely adatlapján nem jelenik meg összehasonlítható, strukturált ár- és fizetésiinformáció.
3. **Nem telephelyspecifikus minősítés:** a weboldali vélemények nem mutatnak telephelyenkénti, kategóriákra bontott értékelést.

### Átvehető megoldások

- Település- és irányítószám-alapú keresés.
- Térképes és listás találatok összekapcsolása.
- Nyitvatartás és szolgáltatások megjelenítése a telephely adatlapján.

---

## 3. Carwash Finder

### A vizsgált szolgáltatás

A Carwash Finder kifejezetten autómosók megtalálására készült mobilalkalmazás. Az App Store leírása interaktív térképet, távolság szerint rendezett listát, külső navigációt, címet, felszereltségi adatokat és közösségi szavazatokat említ. A felhasználók új helyet is hozzáadhatnak, illetve javítást javasolhatnak egy meglévő adathoz.

**Forrás:** [Carwash Finder – App Store](https://apps.apple.com/hu/app/carwash-finder-car-wash-map/id6760556666)  
**Kiegészítő képernyőkép:** `../01-idea/img/05-carwash-finder.PNG`  
**Ellenőrzés:** 2026. december 27.

### A közös feladat kapcsolódó folyamata

A közzétett leírás alapján a felhasználó:
1. megnyitja a térképet és megkeresi a közelében lévő autómosókat;
2. a távolság szerint rendezett listában kiválaszt egy helyet;
3. megtekinti a címet és a rendelkezésre álló felszereltségi adatokat;
4. közösségi szavazatok alapján további jelzést kap a helyről;
5. külső térképalkalmazásban elindíthatja az útvonaltervezést.

**Fontos:** ez a lépéssor a közzétett funkcióleírásból összeállított folyamat, nem saját használati megfigyelés. Kattintásszámot nem adok meg.

### Ami jól működik a leírás alapján

1. **Autómosó-specifikus adatmodell:** az általános helyadatokon túl a felszereltség is megjelenik.
2. **Térkép és távolság szerinti lista:** a földrajzi helyzet és a közelség egyszerre áttekinthető.
3. **Közösségi adatjavítás:** a felhasználók új helyet adhatnak hozzá és hibás adatot jelezhetnek.

### Korlátok az Autómosó Check szempontjából

1. A közzétett leírás nem igazolja az árak és fizetési módok részletes összehasonlíthatóságát.
2. A valós idejű várakozási idő és berendezéshiba-jelzés nem szerepel a felsorolt funkciók között.
3. Az App Store adatlapja iPhone-os alkalmazásként jelöli; a felsorolt nyelvek angol, francia és spanyol.
4. A felület nem fedi le a projekt reszponzív webes platformját.

### Átvehető megoldások

- Autómosó-specifikus térkép és távolság szerinti lista.
- Felszereltségi információk megjelenítése.
- Közösségi adatpontosítás és külső navigáció indítása.

## Kiegészítő, közvetett UX-referencia: Budicheck

### A referencia jellege

A Budicheck nem autómosó-kereső szolgáltatás, hanem közösségi illemhely-kereső és értékelő alkalmazás. Azért került a vizsgálatba, mert a helyszínhez kapcsolódó pontozás, a gyors visszajelzés, a térképes helykeresés és az aktuális állapotjelzés UX-megoldásai adaptálhatók lehetnek az Autómosó Checkhez.

A Budicheck Google Play-adatlapja 1–10-es értékelést, SOS-helykeresést, aktuális állapotjelzést és közösségi funkciókat is ismertet. A jelen dokumentumban felhasznált képernyőképek azonban **a hivatalos weboldal funkcióbemutató oldalairól** származnak. Ezek a vizuális megoldások elemzésére alkalmasak, de nem igazolják az alkalmazás teljes használati folyamatának tényleges tesztelését.

### Értékelési rendszer

A weboldalon bemutatott értékelési skála 1-től 10-ig terjed. A kiválasztott pontszámhoz szín és rövid minősítési kategória társul, így az eredmény gyorsan értelmezhető.

**10–12. ábra – Az értékelőskála három állapota.** Az 1/10, 5/10 és 10/10 példa a skála alacsony, középső és magas értékét, valamint a hozzájuk tartozó vizuális változást mutatja.

<p align="center">
  <img src="img/03-budicheck-01-ertekelo-csuszka-1-pont.PNG" alt="Budicheck – 1/10 értékelés" width="31%">
  <img src="img/03-budicheck-02-ertekelo-csuszka-5-pont.PNG" alt="Budicheck – 5/10 értékelés" width="31%">
  <img src="img/03-budicheck-03-ertekelo-csuszka-10-pont.PNG" alt="Budicheck – 10/10 értékelés" width="31%">
</p>

### Aktuális állapot és gyors helykeresés

A bemutatott LIVE funkció rövid állapotjelzésekkel teszi láthatóvá a helyszín pillanatnyi állapotát. Az SOS funkció a legközelebbi nyitott hely megtalálását, az útvonal megjelenítését és alternatíva ajánlását szemlélteti.

**13. ábra – LIVE állapotjelzés.** Példák a tiszta, koszos, papír nélküli, sorban álló vagy zárva tartó hely jelzésére.

<p align="center"><img src="img/03-budicheck-web-04-live.PNG" alt="Budicheck – LIVE állapotjelzés" width="860"></p>

**14. ábra – SOS gyorskeresés.** A bemutató a legközelebbi nyitott hely, a távolság és az útvonal megjelenítését szemlélteti.

<p align="center"><img src="img/03-budicheck-web-05-sos-gyorskereses.PNG" alt="Budicheck – SOS gyorskeresés" width="860"></p>

**15. ábra – A használati folyamat bemutatása.** A weboldal háromlépéses áttekintése a térképes tájékozódást és a közösségi értékelést kapcsolja össze.

<p align="center"><img src="img/03-budicheck-web-06-mukodes.PNG" alt="Budicheck – hogyan működik" width="860"></p>

A weboldal ezen túl Szünet/Budibér, Munkahely és gyűjthető kártyák funkciókat is bemutat. Ezek kiegészítő, gamifikációs és közösségi elemek, ezért nem részei a jelen benchmark közös helykeresési feladatának.

### Ami a bemutatott mintákban jól működik

1. **Egyszerű, jól látható pontozás:** az 1–10-es skála közvetlenül kezelhető értékelési mintát ad.
2. **Színkódolt, szöveges visszajelzés:** a pontszám mellett megjelenő szín és minősítési kategória gyorsítja az értelmezést.
3. **Aktuális állapot és sürgős keresés:** a LIVE és SOS funkció a pillanatnyi használhatóság megítélését támogatja.

### Korlátok az Autómosó Check szempontjából

1. **Eltérő szolgáltatási terület:** a Budicheck illemhelyekhez kapcsolódik, ezért autómosó-specifikus adatokat nem tartalmaz.
2. **A képernyőképek bemutatóoldalról származnak:** a teljes mobilalkalmazás használhatósága és a tényleges interakciók a jelen anyagból nem értékelhetők.
3. **Az értékelés nem autómosó-kategóriákra bontott:** az általános pontszámot az Autómosó Checkben külön mosási, felszereltségi és tisztasági kategóriákra kell adaptálni.

### Átvehető UX-megoldások

- Könnyen értelmezhető, egyértelmű pontozási skála.
- Színkódolt minősítés, amely szöveges kategóriával is társul.
- Aktuális állapotjelzések és gyors, helyalapú keresés.

---

## 4. Kiegészítő közvetlen versenytárs: Self Car Washes

### A szolgáltatás jellege

A Self Car Washes kifejezetten önkiszolgáló autómosók megtalálására szolgáló Android-alkalmazás. A Google Play leírása szerint közeli önkiszolgáló mosókat jelenít meg élő térképen, a találatokat távolság szerint rendezi, és megmutatja a nyitvatartást, valamint a mosóállások számát. Az alkalmazásból egy érintéssel külső térképalkalmazás nyitható meg útvonaltervezéshez. Kedvencek mentése, offline elérés és Android Auto támogatás is szerepel a leírásban. A Google Play-adatlap legutóbbi frissítési dátuma 2026. november 23.

**Forrás:** [Self Car Washes – Google Play](https://play.google.com/store/apps/details?id=com.selfcarwashes.app)  
**Módszertani státusz:** a közzétett alkalmazásleírás alapján végzett kiegészítő desk research; saját, telepített alkalmazásban végzett feladatmegfigyelés és képernyőképsorozat jelenleg nincs.

### Ami jól működik a leírás alapján

1. **Szűk és egyértelmű cél:** kizárólag önkiszolgáló, magasnyomású mosókat jelenít meg, így a lista a felhasználó feladatához igazodik.
2. **Gyors helyválasztás:** az élő térkép, a távolság szerinti lista és a nyitvatartás együtt segíti a döntést.
3. **Könnyű továbblépés:** az útvonal egyetlen művelettel megnyitható a felhasználó saját térképalkalmazásában.
4. **Alacsony belépési küszöb:** a leírás szerint regisztráció nélkül használható.

### Korlátok az Autómosó Check szempontjából

1. A leírás főként a megtalálást, a távolságot és az üzemeltetési alapadatokat mutatja be; nem ismertet kategóriánkénti minőségértékelést.
2. Nem említ felhasználói értékelési rendszert, ár- és szolgáltatás-összehasonlítást, részletes felszereltségi minősítést vagy aktuális várakozási időt.
3. A szolgáltatás kizárólag önkiszolgáló mosókra fókuszál; az Autómosó Check koncepciója kézi és automata mosókat is kezelne.

### Átvehető megoldások

- Térkép és távolság szerint rendezett lista együttes használata.
- Nyitvatartás és mosóállások számának gyors megjelenítése.
- Kedvencek és külső navigáció egyszerű elérése.

## 5. Kiegészítő technológiai referencia: ISTOBAL Smartwash és ISTOBAL App

### A szolgáltatás jellege

Az ISTOBAL digitális rendszere saját autómosó-berendezéseihez és partneri telephelyeihez kapcsolódik. A hivatalos leírás szerint az ISTOBAL alkalmazás helyszínkeresési, mobilfizetési, gépaktiválási és -leállítási funkciókat kínálhat; a Smartwash Manager pedig a csatlakoztatott berendezések működési adatait, állapotát és riasztásait kezeli. Az ISTOBAL Remote alkalmazás a kompatibilis berendezések távoli felügyeletét és kezelését támogatja.

**Források:**
- [ISTOBAL Smartwash – hivatalos termékoldal](https://istobal.com/uk/smartwash-22)
- [ISTOBAL – magyarországi csatlakoztathatósági szolgáltatások](https://istobal.com/hu/csatlakoztathatosag)

### Miért nem közvetlen versenytárs?

Az ISTOBAL elsősorban egy gyártó saját berendezéseinek és csatlakoztatott telephelyeinek digitális ökoszisztémája. Nem egy független, több márkát és több üzemeltetőt átfogó autómosó-kereső és -értékelő platform. Emiatt nem számítom bele a három fő versenytárs benchmarkjába.

### Átvehető technológiai tanulságok

- A berendezés állapotát érdemes a konkrét eszközhöz kötni, nem csak az egész telephelyre általánosítani.
- A működési hibák és a riasztások csak akkor jelenjenek meg aktuálisként, ha megbízható adatforrásból, friss időbélyeggel érkeznek.
- A felhasználói keresőfelület és az üzemeltetői vezérlőrendszer két külön termékszerep; az Autómosó Check első verziója a felhasználói tájékoztatásra összpontosít, nem a berendezések távoli irányítására.

## Következtetések

A három fő benchmarkpélda eltérő módon támogatja a helykeresést és a döntést. A Google Maps általános helyadatokat és közösségi értékeléseket kapcsol össze; az IMO Car Wash egy hálózaton belüli telephelykeresést és szolgáltatáslistát mutat; a Carwash Finder pedig autómosó-specifikus térképes keresést, távolság szerinti listát és felszereltségi adatokat kínál. Kiegészítő közvetlen példaként a Self Car Washes az önkiszolgáló mosók megtalálását egyszerűsíti; az ISTOBAL kapcsolódó, de gyártóhoz kötött technológiai ökoszisztéma. A Budicheck közvetett UX-referencia az egyszerű pontozás és az aktuális állapotjelzés mintáihoz.

A megállapítások alapján az Autómosó Check lehetősége nem egyetlen meglévő szolgáltatás másolása, hanem a térképes keresés, az autómosó-specifikus adatok és a részletes, helyszínhez kapcsolódó minőségértékelés egyesítése.

### Átvehető minták

- **Google Maps:** térképes és listás találatok egyidejű megjelenítése; fotókkal és értékelésekkel kiegészített adatlap; vélemények keresése és rendezése.
- **IMO Car Wash:** település- és irányítószám-alapú keresés; térképes és listás telephelytalálatok; nyitvatartás és szolgáltatások strukturált megjelenítése.
- **Carwash Finder:** autómosó-specifikus térkép, távolság szerinti lista, felszereltségi adatok, közösségi adatjavítás és külső navigáció.
- **Self Car Washes:** önkiszolgáló mosókra szűkített térkép és lista, távolság, nyitvatartás, mosóállások száma és külső navigáció.
- **ISTOBAL Smartwash:** a berendezés állapotának és hibáinak eszközszintű kezelése, mint technológiai referencia.
- **Budicheck:** kiegészítő mintaként egyszerű, vizuálisan egyértelmű értékelési skála; színkódolt minősítés és aktuális állapotjelzések.

### Hiányok és lehetőségek az Autómosó Check számára

1. **Részletes felszereltségi szűrés:** porszívó, meleg és hideg víz, magasnyomású mosó, habkefe és más berendezések elérhetősége.
2. **Autómosó-típus szerinti szűrés:** kézi, önkiszolgáló és automata mosók elkülönítése.
3. **Átlátható fizetési információk:** készpénzes, bankkártyás és egyéb fizetési lehetőségek jelzése.
4. **Kategóriánkénti minőségértékelés:** mosási eredmény, berendezések állapota, tisztaság, ár-érték arány és használhatóság külön pontozása.
5. **Helyszínhez kötött visszajelzés:** a tényleges helyszíni használathoz kapcsolódó értékelési folyamat.
6. **Aktuális működési információk:** hibás vagy szabad berendezések, várakozási idő és egyéb, a használatot befolyásoló körülmények.
7. **Településenkénti összehasonlítás:** a felhasználó számára releváns helyi alternatívák rangsora.

---

## Forrásjegyzék

### 1. Google Maps

- [Google Maps – webes felület](https://maps.google.com/)
- [Google Maps – Google Play-adatlap](https://play.google.com/store/apps/details?id=com.google.android.apps.maps)

### 2. IMO Car Wash

- [Hivatalos magyarországi weboldal](https://www.imocarwash.com/hu/)
- [IMO Car Wash HU – Google Play](https://play.google.com/store/apps/details?id=com.imocarwash.hungary)
- [IMO Car Wash HU – App Store és felhasználói értékelések](https://apps.apple.com/hu/app/imo-car-wash-hu/id1517435537?platform=iphone&see-all=reviews)

### 3. Carwash Finder

- [Carwash Finder – App Store](https://apps.apple.com/hu/app/carwash-finder-car-wash-map/id6760556666)

### 4. Budicheck – kiegészítő UX-referencia

- [Budicheck – hivatalos weboldal](https://budicheck.app/)
- [Budicheck – Google Play](https://play.google.com/store/apps/details?id=hu.budicheck.app)

### 5. Self Car Washes – kiegészítő közvetlen versenytárs

- [Self Car Washes – Google Play](https://play.google.com/store/apps/details?id=com.selfcarwashes.app)

### 6. ISTOBAL – kiegészítő technológiai referencia

- [ISTOBAL Smartwash – hivatalos termékoldal](https://istobal.com/uk/smartwash-22)
- [ISTOBAL – magyarországi csatlakoztathatóság](https://istobal.com/hu/csatlakoztathatosag)
