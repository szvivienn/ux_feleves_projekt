# Heurisztikus UI review – Autómosó Check

**Dátum:** 2026.12.29.  
**Vizsgált felület:** a Figma mobilprototípusa (kezdőképernyő, keresés, térképes és listás találatok, összehasonlítás, adatlap, aktuális állapot, üres és hibaállapot).  
**Módszer:** szakértői értékelés a Nielsen-féle 10 használhatósági heurisztika, valamint a kontraszt és az érintési célok ellenőrzése alapján. Ez nem helyettesíti a résztvevőkkel végzett használhatósági tesztet.

**Súlyosság:** 0 – nincs probléma; 1 – kisebb; 2 – közepes; 3 – súlyos.

| # | Heurisztika | Értékelés | Megfigyelés és tervezési válasz |
|---:|---|---|---|
| 1 | A rendszer állapotának láthatósága | Megfelel | Betöltési állapot, frissítési idő és „nincs megerősített adat” jelzés segíti az információ értelmezését. |
| 2 | Egyezés a valós világgal | Megfelel | A felület autómosó-specifikus fogalmakat használ: mosótípus, felszereltség, programok, fizetés és várakozási idő. |
| 3 | Felhasználói kontroll és szabadság | Részben | Visszalépés, overlay-bezárás és térkép/lista váltás elérhető. A keresési szűrők kiválasztása még nem őrzi meg minden esetben a választott értéket. |
| 4 | Következetesség és szabványok | Megfelel | Egységes alsó navigáció, gombstílusok, tipográfia és újrafelhasználható UI-komponensek készültek. |
| 5 | Hibamegelőzés | Megfelel | A nem ellenőrzött adat nem jelenik meg tényként; a demóhelyszínek és a mintajelleg egyértelműen jelölt. |
| 6 | Felismerés az emlékezés helyett | Megfelel | A keresési feltételek, az összehasonlítás szempontjai és a szolgáltatások címkéi láthatók. |
| 7 | Rugalmasság és hatékonyság | Megfelel | Térképes és listás találati nézet, szűrők, adatlap és összehasonlítás támogatja a választást. |
| 8 | Esztétikus és minimalista kialakítás | Megfelel | Mobilon egyoszlopos tartalom, jól elkülönített kártyák és korlátozott színpaletta segíti az áttekintést. |
| 9 | Hibafelismerés és helyreállítás | Megfelel | Az üres és hibaállapot külön képernyőt kapott, újrapróbálási és visszalépési lehetőséggel. |
| 10 | Súgó és dokumentáció | Megfelel | A „Hogyan működik?” overlay röviden bemutatja az alkalmazás fő lépéseit. |

## Hozzáférhetőségi ellenőrzés

- A türkiz (#2DC2C7) gombok fehér felirata 2,18:1 kontrasztot adott. A felirat grafitszínűre (#1A262E) módosult; az új kontraszt 7,09:1.
- A fő kezelőelemek érintési felülete legalább 44 px magas; a találati kártyák teljes felülete kattintható.
- A navigációs és összehasonlító szövegek mérete 12 px-re emelkedett.
- A billentyűzetes fókusz, a képernyőolvasó-címkék és a valós eszközön történő használat a Figma-prototípusból nem igazolható; ezeket a fejlesztett változaton külön ellenőrizni kell.

## Nyitott pontok

1. A keresési szűrők kiválasztott értékeinek tartós megjelenítése és visszaállítása.
2. A várakozási és berendezésállapot-adatok valós forrásának, frissítési gyakoriságának meghatározása.
3. Billentyűzetes és képernyőolvasós ellenőrzés a fejlesztett felületen.

**Összegzés:** a fő felhasználói út és a hibaállapotok prototípusa elkészült. A legfontosabb vizuális hozzáférhetőségi problémát a kontraszt javításával kezeltük. A nyitott pontok fejlesztési és további tesztelési feladatok.