# Ciutat Nova Barcelona: web a Squarespace (bcn.ciutatnova.cat)

Aquest repositori és per al web de Barcelona (`cnbcn.squarespace.com`, «ciutat nova 22@»). El web és privat, amb contrasenya, i encara no està publicat.

## Estat (19/12/2026)

Això és la còpia del web en directe de Squarespace (`cnbcn.squarespace.com`, «ciutat nova 22@», privat amb contrasenya, encara no publicat). Les còpies s’han fet amb la sessió d’administració.

**Què no hi és:** la definició completa de cada pàgina del Fluid Engine (posicions exactes dels blocs a la graella, fons i fotos de les franges, ajustos de cada secció) i el formulari de contacte. Això només és a Squarespace, i a la pestanya d’administració hi ha còpies de seguretat (`localStorage.cnBackupV…`). Les imatges són a la biblioteca de Squarespace.

## Contingut

| Ruta | Què hi ha |
|---|---|
| `squarespace/custom.css` | Custom CSS en directe (versió 145), tal com el serveix Squarespace. Squarespace el compila i el minifica; aquí s’ha posat un bloc per línia. Regles `cnp-*` per a les pàgines, `cn-*` per a targetes i hexàgons. |
| `squarespace/code-injection/header.html` | Code injection → Header: tipografies Jigsaw, català (`lang="ca"` i traducció de les etiquetes de Squarespace), dades del culte (`CN.service`). |
| `squarespace/code-injection/footer.html` | Code injection → Footer: classes de blocs (`cnb-*`, `cns-*`), enllaç del logo «cn» del peu, menú mòbil, text alternatiu i H1 que falten, i l’script de plantilles de pàgines secundàries (`cnp`, que el pla de neteja vol treure). |
| `squarespace/code-injection/lock-page.html` | Code injection → Lock Page: estil de la pàgina de contrasenya. |
| `squarespace/pages/code-blocks.html` | Tots els blocs de codi de les pàgines (hexàgons, targeta del culte, podcast, mapa), amb pàgina, secció i bloc. |
| `squarespace/pages/contingut-pagines.md` | El text de cada secció de cada pàgina, en ordre, amb l’ID personalitzat de la secció. |
| `docs/` | Auditories, estat del web, guia de marca i notes d’Instagram. |

## Notes

- No s’hi han de desar contrasenyes.
- El portal `www.ciutatnova.cat` és a `ciutatnova-web`; el web de Girona és a `cngrn`.

## Arquitectura

Com encaixa aquest web amb el de Girona i el portal, i què caldria per a un gestor de continguts comú: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (la mateixa còpia és a `ciutatnova-web` i `cngrn`).
