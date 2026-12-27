# Oldaltérkép – Autómosó Check

**Projektlépés:** 4. Struktúra  
**Platform:** Reszponzív webalkalmazás, mobilhasználatra optimalizálva  
**Állapot:** 8 fő képernyőre rendezett MVP-oldaltérkép

## 1. Az alkalmazás célja

Az Autómosó Check célja, hogy a felhasználók egyetlen felületen találhassák meg és hasonlíthassák össze a környékükön található autómosókat.

Az alkalmazás különös hangsúlyt helyez az önkiszolgáló, magasnyomású autómosók felszereltségére, mosási programjaira, fizetési lehetőségeire, áraira és aktuális működési állapotára.

A koncepciót a Google Forms 2026. december 27-én megosztott, 13 válaszos Összegzés-nézetének eredményei alapján pontosítottam.

## 2. Kutatási alapok és tervezési szempontok

| Kutatási eredmény | Válaszadók |
|---|---:|
| Önkiszolgáló, magasnyomású autómosót használ | 12/13 |
| Fontosnak tartja a mosási minőséget | 9/13 |
| Fontosnak tartja a rövid várakozást | 7/13 |
| Szeretné látni az autómosó felszereltségét | 8/13 |
| Szeretné látni az aktuális várakozási időt | 7/13 |
| Hasznosnak tartja az ár- és szolgáltatás-összehasonlítást | 8/13 |
| Szeretné látni az aktuális hibajelzéseket | 6/13 |
| Hasznosnak tartja a térképes keresést | 7/13 |
| Hasznosnak tartja a felhasználói értékeléseket | 6/13 |
| Készpénz és kártya együttes elfogadását részesíti előnyben | 9/13 |
| Fontos vagy nagyon fontos számára a meleg víz | 10/13 |
| Fontosnak tartja a fizetési lehetőségek feltüntetését | 5/13 |

### Tervezési alapelvek

1. **Szabad böngészés:** az autómosók keresése, adatlapjainak megtekintése és az értékelések olvasása regisztráció nélkül is elérhető.
2. **Összehasonlíthatóság:** a felszereltség, árak, szolgáltatások és fizetési lehetőségek egységes szempontok szerint jelenjenek meg.
3. **Frissesség:** az aktuális állapot- és várakozási jelzések mellett látható legyen azok beküldési vagy frissítési időpontja.
4. **Mobilközpontú kialakítás:** a keresési és kiválasztási folyamat telefonon is egyszerűen használható legyen.
5. **Megbízható tájékoztatás:** a hiányzó vagy elavult adat ne jelenjen meg aktuális, ellenőrzött információként.
6. **Adatvédelem:** a felhasználó e-mail-címe nem jelenik meg nyilvánosan; a visszajelzéseknél a megjelenített felhasználónév látható.
7. **Alkalmazástelepítés nélkül:** a szolgáltatás böngészőből, reszponzív webalkalmazásként használható.

## 3. Navigációs minta

**Választott minta:** három fő navigációs pontból álló, mobilon alsó navigációként, asztali nézetben felső menüként megjelenő navigáció.

- **Keresés:** kereső, térkép, találatok és szűrés.
- **Összehasonlítás:** a kiválasztott autómosók adatainak egymás melletti megjelenítése.
- **Profil:** bejelentkezés, regisztráció és saját értékelések kezelése.

Az autómosó adatlapja, az értékelések és az értékelés beküldése a keresési folyamatból nyitható meg. A szűrés külön oldal helyett a keresési találatokhoz kapcsolódó panelként működik.

**Indoklás:** a projekt fő feladata az autómosók megtalálása és összehasonlítása, ezért a keresés kapja a legfontosabb navigációs szerepet. A három fő pont kevés választási lehetőséget mutat, mobilon könnyen elérhető, a részletes funkciók pedig a fő feladatból kiindulva nyithatók meg.

## 4. Képernyők és funkcióik

Az MVP nyolc fő képernyőcsoportból áll. A bejelentkezés, regisztráció és jelszó-visszaállítás külön állapotként, a fiókfolyamaton belül jelenik meg; nem növeli a fő képernyőcsoportok számát.

### 01 – Keresés és felfedezés

**Cél:** a felhasználó gyorsan megtalálhassa a közelében vagy egy megadott településen található autómosókat.

**Tartalom:**
- Keresőmező település, cím vagy hely megadásához.
- Aktuális helymeghatározás lehetősége.
- Térképes megjelenítés és autómosó-jelölők.
- Közeli autómosók rövid előnézete.
- Találati lista rövid információkkal.

**Műveletek:**
- Hely megadása és keresés indítása.
- Aktuális helyzet használata.
- Térképes és listás nézet közötti váltás.
- Szűrési panel megnyitása.
- Autómosó adatlapjának megnyitása.
- Autómosó hozzáadása az összehasonlításhoz.

### 02 – Találatok, szűrés és rendezés

**Cél:** a felhasználó a saját igényeinek megfelelő autómosókat találhassa meg és tekintse át.

**Tartalom:**
- Autómosók neve, címe és távolsága.
- Autómosó típusa.
- Fontosabb szolgáltatások és felszereltség.
- Elérhető fizetési lehetőségek.
- Összesített értékelés és értékelésszám.
- Aktuális működési jelzés, ha van friss adat.
- Várakozási információ, ha rendelkezésre áll.

**Szűrési feltételek:**
- Autómosó típusa: önkiszolgáló, kézi vagy automata.
- Felszereltség és programok: magasnyomású mosó, aktív hab, habkefe, öblítés, viasz, foltmentes öblítés, alvázmosás, porszívó, gumiszőnyeg-tisztító.
- Meleg vagy hideg víz elérhetősége.
- Fizetési módok: készpénz, bankkártya és egyéb feltüntetett lehetőségek.
- Ár és aktuális működési állapot, amennyiben az adat rendelkezésre áll.

**Rendezés:**
- Távolság szerint.
- Ár szerint, ha az áradatok elérhetők.
- Értékelés szerint.

**Műveletek:**
- Szűrők kiválasztása és alkalmazása.
- Szűrők törlése.
- Rendezési mód kiválasztása.
- Autómosó adatlapjának megnyitása.
- Autómosó hozzáadása az összehasonlításhoz.

### 03 – Autómosók összehasonlítása

**Cél:** több autómosó szolgáltatásainak, felszereltségének és árainak közvetlen összehasonlítása.

**Tartalom:**
- Kiválasztott autómosók neve és helyszíne.
- Távolság és autómosó-típus.
- Elérhető mosási programok és felszereltség.
- Meleg és hideg víz elérhetősége.
- Fizetési lehetőségek.
- Programonkénti árak, ha rendelkezésre állnak.
- Aktuális működési állapot és várakozási információ.
- Összesített értékelés.

**Műveletek:**
- Autómosók hozzáadása vagy eltávolítása az összehasonlításból.
- Adatok egymás melletti áttekintése.
- Részletes adatlap megnyitása.

Az ismeretlen vagy nem elérhető adatok egyértelműen legyenek jelölve. A rendszer ne jelenítsen meg becsült árat vagy várakozási időt igazolt aktuális adatként.

### 04 – Autómosó adatlapja

**Cél:** egy adott autómosó részletes információinak bemutatása.

**Tartalom:**
- Név, cím, távolság és nyitvatartás.
- Autómosó típusa.
- Elérhető szolgáltatások és mosási programok.
- Felszereltség és fizetési lehetőségek.
- Programonkénti árak, ha rendelkezésre állnak.
- Aktuális működési összefoglaló.
- Várakozási információ és utolsó frissítési időpont.
- Összesített értékelés és a legutóbbi vélemények.

**Műveletek:**
- Adatok és szolgáltatások áttekintése.
- Aktuális állapot részleteinek megnyitása.
- Értékelések megtekintése.
- Összehasonlításba helyezés.
- Útvonal megnyitása külső navigációs szolgáltatásban.
- Értékelés beküldésének kezdeményezése.

### 05 – Aktuális állapot és hibajelzés

**Cél:** a felhasználó tájékozódhasson a berendezések aktuális működéséről, illetve jelezhesse a tapasztalt problémákat.

**Tartalom:**
- Magasnyomású mosó állapota.
- Aktív hab és más programok elérhetősége.
- Porszívó és fizetőautomata működési állapota.
- Egyéb hibák és üzemzavarok.
- Várakozási idő vagy várakozási kategória, ha van adat.
- Jelzések beküldési és utolsó frissítési időpontja.

**Műveletek:**
- Működő vagy hibás berendezés jelzése.
- Új hibajelzés beküldése.
- Várakozási helyzet jelzése.
- Korábbi jelzések megtekintése.

**Működés:** a közösségi jelzésekhez időbélyeg tartozik. Az elavult vagy nem ellenőrzött jelzés nem jelenhet meg biztos, jelenlegi állapotként. A valós idejű várakozási adatok biztosítása külön adatforrást és technikai megvalósítást igényel.

### 06 – Értékelések

**Cél:** az adott autómosóval kapcsolatos felhasználói tapasztalatok megismerése.

**Tartalom:**
- Összesített pontszám és értékelésszám.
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
- Vélemények rendezése.
- Új értékelés indítása.

Az értékelések kiegészítő információként jelenjenek meg; ne helyettesítsék a konkrét szolgáltatási és működési adatokat.

### 07 – Értékelés beküldése

**Cél:** a felhasználó megoszthassa a saját tapasztalatát egy adott autómosóról.

**Tartalom:**
- Az értékelt autómosó neve.
- Összesített pontszám.
- Kategóriánkénti pontozási lehetőség.
- Szöveges vélemény.
- Beküldés és visszalépés.

**Műveletek:**
- Pontszámok megadása.
- Szöveges vélemény kitöltése.
- Értékelés elküldése.

**Működés:** az értékelés beküldéséhez bejelentkezés szükséges. Vendégfelhasználó esetén a rendszer a fiók képernyőre irányítja; sikeres bejelentkezés vagy regisztráció után visszavezeti az eredeti értékelési folyamathoz. Az értékelés önkéntes, a keresés és az alapfunkciók használata nem függ tőle.

### 08 – Fiók és profil

**Cél:** a felhasználói fiók létrehozása, elérése és a saját értékelések kezelése.

**Állapotok és tartalom:**
- Bejelentkezés: e-mail-cím és jelszó.
- Regisztráció: megjelenített név, e-mail-cím, jelszó, jelszó megerősítése és adatkezelési elfogadás.
- Elfelejtett jelszó: e-mail-cím és visszaállítási folyamat.
- Profil: megjelenített név, e-mail-cím és saját értékelések listája.

**Műveletek:**
- Bejelentkezés és regisztráció.
- Jelszó-visszaállítás kezdeményezése.
- Saját értékelések megtekintése, szerkesztése és törlése.
- Megjelenített név módosítása.
- Kijelentkezés.

**Hibakezelés:** a rendszer egyértelműen jelezze a hiányzó vagy hibás adatokat, a már regisztrált e-mail-címet és a sikertelen hitelesítést. Az e-mail-cím nem jelenik meg más felhasználók számára.

## 5. Fő felhasználói folyamatok

### A. Autómosó keresése és kiválasztása

1. A felhasználó megnyitja a keresést.
2. Megadja a keresési helyet vagy engedélyezi a helymeghatározást.
3. Megtekinti a térképes vagy listás találatokat.
4. Szükség esetén szűrési feltételeket alkalmaz.
5. Kiválaszt egy autómosót, és megnyitja az adatlapját.
6. Ellenőrzi a felszereltséget, fizetési lehetőségeket, árakat és aktuális állapotot.
7. Igény esetén külső navigációs alkalmazásban útvonalat indít.

### B. Autómosók összehasonlítása

1. A felhasználó a találati listából több autómosót kiválaszt.
2. Megnyitja az összehasonlító nézetet.
3. Egymás mellett áttekinti a szolgáltatásokat, felszereltséget, árakat és aktuális információkat.
4. Kiválasztja a számára megfelelő autómosót.
5. Megnyitja annak adatlapját.

### C. Aktuális állapot ellenőrzése és jelzése

1. A felhasználó megnyitja az autómosó adatlapját.
2. Megtekinti a berendezések állapotát és a várakozási jelzést.
3. Ellenőrzi az információ frissítési idejét.
4. Helyszíni tapasztalat alapján szükség esetén új jelzést küld.

### D. Értékelés beküldése és kezelése

1. A felhasználó elindítja az értékelés beküldését.
2. Vendégként bejelentkezik vagy regisztrál.
3. Megadja a pontszámokat és a szöveges véleményt.
4. Elküldi az értékelést, és visszajelzést kap a sikeres beküldésről.
5. Később a profiljában megtekintheti, szerkesztheti vagy törölheti a saját értékelését.

## 6. Felhasználói jogosultságok

### Vendégfelhasználó

- Autómosók keresése, szűrése és összehasonlítása.
- Adatlapok és aktuális állapotjelzések megtekintése.
- Értékelések olvasása.
- Külső navigáció indítása.

A vendég nem küldhet be szöveges értékelést, és nem kezelhet saját profilt.

### Regisztrált és bejelentkezett felhasználó

- Az összes vendégfunkció használata.
- Új értékelések beküldése.
- Saját értékelések megtekintése, szerkesztése és törlése.
- Saját profil kezelése.

## 7. Hibakezelés és üres állapotok

- **Nincs találat:** a keresés nem adott eredményt; a felhasználó módosíthatja a keresést.
- **Nincs megfelelő találat:** egyik autómosó sem felel meg a szűrőknek; a szűrők törölhetők.
- **Helymeghatározás nem elérhető:** a felhasználó kézzel adhat meg települést vagy címet.
- **Nincs friss állapotadat:** az autómosó működése jelenleg nem ellenőrizhető.
- **Nincs friss várakozási adat:** az alkalmazás jelzi, hogy nincs aktuális információ.
- **Nincs ismert ár:** a program ára nem áll rendelkezésre.
- **Nincs értékelés:** az adott autómosóról még nem érkezett vélemény.
- **Sikertelen bejelentkezés vagy regisztráció:** a rendszer megmutatja a javítandó mezőket.
- **Sikertelen értékelésbeküldés:** a felhasználó visszajelzést kap, és újrapróbálhatja.
- **Sikeres művelet:** a rendszer visszaigazolja a bejelentkezést, regisztrációt vagy értékelésbeküldést.

A hiányzó adatokat nem szabad becsült vagy kitalált értékekkel helyettesíteni.

## 8. A projekt hatókörén kívül eső funkciók

Az első verzió az autómosók keresésére, összehasonlítására, aktuális állapotának megjelenítésére és értékelésére összpontosít.

Az alábbi funkciók nem részei az MVP-nek:

1. Online fizetés az autómosási szolgáltatásokért.
2. Időpont- vagy mosóállás-foglalás.
3. Hűségprogram és pontgyűjtés.
4. Az autómosó berendezéseinek távoli vezérlése.
5. Saját navigációs rendszer; az útvonaltervezés külső szolgáltatással történik.
6. Települési rangsor kialakítása.
7. Natív mobilalkalmazás; az első verzió reszponzív webalkalmazás.

A valós idejű várakozási adatok és berendezésállapotok automatikus biztosítása külön technikai és adatforrási vizsgálatot igényel.

## 9. A tervezés következő lépései

1. A nyolc képernyő ellenőrzése FigJam kártyarendezéssel.
2. A kiválasztott fő felhasználói út megrajzolása minden állapottal.
3. A 6–8 drótváz elkészítése a flow sorrendjében.
4. Üres és hibaállapotok megtervezése.
5. A mobil- és asztali elrendezések ellenőrzése.

**FigJam-tábla:** ux-research-szucs-vivien

**Kapcsolódó dokumentumok:**
- `03-define/persona.md`
- `03-define/journey-map.md`
- `03-define/problem.md`
- `03-define/insights.md`
- `04-structure/concept.md`

**Kutatási forrás:** Autómosó-használati szokások – Google Forms, 13 válaszos Összegzés-nézet, 2026. december 27-én megosztott képernyőképek.


## 10. Fő user flow – autómosó keresése és összehasonlítása

**Fő feladat:** a felhasználó találjon egy számára megfelelő autómosót a megadott környéken, ellenőrizze a szükséges adatokat, hasonlítsa össze a lehetőségeket, majd nyissa meg az útvonalat.

A folyamat a projekt fő felhasználói feladatára épül. A nyilak melletti feliratok minden esetben a felhasználó vagy a rendszer műveletét nevezik meg.

```mermaid
flowchart TD
    A["Kezdés: Keresés képernyő"] -->|"Hely megadása vagy aktuális hely használata"| B["Betöltés: keresési kérés"]
    B -->|"Találatok érkeznek"| C["Sikeres találati lista és térkép"]
    B -->|"Nincs találat a keresésre"| D["Üres állapot: nincs megfelelő autómosó"]
    B -->|"Hálózati vagy helymeghatározási hiba"| E["Hibaállapot: a keresés nem sikerült"]
    D -->|"Hely módosítása vagy szűrők törlése"| A
    E -->|"Újrapróbálás vagy cím kézi megadása"| A
    C -->|"Találat kiválasztása"| F["Autómosó adatlapja"]
    F -->|"Másik hely kiválasztása / hozzáadás"| C
    F -->|"Összehasonlítás indítása"| G["Autómosók összehasonlítása"]
    G -->|"Megfelelő hely kiválasztása"| H["Kiválasztott autómosó"]
    H -->|"Útvonal megnyitása külső navigációban"| I["Siker: külső útvonaltervezés megnyílik"]
```

### Állapotok és visszacsatolások

- **Betöltés:** keresési kérés folyamatban; a térkép és a lista helyén betöltési visszajelzés jelenik meg.
- **Üres állapot:** nincs a feltételeknek megfelelő találat; a felhasználó módosíthatja a helyet vagy törölheti a szűrőket.
- **Hibaállapot:** a keresési kérés vagy helymeghatározás sikertelen; újrapróbálás és kézi helymegadás érhető el.
- **Sikerállapot:** találati lista betöltve, adatlap megnyitható, majd a külső navigáció elindítható.

## 11. Figma 03 Wireframes – javasolt 8 frame

A tanári 6–8 frame követelményhez az alábbi nyolc képernyő illeszkedik a fenti flow-hoz:

| Frame | Képernyő | Fő tartalom és cselekvés |
|---:|---|---|
| 01 | Keresés – alapállapot | Helymező, aktuális hely használata, keresés indítása. |
| 02 | Betöltés | Térkép- és találatkártya-vázlatok, folyamatjelzés. |
| 03 | Találatok | Térkép, lista, szűrők, távolság, fő adatok, adatlapnyitás. |
| 04 | Üres állapot | Nincs találat, keresés módosítása és szűrők törlése. |
| 05 | Hibaállapot | Hiba oka, újrapróbálás, kézi helymegadás. |
| 06 | Autómosó adatlapja | Felszereltség, programok, árak, fizetési módok, frissítési idő. |
| 07 | Összehasonlítás | Kiválasztott mosók egymás melletti, azonos szempontú adatai. |
| 08 | Sikeres kiválasztás | Kiválasztott hely rövid összegzése és külső útvonaltervezés indítása. |

**Fontos:** ez a lista a Figma-drótvázak tartalmi specifikációja. A tényleges 6–8 Figma frame-et, Auto Layoutot és a `04-structure/img/wireframes.png` exportot külön el kell készíteni; a Markdown-táblázat nem helyettesíti a Figma-fájlt.

## 12. Exportok és ellenőrzőpontok

**Elkészült vizuális munkaváltozatok:**

- `04-structure/img/crazy8s.jpg` – nyolc felületi irányt bemutató előzetes vizuális munkaváltozat; a saját időzített Crazy 8s gyakorlat és a kiválasztás indoklása még hátravan.
- `04-structure/img/user-flow.png` – az előírt fő útvonal és az állapotok áttekinthető, vizuális terve.
- `04-structure/img/wireframes.png` – nyolc mobilképernyő alacsony részletességű vizuális munkaváltozata.

**Még szükséges Figma/ FigJam munka:** a user flow-t a megadott FigJam-táblán is fel kell építeni és onnan exportálni; a nyolc wireframe-et a Figma 03 Wireframes oldalon valódi frame-ekkel és Auto Layouttal kell újraépíteni. A helyi PNG-k segédanyagok, nem a Figma-fájl natív exportjai. A 4. lépés emiatt még nem teljesen kész.

## 13. Reszponzív webes megjelenés és következetes navigáció

**Platformdöntés:** az Autómosó Check egyetlen reszponzív webalkalmazás. A mobilnézet nem külön natív mobilalkalmazás, hanem ugyanannak a webes felületnek az átrendezett, érintésre optimalizált változata.

### Mobilnézet

- **Felső fejléc:** az Autómosó Check felirat vagy logó, az aktuális oldal címe és – aloldalakon – jól látható vissza gomb.
- **Alsó fő navigáció:** három állandó menüpont: **Keresés**, **Összehasonlítás**, **Profil**. Az aktív menüpont vizuálisan egyértelmű.
- **Tartalom:** egyoszlopos elrendezés, egymás alá rendezett kártyák és jól olvasható címkék.
- **Térkép és lista:** a felhasználó egyértelmű kapcsolóval válthat a térképes és a listás megjelenítés között; a váltás nem törli a keresést vagy a kiválasztott szűrőket.
- **Szűrők:** a keresési találatok képernyőjén alulról felnyíló panelen jelennek meg; alkalmazás és törlés után a találati lista frissül.
- **Összehasonlítás:** mobilon a fontos összehasonlítási szempontok egymás alatti, egymással könnyen összevethető sorokban jelenjenek meg, ne kelljen széles táblázatot vízszintesen görgetni.
- **Érintési felületek:** a gombok és vezérlők mérete és távolsága tegye kényelmessé az egykezes használatot.

### Asztali és táblagépes nézet

- **Navigáció:** ugyanaz a három fő menüpont a felső fejlécben.
- **Rács:** asztali nézetben 12 oszlopos, mobilnézetben 4 oszlopos rács; a tartalom szélessége a képernyőhöz igazodik.
- **Keresés:** nagyobb képernyőn a térkép és a találati lista egymás mellett jelenhet meg.
- **Összehasonlítás:** a szolgáltatások és adatok táblázatos, egymás melletti elrendezésben is áttekinthetők.

### Visszalépés és a keresési kontextus megőrzése

A navigáció minden képernyőn azonos logikát követ. A felhasználó a fő menüpontokon keresztül bármikor elérheti a Keresést, az Összehasonlítást vagy a Profilt; a vissza gomb pedig az előző képernyőre, nem automatikusan a kezdőlapra visz.

| Kiinduló képernyő | Visszalépés célja | Megőrzendő állapot |
|---|---|---|
| Találatok / szűrés | Keresés | Keresési hely, nézet és korábban kiválasztott szűrők |
| Autómosó adatlapja | Az a képernyő, ahonnan az adatlap megnyílt | Találati lista vagy összehasonlítás, görgetési hely és kiválasztás |
| Összehasonlítás | Találatok vagy az előző adatlap | Kiválasztott autómosók |
| Értékelések | Az adott autómosó adatlapja | Megnyitott autómosó |
| Értékelés beküldése | Az értékelések vagy adatlap | Az addig megadott, még el nem küldött tartalom, amennyiben biztonságosan megőrizhető |
| Bejelentkezés / regisztráció | Az eredeti értékelési folyamat | Az értékelt autómosó és a megkezdett művelet |
| Profil aloldalai | Profil főoldala | A felhasználó korábban megnyitott profilnézete |

**Kötelező visszautak:**
- Minden aloldalon legyen jól látható, szöveges vagy ikonos vissza gomb.
- A böngésző vissza funkciója is működjön.
- Az adatlapról legyen egyértelmű visszaút a találatokhoz, és külön művelet az összehasonlításhoz.
- A fő navigáció ne tűnjön el a folyamat közben; az értékelés beküldése és a hitelesítési képernyők is elérhetők maradjanak a fő menüpontokból.
- A visszalépés ne törölje a felhasználó már megadott keresési feltételeit vagy összehasonlítási választásait.

### Tartalmi és állapotkezelési szabályok

- A hiányzó adatot **„Nincs megerősített adat”** vagy **„Jelenleg nem érhető el”** felirat jelezze; az alkalmazás ne találjon ki árat, felszereltséget vagy várakozási időt.
- A közösségi állapotjelzéseknél mindig jelenjen meg a beküldés ideje; régi jelzés ne kapjon „aktuális” státuszt.
- A sikeres műveleteket rövid, egyértelmű visszajelzés kövesse.
- A hibaüzenet mondja el, mi történt, és mi a következő lehetséges lépés.
- Az értékelés beküldése maradjon önkéntes; a keresés, szűrés, adatlap és összehasonlítás vendégként is használható.

**Tervezési cél:** a mobilfelhasználó legfeljebb néhány könnyen felismerhető döntési ponttal jusson el a kereséstől a kiválasztott autómosó adatlapjáig, és minden pontból vissza tudjon térni anélkül, hogy elveszítené a korábbi választásait.

