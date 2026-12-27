# Információs architektúra – Autómosó Check

**Platform:** mobilközpontú, reszponzív webalkalmazás.

## Navigáció

- **Keresés:** helymegadás, térkép, találatok és szűrők.
- **Összehasonlítás:** kiválasztott autómosók adatainak összevetése.
- **Profil:** bejelentkezés, saját értékelések és fiókbeállítások.

## Képernyők

| # | Képernyő | Tartalom és fő művelet |
|---:|---|---|
| 01 | Keresés | Hely megadása, aktuális hely használata, térkép/lista megnyitása. |
| 02 | Találatok és szűrők | Találatkártyák, távolság, típus, felszereltség, fizetés, ár és rendezés. |
| 03 | Összehasonlítás | Kiválasztott autómosók szolgáltatásainak és adatainak egymás melletti megjelenítése. |
| 04 | Autómosó-adatlap | Cím, nyitvatartás, programok, felszereltség, árak, fizetés és értékelések. |
| 05 | Aktuális állapot | Berendezések működése, hibajelzések, várakozási információ és frissítési idő. |
| 06 | Értékelések | Összesített és kategóriánkénti pontszámok, szöveges vélemények. |
| 07 | Értékelés beküldése | Kategóriapontozás, szöveges visszajelzés és elküldés. |
| 08 | Profil | Regisztráció, bejelentkezés, jelszó-visszaállítás és saját értékelések kezelése. |

## Fő felhasználói folyamat

1. Hely megadása vagy aktuális hely használata.
2. Keresési kérés betöltése.
3. Találatok megjelenítése térképen és listában.
4. Szűrés és rendezés.
5. Autómosó-adatlap megnyitása.
6. Szükség esetén összehasonlítás.
7. Helyszín kiválasztása és útvonal megnyitása külső navigációban.

```mermaid
flowchart TD
    A["Keresés"] --> B["Betöltés"]
    B -->|Találatok| C["Találati lista és térkép"]
    B -->|Nincs találat| D["Üres állapot"]
    B -->|Hiba| E["Hibaállapot"]
    D -->|Keresés módosítása| A
    E -->|Újrapróbálás vagy kézi helymegadás| A
    C -->|Találat kiválasztása| F["Autómosó-adatlap"]
    F -->|Összehasonlítás| G["Összehasonlítás"]
    G -->|Helyszín kiválasztása| H["Kiválasztott autómosó"]
    H -->|Külső útvonaltervezés| I["Navigáció"]
```

## Állapotok és visszajelzések

| Állapot | Rendszerválasz |
|---|---|
| Betöltés | Folyamatjelzés a térkép és a lista helyén. |
| Üres találat | Keresés módosítása vagy szűrők törlése. |
| Hiba | Érthető hibaüzenet, újrapróbálás és kézi helymegadás. |
| Hiányzó adat | „Nincs megerősített adat” vagy „Jelenleg nem érhető el”. |
| Elavult állapot | Az utolsó frissítés idejének egyértelmű megjelenítése. |
| Siker | Találati lista, adatlap vagy elküldött értékelés visszaigazolása. |

## Jogosultságok

**Vendég:** keresés, szűrés, adatlap, összehasonlítás, aktuális állapot és értékelések olvasása.

**Regisztrált felhasználó:** vendégfunkciók, értékelésküldés, saját értékelések szerkesztése és törlése, profilkezelés.

## Reszponzív viselkedés

- Mobilon alsó navigáció, egyoszlopos tartalom és felnyíló szűrőpanel.
- Asztali nézetben a navigáció a fejlécben, a térkép és a találati lista egymás mellett jelenhet meg.
- Mobilon az összehasonlítás egymás alatti, jól áttekinthető sorokat használ.
- A visszalépés megőrzi a keresési helyet, szűrőket és kiválasztott autómosókat.

## MVP-n kívüli funkciók

Online fizetés, időpontfoglalás, mosóállás-foglalás, hűségprogram, pontgyűjtés, távoli berendezésvezérlés, saját navigációs rendszer és natív mobilalkalmazás.