# Trip Vision Digital – V1.4 Digital Design Preview

Nová **samostatná** verze na adrese `/v1-4/`. Nenahrazuje funkční V1.1, V1.2 ani V1.3.

## Co je implementované
- Reálná vektorová mapa (OpenFreeMap / MapLibre) s výrazně tmavým futuristickým barevným stylem; důraz na zlaté hlavní silnice, modré ostatní silnice a vodu.
- Vektorový stylizovaný zadní pohled na Tayron s modrým kruhem (záměrně jednoduchý SVG, **nikoli skutečný 3D model**).
- Minimalistické HUD a schované ovládání přes tlačítko „Nastavení / GPS“.
- Automatický test DEM terénu Vision 3× a vrstevnic (když jsou externí podklady dostupné).
- GPS, rychlost, nadmořská výška, ujetá vzdálenost, směr a orientační FPS.
- Při GPS kamera odsadí polohu auta níže do obrazovky. GPS data jsou skutečná pouze pokud je uživatel povolí.

## Co dosud NENÍ implementované
- Plynulé **selektivní** 3× zvýraznění pouze vzdáleného terénu; MapLibre `setTerrain` stále násobí celý terén.
- Vzdálená holografická panoramatická silueta hor přesně jako na schválené vizualizaci, uměle generované 3D stromy, realistické 3D auto, detaily mostů a památek. Obrázek byl designový cíl, nikoliv reálný výsledek.
- Záruka výkonu 59 FPS u nové scény; test v APTV teprve provést.
- Poloha auta ve spodní třetině při DEMO bez aktivní GPS (pouze GPS režim ji odsazuje).

## Jak nahrát
1. Rozbal ZIP.
2. Nahraj celou složku `v1-4` do kořene repozitáře `TripVisionDigital/trip-vision-digital` pomocí Add file → Upload files → Commit changes.
3. Otevři `https://tripvisiondigital.github.io/trip-vision-digital/v1-4/`.
4. Ve stojícím vozidle vyzkoušej vykreslení, GPS, FPS a možnost vrátit 2D režim při potížích. Srovnej s V1.3.

Vyžaduje internet pro MapLibre, OpenFreeMap, DEM a plugin vrstevnic. Webhosting: GitHub Pages.
