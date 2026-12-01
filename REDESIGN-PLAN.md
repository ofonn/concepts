# Redesign plan for ofonn/concepts

This document tracks the graded audit of `ofonn/concepts`, the approved reference templates, the Batch 1 redesigns shipped on `redesign/neon-medium-batch-1`, and the template direction for the remaining sites.

## Approved reference templates (do not break)

- **Template `eat`** (`eatright-office-lunch`): Clean white canvas, `Gabarito` display type, huge tight-tracked headlines, soft mint rounded containers, playful tilted stickers, chunky 2px ink cards, and a concrete interactive workflow block.
- **Template `book`** (`patabah-booklist-pickup`): Warm paper background, `Instrument Serif` + `Archivo`, crisp 2px ink borders with hard offset shadows, three-column interactive workbench, and strong editorial framing.
- **Template `tiny-toes`** (`tiny-toes-admissions`, `st-ives-patient-portal`): Warm cream canvas, `Fredoka` + `Nunito`, organic photo masks, bright color-blocked giant-numeral cards, and a clean step-by-step intake widget.
- **Other strong references**: `prime-rose-admissions`, `gym-starllion-referrals` (bold dark display + referral ladder), `greenpath-parent-portal` (can be refined), `ecofitness-membership`.

## Batch 1 completed (5 priority total redesigns)

All five sites were rebuilt from scratch as single-file HTML/CSS/JS concepts with zero shared agro/pharma `style.css` boilerplate and distinct visual identities:

1. `turning-heads-booking` (Victoria Island salon and medspa): Rebuilt as an editorial lookbook on warm ivory, espresso, and terracotta (`Cormorant Garamond` + `Plus Jakarta Sans`) with a live 3-step chair booking studio (service, stylist, day/time, and confirmation bar).
2. `okomu-oil-palm` (Edo State palm oil and rubber estate): Rebuilt as agricultural reportage on limestone cream, rainforest green, and palm vermilion (`Fraunces` + `DM Sans`) with a panoramic harvest ledger hero and an interactive wholesale trade allocation desk.
3. `neimeth-field-sales` (Oregun pharmaceutical field team): Rebuilt as a Swiss-modernist clinical dispatch concept on porcelain white, clinical slate, and apothecary teal (`Bricolage Grotesque` + `IBM Plex Sans` / `IBM Plex Mono`) with a live 3-column territory and route board plus filterable medicine cabinet.
4. `multitrex-bean-suppliers` (Warewa cocoa processing Plant B): Rebuilt as an industrial cacao concept on dark roasted cacao, harvest amber, and butter cream (`Syne` + `Space Grotesk` + `JetBrains Mono`) with a 3-column weighbridge gate-booking workbench and a 4-stage bean-to-powder strip.
5. `geovita-where-to-buy` (Ondo cassava and yam staples): Rebuilt on `template eat` energy (`Gabarito`, crisp white, cassava green, mint container, sunny yellow stickers) with a live region-filtering market seller finder across Lagos, Trade Fair, Port Harcourt, and Delta State.

## Batch 2: Remaining total redesigns

- `primus-pharmacy-refills`: Rebuild on a bright Swiss apothecary / `template tiny-toes` stepper direction (upload Rx -> confirm stock -> pickup or dispatch). Drop the old medicinal template completely.
- `may-baker-verify`: Rebuild as a crisp high-trust authentication workbench inspired by `template book` (hard-bordered batch code lookup + instant verification states + heritage strip). Drop the old medicinal template.
- `greenstone-parent-notices`: Fix and rebuild using `template tiny-toes` (clean noticeboard feed by class/term + instant RSVP/acknowledgement toggle).
- `ultra-taste-soup-orders`: Rebuild using `template eat` (bowl cutouts, soup-by-the-litre builder, Lagos delivery day selector, bold warm red/green palette).
- `zichis-investor-centre`: Rebuild as a bespoke dark-forest or warm-stone investor dossier (key harvest/production figures, dividend & filing ledger, interactive investor pack request).
- `baytuzzeenah-shop`: Rebuild as a refined modest-fashion editorial storefront (ivory/sand/ink palette, high-contrast serif display, size/abaya lookbook grid, WhatsApp checkout bag).

## Batch 3: Template-fatigue differentiation

Audit and break away from the shared agro/pharma/clinic `style.css` boilerplate across:
- `crown-flour-mill` (and check `crownflour`) -> Industrial baking & mill craft direction
- `doren-booking` (and check `doren-clinic`) -> Clean `template tiny-toes` / `st-ives-patient-portal` clinic booking flow
- `beloxxi-biscuits` (and check `beloxxi`) -> Playful `template eat` consumer snack brand with distributor carton planner
- Audit other legacy single-template folders (`emzor`, `fidson`, `juhel`, `fmn`, `nascon`, `promasidor`, `uacfoods`, `indomie`, `chi`, `lacasera`, `vitafoam`, `mouka`, `buacement`, `berger`, `cap`, `cutix`, `redstar`, `nteps`, `z4s-logistics`, `eftd-logistics`) to decide which ones stay archived vs. promoted to bespoke concepts.

## Batch 4: Polish and targeted fixes

- **Typography fixes**:
  - `tranquility-uyo-booking`: Tighten display scale, contrast, and line-height hierarchy.
  - `perfumes-for-less-scent-club`: Keep the loved layout and palette; upgrade display/body type pairing and scale.
  - `muse-enugu-book-direct`: Upgrade typography and expand substance (room comparison, direct-booking perks, Enugu location context).
- **Expand length and substance**:
  - `fresh-city-preorder`: Add fuller menu showcase, pickup cadence, and social proof while keeping the punchy tone.
  - `eljjays-room-dining`: Expand room-service categories, delivery timing cues, and dish imagery.
- **Add visual assets**:
  - `wasche-point-pickup`: Source or generate crisp laundry/pickup photography and garment-care icons so the page stops relying on empty text blocks.
- **Incremental polish (already good/okay)**:
  - `olivet-heights-international-school`, `luxor-abuja-gift-cards`, `livestock-feeds`, `life-flour-mill`, `ifgreen-outgrowers`, `hairven-walk-in-queue`, `grand-cereals`, `crunch-fitness-class-booking`, `beverlys-hall-booking`, `blanche-dental-booking`.
