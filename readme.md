# Samoobslužný RFID kiosek a chytrý sběrný box (TO-BE Prototyp)

Interaktivní webový prototyp vytvořený v rámci semestrálního projektu z předmětu **Objektové modelování (OMO1)** (Úkol 6) na základě procesního TO-BE modelu a analytického zadání z Úkolu 5.

**Autoři:** Valenta, Zemánek

## Jak prototyp spustit
1. Stáhněte si soubor `index.html` (nebo otevřete nasazenou stránku přes **GitHub Pages**).
2. Otevřete `index.html` v libovolném moderním webovém prohlížeči (Chrome, Edge, Firefox) – aplikace nevyžaduje žádný backend ani instalaci závislostí.

## Pokryté procesní kroky a scénáře (TO-BE)
- **Identifikace čtenáře a kontrola účtu (`FR-01`, `FR-02`):** Ověření bezdlužnosti účtu v KIS.
- **Úhrada dluhu na kiosku (`UC-01`, `FR-03`, `FR-04`):** Zobrazení platební brány (QR platba) u čtenáře s pokutou, možnost úspěšné platby i storna výpůjčky.
- **Hromadné načtení RFID tagů knih (`UC-02`, `FR-05`):** Okamžité načtení celé sady knih a kontrola jejich dostupnosti k absenční výpůjčce.
- **Chytrý sběrný box na zamítnuté knihy (`UC-03`, `FR-06`):** Odemčení boxu při detekci prezenční knihy a zaevidování jejího odložení.
- **Zápis výpůjčky, deaktivace RFID a potvrzení (`UC-04`, `FR-07`, `FR-08`):** Vypnutí bezpečnostního alarmu a volba mezi výchozím e-potvrzením a tiskem stvrzenky.