# ✅ SPROUTVALE — Batch 1 Verification (2026-12-01)

**Method:** Real running-game test — Playwright (cached Chromium headless shell) served `index.html` over local HTTP at phone viewport **412×915**, drove the game with real keyboard events, real button clicks, and the in-game `window.SPROUTVALE_DEBUG` hook. Console/page errors captured live. **Not** source-only.

**Result: 23/23 checks PASS · zero console/page errors.**

## Checks (actual run output)
| # | Check | Evidence |
|---|---|---|
| 1 | Page loads, debug hook present | PASS |
| 2 | Title screen visible | PASS — shot 01 |
| 3 | New Game starts game | PASS |
| 4 | Starting gold 500 / parsnip seeds 15 | PASS — gold=500 seeds=15 |
| 5 | Starts Spring Day 1, morning | PASS — Spring D1 min=360 |
| 6 | Keyboard D moves player (real key events) | PASS — x 300 → 379 |
| 7 | Hoe tills tile 0,0 | PASS |
| 8 | Hoe costs 2 stamina | PASS — stam=98 |
| 9 | Planting consumes a seed | PASS — seeds 15→14 |
| 10 | Watering wets tile, costs 1 stamina | PASS — stam=96, watered=true |
| 11 | Crop matures (stage 3) after 4 watered nights | PASS — stage=3 days=4 |
| 12 | Date advances | PASS — Day 5 |
| 13 | Sleep refills stamina | PASS — stam=100 |
| 14 | Harvest adds parsnip to inventory | PASS — inv={parsnip:1}, tile cleared |
| 15 | Harvest counted in stats | PASS |
| 16 | Shipping bin takes produce | PASS — ship={parsnip:1} |
| 17 | Overnight shipping pays out | PASS — gold 500 → 535 (+35g parsnip) |
| 18 | Shop panel opens at shop | PASS |
| 19 | Buy potato seeds (real Buy-button click) | PASS — gold −50, potato seeds=1 |
| 20 | Midnight triggers sleep → next day 6 AM | PASS — min=362, day=7 |
| 21 | Save survives page reload | PASS — localStorage key present |
| 22 | Continue restores gold & day | PASS — gold=485 day=7 |
| 23 | Zero console/page errors | PASS — none captured |

## Bug found & fixed during verification
Growth-stage formula capped crops at stage 2 (never mature, never harvestable): `floor(days / ceil(growDays/3))` → corrected to `floor(days / (growDays/3))`. Re-ran full suite: 23/23. Also tightened HUD pill sizing after screenshot review showed the date pill wrapping/crowding at 412px wide.

## Screenshots (in `shots/`)
- `01-title-412x915.png` — title screen, New Game / Continue
- `02-planted-watered.png` — freshly planted + watered tile
- `03-mature-crop.png` — farm view, mature crop on plot, house + SHIP bin, clean HUD
- `04-shop-panel.png` — Petal & Post shop panel
- `05-gameplay.png` — village square, shop + hall, player + toolbar
- `06-after-reload-continue.png` — game restored after reload + Continue

## Notes / known Batch-1 limits (by design)
- Weather is a stub field (`Sunny`) — full weather system is Batch 2.
- Music/SFX are synthesized WebAudio (pad + pentatonic melody + SFX set); headless Chromium can't audibly verify, code path runs without errors and starts on first user interaction per autoplay policy.
- Villagers, fishing, cooking, animals, house interior: Batches 2–4 per DESIGN.md roadmap.
