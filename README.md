[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Ruiii-newbie/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Ruiii-newbie/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

# 🔥 EMBERFALL — Deck of the Deep 🔥

**Draft your deck, stack your relics, and slay the Ember Wyrm on Floor 8.**

A complete roguelike deckbuilder in one HTML file: branching floor map,
turn-based card combat against enemies with readable intents, a 24-card
draft pool, 10 build-defining relics, elites, merchants, rest sites and
treasure — every run a different deck.

## How to play

1. **Choose your path** each floor: ⚔️ Battle, 👿 Elite (relic reward),
   🏕️ Rest, 🛒 Merchant, or 💎 Treasure. Floor 8 is the 🐉 Ember Wyrm.
2. **Combat:** you draw 5 cards and get ⚡ 3 Energy per turn. Click a card
   to play it, click an enemy to target it. Enemy **intents** above their
   heads show exactly what they will do — block the big hits.
3. **Win battles** to earn gold and **draft 1 of 3 cards** into your deck.
   Skip the draft to keep your deck lean and consistent.
4. **Status effects:** 💥 Vulnerable (+50% damage taken), 🕸️ Weak
   (−25% damage dealt), ☠️ Poison (ticks every turn), 💪 Strength,
   🛡️ Block (absorbs damage, resets each turn).
5. **Relics** bend the rules: extra draws, free first card, magma damage,
   mirror block… Elites, treasure and the merchant grant them.
6. Drink 🧪 potions mid-fight, rest to heal or hone (remove) basic cards,
   and spend gold wisely. Die and the run ends — draft greedier next time.

## Controls

| Input | Action |
| --- | --- |
| Click card | Play it |
| Click enemy | Select target |
| `1`–`9` | Play card by position |
| `E` | End turn |

## Features

- 8-floor run with branching node choices and visible progress path
- 24 unique cards (attacks / skills / powers, rares, exhaust, AoE,
  multi-hit, poison, energy and draw engines)
- 8 enemy types + 2 elites + final boss, scaling HP, intent AI
  (attack / defend / empower)
- 10 relics with real mechanical effects, potions, gold economy, shop
- Labelled HUD everywhere: HP, gold, floor, deck size, relic tray with
  descriptions, draw/discard piles, energy, combat log
- Zero dependencies — one HTML file, pure DOM/CSS

## Run it

```sh
node serve.ts
# → http://localhost:8080
```

Or just open `game/index.html` in any browser.
