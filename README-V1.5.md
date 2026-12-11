# Trip Vision Digital – V1.5 Digital Scene Rebuild

Tato verze je samostatná a nijak nemění `v1-4`, `v1-3-1`, `v1-2`, `v1-dev` ani `v0.1`.

## Cíl
V1.5 přestává být jen „mapa s upravenými barvami“. Poprvé skládá **futuristickou digitální scénu**:
- kamera níže za vozidlem,
- výrazné zlaté silnice,
- tmavý modrý podklad,
- lehčí holografické budovy,
- silnější stylizovaný Tayron,
- minimalistický HUD,
- obrazovkový holografický horizont jako vizuální vrstva,
- GPS, DEM a Vision 3× zachovány.

## Důležité omezení
- Holografický horizont je nyní **designový overlay**, nikoliv přesná 3D rekonstrukce vzdálených kopců.
- Reálná mapa pod ním běží dál z OpenFreeMap / OSM stylu.
- Vision 3× stále pracuje s terénem jako celkem; selektivní zvýšení jen ve vzdálené zóně je samostatný další krok.

## Instalace
1. Rozbalit ZIP.
2. Do kořene GitHub repozitáře nahrát složku `v1-5`.
3. Commit changes.
4. Otevřít `https://tripvisiondigital.github.io/trip-vision-digital/v1-5/`.

## Co testovat
- zda vzhled odpovídá schválenému futuristickému směru,
- zda GPS funguje,
- zda se drží FPS kolem 59,
- zda nižší kamera a silnější Tayron působí lépe než V1.4.
