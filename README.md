# Raid Arena Speed Tuner Calculator

Find the minimum speed each turn after your booster needs in Raid: Shadow Legends arena, so an enemy turn-meter booster can't cut into your turn order.

**Use it here:** https://thromenblue.github.io/Raid-Arena-Speed-Tuner-Calculator/

It's a single web page and works on phones. Nothing to install, and nothing is sent anywhere: your team is saved only in your own browser.

## What it does

Your booster moves first and fills your team's turn meter. If the enemy has a turn-meter booster as fast as yours, an enemy champion can act between your turns. This calculator tells you:

- **In-battle speed needed** for each protected turn (arena aura already added), against no Intimidating Presence or the enemy IP level you pick.
- **Sheet speed to aim for**: the number on the stat page each champion needs to reach. It counts their base speed (for the aura) and the hidden decimals from Speed and Perception sets.
- **Turn order**: whether your champions will actually move in the order you listed. A champion with a higher base speed gets more from the aura, so they can move first even with a lower sheet speed. Targets are raised where needed, and the page flags champions that are out of order.
- **Booster tick line**: how many ticks your booster needs to move, and how close she is to needing one more (which raises every floor).
- **Chart**: how the floors change as your booster gets faster or slower, for protecting to turn 2, 3 or 4.

## How to use it

1. Fill in your booster: sheet speed, base speed, arena aura, turn-meter boost, Journal of Necrotos level, and whether her boost also gives a speed buff.
2. Pick the enemy's Intimidating Presence level and how many turns to protect.
3. For each champion after the booster, enter base speed to get their target. Add their sheet speed to see whether they make it.
4. Optional: pick each champion's Speed and Perception sets and Lore of Steel. Without them, targets include up to 1 point of safety buffer for hidden decimals; with them, targets are exact.

A worked example team is built in. Use "Load this example into the calculator" to try it.

## The maths

- In-battle speed = sheet speed + base speed × (aura% − enemy IP) / 100
- Booster ticks to move: N = ⌈100 / (0.07 × s)⌉, where s is the booster's in-battle speed
- Effective boost: b<sub>eff</sub> = b × (1 + r), with Journal of Necrotos r = 0.15 at level 1, +0.03 per level
- Floor for the champion t turns after the booster: x<sub>t</sub> = s − b<sub>eff</sub> / (0.07 × (N + t)) − t × p × base / (N + t), where p is the booster's speed buff (0, 0.15 or 0.30)
- A protected champion needs at least the largest floor from their turn to the last protected turn.

Adapted from the Reddit "Don't cut me bro" calculator. The page lists its known uncertainties (including the Journal bonus at levels 3–5 and how the speed buff is applied) and checks its formula against reference cases.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

Fan-made tool, not affiliated with or endorsed by Plarium. Raid: Shadow Legends is a trademark of Plarium Global Ltd.
