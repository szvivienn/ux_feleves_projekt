# Autómosó Check – előzetes esettanulmány

**Hallgató:** Szűcs Vivien  
**Kurzus:** UX Design Studies I. · METU Média Design  
**Termék:** reszponzív webalkalmazás, mobilhasználatra optimalizálva  
**Státusz:** előzetes koncepció- és felületterv; a 13 válaszos kérdőíves kutatás rendelkezésre áll, a végleges Figma-exportok, a kattintható prototípus és a felhasználói tesztelés még hátravan.

## 1. A probléma

Az autómosót választó autósoknak gyakran több, különböző helyen található információból kell eldönteniük, hogy egy adott mosó megfelelő-e. A döntéshez fontos lehet a felszereltség, a mosási programok, az ár, a fizetési mód, az aktuális várakozás és a berendezések működése.

## 2. Kutatási alap

A Google Forms 2026. december 27-én megosztott Összegzés-nézete 13 választ mutat. A diagramok alapján 12 válaszadó használ önkiszolgáló, magasnyomású autómosót; 9 fő jelölt hosszú várakozással kapcsolatos tapasztalatot; a felszereltséget 8, az aktuális várakozási időt 7 fő szeretné előre látni. A minta nem reprezentatív. A kutatás a kurzus oktatójával egyeztetett kérdőíves módszerrel készült, személyes interjúk helyett.

## 3. Termékcél

Az Autómosó Check egyetlen, mobilon is kényelmesen használható reszponzív webfelületen teszi áttekinthetővé az autómosók keresését, felszereltségét, fizetési módjait, árait és elérhető friss állapotinformációit. A keresés és összehasonlítás regisztráció nélkül használható; az értékelés önkéntes.

## 4. Információs architektúra

A fő navigáció három pontja: Keresés, Összehasonlítás, Profil. A keresésből nyílik a találati lista, az adatlap, az aktuális állapot, az értékelés és az értékelésbeküldés. Az aloldalakról minden esetben vissza lehet térni a korábbi képernyőre a keresési állapot megőrzésével.

## 5. Vizuális és interakciós terv

A felület sötétkék és grafit alapszínt használ türkiz kiemeléssel, világos tartalmi kártyákkal és egyszerű ikonokkal. A mobilnézet alsó navigációt, egyoszlopos tartalmat és felnyíló szűrőpanelt alkalmaz; asztali nézetben a navigáció a fejlécbe kerül, a térkép és lista egymás mellett is megjelenhet.

A hiányzó adatot nem helyettesítjük becsléssel. A közösségi jelzésekhez időbélyeg és frissességi állapot tartozik. A jelen bemutatóban a helyszínadatok minták, nem valós autómosó-adatok.

## 6. Prototípus

Az első bemutató prototípus nyolc fő képernyőcsoportot szemléltet: keresés, találatok, adatlap, összehasonlítás, aktuális állapot, értékelések, értékelés beküldése, profil. A helyi HTML-előnézet mintahelyszíneket használ, nem kapcsolódik backendhez vagy élő térképszolgáltatáshoz, és nem helyettesíti a végleges, kattintható Figma-prototípust. A Figma-prototípus még összeállítandó a megadott tervfájlban. A helyi HTML-előnézet képernyőképei és az előzetes esettanulmány PDF elkészültek, de bináris fájlként még nincsenek feltöltve a GitHub-repositoryba.

## 6/A. Előzetes vizuális mellékletek

A helyi HTML-előnézethez asztali és mobil képernyőképek, valamint egy nyolcoldalas előzetes esettanulmány PDF készült. Ezek a bináris fájlok még nincsenek feltöltve a `06-prototype/` mappába. A képek és a PDF a fejlesztési állapotot dokumentálják; nem jelentenek befejezett Figma-prototípust vagy tesztelt terméket.

## 7. Heurisztikus ellenőrzés

A tervezői review hat fő kockázatot azonosított, közülük a legmagasabb súlyosságú a frissesség nélküli aktuális állapotadat. A terv ezt időbélyeggel és az ismeretlen adat egyértelmű jelölésével kezeli. A mobilos összehasonlítás, visszalépés, színfüggetlen állapotjelzés és vendégként használható keresés is bekerült a specifikációba.

## 8. Korlátok és következő validáció

A 13 válaszos kérdőív kis mintájú és nem reprezentatív; a kurzus oktatójával egyeztetett módszer szerint ez szolgált a személyes interjúk helyett a kutatási alapul. A következő tervezési lépés a 13 válaszos diagramokkal kiegészített FigJam affinitástérkép és journey map véglegesítése, a FigJam user flow elkészítése, majd a Figma 6–8 képernyős, végigkattintható fő útvonal létrehozása. A használhatósági teszt eredményei csak tényleges tesztelés után rögzíthetők.

**A dokumentum előzetes esettanulmány, nem kész, teszteredményekkel igazolt case study.**
