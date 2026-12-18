# Redesign Plan: Graded Audit Response

Branch: `redesign/batch-2-from-muse` (from `origin/redesign/muse-wonder-batch-1` @ `d9137b4`). Batch 1 delivered 5 ground-up redesigns; Batch 2 delivers the next 6 priority total-redesigns below. Everything else is mapped for Batch 3+.

## What "good" means here (from the loved references)

Studied before redesigning: `eatright-office-lunch` (template eat), `patabah-booklist-pickup` (template book), `tiny-toes-admissions` (template tiny-toes). Shared craft:

- One strong type voice per brand (Gabarito 800 / Instrument Serif + Archivo / Fredoka), huge display headlines, tight tracking.
- One proposed interactive widget per page ("Proposed next step"), everything else supports it. Sample data is always labelled.
- Real photos from the business, generous spacing (sections breathe at ~100px), one accent locked per page, mobile collapses cleanly.
- Single-file `index.html`, inline CSS, local `img/` photos, concept ribbon + footer credit. Batch 1 keeps this architecture.

Anti-patterns killed in Batch 1: repeated eyebrow + headline + 3-card grids, identical agro/pharma hero-metric templates, cramped stacked cards, generic stock-icon rows.

## Batch 1: Done in this branch

| Site | New direction | Proposed widget | Type / colour voice |
|---|---|---|---|
| `turning-heads-booking` | Beauty-editorial salon poster. Asymmetric hero, arched photo, service index with rules, dark booking card. | 3-tap booking: service + stylist + time chips update a live "Your chair" summary; deposit CTA confirms as sample. | DM Serif Display + Outfit; ink, coral, sand, gold tag. |
| `okomu-oil-palm` | Estate field ledger. Dark pine hero, mono data ledger (19,011 ha / 74,370 t / 9,097 t / 7,453 jobs), product rows by code (CPO, PK, EXPORT). | Quote enquiry: product + quantity selects update an enquiry summary; send confirms as sample. | Archivo 900 + IBM Plex Mono; pine green, sun yellow. |
| `neimeth-field-sales` | Rep route sheet (breaks the medicinal template). Day-as-timeline, navy + amber, coverage the manager can read at a glance. | Working route: tap "Check in" on stops to advance visits/orders, progress meter fills; reset restores the sample day. | Bricolage Grotesque + Archivo; deep navy, amber. |
| `multitrex-bean-suppliers` | Cocoa warehouse ticket. Dark cocoa hero, capacity marquee, perforated delivery ticket. | Delivery booking: supplier type, gate slot, weight slider and moisture select update the ticket (weight, grade band, status). This week's lots listed below. | Archivo Black + IBM Plex Mono; cocoa brown, amber, paper. |
| `geovita-where-to-buy` | Market board locator. Big market signage type, city pills, seller board with initial avatars. | City filter (Lagos / Port Harcourt / Delta / Trade Fair) re-renders sellers instantly; Call/WhatsApp act as labelled samples. | Sora 800; leaf green, tomato, sun stamp. |

Each redesign uses only photos already in its own `img/` folder, keeps the real facts (addresses, hours, products, figures) from the old page, and adds working vanilla-JS for its widget (no dead mock buttons). No two share a layout skeleton.

## Batch 2: Done in this branch (`redesign/batch-2-from-muse`)

| Site | New direction | Proposed widget | Type / colour voice |
|---|---|---|---|
| `primus-pharmacy-refills` | Warm clinic refill counter (drops old medicinal pattern). Ajao Estate pills, numbered care services, counter + shelf photography. | Monthly refill counter: toggle medicines, switch Counter pickup vs Lagos delivery, pick refill day, confirm as sample. | Plus Jakarta Sans 800 + DM Sans; clinic green, mint, apricot. |
| `may-baker-verify` | Industrial pack-verification desk (drops old medicinal template & `style.css`). Dark slate/crimson hero, 5-pack filterable shelf, Ikeja heritage. | Working batch-code verifier: type or click sample codes (`MB-PARA-2026`, `MB-AMLO-084`, `MB-LOXA-EXP`, `MB-991-FAKE`) for live GENUINE / CHECK EXPIRY / FLAGGED stamp. | Space Grotesk 700 + IBM Plex Mono; slate ink, crimson, steel. |
| `greenstone-parent-notices` | Editorial school noticeboard (tiny-toes warmth + `template book` hard borders & offset shadows). Term week strip, campus photo mosaic. | Noticeboard with class filters (All / Creche / Nursery / Primary) and working Acknowledge read-receipt buttons updating a live progress bar. | Instrument Serif + Plus Jakarta Sans; cream paper, forest green, marigold. |
| `ultra-taste-soup-orders` | Closest to `template eat`: giant centered display type, 3-photo appetite hero with tilted stickers, Ogba-Ikeja catering menu. | Weekly soup pot planner: pick soup (6 options), litre size (1L/2L/4L), delivery day, and pot-count stepper updating a live order card. | Gabarito 800; white, deep plum, stew red, warm gold. |
| `zichis-investor-centre` | Institutional investor ledger (drops old agro template & `style.css`). Dark slate hero with CSS 2024-2030 hectare bar chart, 4-column mono ledger. | Filterable filings table (All / Results / AGM / Governance) with sample PDF preview + working email filing-alert signup. | Archivo 900 + IBM Plex Mono; slate, emerald teal, cool mist. |
| `baytuzzeenah-shop` | Modest-living market shopfront (drops wallpaper pattern & arches). Sunlit split hero, 3 Lagos outlet directory (Ikeja, TBS, Lekki). | Department-filterable shop shelf with working Add/Remove bag buttons, Delivery vs outlet pickup toggle, and Paystack sample checkout. | Fraunces 600 + Plus Jakarta Sans; alabaster, deep teal, warm rust. |

## Next: Remaining template-fatigue rebuilds (Batch 2b / Batch 3 candidates)

| Site | Problem | Recommended direction |
|---|---|---|
| `crown-flour-mill` | Template fatigue (agro mill clone). | Mill dispatch board: flour grades as spec rows, truck-slot booking widget for distributors. |
| `doren-booking` | Template fatigue (clinic clone). | Appointment diary: doctor-day grid, reason-for-visit chips (borrow Turning Heads booking interaction, clinical palette). Separate from `doren-clinic`. |
| `beloxxi-biscuits` | Template fatigue. | Biscuit pack wall: flavour shelf, carton-order widget for retailers, factory story. Bold pack colours, Archivo Black. |

Also audit for the same stale template: `crownflour`, `grandcereals`, `lifeflour`, `livestockfeeds`, `ifgreen`, `neimeth`, `emzor`, `fidson`, `juhel`, `maybaker`, `okomu`, `multitrex`, `geovita`, `zichis` (short-name duplicates/legacy folders). Recommend consolidating each brand to one canonical folder in Batch 2 and deleting or redirecting the duplicate.

## Next: Polish list (Batch 3, targeted, do not rebuild)

- Typography first: `tranquility-uyo-booking` (display scale + line-height pass), `perfumes-for-less-scent-club` (loved; refine display serif kerning, scent-note type scale), `muse-enugu-book-direct` (typography + add substance: room types, rates-sample table, Enugu guide strip).
- Length/substance: `fresh-city-preorder` (add how-it-works + market-day schedule), `eljjays-room-dining` (add menus, room service hours, dining gallery).
- Assets: `wasche-point-pickup` (needs real laundry/pickup photos in `img/`, then hero gallery).
- Make-better (keep structure, refine craft): `olivet-heights-international-school`, `luxor-abuja-gift-cards`, `livestock-feeds`, `life-flour-mill`, `ifgreen-outgrowers`, `hairven-walk-in-queue`, `grand-cereals`, `crunch-fitness-class-booking`, `beverlys-hall-booking`, `blanche-dental-booking`.

## Protected: do not break

Templates: `tiny-toes-admissions` + `st-ives-patient-portal` (tiny-toes), `patabah-booklist-pickup` (book), `eatright-office-lunch` (eat). Loved: `prime-rose-admissions`, `gym-starllion-referrals`, `greenpath-parent-portal` (refine only), `ecofitness-membership`.

## Verification for Batch 1

- All image `src` values checked against each folder's `img/` listing: no missing files.
- Titles, ribbons and "Proposed next step" widgets present on all 5; JS widgets exercised headlessly (chip/slot, enquiry, check-in, ticket, city filter).

## Batch 3: Done in this branch (`redesign/neon-remaining-sites`)

Branched from `origin/redesign/batch-2-from-muse` (`299c345`). Completed all 20 remaining sites across four verified groups, with every page checked in headless Chrome (`1440x900` desktop and `390x844` mobile) for zero horizontal overflow, zero broken images, clean aspect-ratio framing (`dist <= 1.8`), and working vanilla-JS interactive widgets:

- **Group A — Template-fatigue rebuilds (stale `style.css` removed):**
  - `crown-flour-mill`: Warm flour-linen & crimson editorial mill storefront (`Fraunces` + `Plus Jakarta Sans`), 3-sack `object-fit: contain` hero, interactive 50kg bag/plant order desk, filterable 8-bag shelf, panoramic `3.1:1` Tincan Island mill photo.
  - `doren-booking`: Sunlit clinical white/teal appointment diary (`Sora`), `4:3` Ajah hospital hero, interactive branch/specialty/slot booking desk, `4:3` CT & `3:2` ward photography, 3 Lagos branches.
  - `beloxxi-biscuits`: Consumer-warm `template eat`-inspired biscuit showcase (`Gabarito`, Beloxxi royal blue/red/gold), 3-pack cutout hero, interactive carton order builder, filterable 5-pack wall, Agbara factory gallery.
- **Group B — Typography, depth, expansion & visual assets:**
  - `tranquility-uyo-booking`: `Cormorant Garamond` + `Plus Jakarta Sans` typography pass, `4:3` room framing, wired Phase 1/2/3 & room reservation widget.
  - `perfumes-for-less-scent-club`: Preserved layout/palette; upgraded typography (`Playfair Display` + `DM Sans`) and `1:1` `object-fit: contain` bottle framing.
  - `muse-enugu-book-direct`: Replaced spindly type with `Fraunces` + `Plus Jakarta Sans`, wired 5-suite switcher with landscape photos, added Enugu guide & dining hours.
  - `fresh-city-preorder`: Expanded with interactive `+ Add` pre-order ticket + day/time slots, 4-slot Daily Oven Schedule, filterable 8-bake menu (`3:4` frames), and Office & Party Trays.
  - `eljjays-room-dining`: Expanded with Kitchen & Bar Hours strip, filterable QR menu + live Room/Poolside Tray builder, and Lokogoma stay section.
  - `wasche-point-pickup`: Replaced crude CSS bubbles/map with custom SVG brand mark, garment-care icon cards, interactive pickup scheduler, and 5-stage SVG route + order tracker (`#WP-2041`).
- **Group C — Image framing & interactive upgrades:**
  - `hairven-walk-in-queue`, `crunch-fitness-class-booking`, `blanche-dental-booking`, `beverlys-hall-booking`, `luxor-abuja-gift-cards`: Fixed portrait/landscape aspect-ratio mismatches and wired all interactive booking, timetable, hall-date, and gift-card widgets.
- **Group D — Remaining agro rebuilds (stale `style.css` removed), school redesign & gentle polish:**
  - `ifgreen-outgrowers`: Earthy cassava-linen & Epe green brand (`Fraunces` + `Plus Jakarta Sans`), interactive gate-delivery & payout tracker, filterable Staple/Industrial shelf.
  - `livestock-feeds`: Heritage 1963 feed mill (`Space Grotesk` + `Plus Jakarta Sans`), panoramic `2.1:1` mill hero, interactive Ikeja/Aba/Kano distributor bag-order desk, `2:1` programme cards.
  - `life-flour-mill`: Sapele riverfront flour mill (`Bricolage Grotesque` + `Plus Jakarta Sans`), 3-sack showcase, interactive 50kg bakery/distributor load estimator, panoramic `2.4:1` private jetty feature.
  - `grand-cereals`: Multi-brand house (`Grand`, `Vital Feed`, `Binggo`) with SVG logos, filterable 8-product shelf, interactive distributor payment-reconciliation board.
  - `olivet-heights-international-school`: Replaced generic Tailwind CDN page with a single-file emerald/ivory/gold school admissions concept (`Fraunces` + `Plus Jakarta Sans`), `3:2` campus photography, interactive Day/Boarding visit planner, and GRA Phase 1 Port Harcourt map.
  - `greenpath-parent-portal`: Preserved loved `Gloock` + `DM Sans` cream/forest-green/gold bento hero & layout; gently refined image `object-position` and wired interactive First/Second term switching, PDF preview, and fee-checkout status messages.
- **Legacy duplicate cleanup:** Removed 12 short-name legacy Evergreen dashboard duplicate folders (`beloxxi`, `crownflour`, `geovita`, `grandcereals`, `ifgreen`, `lifeflour`, `livestockfeeds`, `maybaker`, `multitrex`, `neimeth`, `okomu`, `zichis`) in favor of their canonical redesigned folders.

## Batch 4: Complete remaining repo audit (`redesign/remaining-audit-batch-4`)

Branched from `origin/main` (`59a0003`) after PR #1 merged. Touched all 40 remaining untouched folders so 100% of sites in `ofonn/concepts` meet the visual craft and interactivity bar:

- **Custom site upgraded:** `autospa-abuja-service-booking` — fixed gallery `4:3` and before/after/tow aspect ratios and wired interactive booking service/day/slot selection and 5-stage Job Card stepper.
- **4 superseded Evergreen duplicates removed:** `doren-clinic`, `ecofitness-gym`, `stives-clinic`, `tranquility-hotel` (superseded by `doren-booking`, `ecofitness-membership`, `st-ives-patient-portal`, and `tranquility-uyo-booking`).
- **35 Evergreen reconciliation concepts rebuilt (zero Tailwind CDN):** Replaced the generic grey sidebar clone with 7 industry-matched single-file design systems (`clinical`, `harvest`, `industrial`, `hospitality`, `studio_dark`, `market`, `waybill`), brand-tuned palettes, and working vanilla-JS interactive controls (status filters, clickable bar/row audit trail inspector, and interactive exception resolve/reopen triage):
  - *Pharma & Healthcare (4):* `emzor`, `fidson`, `juhel`, `westcare-clinic`
  - *Food, Beverage & Agro (8):* `fmn`, `indomie`, `chi`, `lacasera`, `promasidor`, `uacfoods`, `nascon`, `breedwell`
  - *Manufacturing & Industrial (6):* `berger`, `buacement`, `cap`, `cutix`, `mouka`, `vitafoam`
  - *Hotels & Hospitality (4):* `havilah-hotel`, `monty-hotel`, `remalex-hotel`, `vinpy-hotel`
  - *Gyms & Fitness (6):* `bodyline-gym`, `ifitness-gym`, `jacsfitness-gym`, `silvershells-gym`, `skyfitness-gym`, `tawona-gym`
  - *Restaurants, Supermarkets & Logistics (7):* `chefini-restaurant`, `kalina-restaurant`, `nengi-bio-super-market`, `nteps`, `eftd-logistics`, `redstar`, `z4s-logistics`
