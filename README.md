# makefun-tactics-game

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kkker-yeran/makefun-tactics-game/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kkker-yeran/makefun-tactics-game/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Ember Banner** — a complete turn-based tactics game in a single HTML file.
Command five unit classes (Knight, Cavalry, Archer, Mage, Cleric) on a 10×8
grid across three battlefields: movement and attack ranges, terrain bonuses
(forest/hill/fort/water), counterattacks, crits, healing, a scoring enemy AI,
turn order chips, battle log, and victory/defeat with campaign progression.

![Preview](screenshots/map-2-pinewood-ambush.png)

## Play it

Open `game/index.html` in a desktop browser — that's it. Fully offline, no
network requests, no external assets, no build step.

- **Click** a blue unit → blue tiles are movement, red enemies are targets
- **Tab** next unit · **Space** end turn · **Esc** cancel
- Forest +2 DEF · Hill +1 DEF/+1 ranged ATK · Fort +3 DEF and heals 4 HP/turn
- Mages pierce terrain defense; Clerics heal; survivors counterattack

## Preview image

```sh
node main.ts                    # copies first screenshot to /output/entry.png
node main.ts --output entry.png # ...or a path of your choice
```

`main.ts` is the submission entry point (Node 22+, no dependencies).

---

<sub>Entered on [make.fun](https://make.fun/?ref=x95s896j&utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
