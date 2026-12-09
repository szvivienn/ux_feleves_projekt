# Autómosó Check – Benchmark

**Projekt:** Autómosó Check  
**Vizsgálat tárgya:** helykeresés, helyadatlapok és a döntést támogató visszajelzések  
**Fájl helye:** `02-research/benchmark.md`  
**Képernyőképek helye:** `02-research/img/`

> **A dokumentum státusza:** a korábbi vizsgálati jegyzetek rendezett, átdolgozott változata. A jelenleg feltöltött Google Maps- és IMO-képek asztali webnézetek, ezért a tanári előírás teljesítéséhez mobilnézetben (Chrome DevTools / Device Mode) újra kell készíteni őket. A lenti ábrahelyek és fájlnevek maradhatnak: az új képekkel a meglévő fájlokat kell majd lecserélni. A Budicheck-képek a hivatalos weboldal funkcióbemutatójáról készültek, nem az alkalmazás teljes használati folyamatáról.

---

## 1. A kutatás célja és módszere

A benchmark célja annak feltárása, hogy a vizsgált digitális szolgáltatások hogyan támogatják a felhasználót egy hely megtalálásában, a hely adatainak megismerésében és a használhatóság megítélésében. Az eredmények az Autómosó Check keresési, adatlap- és értékelési funkcióinak megtervezéséhez adnak kiindulópontot.

### Vizsgált szolgáltatások

1. **Google Maps** – általános helykeresés, adatlapok és felhasználói értékelések.
2. **IMO Car Wash** – autómosó-hálózati telephelykeresés és szolgáltatásinformációk.
3. **Budicheck** – közösségi helykeresési és állapot-/minőségértékelési UX-referencia, más szolgáltatási területről.

### Közös feladatlogika

**Feladat:** Keress egy helyet a megadott területen, nyisd meg a kiválasztott hely adatlapját vagy állapotnézetét, majd ellenőrizd azokat az információkat és visszajelzéseket, amelyek segítenek eldönteni, hogy megfelelő-e a hely.

A Google Maps és az IMO Car Wash esetében a vizsgált konkrét feladat autómosó megtalálása Budapest XI. kerületében. A Budicheck eltérő szolgáltatási területű, ezért ott a helykeresési és értékelési mintákat vizsgáltuk. **A Budichecket közvetett UX-referenciaként kezeljük, nem közvetlen autómosó-versenytársként.** Emiatt a kattintásszáma nem hasonlítható össze a másik két szolgáltatáséval.

### Az összehasonlítás szempontjai

- Keresés és térképes megjelenítés.
- Találati lista és helyadatlap.
- A döntéshez szükséges információk elérhetősége.
- Szűrési lehetőségek.
- Értékelések, felhasználói visszajelzések és aktuális állapotjelzések.
- Használhatóság és a feladat elvégzéséhez szükséges koppintások.

### Módszertani megjegyzés

A Google Maps és az IMO Car Wash korábbi kattintásszámai eltérő kiinduló állapotból származnak: a Google Maps esetében a számlálás a már betöltött találati listától, az IMO esetében a weboldal főoldaláról indult. Ezért a jelenlegi 4 és 5 koppintás **nem tekinthető teljesen összehasonlítható mérésnek**. A végleges mérésnél mindkét feladatot a keresés megkezdésétől kell újramérni, azonos mobilnézetben.

---

## 2. Összehasonlító táblázat

| Vizsgálati szempont | Google Maps | IMO Car Wash | Budicheck |
|---|---|---|---|
| Szolgáltatás jellege | Általános helykereső és értékelő felület | Autómosó-hálózat telephelykeresője | Közösségi illemhely-kereső és értékelő alkalmazás |
| Keresés | Szöveges helykeresés | Település és irányítószám megadása | Helyalapú keresés bemutatva |
| Térkép és lista | Térkép és találati lista együtt | Térkép és telephelylista együtt | Térképes helyszínmegjelenítés bemutatva |
| Helyadatok | Alapadatok, fotók, értékelések | Cím, nyitvatartás, szolgáltatáslista, fotó | Helypontszám és állapotjelzés a bemutatott funkciókban |
| Szűrés | Nyitvatartás és további általános szűrők | A vizsgált keresőben kevés részletes szolgáltatásszűrő | A webes bemutató alapján nem értékelhető autómosó-szűrés |
| Értékelés | 1–5 csillagos helyértékelések és szöveges vélemények | Márkaszintű szöveges ajánlások; nem látható telephelyenkénti pontozás | 1–10-es, színkódolt pontozási rendszer bemutatva |
| Aktuális állapot | Nyitvatartás és népszerű időszakok | Nyitvatartás | LIVE állapotjelzések bemutatva |
| Koppintások | 4 – előzetes adat, a betöltött találati listától | 5 – előzetes adat, a főoldaltól | Nem mértük az alkalmazásban végrehajtott közös feladatot |
| Összehasonlíthatóság | Közvetlenül releváns helykeresési példa | Közvetlenül releváns autómosó-keresési példa | Közvetett UX-referencia; eltérő szolgáltatási terület és nem tesztelt appfolyamat |

---

## 3. Google Maps

### 3.1. Vizsgált feladat

**Autómosó keresése Budapest XI. kerületében, a MOL kézi autómosó adatlapjának és értékeléseinek megtekintése.**

### 3.2. A vizsgálat menete

1. A „autómosó, Budapest XI.” keresés eredményeinek megjelenítése.
2. A MOL kézi autómosó kiválasztása a találati listából.
3. A hely adatlapjának és értékeléseinek megnyitása.
4. A vélemények rendezése a legalacsonyabb értékelések szerint.

**Rögzített koppintásszám:** 4. A számlálás a már betöltött találati listától indult, ezért a keresés megkezdésétől számított végleges értéket mobilnézetben még újra kell mérni.

### 3.3. Képernyőképek a vizsgálati folyamatról

**1. ábra – Találati lista és térkép.** A térkép és a lista egyidejűleg segíti a közeli alternatívák áttekintését.

<p align="center"><img src="img/01-google-maps-01-talalati-lista.PNG" alt="Google Maps – találati lista és térkép" width="920"></p>

**2. ábra – A kiválasztott autómosó adatlapja.** Az adatlap egy helyen jeleníti meg a helyszín alapadatait és a kapcsolódó tartalmakat.

<p align="center"><img src="img/01-google-maps-02-adatlap.PNG" alt="Google Maps – MOL autómosó adatlapja" width="920"></p>

**3. ábra – Értékelések és rendezés.** A felhasználó áttekintheti az értékelési eloszlást, és rendezheti a véleményeket.

<p align="center"><img src="img/01-google-maps-03-velemenyek.PNG" alt="Google Maps – értékelések" width="920"></p>

**4. ábra – Alacsony értékelésű vélemények.** A negatív visszajelzések konkrét problémákra hívják fel a figyelmet.

<p align="center"><img src="img/01-google-maps-04-negativ-velemenyek.PNG" alt="Google Maps – negatív vélemények" width="920"></p>

### 3.4. Ami jól működik

1. **Térkép és lista együtt:** a felhasználó térben és listanézetben is össze tudja hasonlítani a közeli lehetőségeket.
2. **Részletes helyadatlap:** a cím, a fotók, az alapinformációk és a vélemények egy helyen érhetők el.
3. **Kereshető és rendezhető értékelések:** a felhasználó a saját szempontjai szerint vizsgálhatja meg a visszajelzéseket.

### 3.5. Hiányosságok az Autómosó Check feladatához képest

1. **Nincs autómosó-specifikus felszereltségi adatstruktúra:** például a porszívó, a meleg víz vagy az egyes mosóberendezések állapota nem jelenik meg egységes, szűrhető mezőként.
2. **Nem láthatók strukturált fizetési információk:** a készpénzes, bankkártyás vagy egyéb fizetési lehetőségek nem minden helyszínnél hasonlíthatók össze egységesen.
3. **A helyszíni használat nincs az értékelés beküldéséhez kötve:** a vizsgált felületen nem látható olyan kötelező helyszíni ellenőrzés, amely az Autómosó Check koncepciójának része lenne.

### 3.6. Helyszínszintű felhasználói visszajelzések

A vizsgált MOL kézi autómosó adatlapján szereplő negatív vélemények közül két példa:

> „A magasnyomású programnak akkora a víz nyomása, mint más mosók vizes programjának kb.”

> „A kézi kefe önmagában sem alkalmas arra, amire való lenne.”

Ezek **Google Maps-helyszínértékelések**, nem a Google Maps alkalmazás-áruházi értékelései. A szolgáltatás minőségével kapcsolatos helyi tapasztalatokat mutatják.

### 3.7. Átvehető megoldások

- Térképes és listás találatok egyidejű megjelenítése.
- Gyorsan áttekinthető, fotókkal kiegészített helyadatlap.
- Értékelések keresése és rendezése.

### 3.8. Az Autómosó Check számára azonosított lehetőség

- Autómosó-típus és felszereltség szerinti szűrés.
- Kategóriánkénti minőségértékelés.
- A helyszíni használathoz kötött értékelés.

---

## 4. IMO Car Wash

### 4.1. Vizsgált feladat

**Autómosó keresése Budapesten, a Hamzsabégi úti telephely megtalálása és adatlapjának megtekintése.**

### 4.2. A vizsgálat menete

1. A weboldal főmenüjének megnyitása.
2. A keresési lehetőség kiválasztása.
3. A keresési adatok megadása és a budapesti találatok megjelenítése.
4. A Hamzsabégi úti telephely kiválasztása.
5. A telephely adatlapjának megnyitása.

**Rögzített koppintásszám:** 5 a korábban megfigyelt útvonalon. A végleges, Google Maps-szel összevethető értéket mobilnézetben, egységes kezdőállapotból újra kell mérni.

### 4.3. Képernyőképek a vizsgálati folyamatról

**5. ábra – Oldalmenü és navigáció.** A keresési funkció a főmenüből érhető el.

<p align="center"><img src="img/02-imo-car-wash-02-menu.PNG" alt="IMO Car Wash – oldalmenü" width="920"></p>

**6. ábra – Keresőfelület.** A keresés település vagy irányítószám megadásával indítható.

<p align="center"><img src="img/02-imo-car-wash-03-kereso-kepernyo.PNG" alt="IMO Car Wash – keresőképernyő" width="920"></p>

**7. ábra – Keresési találatok.** A lista a térképes megjelenítéssel együtt mutatja a telephelyeket.

<p align="center"><img src="img/02-imo-car-wash-04-keresesi-talalat.PNG" alt="IMO Car Wash – keresési találatok" width="920"></p>

**8. ábra – Hamzsabégi úti telephely adatlapja.** A kiválasztott helyszínnél fénykép, cím, nyitvatartás és szolgáltatáslista látható.

<p align="center"><img src="img/02-imo-car-wash-01-hamzsa-adatlap.PNG" alt="IMO Car Wash – Hamzsabégi úti adatlap" width="920"></p>

### 4.4. Telephelyadatok – Hamzsabégi út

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

### 4.5. Vélemények

Az IMO külön véleményoldalán rövid, márkaszintű szöveges ajánlások jelennek meg. A vizsgált felületen nem látható telephelyenkénti csillagos értékelési összesítő vagy kategóriánkénti pontozás.

**9. ábra – Az IMO véleményoldala.** A visszajelzések márkaszintűek, nem a Hamzsabégi úti telephelyhez kötődnek.

<p align="center"><img src="img/02-imo-car-wash-05-velemenyek.PNG" alt="IMO Car Wash – véleményoldal" width="920"></p>

### 4.6. Ami jól működik

1. **Egyszerű telephelykeresés:** település vagy irányítószám megadásával indítható.
2. **Térkép és lista együtt:** a találatok térben és listában is áttekinthetők.
3. **Részletes telephelyadatlap:** fénykép, nyitvatartás és szolgáltatáslista segíti a tájékozódást.

### 4.7. Hiányosságok az Autómosó Check feladatához képest

1. **Korlátozott szolgáltatásszűrés:** a vizsgált keresési felületen nem láthatók részletes, például felszereltség szerinti szűrők.
2. **Hiányzó ár- és fizetési részletek:** a telephely adatlapján a mosási szolgáltatások felsorolása mellett nem jelenik meg összehasonlítható ár- és fizetési információ.
3. **Nem telephelyspecifikus értékelések:** a külön véleményoldal rövid márkaszintű ajánlásokat mutat, nem egyes telephelyek részletes, kategóriánkénti értékelését.

### 4.8. Átvehető megoldások

- Település- és irányítószám-alapú keresés.
- Térképes és listás találatok összekapcsolása.
- Nyitvatartás és szolgáltatások megjelenítése a telephely adatlapján.

### 4.9. Az Autómosó Check számára azonosított lehetőség

- Részletes, felszereltség szerinti szűrés.
- Telephelyenkénti, kategóriákra bontott értékelés.
- Átlátható, összehasonlítható ár- és fizetési információk.

---

## 5. Budicheck – közvetett UX-referencia

### 5.1. A referencia jellege és vizsgálati korlátja

A Budicheck nem autómosó-kereső, hanem közösségi helykeresési és értékelési szolgáltatás. Azért került a vizsgálatba, mert a helyszínhez kötött visszajelzések, a gyors pontozás, a térképes keresés és az aktuális állapotjelzések UX-megoldásai átültethetők lehetnek az Autómosó Check koncepciójába.

A rendelkezésre álló képek a hivatalos weboldal funkcióbemutató oldalairól készültek. Ezek alapján a funkciók vizuális és koncepcionális megoldásai elemezhetők, de **nem állítható, hogy az alkalmazás teljes feladatfolyamatát ténylegesen végigteszteltük**. Koppintásszámot ezért nem rögzítettünk.

### 5.2. Értékelési rendszer

A bemutatott felület 1–10 közötti értékelési skálát használ. A pontszámhoz szín és rövid minősítési kategória társul, így a visszajelzés egy pillantással értelmezhető.

**10. ábra – Az interaktív 1–10-es értékelőskála középső állapota.** Egy kép elegendő a teljes skála, a színátmenet és a pontszámhoz rendelt kategória bemutatására; a többi pontállapotot nem ismételjük meg.

<p align="center"><img src="img/03-budicheck-02-ertekelo-csuszka-5-pont.PNG" alt="Budicheck – 1–10-es értékelőskála" width="920"></p>

### 5.3. Helykeresés és aktuális állapot

A weboldal bemutatja a térképes helykeresést, a helyszínekhez társított pontozást, az SOS gyorskeresést és a LIVE állapotjelzéseket.

**11. ábra – LIVE állapotjelzés.** A bemutatott minták között szerepel a tiszta, koszos, papír nélküli, sorban álló vagy zárva tartó hely jelzése.

<p align="center"><img src="img/03-budicheck-web-04-live.PNG" alt="Budicheck – LIVE állapotjelzés" width="920"></p>

**12. ábra – SOS gyorskeresés.** A bemutató a legközelebbi nyitott hely, a távolság és az útvonal megjelenítését szemlélteti.

<p align="center"><img src="img/03-budicheck-web-05-sos-gyorskereses.PNG" alt="Budicheck – SOS gyorskeresés" width="920"></p>

**13. ábra – A használati folyamat bemutatása.** A weboldal háromlépéses áttekintése a térképes tájékozódást és a közösségi értékelést kapcsolja össze.

<p align="center"><img src="img/03-budicheck-web-06-mukodes.PNG" alt="Budicheck – hogyan működik" width="920"></p>

### 5.4. Ami a vizsgált mintákban jól működik

1. **Gyors, könnyen értelmezhető pontozás:** a 1–10-es skála egyértelmű vizuális visszajelzést ad.
2. **Színkódolt értékelés:** a szín és a szöveges kategória együtt gyorsítja az eredmény értelmezését.
3. **Aktuális állapot és sürgős keresés:** a LIVE és SOS funkciók a pillanatnyi használhatóság megítélését támogatják.

### 5.5. Korlátok az Autómosó Check szempontjából

1. **Eltérő szolgáltatási terület:** a Budicheck illemhelyekhez kapcsolódik, ezért autómosó-specifikus információkat nem tartalmaz.
2. **A bemutatóoldal nem helyettesíti az alkalmazás tesztjét:** a teljes keresési és értékelési folyamat tényleges használhatósága a rendelkezésre álló weboldalképekből nem állapítható meg.
3. **A pontszám nem autómosó-kategóriákra bontott:** a bemutatott skála általános helyminősítést jelenít meg; az Autómosó Check számára külön mosási, felszereltségi és tisztasági kategóriák lehetnek relevánsak.

### 5.6. Átvehető UX-megoldások

- Egyértelmű, könnyen kezelhető értékelési skála.
- Színkódolt minősítés, amely szöveges kategóriával is társul.
- Aktuális állapotjelzések és gyors, helyalapú keresés.

---

## 6. Összegzett következtetések

A három vizsgált szolgáltatás eltérő hangsúlyokkal támogatja a helykeresést és a döntést. A Google Maps erőssége az általános helyadatok és közösségi értékelések összekapcsolása. Az IMO Car Wash az autómosó-hálózat saját telephelykeresését, nyitvatartását és szolgáltatáslistáját teszi elérhetővé. A Budicheck közvetett UX-referenciaként az egyszerű pontozás, a színkódolt visszajelzés és az aktuális állapotjelzés megoldásait mutatja.

### 6.1. Átvehető minták

- Térképes és listás találatok egyidejű megjelenítése.
- Gyorsan áttekinthető, fotókkal és alapadatokkal kiegészített telephely-adatlap.
- Szolgáltatások és nyitvatartás strukturált megjelenítése.
- Könnyen értelmezhető, kategóriánkénti pontozás és színkódolt minősítés.
- Aktuális állapotinformációk jól látható jelzése.

### 6.2. Hiányok és lehetőségek az Autómosó Check számára

1. **Részletes felszereltségi szűrés:** porszívó, meleg és hideg víz, magasnyomású mosó, habkefe és egyéb berendezések elérhetősége.
2. **Autómosó-típus szerinti szűrés:** kézi, önkiszolgáló és automata mosók elkülönítése.
3. **Átlátható fizetési információk:** készpénz, bankkártya és egyéb fizetési lehetőségek jelzése.
4. **Kategóriánkénti minőségértékelés:** mosási eredmény, berendezések állapota, tisztaság, ár-érték arány és használhatóság.
5. **Helyszínhez kötött visszajelzés:** a tényleges helyszíni használatot igazoló értékelési folyamat.
6. **Aktuális működési információk:** hibás vagy szabad berendezések, várakozási idő és egyéb, a használatot befolyásoló körülmények.
7. **Településenkénti összehasonlítás:** a felhasználó számára releváns helyi alternatívák rangsora.

---

## 7. A benchmark lezárása előtt elvégzendő ellenőrzések

- [ ] Google Maps-folyamat újramérése mobilnézetben, a keresés megkezdésétől a célig.
- [ ] IMO Car Wash-folyamat újramérése ugyanabban a mobilnézetben, a keresés megkezdésétől a célig.
- [ ] Budicheck alkalmazás tényleges tesztelése mobilon, ha továbbra is a három vizsgált szolgáltatás között marad; a weboldali bemutató csak kiegészítő referencia.
- [ ] Minden feladatlépésről mobilnézetű képernyőkép készítése és mentése a `02-research/img/` mappába.
- [ ] Két, bizonyíthatóan 1 vagy 2 csillagos App Store- vagy Google Play-értékelés szó szerinti idézetének rögzítése. A jelenlegi IMO-idézeteknél az egyedi csillagérték nem igazolt, ezért azok önmagukban még nem teljesítik ezt a pontot.
- [ ] A végleges kattintásszámok és az összehasonlító táblázat frissítése.

## Források

- Google Maps: https://maps.google.com/
- Google Maps – Google Play-adatlap és alkalmazásértékelések: https://play.google.com/store/apps/details?id=com.google.android.apps.maps
- IMO Car Wash Magyarország: https://www.imocarwash.com/hu/
- IMO Car Wash HU – Google Play: https://play.google.com/store/apps/details?id=com.imocarwash.hungary
- IMO Car Wash HU – App Store értékelések: https://apps.apple.com/hu/app/imo-car-wash-hu/id1517435537?platform=iphone&see-all=reviews
- Budicheck hivatalos weboldal: https://budicheck.app/
- Budicheck – Google Play: https://play.google.com/store/apps/details?id=hu.budicheck.app
- Budicheck – App Store értékelések: https://apps.apple.com/hu/app/budicheck-toilet-map/id6775079966?platform=iphone&see-all=reviews
