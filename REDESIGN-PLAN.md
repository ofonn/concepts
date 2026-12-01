# Redesign Plan: Graded Audit Response

Branch: `redesign/muse-wonder-batch-1` (from `main` @ 0de7950). Batch 1 delivers 5 ground-up redesigns. Everything else is mapped below for the next batches.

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

## Next: Total redesigns (Batch 2 candidates)

| Site | Problem | Recommended direction |
|---|---|---|
| `primus-pharmacy-refills` | Same stale medicinal pattern as old Neimeth. | Prescription refill counter: upload script, refill timeline, pickup/ delivery choice. Warm clinic green, humanist sans, big numerals. Borrow tiny-toes warmth, adult tone. |
| `may-baker-verify` | Same bad medicinal pattern. | Product verification desk: enter batch code, big pass/fail stamp result, factory story below. Industrial label aesthetic, mono batch codes (echo Multitrex ticket craft, different colours). |
| `greenstone-parent-notices` | Needs fix + redesign. | School notice board: pinned notices, term calendar strip, acknowledge-receipt widget. Sibling of tiny-toes family but editorial (template book hard shadows, school colours). |
| `ultra-taste-soup-orders` | Total redesign. | Closest to template eat: weekly soup pot planner, pot-size stepper, delivery day picker. Keep eat's appetite appeal, differentiate with dark broth tones + handwritten-style accents sparingly. |
| `zichis-investor-centre` | Hated, total redesign. | Investor ledger: results table, dividend timeline, AGM/documents list, share-price sample chart (CSS bars). Okomu ledger voice (Archivo + mono) in slate/ink, no agro imagery. |
| `baytuzzeenah-shop` | Total redesign. | Market shopfront: product shelves with price tags, bundle builder, WhatsApp order summary. Geovita market-board energy, distinct palette (teal + rust). |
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
