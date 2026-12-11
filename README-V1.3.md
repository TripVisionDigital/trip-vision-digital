# Trip Vision Digital – V1.3 Holographic Horizon (test)

## Instalace bez narušení předchozích verzí
1. Rozbal ZIP a do kořene GitHub repozitáře nahraj **celou složku `v1-3`** (obsahuje `index.html`). Můžeš také přidat `README-V1.3.md`.
2. Potvrď Commit changes. NEMĚŇ `v0.1/`, `v1-dev/`, `v1-2/` ani kořenový `index.html`.
3. Otevři https://tripvisiondigital.github.io/trip-vision-digital/v1-3/

## Co je implementováno
- Zachováno jádro V1.2: MapLibre, OpenFreeMap, GPS, režimy 2D / 1× / Vision 3×, grafika Smart Horizon.
- Nový přepínač **Vrstevnice: zap./vyp.**; izolinie jsou generovány na zařízení z reálných AWS Terrarium DEM dlaždic pomocí open-source maplibre-contour 0.1.0 (BSD-3-Clause).
- Jemné cyanové poloprůhledné čáry, bez těžkých textur či modelů navíc. Základní atmosférické přechody z V1.2 zůstávají.
- Pokud plugin není dostupný, vrstevnice zůstanou vypnuté a původní mapa má fungovat dál.

## Co zatím NENÍ implementováno
- Skutečné geometrické rozlišení blízkého realistického okolí a vzdáleného holografického terénu. Vrstevnice se v této verzi vykreslují na celém viditelném terénu (pouze transparentní styl), nikoli výhradně v dálce.
- Samostatné zvýraznění **jen** vzdálených kopců. Vision 3× stále zvětšuje celý výškový model (stejně jako V1.2).
- Verifikace nové verze v APTV; dynamické LOD a model auta zatím ne.
- Dlouhodobá dostupnost a podmínky AWS DEM služby nejsou zaručené.

## Test ve stojícím autě
1. Otevři V1.3, zapni Vision 3×.
2. Změř FPS s vrstevnicemi vypnutými a zapnutými na stejném místě a při stejné kameře. Ukazatel FPS je jen odhad z render událostí, nikoliv GPU benchmark.
3. Zkus GPS, mapu posunout a otočit; sleduj chyby nebo trhání.
4. Zaznamenej screenshot. Pokud se vrstevnice nezobrazí, zkus horskou oblast a internetové připojení.

Testovat při stání nebo se spolujezdcem. Data a plugin se načítají přes internet. Nepřidávej tajné klíče do veřejného repozitáře.
