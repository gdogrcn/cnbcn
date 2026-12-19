# BCN · estat del web · 11 de desembre de 2026

Canvas: https://claude.ai/artifact/VF1bAsM1TNbw31RG6TqZzM#page-v2

## Pàgines (ja són les definitives)
| Pàgina | Adreça | Col·lecció |
|---|---|---|
| Inici (pàgina d'inici) | /inici | 6b1bd319297e4b25735065d5 |
| Qui som? | /som | 6b1bd312c8fc1043d61142a7 |
| Què creiem? | /creiem | 6b1bd30996fc1e7556cb5bbb |
| Què fem? | /fem | 6b1bd300780ab8037b1e61c9 |
| Visita’ns | /visita | 6b1bd2f449d91d73926a9d9b |
| Contacta | /contacta | 6b1bd2eb7b23b22a355b1319 |

Menú: Qui som? · Què creiem? · Què fem?. Les versions antigues són a «Not Linked» com a «(arxiu 0)» (originals) i «(arxiu 1)» (primeres còpies). El lloc continua privat (amb contrasenya).

Còpies de seguretat a la pestanya d'administració: `localStorage.cnBackupV9…V16_<id>` (pàgines), `cnCssBackupV9…V16` (CSS), `cnLockBackup` i `cnLockInjectBackup` (pàgina de contrasenya).

## Patró de pàgina
- **Capçaleres secundàries:** text a l'esquerra i un hexàgon a la dreta que baixa per sobre de la primera diagonal.
- **Diagonals** a totes les seccions, alternades i amb color rotatiu (verd, groc, coral).
- **Targeta del culte** (màx. 520 px, fons #062826): a l'inici sobre la primera diagonal; a Qui som?, Què creiem? i Què fem?, a la base de la franja amb foto; a Visita’ns, a la capçalera.
- **Marc del podcast** a l'inici: a mig camí de la franja «Predicacions», amb Spotify, Altres plataformes (anchor.fm/cn22) i YouTube.
- **Franges amples** amb foto i icones de YouTube i Instagram.
- **Bloc final i peu** amb l'estructura de Girona: «Et volem conèixer!» (Jigsaw 42 px negreta, verd), text 20 px, botó de contorn groc «contacta-hi», columnes Recursos i col·laboradors (títols grocs 25 px negreta, enllaços 20 px subratllats). Tres nivells de fons: pàgina, bloc final (vel fosc) i peu (vel més fosc), tots amb la mateixa textura.
- **Peu:** logo «cn» en stencil groc a l'esquerra, «església protestant» i © a la dreta.
- **Inici:** el logo petit del capçal està amagat (ja hi ha la marca gran).

## Pàgina de contrasenya
- Lock Screen: marca «ciutat nova barcelona» centrada (PNG generat a partir de l'SVG del web), titular «tornem molt aviat», text amb enllaços a YouTube, Instagram i correu, i la targeta del culte.
- L'estil va per **Settings → Advanced → Code Injection → Lock Page** (el CSS del web no hi arriba): fons verd amb textura, diagonal groga, Jigsaw.

## Fotos
- Sense nens a cap pàgina en ús.
- Tres fotos d'Unsplash enllaçades (Torre Glòries, parada de llibres, casa del Poblenou): convé pujar-les a Squarespace.

## Detalls tècnics
- Al mòbil, una regla apila els blocs de les seccions `cnp-*` en l'ordre del JSON: l'ordre de `gridContents` mana.
- Fotos de les franges a `.section-border` (amb `.section-background` transparent) perquè el retall de la diagonal s'hi apliqui.
- Les targetes i els hexàgons flotants porten `position:absolute` + `z-index:1001` (el separador de Squarespace té 999) i les animacions d'entrada desactivades, perquè no saltin en desplaçar.
- `end.y` d'un bloc ha de ser ≤ files − 1, o l'API respon 400.
- El contingut de la Lock Screen s'edita a /config/pages/lock-screen; es llegeix amb `/api/lock-screen/slide-summary`.

## Comprovat
390, 768, 1024 i 1440 px, les sis pàgines: sense desbordament ni text tallat, cap imatge trencada.

## Pendent
- Decidir si s'esborren les pàgines «(arxiu 0)» i «(arxiu 1)».
- Publicar el lloc quan vulgueu.
