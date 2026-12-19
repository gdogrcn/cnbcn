# Auditoria conjunta GRN + BCN i proposta de portal · 11 de desembre de 2026

Mètode: rastreig del sitemap i de les pàgines de primer nivell de tots dos webs (estat, idioma, H1, descripció, text alternatiu, enllaços interns), lectura del CSS propi de cada web i les revisions visuals d'aquesta setmana. El rastreig llegeix l'HTML abans que s'executin els scripts: els textos en castellà que hi surten («Nombre», «Leer más») ja es tradueixen en pantalla, però continuen sent al codi.

## 1. Què tenen en comú els dos dissenys

| Element | Girona | Barcelona | Comú |
|---|---|---|---|
| Tipografia | Jigsaw (títols, botons), Coranto 2 (text), Jigsaw Stencil (marca) | igual | **Sí, idèntic** |
| Marca | «ciutat / nova / grn» en tres línies, a dalt a l'esquerra | «ciutat / nova / 22@» | Sí; a la dreta, «església protestant» |
| Divisor | diagonal entre seccions | diagonal de 3 vw amb línia fina de color | **Sí** |
| Etiquetes | majúscules, 13 px, espaiat .12 em | igual | Sí |
| Botons | píndola (radi 999 px), plens | píndola, de contorn | Forma sí; farcit no |
| Targetes | radi 16–24 px | radi 24–28 px | Sí (cantonades arrodonides) |
| Xifres | alineades (lining) | igual | Sí |
| Paleta | fons clar; marí #042E42, groc #FFC524, blau #0084C1, taronja #B4470C | fons fosc #08302E amb gra; turquesa #16C4CA, or #F4B62C, corall #FF7061 | **Estructura**: un to fosc, un clar i tres accents (groc/or, blau/turquesa, taronja/corall) |
| Fotos | rectangles arrodonits | hexàgons inclinats | No |
| Estructura | Qui som? · Què creiem? · Visita’ns · Calendari · Contacta | Qui som? · Què creiem? · Què fem? · Visita’ns · Contacta | Sí, gairebé |
| Missatges | «Et volem conèixer!», «Cada diumenge a les 11 h», visió i missió | igual | Sí |
| Menú mòbil | enllaços en Coranto + targeta del culte | igual (adaptat) | Sí |

En resum: comparteixen **tipografia, marca, diagonal, etiquetes, píndoles, cantonades i to de veu**. Es diferencien en **clar/fosc, colors concrets i forma de les fotos**. Això és el que hauria d'heretar el portal (punt 4).

## 2. Barcelona: què falta per tenir-lo a punt

**Fet aquesta setmana:** cinc pàgines noves (còpies) amb disseny coherent, mòbil comprovat, formulari net, menú mòbil, H1 a l'inici.

**Per ordre de prioritat**

1. **Fer el canvi de les còpies** (cal vistiplau). Avui /creiem i /contacta originals no tenen H1 i /contacta encara té el formulari antic. Còpies → /som, /creiem, /fem, /visita, /contacta; originals desactivades; menú principal amb les cinc pàgines.
2. **Sitemap: 180 adreces, la majoria soroll.** Quan es publiqui, Google les veurà totes.
   - Proves i restes per desactivar o amagar (cal vistiplau): /home, /home-1, /index, /new-page, /inici, /connecta-1, /ncc-1, /fem-1, /heidelberg1 («Blog 1»), /recursos1, /trasllat, /live, /converses, /raons.
   - /blog (72) i /musica (56) són contingut real: es queden fins que passin al portal.
3. **Coherència de comunicació**
   - Hora: «11.00» a l'inici, «11 h» a la resta → «11 h» a tot arreu.
   - /donate: títol en anglès i sense H1 → «Donar».
   - L'inici diu «ciutat nova barcelona» i el títol del web «ciutat nova 22@»: decidir un nom per a títols i cercadors.
   - Peu: mateixos enllaços que la secció «Et volem conèixer!» (Predicacions, Articles, Cançoner, Creiem i confessem, Donar).
4. **Pàgines de recursos** (ajornades): sense descripció ni H1 coherent (/musica té 56 H1, /blog 20, /ncc 4; /la-confessi-belga, /els-canons-de-dordt i /live, cap). Si passen al portal, no val la pena arreglar-les aquí.
5. **Robustesa**
   - Les tres fotos d'Unsplash s'enllacen des del servidor d'Unsplash: millor baixar-les i pujar-les a «photo assets».
   - Idioma al codi: `es-ES` (Squarespace no té català); l'script el canvia a `ca`. Es resol de debò amb el portal propi.
   - Neteja de codi: script «Secondary pages (cnp)» al peu i CSS antic (`.cnp-host`, `cn-sec`, `-band`).
6. **Abans de publicar:** imatge per compartir (og:image), dades de l'església (adreça, horari) a Settings → Business information, permís de les fotos amb nens.

## 3. Girona: millores petites

1. **Enllaços trencats al peu:** /musica (404); /connecta i /creiemiconfessem depenen de redireccions. Apuntar-los directament a /contacta, /creiem i al cançoner real (o treure'l).
2. **/proves-inici** és públic i indexable (6 imatges sense text alternatiu): desactivar-la.
3. **/support i /steun:** sense H1 i amb 3 i 1 imatges sense text alternatiu.
4. **/creiem:** una imatge sense text alternatiu.
5. **/calendari:** 11 H1 (un per esdeveniment). Deixar un sol H1 a la capçalera i passar els títols a H2 des de l'script del calendari.
6. **Formularis:** substituir «(obligatori)» per l'asterisc, com a Barcelona (una regla de CSS).
7. **Menú d'escriptori:** afegir-hi Visita’ns i Calendari, com al mòbil.
8. Opcional, per acostar els dos webs: el mateix ordre de menú i la mateixa targeta «Vine diumenge» al final de cada pàgina.

## 4. Portal Ciutat Nova: proposta de base

**Idea:** un web sobri i neutre que presenta «ciutat nova» i fa de porta a les dues localitats i als recursos. Hereta el que és comú i no pren partit per cap dels dos colors.

**Sistema**
- **Tipografia:** Jigsaw per a títols, etiquetes i botons; Coranto 2 per al text; Jigsaw Stencil només per a la marca «ciutat nova». Xifres alineades. (Cal afegir el domini nou a la llicència de Typotheque.)
- **Color:** fons paper clar (#F7F7F4), tinta fosca neutra (#10211F), un sol accent compartit, el groc/or (#F9BD28, entre el de Girona i el de Barcelona). Cada localitat apareix amb els seus colors: Girona marí i groc; Barcelona verd fosc, turquesa i corall.
- **Diagonal:** el divisor de 3 vw amb línia fina, entre capçalera i contingut i entre blocs.
- **Formes:** píndoles de contorn, targetes amb radi de 24 px, etiquetes en majúscules de 13 px. Sense hexàgons (són de Barcelona).
- **Escala:** h1 clamp(40px, 5.5vw, 80px); h2 clamp(30px, 3vw, 44px); h3 26 px; text 20 px (18 px a mòbil); línia màxima d'uns 38 em.

**Pàgina d'inici**
1. Capçalera: marca «ciutat nova» · Recursos · Girona · Barcelona.
2. Frase curta de visió (la compartida pels dos webs).
3. **Dues targetes grans, separades per la diagonal:** «Girona» i «Barcelona», cadascuna amb els seus colors, «Cada diumenge a les 11 h», adreça i botó cap al seu web.
4. **Recursos**, en graella de targetes: Creiem i confessem (credos, Heidelberg, Confessió belga, Cànons de Dordt, Nou catecisme de la ciutat) · Articles · Cançoner · Predicacions i sèries.
5. Peu: col·laboradors, Donar, xarxes.

**Recursos:** plantilles de lectura simples (una columna en Coranto, índex lateral als catecismes, cerca al cançoner). És contingut de text: ideal per a un web estàtic, ràpid i amb `lang="ca"` real.

**Propostes de disseny (11 de desembre, canvas https://claude.ai/artifact/4CpQyVnAr1TTig3MMnzBGk, amb Jigsaw, Jigsaw Stencil i Coranto 2 reals):** 1 Paper (índex de llibre, paper i tinta, subratllat groc) · 3 Biblioteca (recursos primer: cerca i catàleg de credos amb any i mida) · 4 Nit (fons fosc, marca en gran, manifest en Jigsaw Cursive) · 5 Síntesi (obertura de Paper, franja fosca de Nit amb els recursos i les 11 h, pàgina de recursos de Biblioteca en paper). «Dues portes» descartada. Preferència actual: Paper i Nit; Biblioteca per als recursos. A la franja fosca, tot en Jigsaw (ni Cursive ni Coranto).

**Valors principals (decisió de l'equip):** l'evangeli al centre i la llengua catalana. Al portal surten primer a «Som…»: «Centrats en Crist, oberts a tota la vida» i «En català, per a tothom».

**Marca del portal (decisió de l'equip, 13 de desembre):** «cn» en minúscules, en Jigsaw Stencil. Sempre. Ni «ciutat nova» en tres línies ni una tercera línia de lloc (aquestes són de grn i 22@). El text «Barcelona · Girona» pot anar al costat, en Jigsaw.

**Marca comuna, tres propostes (13 de desembre, canvas https://claude.ai/artifact/3QoinhphCA9r1z2hVSTpQK):** tauler 0 amb els elements que fan que sigui Ciutat Nova (marca en plantilla, diagonal amb filet, un fosc + un clar + tres accents, Jigsaw/Coranto/Stencil, peces petites, targeta del culte i veu) i el que ha de fer la portada. A · Diagonal (el portal d'ara tallat amb diagonals i filets de color, targetes de les ciutats sobre la primera diagonal) · B · Franges de color (cada bloc un color a tota amplada, «cn» gegant, tall en paper entre franges) · C · Nit i paper (fosc amb gra, «cn» gran en groc, «Aquesta setmana» en paper). Fosc comú proposat: #062F38 (entre el marí de GRN i el verd de BCN); taronja comú #EE6440.

**Nom i ordre (decisió de l'equip):** «Església protestant a Barcelona i Girona», en singular. Barcelona sempre va primer: menús, llistes, adreces i textos.

**Contingut de «Creiem i confessem» a BCN (revisat l'11 de desembre):**
- /creiemiconfessem: base doctrinal (Credo dels Apòstols, Heidelberg, declaració de l'Aliança Evangèlica adaptada, 9 articles) i «catòlica, evangèlica i reformada».
- /credosuniversals: Apòstols, Nicea-Constantinoble i Calcedònia.
- /heidelberg: traducció pròpia fins al Diumenge 11 (P 1–30), amb notes bíbliques.
- /ncc: el Nou catecisme de la ciutat sencer.
- /la-confessi-belga: buida.
- /els-canons-de-dordt: només text de plantilla en anglès («Introduce your brand»). Desactivar-la abans de publicar.
- A revisar: /creiemiconfessem diu que el Nou catecisme és del 2017; es va publicar el 2012.

**Cançoner (BCN /musica):** 55 cançons. Cada pàgina té lletra, crèdits, partitura en PDF i enllaços anterior/següent. «Senyor, venim a tu» i «Tu ets» no tenen partitura. A «Parla, oh Déu» i «Un dia gloriós», els crèdits estan barrejats amb la lletra. Els acords i l'àudio són a Planning Center.

**Mitjans (revisat l'11 de desembre):**
- **YouTube compartit, @CiutatNova:** 408 vídeos. Una llista per sèrie i per predicador, una de «Sermons (English)» (11) i el pòdcast «Ciutat Nova GRN» (41 episodis).
- **Pòdcast de BCN, «Sermons setmanals (BCN)»:** Spotify (show 4MAE50hV12Im38xZY6h9iY) i Apple (id1479445477). Setmanal des del setembre del 2019, uns 330 episodis.
- **GRN:** sèries «Així és Déu» (12 predicacions, 9 a YouTube) i «Al voltant del pessebre» (6, del 13 de desembre al 10 de gener).
- **BCN /series:** 6 pàgines antigues (Colossencs, Filipencs, Isaïes 40, Mateu 5–7, Apocalipsi 2–3, La realitat del Nadal). La de Nadal mostra el contingut d'una altra sèrie.
- **Correcció:** els enllaços curts de les llistes de GRN (`list=PLcvEatd3Evo4`, `list=PLDKQK3MchNLI`) no estan tallats. Són el format nou d'identificador de YouTube i funcionen (el punt 16 de website-audit-2026-12 era erroni).
- **Portades (11 de desembre):** 22 imatges al canvas del portal, a la pàgina «8 · Predicacions i sèries».
  - De GRN: Al voltant del pessebre, Josep i Així és Déu.
  - De BCN /series: Apocalipsi 2–3, Mateu 5–7 i Isaïes 40.
  - La portada del pòdcast «Sermons setmanals».
  - Les miniatures de YouTube de 15 sèries.
  - Sense portada pròpia: Proverbis a l'estiu, Mateu, Nadal a la ciutat 2025, Setmana Santa 2025, Colossencs i Filipencs.
- **Sèrie actual de BCN:** «Un conte de Nadal» (Advent 2026). El primer vídeo és «El passat que no podem canviar» (Salm 51).

**Web www.ciutatnova.cat (11 de desembre):**
- **Primera versió:** pàgina d'inici estàtica, a partir de «5 · Síntesi». Lliurada en un zip per pujar a SWHosting (`public_html`). Previsualització privada: https://claude.ai/artifact/BUMXKfS6LrDJ6pZ6GCTZRN
- **Lletres:** els mateixos projectes que GRN, Typotheque `WF-013153-003425` (Jigsaw) i Adobe Fonts `fhd8pmw` (Coranto 2).
  - Cal afegir `www.ciutatnova.cat` i `ciutatnova.cat` als dos projectes.
  - Cal afegir el Jigsaw Light (300) al de Typotheque.
- **DNS a Cloudflare** (liz/ashton.ns.cloudflare.com), no a SWHosting:
  - `ciutatnova.cat` i `www` passen pel servidor intermediari de Cloudflare. Des del vespre de l'11 de desembre, `www` ja serveix el portal («Ciutat Nova · Església protestant a Barcelona i Girona»). Ja no hi ha la redirecció 302 a `grn.ciutatnova.cat`, tot i que un navegador que l'hagi vist abans la pot tenir guardada a la memòria cau.
  - `bcn` i `grn` són CNAME a `ext-cust.squarespace.com`.
  - El correu (MX i TXT) és a iCloud: no s'ha de tocar.
- **Squarespace:**
  - `ciutatnova.cat` està connectat al web de **Girona** (`cngrn`), amb «DNS Error». Cal treure'l d'allà, no del de Barcelona.
  - Barcelona (`cnbcn`) només té `bcn.ciutatnova.cat` (principal) i `cn22.org`.
- **`bcn.ciutatnova.cat`:** encara és privat (pàgina «tornem molt aviat», correu info@ciutatnova.cat).

**Migració:** redireccions 301 des de bcn.ciutatnova.cat (/blog, /musica, /creiemiconfessem, /heidelberg, /ncc, /series) cap al portal; després es poden treure de Squarespace, i el sitemap de BCN queda en unes 10 pàgines. Els dos webs locals enllacen «Recursos» al portal.
