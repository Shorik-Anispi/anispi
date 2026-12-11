---
name: balance-check
description: Check Soul Masters numbers (stats, XP, catch/bond rates, Soul Coins, prices, Sigil caps, trainer teams) against the Game Bible and the balance targets, and flag outliers or exploits. Use before or after any change to numbers.
argument-hint: "[battles | bonding | economy | progression | <line or area name>]"
---

# Balance check

Adapted from the balance-check skill in Claude Code Game Studios (MIT, see `.claude/THIRD_PARTY_NOTICES.md`).

## 1. Gather inputs, and stop if they are missing
List each input as FOUND or ABSENT:
- Game code (single HTML file, see `.claude/CLAUDE.md`).
- Game Bible sections for the domain: 5 Anispi (stats, rarity, growth), 6 Battles, 7 Bonding and SBP,
  10 Soul Sigils and limits, 11 Economy, 12 Items, 14 Areas.
- Sim tests, if present: `balance-pass-2026-12-05/sim-tests/` (`sim.js`, `play.js`, `baseline.json`, `final.json`).

If the code is ABSENT, the whole verdict is **NOT ASSESSED — NO DATA**. If a section has no Bible target,
that section is NOT ASSESSED and says which target is missing. Never infer a target from the code itself.

## 2. Targets (from Riccardo's balance passes)
- Each starter wins 45–65% against the field.
- A casual player beats Master Orin on the first try about 65–70%; a rusher about 50%.
- About 27 wild battles to the first Soul Sigil.
- Sigil limits (level cap, career cap, skill cap, base SBP) exactly as the Bible table.
- Economy: a Soul Fruit costs about 4 wild wins; Master Orin's prize buys about 3 charms or herbs.
- Rarity and growth curves follow the Bible tables; Heroic lines (#34–35) sit below Legendaries (#36–38).
If the Bible or project memory has newer targets, use those and say so.

## 3. Analyse the domain asked for
- **Battles:** damage per move at each stage, type wheel edges, turns-to-win per area, any move or line
  that beats every alternative, any unkillable or no-damage state.
- **Bonding:** bond chance at each HP band, rarity and SBP; can a player bond far above the level cap?
- **Economy:** every Soul Coin source and sink, coins per hour, any loop that prints coins
  (selling, re-fighting trainers, losing penalties that can be dodged).
- **Progression:** XP curve per rarity, level-ups per area, dead zones and spikes, Sigil gates vs expected team level.
Run the sims headless where they exist (Playwright: `require('/opt/node-tools/node_modules/playwright')`,
route `**/three.min.js` to a local copy because cdnjs is blocked). Quote the numbers you measured.

## 4. Report
```
## Balance check: <domain>
Inputs: <files read, FOUND/ABSENT>
Verdict: CRITICAL / CONCERNS / NOT ASSESSED / HEALTHY
| Value | Target | Actual | Issue |
Exploits or dominant choices: ...
Suggested changes: <old -> new, why, what else it touches>
Bible sections to update: ...
```
Verdict rule, worst first: CRITICAL (a dominant strategy, a stuck progression, a coin loop with no sink) >
CONCERNS (outliers a tuning pass fixes) > NOT ASSESSED (something could not be judged; name it) > HEALTHY.

Do not change numbers in this skill. Propose them; apply only when Riccardo asks, then re-run the check.
