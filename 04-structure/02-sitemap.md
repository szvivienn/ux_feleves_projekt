
# Oldaltérkép – Autómosó Check

**Projektlépés:** 4. Struktúra  
**Platform:** Reszponzív webalkalmazás, mobilhasználatra optimalizálva  
**Állapot:** Kutatási eredmények alapján pontosított MVP-struktúra

## 1. Az alkalmazás célja

Az Autómosó Check célja, hogy a felhasználók egyetlen felületen találhassák meg, hasonlíthassák össze és értékelhessék a környékükön található autómosókat.

Az alkalmazás különös hangsúlyt helyez az önkiszolgáló, magasnyomású autómosókra, azok felszereltségére, mosási programjaira, fizetési lehetőségeire és aktuális működési állapotára.

A felhasználók térképes és listás kereséssel találhatják meg a megfelelő autómosót, majd az árak, szolgáltatások, várakozási idő és más felhasználók visszajelzései alapján hasonlíthatják össze a lehetőségeket.

A koncepciót a 2026. december 26-án exportált kérdőív 11 válasza alapján pontosítottam.

## 2. Kutatási alapok és tervezési szempontok

A kérdőív alapján az alábbi igények kaptak kiemelt figyelmet:

| Kutatási eredmény | Válaszadók |
|---|---:|
| Önkiszolgáló, magasnyomású autómosót használ | 10/11 |
| Fontosnak tartja a mosási minőséget | 7/11 |
| Fontosnak tartja a rövid várakozást | 7/11 |
| Szeretné látni az autómosó felszereltségét | 7/11 |
| Szeretné látni az aktuális várakozási időt | 7/11 |
| Hasznosnak tartja az ár- és szolgáltatás-összehasonlítást | 7/11 |
| Szeretné látni az aktuális hibajelzéseket | 5/11 |
| Fontosnak tartja a fizetési lehetőségek feltüntetését | 5/11 |

### A tervezés alapelvei

1. **Szabad böngészés:** az autómosók keresése, adatlapjainak megtekintése és az értékelések olvasása regisztráció nélkül is elérhető.

2. **Összehasonlíthatóság:** az árak, szolgáltatások, felszereltség és aktuális állapot áttekinthető módon hasonlítható össze.

3. **Aktuális információk:** a várakozási idő és a berendezések működési állapota mellett a jelzés időpontja is jelenjen meg.

4. **Mobilközpontú kialakítás:** a keresési és kiválasztási folyamat telefonon is egyszerűen használható legyen.

5. **Megbízható tájékoztatás:** a felhasználói jelzések és értékelések mellett az információk frissessége is legyen látható.

6. **Adatvédelem:** a felhasználó e-mail-címe nem jelenik meg nyilvánosan. Az értékeléseknél a megjelenített felhasználónév látható.

7. **Alkalmazástelepítés nélkül:** a szolgáltatás böngészőből, reszponzív webalkalmazásként használható.

## 3. Fő navigáció

A fő navigáció az alábbi elemekből áll:

- **Keresés:** autómosók térképes és listás keresése.
- **Összehasonlítás:** a kiválasztott autómosók adatainak egymás melletti megjelenítése.
- **Bejelentkezés / Regisztráció:** a vendégfelhasználók számára, amikor saját értékelést szeretnének beküldeni.
- **Profil:** kizárólag bejelentkezett felhasználók számára.

Mobilon a navigáció egyszerű és könnyen elérhető legyen.

Asztali nézetben a fő navigáció felső menüsorban jelenjen meg.

A települési rangsor nem része az első MVP fő navigációjának. Későbbi fejlesztési lehetőségként megtartható.

## 4. Képernyők és funkcióik

### 01 – Keresés és felfedezés

**Cél:** a felhasználó gyorsan megtalálhassa a közelében vagy egy megadott településen található autómosókat.

**Tartalom:**
- Keresőmező település, cím vagy hely megadásához.
- Aktuális helymeghatározás lehetősége.
- Térképes megjelenítés.
- Közeli autómosók jelölése a térképen.
- Találati lista rövid információkkal.
- Az autómosók összesített értékelése.
- Fontosabb szolgáltatások és működési jelzések.
- Szűrés és összehasonlítás elérhetősége.

**Műveletek:**
- Keresés indítása.
- Aktuális helyzet használata.
- Térképes és listás megjelenítés közötti váltás.
- Szűrési feltételek megnyitása.
- Autómosó kiválasztása.
- Autómosó hozzáadása az összehasonlításhoz.

### 02 – Szűrés és rendezés

**Cél:** a felhasználó saját igényeinek megfelelő autómosókat találhasson.

**Autómosó típusa:**
- Önkiszolgáló, magasnyomású autómosó.
- Kézi autómosó.
- Automata, gépi autómosó.

**Felszereltség és szolgáltatások:**
- Magasnyomású mosó.
- Aktív hab.
- Habkefe.
- Öblítőprogram.
- Viaszprogram.
- Foltmentes öblítés.
- Alvázmosás.
- Porszívó.
- Gumiszőnyeg-tisztító.
- Meleg vizes mosás.
- Hideg vizes mosás.

**Fizetési lehetőségek:**
- Készpénz.
- Bankkártya.
- Egyéb elérhető fizetési módok.

**Egyéb szűrési feltételek:**
- Aktuális működési állapot.
- Elérhető várakozási időre vonatkozó információ.
- Árak és szolgáltatások.

**Rendezési lehetőségek:**
- Távolság szerint.
- Ár szerint, amennyiben az adatok rendelkezésre állnak.
- Értékelés szerint.

**Műveletek:**
- Szűrési feltételek kiválasztása.
- Szűrés alkalmazása.
- Feltételek törlése.
- Rendezési mód kiválasztása.

### 03 – Találati lista

**Cél:** a keresési feltételeknek megfelelő autómosók gyors áttekintése.

**Tartalom:**
- Autómosók neve.
- Cím és település.
- Távolság.
- Autómosó típusa.
- Összesített értékelés és értékelések száma.
- Fontosabb szolgáltatások és felszereltség.
- Elérhető fizetési lehetőségek.
- Aktuális működési állapot.
- Várakozási időre vonatkozó információ, ha rendelkezésre áll.

**Műveletek:**
- Találatok áttekintése.
- Rendezés módosítása.
- Térképes és listás nézet közötti váltás.
- Autómosó adatlapjának megnyitása.
- Autómosó hozzáadása az összehasonlításhoz.

### 04 – Autómosók összehasonlítása

**Cél:** a felhasználó több autómosó szolgáltatásait, felszereltségét és árait közvetlenül összehasonlíthassa.

**Tartalom:**
- Kiválasztott autómosók neve és helyszíne.
- Távolság.
- Autómosó típusa.
- Elérhető mosási programok.
- Felszereltség.
- Meleg és hideg víz elérhetősége.
- Fizetési lehetőségek.
- Programonkénti árak, amennyiben rendelkezésre állnak.
- Aktuális működési állapot.
- Várakozási időre vonatkozó adatok.
- Összesített értékelés.

**Műveletek:**
- Autómosók kiválasztása az összehasonlításhoz.
- Kiválasztott helyszínek eltávolítása.
- Adatok egymás melletti áttekintése.
- Autómosó adatlapjának megnyitása.

Az ismeretlen vagy nem elérhető adatok egyértelműen legyenek jelölve. A rendszer ne jelenítsen meg becsült árat vagy várakozási időt igazolt aktuális adatként.

### 05 – Autómosó adatlapja

**Cél:** egy adott autómosó részletes információinak bemutatása.

**Tartalom:**
- Autómosó neve.
- Cím és pontos helyszín.
- Távolság.
- Nyitvatartás.
- Autómosó típusa.
- Elérhető szolgáltatások.
- Felszereltség és mosási programok.
- Meleg és hideg víz elérhetősége.
- Fizetési lehetőségek.
- Programonkénti árak, ha rendelkezésre állnak.
- Aktuális működési állapot.
- Várakozási időre vonatkozó információ.
- Információk utolsó frissítési időpontja.
- Összesített értékelés.
- Felhasználói vélemények.

**Műveletek:**
- Adatok és szolgáltatások megtekintése.
- Értékelések megnyitása.
- Aktuális hibajelzés megtekintése.
- Várakozási idő megtekintése.
- Saját állapotjelzés beküldése.
- Autómosó összehasonlításba helyezése.
- Útvonal megnyitása külső navigációs szolgáltatásban.
- Új értékelés kezdeményezése.

### 06 – Aktuális állapot és hibajelzés

**Cél:** a felhasználó tájékozódhasson az autómosó aktuális működéséről, illetve jelezhesse a tapasztalt problémákat.

**Tartalom:**
- Berendezések működési állapota.
- Magasnyomású mosó állapota.
- Aktív hab és egyéb programok elérhetősége.
- Porszívó működési állapota.
- Fizetőautomata működési állapota.
- Egyéb hibák és üzemzavarok.
- Aktuális várakozási idő vagy várakozási kategória.
- Jelzések beküldésének időpontja.
- Utolsó frissítés időpontja.

**Műveletek:**
- Működő vagy hibás berendezés jelzése.
- Új hibajelzés beküldése.
- Várakozási helyzet jelzése.
- Korábbi jelzések megtekintése.

**Működés:**

Az állapotjelzések közösségi visszajelzésekből származhatnak. Minden jelzéshez tartozzon időbélyeg, hogy a felhasználó láthassa, mennyire aktuális az információ.

Az elavult vagy nem ellenőrzött jelzés ne jelenjen meg biztos, jelenlegi állapotként.

A valós idejű várakozási adatok rendelkezésre állása külön adatforrást és későbbi technikai megvalósítást igényel.

### 07 – Értékelések

**Cél:** az adott autómosóval kapcsolatos felhasználói tapasztalatok megismerése.

**Tartalom:**
- Összesített pontszám.
- Értékelések száma.
- Kategóriánkénti pontszámok.
- Felhasználói vélemények.
- Értékelések dátuma.
- Megjelenített felhasználónév.

**Értékelési szempontok:**
- Mosás eredménye.
- Berendezések működése és állapota.
- Tisztaság.
- Használhatóság.
- Várakozási idő.
- Ár-érték arány.

**Műveletek:**
- Értékelések áttekintése.
- Vélemények összehasonlítása.
- Új értékelés indítása.

Az értékelések kiegészítő információként jelenjenek meg, ne helyettesítsék az autómosó konkrét szolgáltatási és működési adatait.

### 08 – Értékelés beküldése

**Cél:** a felhasználó saját tapasztalatainak megosztása egy adott autómosóról.

**Elérhetőség:** bejelentkezett felhasználóknak.

**Tartalom:**
- Az értékelt autómosó neve.
- Összesített pontszám.
- Kategóriánkénti pontozási lehetőség.
- Szöveges vélemény.
- Értékelés beküldése.

**Műveletek:**
- Pontszámok megadása.
- Szöveges vélemény kitöltése.
- Értékelés elküldése.
- Visszalépés az autómosó adatlapjára.

**Működés:**

Vendégfelhasználó esetén a rendszer felajánlja a bejelentkezést vagy a regisztrációt.

Sikeres hitelesítés után a felhasználó visszakerül az eredetileg kiválasztott autómosó értékelési folyamatához.

Sikeres beküldés után visszajelzést kap, és az értékelés megjelenik az adott autómosó adatlapján.

Az értékelés beküldése önkéntes, a keresés és az alkalmazás többi alapfunkciója nem függ tőle.

### 09 – Bejelentkezés

**Cél:** meglévő felhasználói fiók elérése.

**Tartalom:**
- E-mail-cím mező.
- Jelszó mező.
- Jelszó láthatóságának kapcsolója.
- Bejelentkezés gomb.
- Elfelejtett jelszó lehetősége.
- Regisztrációhoz vezető hivatkozás.

**Műveletek:**
- E-mail-cím és jelszó megadása.
- Bejelentkezés.
- Regisztráció megnyitása.
- Jelszó-visszaállítás kezdeményezése.

**Hibakezelés:**
- Hibás e-mail-cím vagy jelszó.
- Hiányzó kötelező mezők.
- Sikertelen bejelentkezés visszajelzése.

### 10 – Regisztráció

**Cél:** új felhasználói fiók létrehozása.

**Tartalom:**
- Megjelenített felhasználónév.
- E-mail-cím.
- Jelszó.
- Jelszó megerősítése.
- Adatkezelési tájékoztató elfogadása.
- Regisztráció gomb.
- Bejelentkezéshez vezető hivatkozás.

**Műveletek:**
- Kötelező adatok kitöltése.
- Jelszó megadása és megerősítése.
- Adatkezelési feltételek elfogadása.
- Regisztráció elküldése.

**Hibakezelés:**
- Már regisztrált e-mail-cím.
- Nem megfelelő jelszó.
- A két jelszó nem egyezik.
- Hiányzó kötelező adatok.

A regisztráció nem feltétele az alkalmazás böngészésének. A fiók elsősorban az értékelések beküldéséhez és a saját tartalmak kezeléséhez szükséges.

### 11 – Elfelejtett jelszó

**Cél:** hozzáférés helyreállítása elfelejtett jelszó esetén.

**Tartalom:**
- E-mail-cím mező.
- Jelszó-visszaállítási kérés elküldése.
- Visszalépés a bejelentkezéshez.

**Műveletek:**
- Regisztrált e-mail-cím megadása.
- Visszaállítási kérés elküldése.
- E-mailben érkező visszaállító hivatkozás megnyitása.
- Új jelszó megadása és megerősítése.

Sikeres jelszó-visszaállítás után a felhasználó visszatérhet a bejelentkezési oldalra.

### 12 – Saját profil

**Cél:** a bejelentkezett felhasználó saját fiókjának és értékeléseinek kezelése.

**Tartalom:**
- Megjelenített felhasználónév.
- Regisztrált e-mail-cím.
- Saját értékelések listája.
- Korábban beküldött vélemények.
- Fiókbeállítások.

**Műveletek:**
- Saját értékelések megtekintése.
- Saját értékelés szerkesztése.
- Saját értékelés törlése.
- Megjelenített név módosítása.
- Jelszó megváltoztatásának kezdeményezése.
- Kijelentkezés.

Értékelés törlése előtt a rendszer megerősítést kér.

A felhasználó e-mail-címe nem jelenik meg más felhasználók számára.

## 5. Fő felhasználói folyamatok

### A. Autómosó keresése és kiválasztása

1. A felhasználó megnyitja az alkalmazást.
2. Megadja a keresési helyet vagy engedélyezi a helymeghatározást.
3. Megtekinti a térképes vagy listás találatokat.
4. Szükség esetén szűrési feltételeket alkalmaz.
5. Kiválaszt egy autómosót.
6. Megnyitja az adatlapját.
7. Ellenőrzi a felszereltséget, fizetési lehetőségeket, árakat és aktuális állapotot.
8. Igény esetén külső navigációs alkalmazásban útvonalat indít.

### B. Autómosók összehasonlítása

1. A felhasználó keresést indít.
2. Megtekinti a találati listát.
3. Kiválasztja az összehasonlítani kívánt autómosókat.
4. Megnyitja az összehasonlító nézetet.
5. Egymás mellett áttekinti a szolgáltatásokat, felszereltséget, árakat és aktuális információkat.
6. Kiválasztja a számára megfelelő autómosót.
7. Megnyitja annak adatlapját.

### C. Aktuális állapot ellenőrzése

1. A felhasználó megnyitja egy autómosó adatlapját.
2. Megtekinti a berendezések állapotát.
3. Ellenőrzi a várakozási időre vonatkozó jelzéseket.
4. Megnézi a jelzések időpontját.
5. A helyszíni tapasztalata alapján szükség esetén új jelzést küld.

### D. Értékelés beküldése vendégfelhasználóként

1. A felhasználó megnyitja egy autómosó adatlapját.
2. Kiválasztja az értékelés beküldésének lehetőségét.
3. A rendszer jelzi, hogy ehhez bejelentkezés szükséges.
4. A felhasználó bejelentkezik vagy regisztrál.
5. Sikeres hitelesítés után visszakerül az eredeti értékelési folyamathoz.
6. Kitölti és elküldi az értékelést.
7. A rendszer visszajelzést ad a sikeres beküldésről.

### E. Saját értékelések kezelése

1. A felhasználó bejelentkezik.
2. Megnyitja a saját profilját.
3. Kiválasztja a saját értékeléseit.
4. Megnyit egy korábban beküldött véleményt.
5. Szükség esetén szerkeszti vagy törli azt.
6. Törlés esetén megerősíti a műveletet.

### F. Elfelejtett jelszó visszaállítása

1. A felhasználó megnyitja a bejelentkezési oldalt.
2. Kiválasztja az elfelejtett jelszó lehetőséget.
3. Megadja a regisztrált e-mail-címét.
4. A rendszer visszaállító e-mailt küld.
5. A felhasználó megnyitja a hivatkozást.
6. Új jelszót állít be.
7. Visszatérhet a bejelentkezési oldalra.

## 6. Felhasználói jogosultságok

Az alkalmazás két alapvető felhasználói állapotot különböztet meg.

### Vendégfelhasználó

Elérhető funkciók:
- Autómosók keresése.
- Térkép megtekintése.
- Szűrés és rendezés.
- Találati lista megtekintése.
- Autómosók összehasonlítása.
- Autómosók adatlapjainak megtekintése.
- Felszereltség és árak áttekintése.
- Aktuális állapotjelzések megtekintése.
- Várakozási időre vonatkozó információk megtekintése.
- Értékelések olvasása.

Nem elérhető funkciók:
- Új szöveges értékelés beküldése.
- Saját profil kezelése.
- Saját értékelések szerkesztése és törlése.

### Regisztrált és bejelentkezett felhasználó

Elérhető funkciók:
- Az összes vendégfunkció használata.
- Új értékelések beküldése.
- Saját értékelések megtekintése.
- Saját értékelések szerkesztése és törlése.
- Saját profil kezelése.

## 7. Hibakezelés és üres állapotok

A felület minden fontosabb folyamatnál egyértelmű visszajelzést adjon.

Tervezendő állapotok:

- **Nincs találat:** a keresés nem adott eredményt.
- **Nincs megfelelő találat:** az alkalmazott szűrőknek egyik autómosó sem felel meg.
- **Helymeghatározás nem elérhető:** a felhasználó kézzel adhat meg települést vagy címet.
- **Nincs friss állapotadat:** az autómosó működése jelenleg nem ellenőrizhető.
- **Nincs friss várakozási adat:** a rendszer nem rendelkezik aktuális várakozási információval.
- **Nincs ismert ár:** a program ára nem áll rendelkezésre.
- **Nincs értékelés:** az adott autómosóról még nem érkezett vélemény.
- **Sikertelen bejelentkezés:** a rendszer jelzi a hitelesítési hibát.
- **Sikertelen regisztráció:** a rendszer megmutatja a javítandó mezőket.
- **Sikertelen értékelésbeküldés:** a felhasználó visszajelzést kap, és lehetősége van újrapróbálni.
- **Sikeres művelet:** a rendszer visszaigazolja a bejelentkezést, regisztrációt, értékelésbeküldést vagy módosítást.

A hiányzó adatokat nem szabad becsült vagy kitalált értékekkel helyettesíteni.

## 8. A projekt hatókörén kívül eső funkciók

Az első verzió az autómosók keresésére, összehasonlítására, aktuális állapotának megjelenítésére és értékelésére összpontosít.

Az alábbi funkciók nem részei az MVP-nek:

1. **Online fizetés:** az autómosási szolgáltatások közvetlen kifizetése az alkalmazáson keresztül.
2. **Időpontfoglalás:** mosási időpontok vagy mosóállások előzetes lefoglalása.
3. **Hűségprogram:** pontgyűjtés és felhasználói jutalmazás.
4. **Távoli vezérlés:** az autómosó berendezéseinek alkalmazásból történő aktiválása vagy irányítása.
5. **Saját navigációs rendszer:** az útvonaltervezés külső navigációs szolgáltatással történik.
6. **Települési rangsor:** külön rangsorolási felület kialakítása, amíg annak felhasználói értéke nincs megfelelően igazolva.
7. **Natív mobilalkalmazás:** az első verzió böngészőből használható reszponzív webalkalmazás.

A valós idejű várakozási adatok és berendezésállapotok automatikus biztosítása külön technikai és adatforrási vizsgálatot igényel.

## 9. A tervezés következő lépései

Az oldaltérkép alapján a következő tervezési feladatok következnek:

1. A FigJam-ben elkészített kártyarendezés és információs architektúra ellenőrzése.
2. A keresési és szűrési folyamat drótvázának elkészítése.
3. A találati lista és az autómosó-adatlap megtervezése.
4. Az összehasonlító képernyő kialakítása.
5. Az aktuális állapot és hibajelzési felület megtervezése.
6. Az értékelési folyamat kialakítása.
7. A bejelentkezési, regisztrációs és jelszó-visszaállítási képernyők elkészítése.
8. A saját profil megtervezése.
9. A mobil- és asztali megjelenés kialakítása.
10. A kattintható prototípus elkészítése és használhatósági tesztelése.

**A prototípusban ellenőrizendő fő feladatok:**
- Autómosó keresése és kiválasztása.
- Szűrési feltételek alkalmazása.
- Autómosók összehasonlítása.
- Felszereltség és fizetési lehetőségek ellenőrzése.
- Aktuális hibák és várakozási információk megtekintése.
- Értékelések megtekintése.
- Regisztráció és bejelentkezés.
- Új értékelés beküldése.
- Saját értékelés módosítása és törlése.

---

**FigJam-tábla:** ux-research-szucs-vivien

**Kapcsolódó dokumentumok:**
- `03-define/persona.md`
- `03-define/journey-map.md`
- `03-define/problem.md`
- `03-define/insights.md`
- `04-structure/01-concept.md`

**Kutatási forrás:** Autómosó-használati szokások – Google Forms, 11 válasz, 2026. december 26-i export.
