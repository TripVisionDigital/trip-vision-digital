# Trip Vision Digital V1.2 — technologický test 3D terénu

Tento balíček přidává **pouze novou složku `v1-2/`**. Nepřepisuje funkční `v1-dev/`, původní `v0.1/` ani kořenový `index.html`.

## Nahrání
1. Rozbal ZIP.
2. V repozitáři `TripVisionDigital/trip-vision-digital` zvol Add file → Upload files.
3. Nahraj **složku `v1-2` se souborem `index.html`** do kořene repozitáře. Soubor `README-V1.2.md` můžeš nahrát také.
4. Commit changes.
5. Otevři https://tripvisiondigital.github.io/trip-vision-digital/v1-2/

## Funkce a omezení
- Základ V1.1 + zdroj výškových dlaždic AWS Terrarium, tlačítka **2D / 1× / Vision 3×**.
- 2D záložní režim bez terénu.
- Testuj při stojícím vozidle, porovnej FPS a zda se terén načítá v APTV.
- **Důležité:** 3× nyní zvětšuje **celý** terén přes MapLibre `setTerrain`, nikoli pouze vzdálené hory. Pro zachování realistického bezprostředního okolí auta bude třeba samostatná selektivní technologie. Není zde zatím implementována holografická vrstevnicová vrstva.
- Ukazatel FPS vychází z render událostí MapLibre a není přesným měřením GPU výkonu.
- Výšková data vyžadují internet a dostupnost veřejného AWS endpointu. Použití veřejné služby pro dlouhodobý provoz je nutné dále posoudit z hlediska dostupnosti a provozních podmínek.
- Skutečné nadmořské výšky zobrazované z GPS se nezvyšují.

## Testovací protokol
Změř FPS a funkci GPS v režimu 2D, 1× a 3×. Ověř, že silnice nepůsobí deformovaně, a pošli snímek obrazovky. Test za jízdy prováděj pouze bezpečným způsobem se spolujezdcem.
