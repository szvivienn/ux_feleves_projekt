# Journey Map – Autómosó Check

**Projektlépés:** 3. Definiálás  
**Állapot:** A 11 anonim kérdőíves válasz alapján összeállított, előzetes felhasználói út

> **Módszertani megjegyzés:** A kérdőív anonim volt, és nem követte végig egy-egy válaszadó teljes autómosó-keresési folyamatát. A térkép ezért az összesített válaszokból kirajzolódó lépéseket és problémákat mutatja be, nem egy konkrét személy megfigyelt útját.

## A felhasználói út

A diagram öt egyszerű lépésben mutatja be, hogyan választ autómosót a felhasználó. A számok a 11 kérdőíves válaszból származnak.

**FigJam-export:** a tanár által kért ötsoros, öt szakaszból álló vizuális Journey Mapet a FigJam-táblán kell elkészíteni, majd `03-define/img/journey-map.png` néven exportálni. A lentebbi egyszerű folyamatábra csak a fő lépéseket foglalja össze; nem helyettesíti ezt az exportot.

```mermaid
flowchart LR
    A["1. AUTÓMOSÁS IGÉNYE<br/>6/11 havonta egyszer mos autót"] 
    B["2. KERESÉS<br/>8/11 többnyire ismert helyet választ"]
    C["3. MÉRLEGELÉS<br/>7/11-nek fontos a jó mosási minőség<br/>7/11-nek fontos a rövid várakozás"]
    D["4. ADATOK ELLENŐRZÉSE<br/>7/11 felszereltséget és várakozást is látna előre"]
    E["5. VÁLASZTÁS ÉS HASZNÁLAT<br/>8/11 tapasztalt már hosszú várakozást"]
    A --> B --> C --> D --> E
```

## Mi nehezíti leginkább a választást?

A választás előtt a válaszadók a felszereltségről, várakozási időről, fizetési lehetőségekről és az aktuális hibákról szeretnének tájékozódni. A leggyakrabban megjelölt használati probléma a hosszú várakozás volt.

- **Felszereltség:** 7/11 válaszadó szeretné előre látni.
- **Várakozási idő:** 7/11 válaszadó szeretné előre látni.
- **Aktuális hibajelzések:** 5/11 válaszadó szeretné látni.
- **Hosszú várakozást már tapasztalt:** 8/11 válaszadó.

## Legrosszabb szakasz

**A legnagyobb nehézséget az információk ellenőrzése és a választás előtti tájékozódás jelenti.**

Ezt az támasztja alá, hogy a felszereltséget és az aktuális várakozási időt 7-7 válaszadó szeretné előre látni, az aktuális hibajelzéseket pedig 5 fő. A választás legnagyobb nehézségeként 4 fő a hosszú várakozást jelölte meg.

**Tervezési lehetőség:** az alkalmazás egy helyen, könnyen összehasonlítható formában mutassa meg az autómosók felszereltségét, árait, fizetési lehetőségeit és aktuális állapotát.

## Gondolatok és érzések

A kérdőív nem kérdezett rá közvetlenül arra, hogy a felhasználók az egyes lépésekben mit gondolnak vagy milyen érzéseket élnek át. Ezeket ezért nem állítom tényként, és nem találok ki hozzájuk idézeteket.

## Kutatási korlátok

A kutatás 11 anonim, önbevalláson alapuló kérdőíves válaszból áll, ezért nem reprezentatív. A teljes felhasználói út közvetlen megfigyelése nem történt meg. A térkép előzetes, kérdőíves adatokból készített összefoglaló; kvalitatív interjúkkal és megfigyeléssel később tovább pontosítható.

**Kutatási forrás:** „Autómosó-használati szokások – UX-kutatás”, Google Forms, 11 anonim kitöltés.

**Kapcsolódó dokumentumok:** `03-define/insights.md`, `03-define/persona.md` és `03-define/problem.md`.
