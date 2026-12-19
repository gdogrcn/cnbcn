# Ciutat Nova Barcelona: web a Squarespace (bcn.ciutatnova.cat)

Aquest repositori és per al web de Barcelona (`cnbcn.squarespace.com`, «ciutat nova 22@»). El web és privat, amb contrasenya, i encara no està publicat.

## Estat: incomplet

El web és privat i només el pot veure qui hi ha entrat. Per això només s’ha pogut copiar el que serveix la pàgina de contrasenya. **Falta el codi que fa el web de debò**, que és a l’administració de Squarespace:

- Custom CSS (blocs v2 a v16, regles `cnp-*`).
- Code injection → Header i Footer (inclou l’script que marca blocs amb classes `cnb-*` i `cns-*`).
- Blocs de codi de cada pàgina (Inici, Qui som?, Què creiem?, Què fem?, Visita’ns, Contacta, English): hexàgons, targeta del culte, marc del podcast.

Perquè hi sigui, cal copiar-ho del web en directe (cal iniciar sessió a Squarespace) o enganxar-ho aquí.

## Contingut

| Ruta | Què hi ha |
|---|---|
| `squarespace/code-injection/lock-page.html` | Code injection → Lock Page: l’estil de la pàgina de contrasenya (fons verd, diagonal groga, Jigsaw). |
| `docs/website-audit-bcn-2026-12.md` | Auditoria i registre dels canvis del 11/12/2026 (disseny nou, fotos, hexàgons). |
| `docs/bcn-proposta-v2-estat.md` | Estat del web: pàgines, patró de disseny, detalls tècnics, pendents. |
| `docs/marca-bcn-i-instagram.md` | Guia de marca i propostes d’Instagram. |
| `docs/auditoria-grn-bcn-i-portal-2026-12.md` | Auditoria conjunta de Girona i Barcelona i proposta de portal. |
| `docs/brandguide-ciutat-nova.md` | Guia de marca comuna. |

## Notes

- No s’hi han de desar contrasenyes.
- El portal `www.ciutatnova.cat` és a `ciutatnova-web`; el web de Girona és a `cngrn`.
