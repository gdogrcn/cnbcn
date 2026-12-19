# Ciutat Nova brand guide (for Claude threads) · 18/12/2026

Read this first whenever you write, design or code anything for Ciutat Nova (Girona = GRN, Barcelona = BCN, and the shared portal www.ciutatnova.cat). It gathers decisions recorded in the other project docs; where a value is still open, it says so. Owners: Guido (GG) and Evelin Groeneveld, church planters in Girona.

---

## 1. Who we are

- **Name:** Ciutat Nova. One church: «Església protestant a Barcelona i Girona» (singular). **Barcelona always comes first** in menus, lists, addresses and copy.
- **Local names:** Ciutat Nova GRN (Girona), Ciutat Nova 22@ (Barcelona). Use a non-breaking space in «Ciutat Nova GRN».
- **Core values (team decision):** the gospel at the centre, and the Catalan language. Portal lines: «Centrats en Crist, oberts a tota la vida» · «En català, per a tothom». Also «Arrelats i enviats».
- **Identity:** «catòlica, evangèlica i reformada». Confessional basis: Apostles’ Creed, Nicene-Constantinopolitan, Chalcedon, Heidelberg, Belgic Confession, Canons of Dort, New City Catechism.
- **Sunday:** «Cada diumenge a les 11 h» (always «11 h», never «11.00»). Girona: Little Marga & Rita, Carrer de la Rutlla, 3 · 17002 Girona (the venue changes on some Sundays: point to /calendari).

## 2. Voice and tone

- **Catalan first.** The sites are in Catalan; Spanish appears only when searched for. English and Dutch only for supporter material (newsletter, print for partner churches).
- Warm, plain and direct. Explain church terms briefly; assume the reader may be new to faith. Short sentences. No pressure («Pots venir tal com ets», «Sense cap compromís»).
- **God-centred, not leader-centred:** no photos of musicians or preachers as the focus; worship is directed to God.
- Address the reader as «tu».
- **Typography in text (project rule):** always curly, typographic apostrophes and quotes: ’ not ', « » for Catalan quotations, “ ” in English and Dutch. Non-breaking spaces to avoid widows and split names.
- Don’t write “Spain” in English copy; say “Girona, Catalonia, an hour north of Barcelona”.

## 3. Logo

- **Girona logo:** «cn» mark in full colour, colours `#FFC524` yellow, `#0084C1` blue, `#F26B15` orange (file `logo.svg` / `full-color.png`). Signature detail: the orange dot, blue where it overlaps a photo (Multiply).
- **Local lockups:** «ciutat / nova / grn» and «ciutat / nova / 22@» in three lines, Jigsaw Stencil; «església protestant» to the right.
- **Portal / shared mark (team decision, 13/12):** «cn» in lower case, Jigsaw Stencil, always. No three-line version and no place line on the portal. «Barcelona · Girona» may sit beside it in Jigsaw.
- The yellow «cn» on light paper is decorative (contrast 1.5:1): mark it `aria-hidden`, and include the visible text in the accessible name («cn — Ciutat Nova, inici»).

## 4. Typography

| Role | Typeface | Notes |
|---|---|---|
| Page and section titles, newsletter masthead, large quotes | **Coranto 2** Regular (Adobe Fonts, kit `fhd8pmw`, family `coranto-2`) | Italic for quotations; Bold exists but is not used in the house style. Never fake a weight |
| Everything else: body on GRN, navigation, buttons, labels, captions | **Jigsaw** Regular / Medium / Bold (Typotheque, `WF-013153-003425`) | Body on the portal and in long documents is Coranto |
| Brand mark, h5 accents, big numbers | **Jigsaw Stencil** | Marks only, never running text |
| ♭ ♮ ♯ in chords | **CN Alteracions** (own font, `assets/type/`) | Jigsaw lacks these glyphs |

CSS stacks:
```css
--cn-sans: "Jigsaw", "Helvetica Neue", Helvetica, Arial, sans-serif;
--cn-stencil: "Jigsaw Stencil", "Jigsaw", "Helvetica Neue", Arial, sans-serif;
--cn-serif: coranto-2, Georgia, serif;
```
Email fallbacks: `'Jigsaw', Arial, Helvetica, sans-serif` and `'Coranto 2', Georgia, serif`.

**Rules**
- Lining figures everywhere (`font-variant-numeric: lining-nums`).
- The fonts’ own kerning; no manual kerning. No tracking except **all-caps labels: 13 px, 0.12 em**, Jigsaw Bold/Medium.
- `text-wrap: balance` on intros and headings, `pretty` on body.
- Rule of thumb (15/12): Coranto for page and section titles, Jigsaw for the rest. Coranto Bold appears nowhere.
- The font files (Jigsaw with Italic and Cursive, Coranto 2 Regular/Italic/Bold) are bundled in the `ciutat-nova-brand` skill (18/12). Jigsaw Stencil is not.

**Web type scale (site.css variables):** `--fs-xs` 13 · `--fs-s` 15 · `--fs-m` 17 · `--fs-body` 18–20 · `--fs-lead` 20–23 · `--fs-h3` 21–25 · `--fs-h2` 32–44 · `--fs-h2-xl` 44–72 · `--fs-h1` 48–95. Body line max ≈ 38 em.

**Print scale (A4/Letter):** 80 headline / 30 panel titles / 18 subheads bold / 16 body / 14 captions / 12 footer.

## 5. Colour

Structure shared by both cities: **one dark, one light, three accents** (yellow/gold, blue/turquoise, orange/coral).

**Girona (GRN)**
| Token | Hex | Use |
|---|---|---|
| Marí (web ink) | `#042E42` | Text and dark bands on grn.ciutatnova.cat |
| Navy (print/email ink) | `#1B2F4B` | Text in print and newsletter |
| Groc / yellow | `#FFC524` | Logo, highlights, play buttons (GRN = brand yellow) |
| Logo blau | `#0084C1` | Links, large type only |
| Blau | `#006E9F` | Panels with white text, small blue text |
| Blau mitjà | `#36699F` | «Girona!» in the newsletter wordmark |
| Taronja | `#F26B15` | Dot, icons |
| Taronja fosc | `#B4470C` | Small orange text, caps labels (passes contrast) |
| Roze licht | `#FDEBDD` | Highlight boxes (print) |
| Leisteen | `#44546A` | Footers (print) |
| Card grey | `#EEF1F3` | Calendar cards |
| Paper | `#FFFFFF` / `#F7F5F0` | Page background |

**Barcelona (BCN):** dark green `#08302E` with grain · turquoise `#16C4CA` · gold `#F4B62C` · coral `#FF7061` · kicker turquoise `#0B7D82` (darken to `#0A747A` for contrast). Photos in tilted **hexagons** (BCN only).

**Portal (shared):** paper `#F7F7F4` · ink `#10211F` · one accent, yellow/gold `#F9BD28` · readable yellow text uses ochre `#8A5E00` · brand black `#1B1B19` (`var(--ink)`). Proposed common dark `#062F38` and orange `#EE6440` (not yet decided).

**Newsletter backgrounds (soft):** Licht `#F4F2EE` · Boter `#FAE8B4` · Roze `#F8E3D6` · Perzik `#F6CDB0` · Hemelsblauw `#D9E8F0` · Salie/Christmas `#D6E4DA` (ink `#1E4A39`, accent `#B4470C`) · Dennengroen `#2E4B42` (white, accent `#F4D58D`) · Antraciet mono `#2B2B2B`.

**Open point:** two near-identical yellows (`#FFC524` GRN vs `#F9BD28` portal) and two navies (`#042E42` web vs `#1B2F4B` print). Keep each in its own medium until the team unifies them.

## 6. Shapes and layout

- **Diagonal divider:** 3 vw diagonal with a thin coloured rule, between header and content and between blocks. Signature element for both cities.
- **Radii (three only):** pill `999px` (`--r-pill`), card `16px` (`--r-card`; 24 px on print panels and portal cards), small `4px` (`--r-s`). Video players 30 px with a soft deep shadow.
- **Buttons:** pills. GRN filled, BCN outline. Jigsaw 600.
- **Photos:** rounded rectangles (GRN); hexagons (BCN only, never on the portal). Keep faces uncropped (`object-position: 50% 0%`). Check consent before showing children’s faces.
- **Social images:** 1200 × 630, «Què, quan i on» template: blue duotone photo, yellow Jigsaw Stencil headline, real logo.
- **Icons:** 24 px stroke icons, stroke 2, round caps, orange.
- **Accessibility:** contrast 4.5:1 for readable text, `:focus-visible`, «Salta al contingut», respect `prefers-reduced-motion`, unique `aria-label` on each search.

## 7. Medium-specific notes

- **Squarespace (grn.ciutatnova.cat):** Jigsaw loaded in Code injection → Header; custom CSS in `claude/custom-css-cleaned.css`. LESS breaks on `saturate()` inside `filter`: escape with `~"…"`.
- **Static portal (www.ciutatnova.cat):** edit CSS in `tools/css/site/*.css` modules, never in `site/assets/css/`; build with `python3 tools/build_all.py`. Fonts are not in the zip (licence); CN Alteracions is.
- **Newsletter «Hola from Girona!»:** masthead in Coranto 2 («Hola from» navy, «Girona!» `#36699F`), content in white cards (12 px corners), 600 px, 32 px margins, NL and EN, 2–3 times a year. See `claude/mailchimp-sjabloon.md`.
- **Print:** use the `ciutat-nova-print` skill (posters, flyers; IDML + PDF delivery). Dutch/A4 for Antwerp (CGK), English/US Letter for American churches.

## 8. Fixed facts and links

- Web: grn.ciutatnova.cat · www.ciutatnova.cat · Instagram @ciutatnovagrn · YouTube @CiutatNova
- Support: NL grn.ciutatnova.cat/steun · EN grn.ciutatnova.cat/support · give grn.ciutatnova.cat/give
- IBAN: ES80 0182 1379 3002 0231 9890 · Església Ciutat Nova GRN · BIC BBVAESMMXXX
- WhatsApp channel «Hola from Girona»: https://whatsapp.com/channel/0029Vb9qI4wEFeXi0BUENP3f
- Bible references link to BCI on bible.com (version 335).

## 9. Quick checklist before you hand anything over

1. Catalan first, «tu», plain words; Barcelona before Girona.
2. Curly ’ and « » / “ ”; «11 h»; non-breaking spaces in names.
3. Coranto for titles, Jigsaw for the rest, Stencil only for the mark; no fake bold/italic.
4. Colours from the right palette for the medium (GRN, BCN or portal); readable text passes 4.5:1.
5. Radii: pill, card, small. Diagonal divider where sections change.
6. No hexagons outside Barcelona; no leader-focused photos.
