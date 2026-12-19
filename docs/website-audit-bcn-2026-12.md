# Ciutat Nova BCN (cnbcn.squarespace.com, «ciutat nova 22@»): auditoria i estat · 11 de desembre de 2026

Les pàgines de recursos (cançoner, creiem i confessem, sèries, catecismes) s'han deixat per més endavant, a petició de l'equip.

## 11 de desembre (8): Contacta com a Girona, fotos de ciutat, hexàgons alternats

**Contacta (/contacta-1)**, amb l'estructura de la pàgina de Girona i el disseny de BCN: una sola secció amb text a l'esquerra («Et volem conèixer!», diumenge, pregària, botons Primera visita? · Instagram · YouTube) i el formulari en una targeta a la dreta (a mòbil, a sota). Sense foto a la capçalera. La secció «targeta» antiga s'ha tret.
- **Formulari** (editat a l'editor de Squarespace): tres camps, tots obligatoris: Nom i cognoms, Correu electrònic, Missatge. S'ha tret «Com ens has trobat?» i el camp doble Nom/Cognoms (sortia «Nombre/Apellido»).
- «(obligatori)» s'ha substituït per un asterisc corall a tots els formularis del web (CSS v7, `form span.required`).

**Franges amples:** només a la part baixa de les pàgines, mai a la capçalera (Contacta ja no en porta).

**Menys grups d'hexàgons:** s'han tret els grups sense context de Qui som?, Què creiem? i Què fem?. Queden el de l'inici i el de Visita’ns (després de «Què passa un diumenge»).

**Ciutat i barri on el text en parla** (fotos d'Unsplash, llicència lliure, enllaçades des d'images.unsplash.com; el crèdit és en un comentari dins del bloc de codi):
| Lloc | Foto |
|---|---|
| Qui som? · capçalera («una església per la ciutat de Barcelona») | Torre Glòries amb el tramvia (Yvan Haralambidis) |
| Què fem? · capçalera («busquem el bé de la nostra ciutat») | Torre Glòries contra el cel (Darien Attridge) |
| Què fem? · Servim («Estimem el barri») | parada de llibres al carrer, com per Sant Jordi (Sergey Sukhov) |
| Visita’ns · capçalera | cotxes passant pel carrer Pujades davant del local (cn-visita-carrer) |
| Visita’ns · Quan i on | cartell «Benvinguts a l’Església!» a l’entrada (cn-visita-cartell) |

**Hexàgons alternats:** si la capçalera té l'hexàgon a la dreta, el següent va a l'esquerra. Qui som?: capçalera dreta → «Vine diumenge» esquerra. Què fem?: capçalera dreta → Servim esquerra → «Vine diumenge» dreta. Visita’ns: capçalera dreta (ara gran, com a les altres) → Quan i on esquerra → grup → famílies dreta.

**Altres correccions**
- Què fem? · «Vine diumenge»: hi sortia el predicador; ara és la congregació cantant (cn-fem-banda-cant).
- Visita’ns · «Abans de venir»: els botons Escriu-nos i Instagram se solapaven; separats.
- Blocs de codi amb foto: la font que fa servir l'editor (`wysiwyg.source`) no coincidia amb l'HTML publicat en alguns blocs; sincronitzat, perquè en obrir un bloc no torni la foto antiga.
- Inici: H1 ocult per a cercadors i lectors de pantalla dins de la capçalera («Ciutat Nova Barcelona, església protestant al Poblenou (22@)»); el botó «contacta-hi» anava a /connecta (redirecció) i ara va a /contacta.

**Comprovat** (vista de visitant, inici i cinc còpies, 390 i 1440 px): cap desbordament, cap text tallat, cap bloc solapat, un H1 per pàgina, cap imatge sense text alternatiu ni trencada, cap text en castellà visible. La tipografia coincideix amb el canvas: escriptori h1 75 px, kicker 13 px, h2 43 px serif, h3 26 px, text 20 px, botons 19 px; mòbil 44 / 30 / 21 / 18 px.

**Fotos actuals**
| Pàgina | Fotos |
|---|---|
| Qui som? | capçalera: Torre Glòries + tramvia (Unsplash); ampla: cn-ample-pregant; vine: cn-som-banda-sala |
| Què creiem? | capçalera: cn-creiem-escoltem; ampla: cn-creiem-biblia (Joan 5,39) |
| Què fem? | capçalera: Torre Glòries (Unsplash); servim: parada de llibres (Unsplash); ampla: cn-ample-cantem; vine: cn-fem-banda-cant |
| Visita’ns | capçalera: cn-visita-carrer; quan i on: cn-visita-cartell; grup: cn-visita-cadires, cn-contacta-guitarrista, cn-visita-banda-sala; famílies: cn-creiem-escoltant; ampla: cn-ample-sala |
| Contacta | cap |

**A revisar per l'equip**
- Permís de les fotos amb nens: cn-ample-pregant, cn-creiem-escoltem, cn-creiem-escoltant.
- /donate té el títol en anglès («Donate»).
- A l'inici, «CADA DIUMENGE A LES 11.00»; a la resta del web, «11 h».

## 11 de desembre (7): franges amples i més fidelitat al canvas
- Una franja ampla amb foto i text per pàgina (CSS v5, `--cnimg` a la regla de cada secció).
- CSS v6: botons de 19 px amb el color de la secció; Ens trobem (hora | activitat); Servim amb etiquetes de colors; s'ha tret «Preguntes freqüents»; pilars de Què creiem? en or; targetes de Visita’ns com al canvas.
- Còpies de seguretat al navegador: `localStorage.cnBackupV5_<id>`, `cnBackupV7_<id>`, `cnBackupV8_<id>`; formulari original: `localStorage.cnFormBackup`.

## 11 de desembre (6): llista numerada i menú mòbil
- Llista de Qui som? amb número gran al davant. Menú mòbil com a Girona.

## 11 de desembre (5): versió 3
- «Et volem conèixer!» a totes les pàgines damunt del peu (capa 0,30), excepte Contacta. Textos de Girona a Què creiem? i Visita’ns. Tipografia ajustada.

## 11 de desembre (4): fotos reals, hexàgons i requadres amb línia
- Fotos en blocs de codi (`<div class="cnp-hex" data-t="…"><img src="…" alt="…">`). Els límits de les graelles del JSON són inclusius.

## 11 de desembre (3): disseny nou amb seccions natives, en còpies

Disseny aprovat (canvas: https://claude.ai/artifact/VF1bAsM1TNbw31RG6TqZzM).

| Còpia | Adreça | Col·lecció |
|---|---|---|
| Qui som? (Copy) | /som-1 | 6b1ba93f49d91d739265f4dd |
| Què creiem? (Copy) | /creiem-1 | 6b1bab62916398772a11fe93 |
| Què fem? (Copy) | /fem-2 | 6b1bab6e96fc1e7556c70511 |
| Visita’ns (Copy) | /visita-1 | 6b1bab7984ba41576c34ea39 |
| Contacta (Copy) | /contacta-1 | 6b1bab85f0f1b220385390b7 |

Les originals estan intactes. Tot és natiu de Squarespace i es pot editar a l'editor. Cada secció té un ID que comença per `cnp-`; el CSS (Design → Custom CSS, blocs v2–v7) només afecta aquestes seccions (excepte l'asterisc dels formularis).

**Quan l'equip doni el vistiplau:** canviar les adreces (original → `/som-antic` desactivada, còpia → `/som`, etc.), posar les còpies al menú principal i treure les originals.

## Pendent
1. **Publicar el web** (ara és privat). Cal vistiplau.
2. Fer el canvi final de les còpies (vegeu a dalt).
3. Netejar restes de l'intent amb codi (script «Secondary pages (cnp)» al Footer, CSS `.cnp-host`/`cn-sec`, `-band`, `.sqs-block-image`).
4. **/blog:** bloc «Recursos» amb enllaç a `cn22.org`.
5. Neteja de pàgines a «Not Linked» (cal vistiplau).
6. Sitemap, og:image, dades estructurades.
