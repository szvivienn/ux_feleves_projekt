
# Koncepció és értékajánlat – Autómosó Check

**Projektlépés:** 4. Struktúra  
**Platform:** Reszponzív webalkalmazás, mobilhasználatra optimalizálva  
**Állapot:** Kérdőíves kutatási eredmények alapján pontosított koncepció

## 1. Crazy 8s – kiválasztott ötletek

**Előzetes vizuális munkaváltozat:** nyolc eltérő felületi irányt és mobil elrendezési ötletet mutat be. A végleges ideációs gyakorlatban a két legerősebb irány kiválasztását és indoklását még rögzíteni kell. A `04-structure/img/crazy8s.jpg` célfájl még nincs feltöltve a GitHub-repositoryba.

**Kiválasztás:** a lap nyolc kiinduló megoldást tesz láthatóvá, de a két legerősebb irány végleges kiválasztását és indoklását a hallgatónak kell elvégeznie és a saját Figma/ FigJam munkájába átvezetnie. A tanári ideációs gyakorlat ezért még nem tekinthető teljesen lezártnak.

A koncepció kialakításánál elsődleges szempont az autómosók gyors megtalálása, a szolgáltatások összehasonlíthatósága, valamint a várakozási időre és a működési állapotra vonatkozó információk elérhetősége.

## 2. Értékajánlat

A Magyarországon autómosót kereső autósok számára, akik szeretnék előre megismerni és összehasonlítani a különböző autómosók felszereltségét, árait, szolgáltatásait és aktuális működési állapotát, az **Autómosó Check** egy mobilon is kényelmesen használható, reszponzív webalkalmazás, amely egyetlen felületen segíti a megfelelő autómosó kiválasztását.

A Google Maps általános helykereső és értékelő megoldásával szemben az Autómosó Check kifejezetten az autómosók sajátosságaira összpontosít. Nem csupán azt mutatja meg, hogy hol található egy autómosó, hanem azt is, hogy milyen programokkal, berendezésekkel és fizetési lehetőségekkel rendelkezik, milyen áron használható, valamint milyen aktuális tapasztalatok és működési információk kapcsolódnak hozzá.

## 3. A koncepció bemutatása

Az Autómosó Check célja, hogy a felhasználók egyetlen felületen találhassák meg és hasonlíthassák össze a környékükön vagy egy általuk megadott településen található autómosókat.

A kérdőíves kutatás 11 kitöltőjének válaszai alapján a tervezés elsődleges fókusza az önkiszolgáló, magasnyomású autómosókra kerül. Ez nem jelenti azt, hogy az alkalmazás kizárólag ilyen mosókat tartalmazhat: az adatbázisban kézi és automata autómosók is szerepelhetnek.

A szolgáltatás elsődleges nézete térképes és listás keresést biztosít. A felhasználók aktuális helyzetük vagy megadott település alapján kereshetnek autómosókat, majd különböző szempontok szerint szűrhetik és rendezhetik a találatokat.

A találatoknál megjelennek a legfontosabb helyszínadatok, az autómosó típusa, felszereltsége, értékelése és a rendelkezésre álló aktuális információk.

### 3.1. Felszereltség és szolgáltatások összehasonlítása

Az alkalmazás egyik legfontosabb funkciója a különböző autómosók összehasonlítása.

A felhasználók megtekinthetik az egyes helyszínek:
- Mosási programjait.
- Magasnyomású mosási lehetőségeit.
- Meleg és hideg vizes mosási szolgáltatásait.
- Aktív hab, habkefe és öblítőprogram elérhetőségét.
- Porszívóit és egyéb kiegészítő berendezéseit.
- Fizetési lehetőségeit.
- Programonkénti árait, amennyiben rendelkezésre állnak.

A kiválasztott autómosók adatai egymás mellett is megjeleníthetők, így a felhasználó könnyebben eldöntheti, melyik helyszín felel meg leginkább az igényeinek.

### 3.2. Aktuális működési állapot és várakozási idő

Az alkalmazás további fontos eleme az autómosók aktuális működési állapotának bemutatása.

A felhasználók tájékozódhatnak az egyes berendezések elérhetőségéről, az esetleges meghibásodásokról és a várakozási időre vonatkozó információkról.

A koncepció lehetőséget biztosít arra is, hogy a felhasználók saját tapasztalataik alapján állapotjelzéseket küldjenek be, például egy hibás porszívóról vagy nem működő fizetőautomatáról.

A várakozási időre és a működési állapotra vonatkozó információknál különösen fontos a frissesség feltüntetése. Az adatok időbélyeggel jelenjenek meg, a régi vagy nem ellenőrzött jelzések pedig ne jelenjenek meg aktuális, biztos információként.

A valós idejű adatok automatikus biztosítása külön technikai és adatforrási vizsgálatot igényel. Amennyiben ilyen adat nem áll rendelkezésre, az alkalmazás ezt egyértelműen jelezze.

### 3.3. Értékelési rendszer

A felhasználók az általános pontszám mellett különböző szempontok szerint is értékelhetik az autómosókat.

A tervezett értékelési kategóriák:
- Mosás eredménye.
- Berendezések működése és állapota.
- Tisztaság.
- Használhatóság.
- Várakozási idő.
- Ár-érték arány.

Az értékelések kiegészítő információként segítik a döntést, de nem helyettesítik a konkrét felszereltségi, szolgáltatási és működési adatokat.

A kérdőíves válaszok alapján az értékelés beküldése önkéntes funkció marad. Az alkalmazás alapvető keresési és összehasonlítási funkciói regisztráció nélkül is használhatók.

## 4. Célcsoport és felhasználási helyzet

Az alkalmazás elsődleges célcsoportját a Magyarországon autót használó személyek alkotják, akik rendszeresen vagy alkalmanként vesznek igénybe autómosási szolgáltatásokat.

A kérdőíves kutatás válaszai alapján különösen fontos felhasználási helyzetek:
- Autómosó keresése egy adott településen vagy a felhasználó közelében.
- A különböző mosási szolgáltatások és árak összehasonlítása.
- Annak ellenőrzése, hogy egy adott autómosó rendelkezik-e a szükséges felszereltséggel.
- A várakozási idő előzetes felmérése.
- Az esetleges meghibásodások és üzemzavarok ellenőrzése.
- A megfelelő fizetési lehetőség kiválasztása.

A tervezés mobilhasználatra optimalizált, de az alkalmazás asztali számítógépen is kényelmesen használható legyen.

## 5. A felhasználói fiók szerepe

Az alkalmazás alapvető funkciói regisztráció nélkül is elérhetők.

Vendégfelhasználók:
- Autómosókat kereshetnek.
- Szűrhetik és összehasonlíthatják a találatokat.
- Megtekinthetik az adatlapokat és a felszereltséget.
- Elolvashatják a felhasználói értékeléseket.

Regisztrált felhasználók:
- Értékeléseket küldhetnek be.
- Kezelhetik saját értékeléseiket.
- Szerkeszthetik és törölhetik korábbi véleményeiket.
- Kezelhetik saját profiljukat.

A regisztráció nem kötelező a kereséshez és az összehasonlításhoz. A felhasználói fiók elsősorban a saját tartalmak kezelését és az értékelési funkciókat szolgálja.

## 6. A kérdőíves kutatás szerepe a koncepció kialakításában

A koncepció pontosítása a Google Forms 2026. december 27-én megosztott, 13 válaszos Összegzés-nézetének feldolgozásával történt. A korábbi, 11 sort tartalmazó CSV-t az újabb összesítés nem váltja ki soronként; az itt szereplő adatok az aktuális diagramokból származnak.

A válaszok alapján:
- 12/13 válaszadó használ önkiszolgáló, magasnyomású autómosót.
- 9/13 válaszadó fontos választási szempontként jelölte a mosási minőséget; a rövid várakozást 7/13 fő választotta.
- A felszereltséget 8/13, az aktuális várakozási időt 7/13 válaszadó szeretné előre látni.
- Az ár- és szolgáltatás-összehasonlítást 8/13 fő tartja hasznosnak.
- A térképes keresést, a részletes felszereltségi adatokat és az aktuális állapotjelzéseket 7-7-7 válaszadó választotta.
- A várakozási idő megtekintését és a felhasználói értékeléseket 6-6 válaszadó jelölte meg.
- 9/13 válaszadó a készpénzes és bankkártyás fizetés együttes lehetőségét részesíti előnyben; 10/13 fő számára fontos vagy nagyon fontos a meleg víz.
- A szolgáltatások közül a magasnyomású mosót 12, az aktív habot 10, a foltmentes öblítést 9 válaszadó jelölte meg.

Ezek az eredmények a funkciók tervezési prioritásainak meghatározását segítik.

A 19. kérdés egyik szabad szöveges válaszában egy résztvevő kifejezetten jelezte, hogy autómosáshoz nem szeretne külön alkalmazást használni. Ez az egy válasz önmagában nem általánosítható, de a böngészőből elérhető reszponzív webalkalmazás mellett szóló szempontként figyelembe vehető. A kutatás kis mintaszáma miatt az eredmények előzetes felhasználói iránymutatásként kezelendők, nem reprezentatív piaci következtetésként.

**Kutatási forrás:** Autómosó-használati szokások – Google Forms, 13 válaszos Összegzés-nézet, 2026. december 27-én megosztott képernyőképek.

## 7. A projekt hatókörén kívül eső funkciók

A tanári feladat szerint három, egyértelműen kizárt funkciócsoportot határozok meg az első verzió számára:

1. **Foglalás és online fizetés:** az alkalmazás nem tesz lehetővé mosóállás- vagy időpontfoglalást, és nem kezeli közvetlenül a mosási szolgáltatás ellenértékét.
2. **Saját navigáció és natív mobilalkalmazás:** az első verzió reszponzív webalkalmazás; az útvonaltervezés külső navigációs szolgáltatásban történik.
3. **Kiegészítő szolgáltatások és távoli vezérlés:** nem része az MVP-nek a hűségprogram, a pontgyűjtés, a települési rangsor és az autómosó berendezéseinek távoli aktiválása vagy irányítása.

## 8. A koncepció további pontosítása és technikai feltételei

A végleges felhasználói élmény kialakításához a következő kérdéseket kell a további tervezés során tisztázni:

- Milyen adatforrásból származnak az autómosók felszereltségi és árinformációi?
- Hogyan biztosítható az adatok rendszeres frissítése?
- Hogyan lehet megkülönböztetni a szolgáltató által megerősített információkat a felhasználói jelzésektől?
- Mennyi ideig tekinthető aktuálisnak egy várakozási időre vagy meghibásodásra vonatkozó jelzés?
- Hogyan előzhető meg a téves vagy félrevezető állapotjelzések megjelenése?
- Milyen külső térképes és navigációs szolgáltatás használható?

Ezek tisztázása szükséges ahhoz, hogy az alkalmazás ne csak jól áttekinthető, hanem hiteles és hosszú távon is használható információkat biztosítson.

## 9. A tervezés következő lépései

A koncepció alapján a következő feladatok következnek:

1. A Crazy 8s vázlatok elkészítése és a két legjobb megoldás kiválasztása.
2. A kiválasztott How Might We kérdés véglegesítése.
3. Az információs architektúra ellenőrzése a FigJam kártyarendezésével.
4. A fő felhasználói folyamatok megtervezése.
5. A keresés, szűrés és találati lista drótvázainak elkészítése.
6. Az összehasonlító nézet kialakítása.
7. Az autómosó-adatlap és az aktuális állapotjelzések megtervezése.
8. Az értékelési és felhasználói profilfolyamatok kidolgozása.
9. A UI kit és a vizuális rendszer kialakítása.
10. A kattintható prototípus elkészítése és használhatósági tesztelése.

**A cél:** egy olyan reszponzív webalkalmazás kialakítása, amely az autómosók keresését és összehasonlítását konkrét, könnyen értelmezhető szolgáltatási és működési információkkal teszi egyszerűbbé.

## 10. Vizuális és interakciós irány

A vizuális rendszer a `01-idea/references.md` fájlban összegyűjtött referenciákból indul ki:

- **Alaphangulat:** letisztult, térképközpontú, modern felület; sötétkék és grafit tónusokkal.
- **Kiemelés:** egyetlen élénk akcentusszín a fő műveletekhez és az aktív állapotokhoz; a szín ne legyen önmagában az információ hordozója.
- **Tartalmi felületek:** jól elkülönülő, olvasható kártyák; rövid címek, egyszerű magyar megfogalmazás és következetes ikonhasználat.
- **Hierarchia:** képernyőnként egy elsődleges művelet; a másodlagos lehetőségek ne versenyezzenek a fő feladattal.
- **Állapotjelzés:** a működő, hibás, ismeretlen vagy elavult állapotot szöveges címke és ikon is jelezze, ne kizárólag szín.
- **Olvashatóság:** a térkép vizuális háttere ne csökkentse a kártyák és a szövegek kontrasztját.

A konkrét színértékek, betűstílusok és komponensvariánsok a tanári követelmény szerinti UI kitben készülnek el. A hat színstílust és az öt szövegstílust kontrasztellenőrzés után kell rögzíteni; a jelen dokumentum tervezési irányt ad, nem helyettesíti a Figma UI kitet.

## 11. A korai koncepció pontosítása a kutatás alapján

A korábbi ötletdokumentum még két hangsúlyosabb funkciót vetett fel: a felhasználói értékelés beküldéséhez kapcsolódó, körülbelül ötperces helyszíni jelenlét-ellenőrzést és a településenkénti autómosó-rangsort. Ezeket a lehetőségeket a kérdőíves eredmények alapján felülvizsgáltam.

### Helyszínellenőrzés és értékelési hitelesség

A 15. kérdésben 2 válaszadó jelölte meg az igazolt helyszíni használatot az értékelés hitelességének egyik lehetséges feltételeként; 3-an több különböző felhasználó véleményét, 2-en fényképes vagy videós visszajelzést, 1 fő pedig a friss értékelést választotta. A 16. kérdésben 6 válaszadó azt jelezte, hogy nem értékelt autómosót, és nem is szeretne; további 4 fő még nem értékelt, de gondolt rá.

**Tervezési döntés:** az első verzióban az értékelés önkéntes marad, és nem kötjük automatikusan ötperces helyszíni jelenléthez. A helyszínellenőrzés később külön vizsgálható, de csak akkor kerülhet be, ha a használhatósága, adatvédelmi feltételei és technikai megbízhatósága igazolható. A keresés és összehasonlítás nem függhet a helyadatok megosztásától vagy az értékeléstől.

### Településenkénti rangsor

A korai ötlet a helyi rangsorolást is felvetette. A kérdőívben azonban nem szerepelt olyan közvetlen kérdés, amely a települési rangsor iránti igényt mérte volna; a rangsor fontosságát ezért a jelenlegi adatok nem támasztják alá.

**Tervezési döntés:** a települési rangsor nem része az MVP-nek. Elsőként a keresés, a felszereltség és az árak összehasonlíthatósága, valamint a friss működési információk kapnak prioritást.

## 12. Akadálymentesség, platformirányelvek és vizuális hierarchia

A tantárgyi leírás alapján a felületnek nemcsak esztétikusnak, hanem hozzáférhetőnek és etikusan használhatónak is kell lennie.

- **WCAG-alapelvek:** megfelelő szöveg- és háttérkontraszt, jól olvasható tipográfia, egyértelmű címkék, billentyűzettel is használható vezérlők és felismerhető fókuszállapotok.
- **Reszponzív webes irányelv:** a Material Design 3 webes felülethez is használható komponens- és akadálymentességi referenciaként; nem natív Android-alkalmazás készül.
- **Érthető állapotok:** a működő, hibás, elavult és ismeretlen információt szöveg és ikon is jelezze, ne kizárólag szín.
- **Etikus tervezés:** kerülni kell a dark pattern megoldásokat, a kényszerített regisztrációt, a félrevezető visszajelzéseket és az olyan felületi nyomást, amely az értékelés beküldésére kényszerít.
- **Vizuális hierarchia ellenőrzése:** a Figma képernyőterveken AI-alapú saliency-előrejelzéssel kell megvizsgálni, hogy a fő információk és elsődleges műveletek kapják-e a megfelelő figyelmet. A tantárgyi gyakorlat része a páros WebGazer-alapú, webkamerás szemmozgás-mérés is; a szándékolt és a mért vizuális hierarchiát össze kell vetni, a módszer korlátait és kutatásetikai feltételeit dokumentálva.

Ezek eredményei a későbbi `05-ui/review.md` fájlban és a Figma UI kit ellenőrzése során rögzíthetők. A vizuális hierarchia vizsgálata nem helyettesíti a felhasználói kutatást, és önmagában nem bizonyítja a használhatóságot.

## 13. A félév végi prototípus és a tesztelés hatóköre

A tantárgyi leírás az első félév céljaként egy **minimális, de végigkattintható prototípust** határoz meg, legalább 5–8 kulcsképernyővel és egy hiánytalanul bejárható fő felhasználói útvonallal. A teljes értékű prototípus továbbfejlesztése, használhatósági tesztelése és portfólióba illeszthető esettanulmánya a leírás szerint a következő félév feladata.

A részletes, hatlépéses projektútmutató ugyanakkor külön teszttervet, teszteredményeket és esettanulmány-fájlokat is felsorol a 6. lépéshez. Emiatt az alábbi munkamegosztást kell követni:

1. **Biztosan szükséges az első félévben:** a 5–8 képernyős, legalább egy fő útvonalon végigkattintható Figma-prototípus és annak rövid bemutatása.
2. **Előkészítendő:** a tesztfeladatok és a tesztelés lehetséges résztvevőinek terve, amennyiben ezt a projektfüzet kéri.
3. **Egyeztetendő az oktatóval:** a tényleges tesztelési eredmények és a 8 diás esettanulmány aktuális féléves leadása, mert a tantárgyi leírás ezeket a következő féléves fejlesztési szakaszhoz is köti.

Teszteredményt, tesztelői visszajelzést vagy előtte–utána javítást csak tényleges teszt elvégzése után szabad dokumentálni.

---

**Kapcsolódó dokumentumok:**
- `01-idea/idea.md`
- `02-research/benchmark.md`
- `02-research/interview-guide.md`
- `03-define/persona.md`
- `03-define/journey-map.md`
- `03-define/problem.md`
- `03-define/insights.md`
- `04-structure/sitemap.md`
