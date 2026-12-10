

# Oldaltérkép – Autómosó Check

**Projektlépés:** 4. Struktúra  
**Állapot:** Előzetes információs architektúra, FigJam-kártyarendezéssel pontosítandó

## 1. A fő felhasználói feladat

A felhasználó találjon egy számára megfelelő autómosót, tudja összehasonlítani a lehetőségeket, majd megtekinthesse a kiválasztott hely részletes adatait és értékeléseit.

## 2. Képernyők és tartalmuk

### 01 – Keresés és felfedezés

**Tartalom:**
- Keresőmező.
- Térképes megjelenítés.
- Közeli autómosók jelölése.
- Találatok listája.

**Műveletek:**
- Keresés hely vagy település alapján.
- Találat kiválasztása.
- Szűrés megnyitása.

### 02 – Szűrés

**Tartalom:**
- Autómosó típusa.
- Felszereltség.
- Porszívó elérhetősége.
- Meleg- és hideg vizes mosás.
- Fizetési lehetőségek.

**Műveletek:**
- Szűrési feltételek kiválasztása.
- Szűrés alkalmazása.
- Feltételek törlése.

### 03 – Találati lista

**Tartalom:**
- Autómosók neve és helye.
- Távolság.
- Összesített értékelés.
- Fontos szolgáltatások és felszereltség.

**Műveletek:**
- Találatok áttekintése.
- Találatok összehasonlítása.
- Autómosó adatlapjának megnyitása.

### 04 – Autómosó adatlapja

**Tartalom:**
- Név és cím.
- Nyitvatartás.
- Autómosó típusa.
- Szolgáltatások és felszereltség.
- Fizetési információk.
- Összesített értékelés.

**Műveletek:**
- Adatok megtekintése.
- Útvonal megnyitása.
- Értékelések megtekintése.

### 05 – Értékelések

**Tartalom:**
- Összesített pontszám.
- Kategóriánkénti értékelések.
- Felhasználói vélemények.

**Műveletek:**
- Értékelések áttekintése.
- Vélemények összehasonlítása.
- Új értékelés kezdeményezése.

### 06 – Értékelés beküldése

**Tartalom:**
- Értékelési kategóriák.
- Pontozási lehetőség.
- Szöveges vélemény.

**Műveletek:**
- Kategóriák pontozása.
- Vélemény megadása.
- Értékelés beküldése.

*A helyszínhez kötött értékelés a koncepció tervezett eleme; technikai megvalósítása később pontosítandó.*

### 07 – Települési rangsor

**Tartalom:**
- Települések szerinti csoportosítás.
- Autómosók rangsora.
- Összesített értékelések.

**Műveletek:**
- Település kiválasztása.
- Rangsor áttekintése.
- Autómosó adatlapjának megnyitása.

## 3. Navigációs minta

**Előzetes javaslat:** hierarchikus navigáció, keresési és rangsoroldali belépési lehetőséggel.

A fő felhasználói út a keresésből indul, a találatokhoz, majd az autómosó adatlapjához és az értékelésekhez vezet. A települési rangsor külön belépési pontként kapcsolódik a rendszerhez.

**Indoklás:** a keresés, az összehasonlítás és az adatlap megtekintése egymásra épülő feladatok. A rangsor ettől elkülönülő összehasonlítási lehetőség.

## 4. A kártyarendezés eredménye

**FigJam-tábla:** ux-research-szucs-vivien

A végleges képernyőcsoportokat és a navigációs mintát a FigJam-kártyarendezés után kell ellenőrizni és pontosítani.

