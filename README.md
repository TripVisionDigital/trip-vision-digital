# Trip Vision Digital

Samostatný webový projekt pro APTV / VW Tayron. Veřejný repozitář pro bezplatný GitHub Pages.

## Stav
- **V0.1**: nezměněný technologický test, ověřený 11. 12. 2026 ve vozidle (59 FPS, GPS, rotace 3D mapy).
- **V1.1 DEV**: samostatná vývojová verze — styl mapy, GPS Free Drive, základní HUD, orientační FPS. Dosud netestována v APTV.
- **Vision 3×**: schválený koncept budoucí holografické krajiny; dosud není implementován.

## Odkazy po aktivaci GitHub Pages
- Start: `/trip-vision-digital/`
- Vývojová verze: `/trip-vision-digital/v1-dev/`
- Původní test: `/trip-vision-digital/v0.1/Trip-Vision-Test.html`

## Publikování
GitHub > Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: `main`, Folder: `/(root)` > Save.

## Bezpečnost a omezení
Veřejný zdrojový kód. Nepřidávat API klíče, hesla ani osobní údaje. Všechny externí mapové podklady potřebují internet. GPS vyžaduje HTTPS a povolení polohy. FPS je pouze orientační počet vykreslovacích událostí (ne přesný výkonový benchmark). Měřit a testovat v zaparkovaném vozidle nebo se spolujezdcem. Před nasazením DEM ověřit licence, atribuci a limity poskytovatele.
