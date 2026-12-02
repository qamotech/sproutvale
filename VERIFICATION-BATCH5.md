# ✅ SPROUTVALE — Batch 5 Verification (FINAL polish) (2026-12-02)

**Method:** Real running-game tests — Playwright-core + cached Chromium headless shell (1255) served `index.html` over local HTTP, driving the game with real keyboard events, real DOM clicks/slider input events, and the extended `window.SPROUTVALE_DEBUG` hook. Console/page errors captured live in every suite. **Not** source-only. (`/opt/meta-chromium` not used — gated.)

**Result: Batch 1+2 regression 40/40 PASS · Batch 3 new 43/43 PASS · Batch 3-migration 15/15 PASS · Batch 4 new 49/49 PASS · Batch 3→4 migration 17/17 PASS · Batch 5 new 75/75 PASS · zero console/page errors in every suite.**

## Regressions (all still pass on the Batch 5 build)
All prior suites re-run against the Batch 5 build. **Only expectation adapted:** the save-version assertions (fresh state v4→v5 in the Batch 4 suite; "v bumped" 4→5 in both migration scripts) — the version bump is the Batch 5 change itself. No gold/behaviour expectations moved; the tool-upgrade purchases happen only through the new shop section / `buyToolUpgrade`, and Lv1 tool behaviour is byte-for-byte the old code path (asserted again in the Batch 5 suite).

## Batch 5 new checks (75)
| Area | Evidence |
|---|---|
| Fresh state | New game starts at save **v5**, tools `{hoe:1, can:1, rod:1}`, volume settings default `musicVol=1, sfxVol=1` |
| Lv1 unchanged | Hoe Lv1 tills ONLY the faced tile; Can Lv1 waters ONLY the faced tile; stamina 100→97 for hoe+can exactly as Batch 1 |
| Buy rules | Can Lv2 blocked at 500g (<1500g, gold untouched) → bought for exactly −1500g; re-buy blocked with gold unchanged; Hoe Lv2 −1500g; Golden Rod −2000g |
| Can Lv2 | Waters tiles (2,6),(3,6),(4,6) in the facing line in ONE use; stamina cost **1** for the whole line; re-use on a fully-watered line spends nothing; facing an untilled tile blocks gracefully (no stamina, nothing watered) — invalid tiles are skipped, never error |
| Hoe Lv2 | Tills 3 tiles in the facing line in ONE use; stamina cost **2** for the whole line; line clips at the plot edge (facing 10,7 tills only 10,7 + 11,7) |
| Golden Rod | `fishZone('sunfish')` = 0.34 at Lv1 → **0.544** with the Golden Rod (×1.6, cap 0.75); a live cast→bite→reel at the pond produced a bar whose `zoneSize` exactly equals the Golden Rod zone for the hooked fish |
| Display | Toolbar buttons read "Hoe Lv2 / Can Lv2 / Rod Lv2" once owned; shop 🔧 Tool Upgrades section lists all three with prices, descriptions and "owned ✔ — Lv 2 active" state |
| Persistence | Reload + Continue: all three tool levels still Lv2, gold exact, save v5 |
| Volume sliders | Audio buses exist and sit at gain 1.0 by default; pause slider syncs FROM settings (set 0.42 → slider shows 42); real slider `input` events set settings to 0.30 / 0.55 **and** drive the live `musicBus`/`sfxBus` gains to 0.30 / 0.55; after reload + Continue both settings and gains are restored from the save |
| Title summary | No save → summary hidden. Seeded save (Fall, Day 12, 1234g) → title shows "📂 Your farm: 🍂 Fall · Day 12 · Year 1 · 🪙 1234g — tap Continue!" and Continue loads exactly that farm; footer reads "Batch 5 · Sproutvale complete 🌻" |
| Help | Pause panel gained a 🎉 Festivals & 🔧 Tool Upgrades help section (festival days/activities, what each upgrade does, where the volume sliders live) — fishing/cooking/animals help from Batch 3 was already present and is unchanged |
| Fit 360×740 | HUD + toolbar max right edge 354 ≤ 360; `document.scrollHeight` = 740 = viewport (page never scrolls); all 9 panels (shop, kitchen, collection, dialogue, house, animals, inventory, festival, pause/settings) open visibly with panel right edge ≤ 346 and no horizontal overflow; long panels scroll internally (shop content 2046px in a 647px panel, `overflow-y:auto`) |
| Fit 412×915 | Same checks pass (max right 406 ≤ 412; scrollHeight 915 = viewport; shop 1828px content scrolls internally) |
| Migrations | Hand-built **Batch 1-format** save (v1, gold 777, potato inventory/tile, partial stats/settings) → loads at v5 with gold/inventory/day preserved, tools defaulted Lv1, volumes defaulted 1. Hand-built **Batch 3-format** save (v3, gold 7777, named chicken Sunny, hay/produce/fish) → loads at v5, everything preserved, tools/volumes defaulted |
| Performance | 30 s rAF sample (12 s walking right + 8 s walking down + idle): **1802 frames / 30.0 s = 60.0 FPS**, zero errors |

## Design choices (vs task / DESIGN.md)
- **Tool set follows the task spec** (Can Lv2 1500g, Hoe Lv2 1500g, Golden Rod 2000g) rather than DESIGN §3's Copper→Iron→Gold forge sketch — one upgrade tier each, bought instantly at the shop's new 🔧 section (no smithy exists in the world; Mabel's shop is the valley's only storefront in every batch so far).
- **Stamina choice (documented per task):** an upgraded use costs the SAME as one Lv1 use (Hoe 2, Can 1) no matter how many line tiles were valid — one charge per action, cozy and simple.
- **Golden Rod zone:** ×1.6 multiplier on each fish's base zone, capped at 0.75 so the bar stays a game; marker speed unchanged.
- **Volumes:** music and SFX now route through two master gain buses (`musicBus`/`sfxBus`); every existing tone/noise call defaults to the SFX bus and the music sequencer explicitly uses the music bus, so the sliders control real loudness, not just a stored number. Defaults are 1.0 = the exact Batch 1–4 loudness.
- **Fit pass fix:** below 480px the HUD wraps, pills/toolbar shrink (toolbar 6×58px = 383px did not fit 360px before this batch), panels get tighter padding, and shop-row text can shrink (`min-width:0`) — measured, not assumed: the fit suite asserts edges at both phone sizes.
- **Save version 5** with the same deep-merge migration pattern as Batches 2–4 (pristine defaults snapshot; new fields: `tools`, `settings.musicVol`, `settings.sfxVol`).
- **Debug hook extended:** `getTools/buyToolUpgrade/toolLevel/fishZone/getTile/getFacingTile/getSettings/getAudio/audioInit/setMusicVol/setSfxVol/openPause/openInv`.
- File synced to `repo/index.html` staging copy (md5-matched). NOT pushed; Library/Drive untouched — ship decision is Nathan's. Sproutvale is complete: Batches 1–5 all built and verified.

## Bugs found & fixed during verification
1. **Test-harness issue (not a game bug):** the first Batch 5 run failed one check — "Can Lv2 facing untilled tile" asserted the faced tile entry must not exist, but `doAction` has always materialised a default tile record for the faced tile before any tool runs (Batch 1 behaviour). The check now asserts the real contract: no stamina spent and nothing watered. Re-run: 75/75.
2. No game bugs were caught by the suites this batch — the fit risks (360px toolbar/HUD width) were handled up front by the ≤480px CSS pass and then proven by measurement in the fit suite.

## Screenshots (in `shots/`, visually inspected)
- `batch5-shop-tools.png` — Shop scrolled to 🔧 Tool Upgrades: all three upgrades "owned ✔ — Lv 2 active", toolbar below shows Hoe Lv2 / Can Lv2 / Rod Lv2 badges, no crowding
- `batch5-title-continue.png` — Title screen with a seeded save: Continue summary pill (🍂 Fall · Day 12 · Year 1 · 🪙 1234g) above the "Batch 5 · Sproutvale complete 🌻" footer
- `batch5-panel-360.png` — Pause/Settings panel at 360×740: 🎵/🔔 volume sliders at 100%, friends list below, HUD wrapped tidily with nothing off-screen
