# makefun-deck-0643

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/X3070968507/makefun-deck-0643/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/X3070968507/makefun-deck-0643/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Tidebound Cartographer** — an original roguelike deckbuilder. You are Wren, last chart-keeper of a drowned archipelago. Cross eight flooded chart-rows on a branching map of fights, elites, lantern rests, bottled-weather shops, events and sunken treasure. In combat, read each enemy's telegraphed intent, spend 3 Energy per turn from your hand of tide-cards, stack Block, Brine, Weak, Vulnerable and Kindle, draft a new card after every victory, collect relics, and relight the Sunken Beacon by defeating **The Hollow Tide** boss. 24 original cards, 8 enemy types, seeded runs, card upgrades, synthesized WebAudio sounds, keyboard + mouse, fully offline static files — no build step, no network.

## How to play

- **Map:** click a glowing node. Every route branches and ends at the boss on row 8.
- **Combat:** click a card (or press `1`–`9`), then click a target enemy if asked. `E` ends your turn; enemies then act on the intent shown above them. `D` views your deck.
- **Build:** draft 1 of 3 cards after fights, buy/remove cards at shops, rest to heal or upgrade, and grab relics from elites and treasure.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 — or open game/index.html in desktop Chrome
```

Entry program (writes game/, screenshots/ and dossier.json to /output):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are deterministic renders of the game's own code: `?shot=map|combat|reward|boss&seed=7` (see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=3mcxv1zk&utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
