# UI review – Autómosó Check

**Projektlépés:** 5. Felület  
**Állapot:** első, önálló heurisztikus ellenőrzés az AI-val támogatott UI-munkaváltozatok és a helyi HTML-előnézet alapján. A vizuális képek nem Figma-exportok; felhasználói teszt még nem történt.

## Kapcsolódó vizuális munkaváltozatok

- [Előzetes UI kit](img/ui-kit.png)
- [Előzetes képernyőtervek](img/screens.png)

Ezek a képek a vizuális irányt és a heurisztikus ellenőrzés alapját dokumentálják. A Figma UI kit, komponensvariánsok, 5–8 végleges képernyő és azok natív exportjai még elkészítendők.

## Vizsgált szempontok

Az ellenőrzés a Nielsen-féle használhatósági heurisztikák, az érthető állapot-visszajelzés, a következetesség, a hibamegelőzés és az alapvető WCAG-hozzáférhetőség szempontjait használja. Ez szakértői/tervezői ellenőrzés, nem empirikus felhasználói teszt.

| # | Megállapítás | Súlyosság (0–3) | Javítás / jelenlegi állapot |
|---:|---|---:|---|
| 1 | Az aktuális várakozási idő vagy berendezéshiba könnyen félrevezető lehet, ha nem látszik az adat frissessége. | 3 | Javítva a tervben: minden állapotjelzéshez időbélyeg és forrásstátusz tartozik; hiányzó adatnál „Nincs megerősített adat” látszik. |
| 2 | A mobilos összehasonlító táblázat vízszintes görgetése nehézkes lenne. | 2 | Javítva a sitemap specifikációban: mobilon egymás alatti, egységes összehasonlító sorok; asztali nézetben táblázat. |
| 3 | Az adatlap, az értékelés és a profil folyamataiból elveszhet a keresési kontextus. | 2 | Javítva: következetes vissza gomb, böngésző-vissza támogatás, korábbi keresés/szűrő/kiválasztás megőrzése. |
| 4 | A státuszok szín alapján önmagukban nem lennének mindenki számára érthetők. | 2 | Javítva: szöveges címke és ikon társul a színekhez; kontrasztellenőrzés a UI kitben előírt. |
| 5 | A regisztráció kényszerítése a böngészés előtt felesleges akadály lenne. | 2 | Javítva: vendégként is elérhető keresés, szűrés, adatlap, összehasonlítás és értékelés-olvasás. |
| 6 | A szűrők és az elsődleges műveletek túl sok választási lehetőséget mutathatnak egyszerre. | 1 | Mérsékelve: három fő navigációs pont; a részletes szűrők külön panelen, a gyakoriak gyorsszűrőként jelennek meg. |

## Nyitott ellenőrzési feladatok

- A színpárok tényleges kontrasztarányának ellenőrzése a Figma UI kitben.
- Billentyűzetes fókuszsorrend és képernyőolvasó-címkék vizsgálata a tényleges prototípuson.
- AI-alapú saliency-előrejelzés és a tantárgyi gyakorlat szerinti WebGazer-összevetés dokumentálása.
- Legalább egy valós felhasználói útvonal tesztelése résztvevőkkel; a teszt eredményei ettől a heurisztikus review-tól elkülönítendők.

**Összegzés:** a súlyosság 3-as, legnagyobb kockázatot a frissesség nélküli működési információ jelenti. A jelen tervben ezt időbélyeggel és az ismeretlen adatok egyértelmű jelölésével kezeltük. A javítás ellenőrzése tényleges prototípusban még szükséges.
