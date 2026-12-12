# Dossier — Tidebound Cartographer

Original roguelike deckbuilder, deterministic description for judges:

- **Premise:** Wren, last chart-keeper of a drowned archipelago, crosses 8 branching chart-rows to relight the Sunken Beacon and defeat the boss, The Hollow Tide.
- **Structure:** `game/index.html` is the whole game (inline CSS/JS, no network, no build step). `main.ts` (Node 22) copies `game/` + `screenshots/` to `/output` and writes `dossier.json` via the unmodified kit `vendor/makefun-game.ts`. `serve.ts` is a local static server.
- **Map:** 8 rows; rows 1–7 hold 3–4 nodes each (fight / elite / rest / shop / event / treasure) with guaranteed-reachable branching edges; row 8 is the single boss node ending the run.
- **Combat:** 3 Energy/turn orb, 5-card hand, draw/discard piles with reshuffle, Block, Brine (poison), Weak, Vulnerable, Kindle (Strength), multi-hit and AoE cards, exhaust, targeted card play. Every enemy shows a telegraphed intent (attack/block/buff/debuff/summon) before acting.
- **Progression:** 24 original cards (starter/common/uncommon/rare), draft 1-of-3 after fights, gold, 7 relics with passive effects, rest (heal 30% or upgrade a card +50%), shop (buy cards/relic/heal/remove card), 3 authored events with choices, treasure nodes, elites, win screen after the boss and lose screen at 0 HP, run stats, seeded RNG (`?seed=`).
- **Controls:** mouse click cards/nodes/targets; keyboard `1`–`9` play/select, `E` end turn, `D` deck view, Enter to start. Synthesized WebAudio blips; CSS/emoji original art, no commercial IP.
- **Screenshots (1280×800, real headless-Chrome renders of the game itself, `shots.json`):** `1-map.jpg` branching map, `2-combat.jpg` hand + Energy + enemy intents + piles, `3-reward.jpg` draft/relic reward, `4-boss.jpg` boss fight. Reproduce with `?shot=map|combat|reward|boss&seed=7`.
