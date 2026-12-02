# 🌱 SPROUTVALE — Design Document

**Genre:** Cozy farm & village life sim · **Explicitly:** NO gems 💎🚫 · NO combat ⚔️🚫 · NO fail state — nobody dies, nothing is lost forever; the worst day in Sproutvale is a sleepy one.
**Platform:** Single-file HTML (`index.html`), zero dependencies, fully offline, `localStorage` save. Phone-first touch + full keyboard on desktop. Canvas, all art drawn in code.
**Audience:** Kids and adults alike. Reading-light, button-big, forgiving systems.

---

## 1. Core Fantasy & Pillars
You inherit a small, friendly valley farm. You grow things, meet people, cook, fish, raise animals, and watch the valley change with the seasons. Depth comes from **systems, seasons, and relationships** — never from danger.

Pillars: ① Every day is short, gentle, and ends with progress saved. ② Everything you grow has somewhere to go (eat it, cook it, gift it, ship it, donate it). ③ Villagers are people with routines, birthdays, and favourite things. ④ The world visibly breathes — time of day, weather, and season recolor everything.

## 2. Time, Days & Stamina
- Day runs **6:00 AM → 12:00 AM** (1 game minute ≈ 0.7 real seconds ≈ 21 min/day). Clock pauses in menus/panels.
- **Stamina:** 100/day. Hoe/harvest actions cost 2, watering costs 1, planting 1. At 0 you're "very sleepy" — you can still walk and talk, but tools rest until tomorrow (no collapse penalty beyond a gentle nudge to bed).
- **Sleep:** Interact with your house door / bed, or reach midnight (you "head home sleepy"). Overnight sequence: shipping bin sells → crops grow (only if watered, or if it rained) → weather rolls → season/day advances → stamina refills → **autosave**.
- No fail state: crops never die from neglect (they just wait), animals never get sick permanently, quests never expire into failure (they wait or refresh).

## 3. Farming Core
- **Tile-grid farm:** 12 × 10 tillable plot (Batch 1) expanding with farm upgrades later.
- **Loop:** Hoe (till grass → soil) → Seeds (plant) → Watering Can (water; wet soil is darker) → growth overnight → Harvest (Hand/Scythe) → inventory.
- **Crops have 4 visual growth stages** drawn in code (sprout → leafy → budding → mature with fruit/veg showing). A crop only advances a stage overnight if its tile was watered that day (rain counts).
- **Tool upgrades** (Blacksmith, Batch 2+ planning): Copper → Iron → Gold tiers for Hoe, Can (bigger water area: 1 → 3 → 5 tiles), and Scythe. Costs gold + days to forge.
- **Quality:** Occasional ★ quality crops (loved tiles / fertilizer later) sell for 1.5× and make better gifts.
- **Sprinklers** (mid-game craft): auto-water adjacent tiles each morning.

### Crop Table (launch set; more per batch)
| Crop | Season | Seed | Grow days | Sell | Notes |
|---|---|---|---|---|---|
| Parsnip | Spring | 20g | 4 | 35g | Friendly starter crop |
| Potato | Spring | 50g | 6 | 80g | Sometimes yields 2 |
| Strawberry | Spring | 100g | 8 | 120g | Regrows every 2 days |
| Pumpkin | Fall (planned) | 100g | 13 | 320g | Giant-crop chance |
| Corn | Summer (planned) | 150g | 14 | 50g | Regrows every 4 days |
| Melon | Summer (planned) | 80g | 12 | 250g | — |
| Carrot | Winter-ish (planned) | 30g | 7 | 55g | Hardy |
| Wheat | Summer/Fall (planned) | 10g | 4 | 25g | Mill → flour → cooking |

## 4. Economy — Shop & Shipping Bin
- **Shipping Bin** (by the house): put produce in during the day; it sells overnight at full price; a morning summary toast shows earnings. Coin SFX on payout.
- **Village Shop** ("Petal & Post General Store"): buy seeds (seasonal stock only), animal feed, cooking basics, house decorations, backpack upgrade. Sells back basic goods at half price. Shop hours 8 AM–8 PM (Batch 2; Batch 1 panel is always open for testing kindness).
- **Gold** is the only currency. Starting gold: 500g + 15 parsnip seeds so Day 1 always works.

## 5. Seasons & Weather
- **4 seasons × 28 days:** Spring 🌸, Summer ☀️, Fall 🍂, Winter ❄️. Crops only grow in their season; out-of-season planted crops pause (never die) and resume/wither-to-compost at season change (compost refunds a little fertilizer — still no loss spiral).
- **Seasonal recolor:** grass, trees, water, and light palettes swap per season; winter brings snow ground + frozen pond edges (ice fishing hole in Batch 3+).
- **Weather system:** Sunny / Rain / Storm (rain + prettier) / Snow (winter). **Rain waters every outdoor crop** and refills the watering can for free. Forecast shown for tomorrow on the HUD/calendar. Weather rolled nightly with seasonal weights.
- **Festival each season** (Batch 4): 🌸 Spring Blossom Dance (Day 14), ☀️ Summer Pond Picnic & fishing contest (Day 14), 🍂 Fall Harvest Fair — enter your best crop (Day 21), ❄️ Winter Lantern Night (Day 21). Festivals = mini-games, unique dialogue, friendship boosts, exclusive decorations.
- **Calendar:** in-house calendar + HUD shows villager **birthdays**; a loved gift on a birthday = 8× friendship.

## 6. Village Life
8+ villagers, each with name, personality, home, daily schedule (waypoints by hour), loved/liked gifts, and heart meter (10 hearts, 25 pts each).

| Villager | Personality | Loves | Schedule sketch |
|---|---|---|---|
| **Mabel** | Warm shopkeeper, runs the store | Strawberry, Jam | Shop 8–8, square evenings |
| **Theo** | Quiet fisher kid (adult-hearted dreamer) | Any fish, Potato | Pond mornings, forest afternoons |
| **Priya** | Cheerful baker | Wheat/flour, Melon | Bakery mornings, square midday |
| **Old Bram** | Grumbly-sweet retired farmer | Parsnip, Pumpkin Pie | Farm-edge bench, early riser |
| **Luna** | Stargazing artist | Flowers, shiny forage | Sleeps late, hilltop nights |
| **Marco** | Traveling-musician energy, fixes fences | Corn, Grilled Fish | Square music spot, wanders |
| **Suki** | Animal whisperer | Egg, Milk, flowers | Animal pens, forest forage |
| **Mayor Wren** | Organized, kind, runs festivals | Tea, any ★ crop | Town hall, festival prep |

- **Talk:** daily rotating dialogue lines (season/weather/friendship aware), one gift per villager per day.
- **Friendship hearts:** talk +10/day cap, liked gift +45, loved +80, birthday loved +640 (capped display), quests +100–200. Heart milestones unlock recipes, decorations, and letters.
- **Quests:** simple, kind requests on the square notice board + direct asks: *fetch* (bring item), *deliver* (take A to B), *grow-for-me* (grow crop X). Rewards: gold, seeds, recipes, friendship. No timers that punish — a quest waits until done or gently refreshes weekly.

## 7. Fishing Mini-Game 🎣 (Batch 3)
At the pond (and river spot): cast → wait for "!" bite → timing-bar mini-game (keep the fish icon inside the moving green zone). Seasonal + weather + time-of-day fish tables: e.g. Spring: Sunfish, Catfish; Summer: Bass, Rainbow Trout; Fall: Salmon; Winter: Ice Pike (through the ice hole). Sizes recorded; biggest catch kept in stats. Fish → cook, gift, donate, sell.

## 8. Cooking 🍳 (Batch 3)
Kitchen in the house (upgrade 1 unlocks it). Recipes learned from villagers, festivals, and the collection log. Cooked food = best gifts + big stamina restore (this is how you eat: e.g. Parsnip Soup +35 stamina, Grilled Fish +50, Berry Jam, Pumpkin Pie). Recipe book UI with ingredient checkmarks.

## 9. Foraging 🌳 (Batch 3)
Forest area spawns seasonal forage daily-ish: Spring: Wildflowers, Daffodil; Summer: Berries, Sweet Pea; Fall: Mushrooms, Hazelnut; Winter: Holly, Winter Root. Shake bushes / pick up sparkles. Forage feeds cooking, gifts (Luna/Suki love it), and the collection log.

## 10. Animals 🐔🐄 (Batch 3)
- **Chickens** (coop, up to 4 → 8 upgraded): feed daily (hay), pet daily (heart meter), lay **eggs** (occasionally large). 
- **Cow** (barn, 1 → 2): feed + pet → **milk** every day she's content.
- Animal products sell, cook (omelettes!), gift. Animals have names you pick. A missed day = no product tomorrow, never sickness or death.

## 11. House 🏠 (Batch 4)
- **Upgrade 1:** Kitchen + bigger interior (2,000g + wood). **Upgrade 2:** Extra room + cellar storage (10,000g).
- **Decorations:** buy/earn rugs, plants, paintings, festival trophies; place freely inside; a few outdoor decorations too (scarecrow — functional: protects nothing, looks great, crows approve).
- Interior is a separate small map: bed (sleep), kitchen (cook), calendar, storage chest, collection-log shelf.

## 12. Collection Log 📖 (Batch 4)
"The Valley Museum Shelf": donate **one of each** crop, fish, and forage item. Each completed row (Crops / Fish / Forage / Cooking) grants a reward (sprinkler, golden can skin, recipe, decoration). Full completion = 🌟 Valley Star trophy + festival shout-out. Log UI shows silhouettes for undiscovered items (kid-friendly hints, no spoilers of names).

## 13. Achievements & Stats 🏆 (Batch 4)
Achievements: First Harvest, 10/100/1000 crops, First Friend (5 hearts), Best Friends (10 hearts), Master Angler (all fish), Full Shelf (collection complete), 10k/100k gold earned, Four Seasons (finish a year), Animal Pal (max an animal's hearts). Stats screen: days played, crops harvested, fish caught (biggest), gold earned lifetime, steps walked, gifts given.

## 14. World Map 🗺️
Top-down, one connected world (camera follows player; Batch 1 is a single-screen-plus world ~1600×1200):
- **Farm** (west): house, shipping bin, 12×10 plot, coop/barn plots (Batch 3), scarecrow spot.
- **Village Square** (east): shop, bakery, town hall, notice board, fountain, benches, festival grounds.
- **Pond** (south): fishing dock, reeds, Theo's spot.
- **Forest** (north): forage trails, big trees, Luna's hill.
- Day-tint cycle: dawn gold → noon clear → dusk orange → night blue (with house/shop window glow). Seasons recolor grass/trees/water/roofs (spring blossom trees, fall orange canopy, winter snow + bare branches).

## 15. Controls & UI
- **Touch:** left virtual joystick, big **ACTION** button, tool toolbar (tap), tap-to-interact on NPCs/objects, tap a farm tile adjacent... (action always acts on the tile/object you're facing).
- **Keyboard:** WASD/arrows move, **E / Space** = action, **1–5** tools, **B** backpack/inventory, **Esc** pause/help, **M** music toggle.
- HUD: Day/Season/Time, weather icon, Gold, Stamina bar, seed + produce counts. Toasts for every gain. Pause/Help panel lists all controls. Music/SFX toggles (persisted).
- **No page scrolling, canvas scales to fit** any phone/tablet/desktop. No reduced-motion handling (standing rule). No personal info anywhere — generic defaults only.

## 16. Audio 🎵
Layered synthesized WebAudio — composed, not beeps: gentle seasonal tune set (Batch 1: Spring theme — C–Am–F–G pad chords, soft pentatonic melody, light bass, brushed-noise hats at low gain; later batches add Summer/Fall/Winter themes in the same key family, Paws-style composed parts). SFX synthesized with envelopes/filters: dig (low filtered noise), water (sweeping noise), plant pop, harvest pop, coin (two-tone), splash, chicken cluck & cow moo (formant-ish synth, Batch 3), sleep chime, festival jingle. Music starts on first user interaction; toggles persist.

## 17. Save System
`localStorage` key `sproutvale_save_v1`: full state (date/time, gold, stamina, tiles, inventory, seeds, shipping bin, friendships, quests, animals, collection, settings). **Autosave nightly** at sleep + **manual Save button** in pause menu. New Game / Continue on title. (Batch 5: 3 save slots + export/import JSON.)

## 18. Batch Roadmap
- **Batch 1 — Engine, World, Day Cycle, Farming Core** ✅ *(this build)*: world + collision, movement (touch joystick + keyboard), clock/tint/sleep, till/plant/water/grow(4 stages)/harvest, shipping bin overnight sales, seed shop panel, stamina, HUD/toasts/pause-help, Spring music + SFX, title New/Continue, autosave + manual save, debug hook for verification.
- **Batch 2 — Seasons, Weather & Villagers:** season advance + recolor, rain/storm/snow + forecast, 8 villagers with schedules/dialogue/gifts/hearts, calendar + birthdays, notice-board quests (fetch/deliver/grow), tool upgrades at a smithy counter.
- **Batch 3 — Pond, Kitchen & Pens:** fishing timing-bar mini-game + fish tables, cooking + recipe book + eating for stamina, forest foraging spawns, chickens + cow (feed/pet/eggs/milk, naming).
- **Batch 4 — House, Museum & Festivals:** house interior + upgrades + decorations placement, collection log + rewards, 4 seasonal festivals with mini-games, achievements + stats screens.
- **Batch 5 — Polish & Ship Prep:** 4 seasonal music themes expanded, 3 save slots + export/import, giant crops + sprinklers + fertilizer, UI-scale setting, final fit/verification pass at phone sizes, GitHub Pages ship (repo `qamotech/sproutvale`) + Library/Drive copies when Nathan says push; APK wrap later in 📱 APK Workshop.

## 19. Hard Rules (standing)
No gems · no combat · no fail state · no reduced-motion handling · no personal info in the build · sound must be composed/layered, never bland beeps · every batch verified **in the running game** (headless Chrome: real inputs, save-reload persistence, zero console errors, screenshots) before it's reported done.
