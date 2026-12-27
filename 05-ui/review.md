# Heurisztikus UI review – Autómosó Check

Az előzetes felületterv értékelése a Nielsen-féle használhatósági heurisztikák, az állapot-visszajelzés, a következetesség és az alapvető hozzáférhetőség alapján.

| # | Megállapítás | Súlyosság (0–3) | Tervezési válasz |
|---:|---|---:|---|
| 1 | Az aktuális várakozási vagy hibainformáció félrevezető lehet frissítési idő nélkül. | 3 | Időbélyeg, forrásstátusz és egyértelmű hiányzóadat-jelzés. |
| 2 | A mobilos összehasonlító táblázat vízszintes görgetése nehézkes. | 2 | Mobilon egymás alatti, azonos szempontú összehasonlító sorok. |
| 3 | Navigáció közben elveszhet a keresési kontextus. | 2 | Következetes visszalépés és a keresés/szűrők megőrzése. |
| 4 | A szín önmagában nem elég az állapotok megkülönböztetéséhez. | 2 | Szöveges címke és ikon a szín mellett. |
| 5 | A kötelező regisztráció akadályozná az elsődleges feladatot. | 2 | Keresés, adatlap, összehasonlítás és értékelésolvasás vendégként. |
| 6 | Túl sok szűrő vagy elsődleges művelet terhelheti a felületet. | 1 | Három fő navigációs pont; részletes szűrők külön panelen. |

## Ellenőrzési szempontok

- Szöveg- és háttérkontraszt.
- Billentyűzetes fókuszsorrend és jól azonosítható fókuszállapot.
- Képernyőolvasó számára értelmezhető címkék.
- A hiányzó, elavult és hibás állapotok következetes megjelenítése.

**Összegzés:** a legnagyobb tervezési kockázat a frissesség nélküli működési információ. A specifikáció időbélyeggel és az ismeretlen adatok egyértelmű jelölésével kezeli ezt. A megoldások végső ellenőrzése a kész UI-n szükséges.