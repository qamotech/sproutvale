# ✅ SPROUTVALE — Batch 3 Verification (2026-12-01)

**Method:** Real running-game tests — Playwright-core + cached Chromium headless shell (1255) served `index.html` over local HTTP at phone viewport **412×915**, driving the game with real keyboard events, real DOM button clicks, and the extended `window.SPROUTVALE_DEBUG` hook. Console/page errors captured live. **Not** source-only. (`/opt/meta-chromium` not used — gated.)

**Result: Batch 1+2 regression 40/40 PASS · Batch 3 new checks 43/43 PASS · Batch 2→3 save migration 15/15 PASS · zero console/page errors in every suite.**

## Regressions (all still pass on the Batch 3 build)
The full Batch 2 suite was re-run unchanged: farming loop (till/plant/water/mature/harvest), shipping payout 500→535g, shop seed buy, season roll Spring D28→Summer D1, withering, shop season rotation, planting blocks, rain auto-water + crop progress, forecast, 8 villagers walking schedules, talk +10 once/day, loved gift +80, birthday gift ×5 = +400, Winter planting block, quest accept→deliver (+60g/+100pts), reload persistence (season/weather/friendship/gold).

## Batch 3 new checks (43)
| Area | Evidence |
|---|---|
| Rod tool | Toolbar renders 6 tools incl. 🎣 Rod |
| Forage spawn | 4 nodes on Day 1, all Spring items (wildflower/daffodil per DESIGN §9) |
| Forage pickup | Walk-up USE via `teleportToForage`+`action`: item in inventory, `stats.foragePicked=1`, node consumed (4→3) |
| Forage respawn | After sleep: 4 fresh nodes |
| Fishing cast | At pond dock: phase `wait`, stamina 100→98 (2 per cast) |
| Bite → bar | `forceBite` → bite phase (! cue, screenshot) → reel → `bar` phase with per-fish zone (Sunfish zone 0.34; Catfish 0.24 in runs) |
| Catch | Marker set in zone + reel in one evaluate → correct fish in inventory, `stats.fishCaught=1`, state cleared |
| Miss | Marker set outside zone + reel → fish lost, no crash, count unchanged |
| Fish shipping | Fish staged at bin → overnight gold += table price exactly (Catfish run: bin total +115 = catfish 75 + wildflower 40, both shipped by design) |
| Cooking | Parsnip Soup: 2 parsnip consumed → dish added, `dishesCooked=1`; Pumpkin Pie blocked with no ingredients; Grilled Fish cooks from `anyfish` (sunfish consumed) |
| Eating | Stamina burned to 80 by hoeing → Soup +35 caps at 100 (not 115); Grilled Fish +50 restores 90→100; dishes consumed |
| Buy animals | Chicken 800g, Cow 1500g, 2nd Chicken 800g — gold exact (g0−3100); auto-named Sunny / Daisy / Pepper |
| Pet | +20 animal friendship; second pet same day blocked |
| Feed | Blocked with no hay; `giveHay(3)` → feed all 3, hay 3→0; second feed same day blocked |
| Produce | Sleep after feeding → pen produce {egg:2, milk:1} (2 fed chickens + 1 fed cow); morning toast fires |
| Collect | `collectProduce()` = 3 → inv egg×2, milk×1, `produceCollected=3`, pen emptied |
| No-feed day | Next sleep → produce {0,0} (no sickness/death, per DESIGN) |
| Dish gift | Fried Egg → Suki = liked **+45** through the standard gift flow |
| Forage gift | Wildflowers → Luna = loved **+80** (DESIGN: Luna loves flowers) |
| Fish gift | Salmon → Theo = loved **+80** (DESIGN: Theo loves any fish) |
| Kitchen panel | Opens at the stove; all 7 recipes listed with owned-ingredient counts, stamina + ship values (screenshot) |
| Winter fishing | Frozen pond fishes through the ice hole; Winter pool = **Ice Pike only**; caught, `fishCaught=2` |
| Persistence | Reload+Continue: 3 animals with names, fish/dish stats, ice_pike in inventory, season Winter, gold, Suki friendship, forage nodes — all preserved |

## Save migration test (separate run, 15/15)
A hand-built Batch 2-format save (v2, Summer D14, gold 4321, Bram 190pts, one quest done + one active, corn tile at stage 2, stats without Batch 3 fields) loaded via Continue: everything preserved; v→3; hay/produce/forage/animals defaulted; forage spawned for the day; Batch 3 stat fields defaulted to 0.

## Bugs found & fixed during verification
1. **Migration stat-default bug (real, pre-existing pattern):** `loadGame` merged stats/settings into objects already replaced by `Object.assign(base, data)`, so old saves would have kept `undefined` Batch 3 stat fields (`fishCaught++` → NaN on a migrated save). Fixed by merging from pristine default snapshots. Caught by the migration test; re-ran all suites green.
2. **Test-flow bugs (not game bugs):** (a) first fish-sell expectation missed that the bin ships *all* inventory — the forage wildflower (40g) shipped alongside the fish, correctly; expectation made data-driven from bin contents. (b) Hoe actions on plot cols 8–9 fell inside Old Bram's talk radius (he stands at the farm-edge bench, DESIGN schedule) and opened his dialogue instead — test moved its hoeing to cols 0–7 and closes panels first; also confirmed talk interception works as designed.
3. **Visual fix from screenshot review:** forage nodes rendered pale against grass (pastel emoji at 19px). Added a pulsing gold glow ring + patch behind each node and bumped the sprite to 21px — re-shot and confirmed clearly visible.

## Screenshots (in `shots/`, visually inspected)
- `batch3-fishing.png` — timing bar open at the dock: fish name, green catch zone, marker, bobber + line in the pond, Rod selected; pen visible at left; no HUD crowding
- `batch3-cooking.png` — Farmhouse Kitchen panel: 7 recipes, ingredient counts, stamina/ship values, dimmed Cook buttons when short
- `batch3-forage.png` — forage node in the forest (re-shot after the glow-ring fix; node ring clearly visible in the zoom check)
- `batch3-animals.png` — pen east of the plot: fence + PEN sign, Daisy the cow sprite, Sunny & Pepper name labels, player at the gate
- `batch3-animal-panel.png` — pen panel: hay count, per-animal pet/feed state

## Batch 3 design choices (vs DESIGN.md)
- **Fish table** merges the task list with DESIGN §7: Sunfish (Sp/Su, 40g), Brook Trout (Sp, 90g), Catfish (Sp/Su/Fa, 75g), Bass (Su, 110g), Rainbow Trout (Su, 130g), Salmon (Fa, 150g), Ice Pike (Wi, 140g, through the DESIGN §5 ice hole). Harder fish = smaller zone + faster marker.
- **Recipes (7):** Parsnip Soup (2 parsnip, +35⚡, DESIGN value), Fried Egg (1 egg, +25), Valley Omelette (2 egg, +45), Grilled Fish (any fish, +50⚡, DESIGN value), Strawberry Jam (2 strawberry, +20), Cornbread (corn+wheat, +40), Pumpkin Pie (pumpkin+egg+milk, +60, ships 400g). Dishes ship above raw-ingredient value (e.g. soup 90g > 2×35g parsnip) and gift as liked (+45) unless they're a villager's loved item (Jam→Mabel, Pie→Bram/Priya, Grilled Fish→Marco).
- **Forage:** DESIGN §9 items verbatim (Spring Wildflowers/Daffodil, Summer Berries/Sweet Pea, Fall Mushrooms/Hazelnut, Winter Holly/Winter Root), 4 nodes/day at 14 forest/trail/pond-edge spots, 0 stamina, respawn at sleep.
- **Animals:** DESIGN prices followed — Chicken 800g (max 4), Cow 1500g (max 2), Hay 10g at the shop's Animals & Feed section. Auto cute names (no naming UI yet). Pet +20 / feed +10 animal friendship once daily each; fed animals leave produce **at the pen**, collected via the pen panel (morning sleep toast announces it). Large-egg/milk bonus variant skipped per the task's optional note to protect regressions.
- **Kitchen access:** stove spot beside the house door (door still sleeps, per Batch 1 behaviour); pen is a fenced solid east of the plot with its own panel.
- **Gift-table updates for new items:** Luna's loves corrected to DESIGN §6 (flowers), Suki loves egg/milk/wildflower, Priya loves wheat+melon; Theo loves any fish (special case).
- **Audio:** new layered SFX — splash (filtered noise sweep), reel (click train), catch jingle (rising arpeggio), cooking bubbles (random lowpass pops over a hum), eat, chicken cluck (square blips), cow moo (low saw+triangle), happy chime. No plain beeps; headless can't judge audio, code path runs error-free.
- File synced to `repo/index.html` staging copy (md5-matched). NOT pushed; Library/Drive untouched — Batch 2 is also still unpushed (live site = Batch 1); ship decision is Nathan's.
