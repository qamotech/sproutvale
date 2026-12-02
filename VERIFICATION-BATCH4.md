# ✅ SPROUTVALE — Batch 4 Verification (2026-12-02)

**Method:** Real running-game tests — Playwright-core + cached Chromium headless shell (1255) served `index.html` over local HTTP at phone viewport **412×915**, driving the game with real keyboard events, real DOM button clicks, and the extended `window.SPROUTVALE_DEBUG` hook. Console/page errors captured live. **Not** source-only. (`/opt/meta-chromium` not used — gated.)

**Result: Batch 1+2 regression 40/40 PASS · Batch 3 new checks 43/43 PASS · Batch 2→3 migration 15/15 PASS · Batch 4 new checks 49/49 PASS · Batch 3→4 migration 17/17 PASS · full-collection spot-check PASS · zero console/page errors in every suite.**

## Regressions (all still pass on the Batch 4 build)
Batch 1+2 suite (40) and Batch 3 suite (43) re-run unchanged in spirit. **Two expectations were adapted, both caused by a legitimate new Batch 4 reward, not a regression:** harvesting now unlocks the 🏆 First Harvest achievement (+50g), so the old "overnight payout 500→535" check now expects 585 (535 payout + 50 achievement) and the following shop-buy check expects 535 after the −50g seed purchase. All other gold checks in the old suites were relative and passed untouched. The Batch 2→3 migration script's version expectation was bumped 3→4.

## Batch 4 new checks (49)
| Area | Evidence |
|---|---|
| Fresh state | New game starts at save **v4**, house tier 0 |
| House tiers | Tier 1 blocked at 500g (<1000g, gold untouched) → bought for exactly −1000g; Tier 2 blocked at 500g → bought, max stamina 100→**110**; Tier 3 bought for −15000g, max stamina **120** (+20 total), Full House achievement pays its +500g on top |
| Exterior | Tier state drives the drawing: extension + flower boxes (T1), porch + animated chimney smoke (T2), stone path to the plot + glowing lantern posts + "🏰 MANOR" sign pill (T3) — screenshot-inspected |
| Decor in shop | Shop Decor section lists Flower Pot, Fence Flower Box, Garden Bench, Garden Gnome, Garden Lantern (+ Golden Lantern shown as the collection reward, not for sale) |
| Decor buy/slots | Flower Pot bought −150g → owned + shown at its fixed slot; `placeDecor` toggles off → **reload: still off, tier 3 + 120 stamina persist** → toggles back on; `giveDecor` grants the Gnome owned+shown |
| House panel | Opens via real USE at the house front (west zone — the door itself still sleeps, the stove still cooks); shows Tier 3 / 120 stamina / decor toggles / Sleep + Kitchen buttons |
| Collection donate | Unowned donate blocked; owned Parsnip: exactly 1 copy consumed, marked, +25g; re-donate blocked, spare copy kept |
| Milestones | 9th donation (27%) pays 25+**250**g and sets the 25% flag once; at 17/33 (51%): 50% flag set, 🏮 Golden Lantern decor granted, Collector achievement unlocked. Spot-check (separate run): donating all **33** items pays every milestone exactly once — final gold matched the hand-computed 7075g to the coin, 100% sets title **Vale Curator** |
| Collection panel | Opens via real USE at the Village Hall; shows "17 / 33", groups (Crops 9 / Fish 7 / Forage 8 / Farm Goods egg+milk / Dishes 7), per-item Donate buttons |
| Festival days | Per DESIGN §5: **Spring 14 Flower Dance · Summer 14 Sun Fair · Fall 21 Harvest Fair · Winter 21 Winter Lights** (DESIGN days win over the fallback list). Morning toast + jingle on the sleep into a festival day, canvas banner + bunting/stalls all day |
| Villagers at festival | On Spring 14 all 8 villagers snap to square spots and stay there; festival-specific dialogue line serves in talk |
| Flower Dance | `danceWith('bram')` = **+30 friendship** exactly; second dance with the same villager blocked; spin + dance SFX fire |
| Sun Fair Ring Toss | Reuses the fishing-bar mechanic (own bar UI): 3 throws, marker set in zone → 3 ringers, `ringDone`, prize **+300g** |
| Harvest Fair | Entering a Pumpkin (320g sell) consumes 1, top tier **+500g** prize, trophy stat +1; second entry blocked |
| Winter Lights | 4 lanterns via helper + the 5th by **walking up and pressing USE** in the world → all lit, `lanternDone`, **+400g**, fireworks notes + drawn fireworks |
| Festival reset | Sleeping past Spring 14 and Winter 21: festival inactive next day, dance record and lantern state fully cleared, no penalty |
| Stats wiring | Bin shipping increments `itemsShipped`; `festivalsAttended` = 4 after attending all four; `getStats().collectionPct` matches the log (51%); quests-done and animal-pets counters wired into deliver/pet |
| Achievements | 12 defined. Forcing `cropsHarvested=50` via `setStat` unlocks First Harvest + Green Thumb and pays exactly 50+200g; re-forcing pays **nothing twice**; Animal Friend at 25 pets; Year One on reaching Year 2; pause-menu Stats panel renders live counts + the achievement list (screenshot) |
| Persistence | Reload mid-suite: achievements, collection (17), decor toggle, house tier all preserved, no milestone/achievement re-pay |

## Save migration test (Batch 3 → 4, separate run, 17/17)
A hand-built Batch 3-format save (v3, Fall D9, gold 7777, pumpkin tile, Suki 230 pts, a named chicken, hay/produce, Batch 3 stats) loaded via Continue: everything preserved; v→4; houseTier/decor/decorOn/collectionMilestones/title/festival defaulted; new stat counters defaulted to 0; maxStamina recalculated to 100 at tier 0; `getStats` works on the migrated save.

## Bugs found & fixed during verification
1. **HUD stamina denominator was hard-coded "/100"** — at Tier 2/3 the pill read "120/100". Caught by screenshot inspection. Fixed: denominator is now a live span updated in `refreshHUD` (final shots read 120/120).
2. **Tier name label collided with the building label** ("🏠 Your House" / "MANOR" printed on the same line). Fixed: tier name is now a dark pill sign below the building label, and the Tier 3 stone path was re-routed to start below it and run down to the plot.
3. **Festival spots stood villagers on the Village Hall** — the bottom festival row (y 600–620) overlaps the hall building (y 560–660). Fixed: bottom-row spots moved to the square's south edge / below the hall (y 590/678); re-shot and confirmed nobody stands on a building.
4. **Test-harness issues (not game bugs):** (a) two Batch 1/2 gold expectations predated achievement rewards — adapted with the reason recorded above; (b) the headless `#pauseBtn` click timed out (button reported outside the viewport in the headless layout) — the stats-panel check uses the real Escape-key pause path instead, which runs the same `renderPauseExtras` code.

## Design choices (vs DESIGN.md / task)
- **Festival days follow DESIGN §5** (Spring 14, Summer 14, Fall 21, Winter 21), as the task instructed ("fixed days per DESIGN, else…"). Summer's activity is the task-specified ring toss (DESIGN's fishing contest is already the pond's everyday game); Fall/Winter activities follow the task text.
- **House tiers follow the task prices** (1000 / 5000 / 15000g) rather than DESIGN §11's wood-cost sketch; stamina bonuses per task (+10 at T2, +20 total at T3). The house is exterior-only in this build (no separate interior map in any batch so far) — the House panel is the interior hub, with Sleep and Kitchen one tap away, and the door/stove interactions are unchanged.
- **Collection = 33 items** (9 crops + 7 fish + 8 forage + egg/milk + 7 dishes). Milestones use floored % (25% first met at 9 items = 27%, 50% at 17 = 51%): 250g / 750g + Golden Lantern decor / 1500g / 3000g + Vale Curator title (shown in the House panel, stats, and collection header).
- **Decor is slot-based** at fixed spots around the house (per task), toggled from the House panel; bought decor defaults to shown.
- **Achievement rewards** are gold-only, paid once, checked after every relevant action and via `checkAchievements()`; unlocking toasts stack with the action's own toast.
- **Audio:** new layered synth SFX — festival jingle (arpeggio + hat shimmer), dance melody, trophy fanfare, fireworks (filtered noise bursts + falling tones). No plain beeps; headless can't judge audio, code path runs error-free.
- **Debug hook extended** per task: `getHouse/buyHouseTier/openHouse`, `buyDecor/giveDecor/placeDecor`, `donate/getCollection/openCollection`, `getFestival/openFestival/danceWith/startRing/getRing/setRingMarker/setRingMarkerInZone/throwRing/enterHarvest/lightLantern/getLanterns/teleportToLantern`, `getAchievements/checkAchievements/getStats/setStat/setYear`. Footer/title now reads Batch 4.
- File synced to `repo/index.html` staging copy (md5-matched). NOT pushed; Library/Drive untouched — ship decision is Nathan's.

## Screenshots (in `shots/`, visually inspected)
- `batch4-house-tier.png` — Tier 3 Manor: porch, chimney, flower boxes, extension, stone path, MANOR sign, 120/120 stamina pill, upgrade + Full House toasts; no HUD crowding
- `batch4-collection.png` — Collection Log at the hall: 17/33 header, milestone line, donated crop rows with ✔
- `batch4-festival.png` — Flower Dance day: bunting over the square, all villagers gathered, blossom row, festival banner behind toasts
- `batch4-achievements.png` — Pause panel scrolled to Achievements: unlocked ✔ rows (First Harvest, Green Thumb, Collector, Full House, Animal Friend) beside 🔒 locked rows with rewards
