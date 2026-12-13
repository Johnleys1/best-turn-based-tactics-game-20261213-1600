# best-turn-based-tactics-game-20261213-1600

[![make.fun competition](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Johnleys1/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Johnleys1/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

## Aegis of the Sky Isles

A turn-based tactics campaign above the clouds, in a single self-contained
`game/index.html` (canvas 1280×720, no libraries, no network).

Lead six heroes — Knight, Archer, Mage, Cleric, Rogue and Cavalier, each with
its own stats and signature ability (Shield Wall, Volley, Starfall AoE, Mend,
Backstab + poison, Sky Charge) — across six floating-isle missions: rout the
raiders, survive a pinewood ambush, seize the Aegis Fort, hold the bridge for
six rounds, protect Mira the cartographer, and defeat the Storm Warden.

- 12×9 tactical grid with meadow, sky road, pinewood cover, high bluffs
  (+range/accuracy), impassable cloud sea, forts and healing crystal shrines
- BFS movement with terrain costs, path preview, undo-move, damage/hit/crit
  forecasts, flanking and high-ground bonuses, counterattacks
- Status effects: poison, burn, stun, shield; particles, damage numbers,
  projectiles, synthesized WebAudio sound with mute
- Enemy AI that finishes wounded heroes, hunts your healer, uses cover and
  abilities, heals its own and retreats when dying
- Campaign map with stars, XP and level-ups between missions, gold and a
  skyport shop (party-wide weapons/armor, potions, tonics), progress saved in
  localStorage. Fallen heroes revive after each battle — no permadeath, but
  three stars need at least five heroes standing.
- Full mouse + keyboard control (Tab next hero, Space end turn, A attack,
  1 ability, I item, W wait, Esc cancel/pause, H help, M mute), help overlay
  and pause.

Deterministic screenshot scenes: `game/index.html?shot=cover|battle|campaign|shop&seed=7`.

## Run it

Open `game/index.html` in any desktop browser — it runs offline as-is.

To build the entry dossier (Node 22, standard library only):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/aegis-out node main.ts
```

This copies `game/` and `screenshots/` into the output directory and writes
`dossier.json` there via the vendored `vendor/makefun-game.ts`.

---

Entered on [make.fun](https://make.fun/?ref=2vn3gr8z&utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) — see the [bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) and [leaderboard](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600).
