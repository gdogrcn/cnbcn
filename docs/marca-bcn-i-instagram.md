# Ciutat Nova Barcelona: guia de marca i Instagram (11/12/2026)

- **Guia de marca** (sistema de disseny, compartible): https://claude.ai/artifact/AnqctXDwNLnvTBP7Vubn87. Marca en vector (fosc, clar, una tinta), colors (14 tokens, temes fosc i clar), tipografia (Jigsaw, Coranto 2, Jigsaw Stencil), hexàgon, diagonal, targeta del culte, botons, llista numerada, marc del podcast, menú mòbil; veu i to, fotografia, detalls tipogràfics.
- **Instagram, tres propostes** (llenç): https://claude.ai/artifact/HTpe18DS9ZkKFoScfh1Zmg. A · Diagonal (el web portat a Instagram), B · Bresc (color a tota pàgina, lletra gran), C · Paper (clar, tipus full parroquial). Cada proposta: culte, cita, predicació, activitat (pregària), story i portades de destacats. Les fotos són espais per deixar-hi imatges; les lletres de prova són Source Sans 3 / Source Serif 4.

## Notes tècniques del web (après avui)
- L'script de capçalera que posava `cn-sec cn-p-<pàgina>` a /som, /creiem, /fem, /visita, /contacta està desactivat: activava CSS del disseny antic. La vista prèvia per iframe srcdoc no el veia (el camí no és /som): comprovar sempre també a la pàgina real (iframe de l'editor a /config/pages).
- LESS de Squarespace: `saturate()` dins de `filter` trenca tot el CSS; cal escapar-lo amb `~"…"`.
- Footer: script que marca blocs amb classes `cnb-*` / `cns-*`; el CSS té regles duplicades per classe a més de `:has()`.
