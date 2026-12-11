# Trip Vision Digital – V1.3.1 (viditelný test)
Tato verze je **samostatná** a nijak nemění `v1-3`, `v1-2`, `v1-dev` ani `v0.1`.

Změny:
- Vision 3× se automaticky aktivuje po načtení DEM.
- Vrstevnice z DEM jsou po načtení knihovny standardně zapnuté, mají vyšší kontrast a tloušťku.
- Jemné dekorativní holografické světlo/rastr u horizontu (není to model skutečné krajiny).
- Zachované ovládání GPS, mapy, tlačítka režimů a informační panely.

**Důležité omezení:** zatím se 3× aplikuje na celý terén, nikoliv jen na kopce v dálce. Opravdové oddělení blízké a vzdálené zóny je samostatný vývojový úkol. Vrstevnice pocházejí z DEM dlaždic, pokud je úspěšně načte externí knihovna. FPS je orientační ukazatel událostí vykreslení, ne laboratorní benchmark.

Postup: rozbalit ZIP, nahrát složku `v1-3-1` do kořene GitHub repozitáře, commit. Otevřít `https://tripvisiondigital.github.io/trip-vision-digital/v1-3-1/`. V Tayronu testovat při stání.
