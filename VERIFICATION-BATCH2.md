# ✅ SPROUTVALE — Batch 2 Verification (2026-12-01)

**Method:** Real running-game test — Playwright-core + cached Chromium headless shell (1255) served `index.html` over local HTTP at phone viewport **412×915**, drove the game with real keyboard events, real DOM button clicks, and the extended `window.SPROUTVALE_DEBUG` hook. Console/page errors captured live. **Not** source-only.

**Result: 40/40 checks PASS · zero console/page errors · plus a separate Batch 1 save-migration test PASS.**

## Batch 1 regression (all still pass)
Page loads + debug hook · New Game · start gold 500 / 15 parsnip seeds · real-key movement (x 300→364) · hoe tills 0,0 (stamina 98) · plant consumes seed · water (stamina 96, watered=true) · crop matures stage 3 after 4 watered nights · day advances to 5 · harvest → inventory · shipping bin takes produce · overnight payout **500→535g** · shop Buy click (potato seeds −50g → 485g).

## Batch 2 new checks
| Check | Evidence |
|---|---|
| Season advances Spring D28 → Summer D1 | after setDay(28)+sleep: season=Summer day=1 |
| Out-of-season crop withers on season change | parsnip on tile 1,0 → crop=null after roll into Summer |
| Shop rotates by season | Summer shop lists Corn/Melon/Tomato/Wheat, no Parsnip; header "☀️ Summer seeds in stock" |
| Out-of-season planting blocked | parsnip seed action in Summer: tile stays empty, seeds unconsumed, toast shown |
| Summer crop plants | corn planted on tile 2,0 in Summer |
| Forecast → today's weather | setForecast('Rain') + sleep → weather=Rain |
| Rain auto-waters planted tiles | corn tile watered=true with no manual watering; wet-soil visual in screenshot |
| Rain-watered crop progresses | corn days 0→1 overnight |
| Tomorrow forecast always present | forecast rolled each sleep (e.g. Storm) and shown in HUD + pause panel |
| 8 villagers exist & walk schedules | Mabel moved 184px from morning (shop) to evening (square) waypoint after setMinutes(1200) |
| Talk opens dialogue, +10 once/day | talkTo('bram') → 10 pts, panel open; second talk same day → still 10 |
| Loved gift +80, consumes item, 1/day | parsnip→Bram: +80 (90 total), inv 5→4; second gift returns 0, inv unchanged |
| Birthday gift ×5 | Bram on Winter 15 (his birthday): loved gift = +400 exactly (490 total) |
| Winter planting blocked | hoe+seed in Winter: no crop, friendly toast (screenshot) |
| Snow weather in Winter | setWeather('Snow') state + snowfall overlay + snow palette + frozen pond (screenshot) |
| Quest accept → deliver → reward | bram_parsnip: delivered=true, gold +60, friendship +100, 2 parsnips consumed, status=done |
| Save reload persistence | season (Fall), weather (Cloudy), forecast, friendship (590 pts), gold all restored after reload + Continue |
| Zero console/page errors | none captured across the whole run |

## Save migration test (separate run)
A hand-built Batch 1-format save (v1, 3-crop seeds, quests=[], no forecast) loaded via Continue: gold 777, day 9, potato inventory 4, tile crop, all preserved; seeds gained new-crop defaults (corn=0…), quests populated (3), forecast added, v bumped to 2. **PASS, zero errors.**

## Bugs found & fixed during verification
1. **Gift/quest friendship leak:** refreshing the dialogue after a gift (and after quest delivery) re-ran the talk-bonus path, silently adding +10 on a new day-stamp — birthday gift measured +410 instead of +400 and quest +110 instead of +100. Fixed: `openDialogue(vid, skipTalkBonus)` used for refresh/delivery paths. Re-ran full suite: exact values now pass.
2. Test-harness bug (not a game bug): harvest step initially acted at the house door because sleep() returns the player home — the action slept again instead of harvesting. Fixed the test to teleport back to the plot first; Batch 1's original suite had done the same.

## Screenshots (in `shots/`, visually inspected)
- `batch2-summer-farm.png` — Summer palette + shop area
- `batch2-rain-day.png` — rain streaks, wet dark soil, Summer farmhouse
- `batch2-dialogue.png` — Old Bram dialogue: hearts row, quest offer, gift area — clean at 412px, no HUD crowding
- `batch2-fall-palette.png` — Fall olive/gold world, quest-complete toast, Bram sprite + name label
- `batch2-winter-snow.png` — snow ground, falling snow, frozen pond, Winter planting-block toast
- `batch2-regression-mature.png` — Batch 1 regression mature crop

## Notes / Batch 2 design choices
- Crops added per DESIGN §3 + task picks: Summer Corn (150g/14d/regrow), Melon (80g/12d), Tomato (50g/9d/regrow); Fall Pumpkin (100g/13d), Carrot (30g/7d), Wheat (10g/4d, also Summer). Winter: no outdoor planting (friendly block).
- Birthdays: Mabel Spring 8 · Theo Summer 12 · Priya Fall 6 · Bram Winter 15 · Luna Summer 24 · Marco Fall 18 · Suki Spring 19 · Wren Winter 3. Birthday gift multiplier ×5 per task spec (DESIGN's 8× loved-birthday note superseded by the task).
- Hearts = floor(points/100), cap 10 (DESIGN §6 said 25 pts/heart in one line but its own point values — loved 80, quest 100–200 — only make sense at 100/heart; task spec governs).
- Music: seasonal tempo shift (Spring bar 3.4s, Summer 3.0, Fall 3.7, Winter 4.2) on the existing composed loop; audio path error-free (can't be audibly judged headless).
- Weather probabilities vary by season; Winter rolls Snow instead of Rain/Storm. Wet weather auto-waters all tilled tiles at day start.
- File synced to `repo/index.html` staging copy (md5-matched). NOT pushed; Library/Drive untouched — ship waits for Nathan's word.
