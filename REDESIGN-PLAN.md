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
