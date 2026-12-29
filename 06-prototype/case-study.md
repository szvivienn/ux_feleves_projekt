# Autómosó Check – esettanulmány

**Termék:** reszponzív, mobilközpontú webalkalmazás  
**Projekt:** UX Design Studies I. · METU Média Design

## Probléma

Az autósoknak több forrásból kell összegyűjteniük az autómosó kiválasztásához szükséges információkat: felszereltség, programok, árak, fizetési módok, várakozási idő és a berendezések aktuális állapota.

## Kutatási alap

A Google Forms kérdőív elemzési metszete 13 választ tartalmaz (2026.12.27.).

- 12 válaszadó használ önkiszolgáló, magasnyomású mosót.
- 9 válaszadó hosszú várakozási időt jelölt problémaként.
- 8 válaszadó előzetesen tájékozódna a felszereltségről.
- 8 válaszadó hasznosnak tartja az ár- és szolgáltatás-összehasonlítást.

A minta kis elemszámú, nem reprezentatív; az eredmények irányadó tervezési inputként szolgálnak.

## Megoldás

Az Autómosó Check térképes és listás keresést, autómosó-specifikus szűrőket, strukturált adatlapot és összehasonlító nézetet kínál. A berendezések állapotát és a várakozást időbélyeggel ellátott jelzések mutatják. Az értékelés és az állapotjelzés önkéntes; a keresés és az összehasonlítás regisztráció nélkül elérhető.

## Információs architektúra

A fő navigáció három pontja: Keresés, Összehasonlítás és Továbbiak. A keresésből érhető el a találati térkép és lista, az autómosó-adatlap, az aktuális állapot, az értékelések és az állapotjelzés.

## Vizuális és interakciós irány

Világos, semleges háttér, grafitszínű szöveg és türkiz kiemelés határozza meg a felületet. A tipográfia Inter; a UI Kit két fő színstílust, két tipográfiai stílust és újrafelhasználható gomb-, beviteli mező-, állapotjelző- és találatikártya-komponenseket tartalmaz. Mobilon alsó navigáció és egyoszlopos tartalom jelenik meg.

## Prototípus állapota

A Figma-fájl négy rendezett oldalt tartalmaz: projektáttekintés, UI Kit, drótvázak, valamint végleges képernyők és prototípus. Elkészült a nyolc alapképernyő, a külön listanézet, a betöltési, üres és hibaállapot, továbbá a fő navigáció és a kapcsolódó overlayek kattintható folyamata.

A prototípus mintahelyszíneket és demo adatokat használ. Nem kapcsolódik backendhez, élő térképszolgáltatáshoz vagy valós idejű adatforráshoz; az útvonaltervezés külső térképszolgáltatást nyit meg.

## Tervezési korlátok és következő lépések

A keresési feltételek kiválasztott értékeinek tartós megjelenítése, a valós állapotadatok forrása és a billentyűzetes/képernyőolvasós ellenőrzés további feladat. A használhatósági tesztet a résztvevőkkel el kell végezni; eredmények, idézetek és feladatsikerességi adatok csak a tényleges teszt után rögzíthetők.