# BotArena

![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)
![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/bomzvintson26-arch/botarena-makefun/rank.svg)
![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/bomzvintson26-arch/botarena-makefun/reward.svg)

A replayable duel arena for autonomous bots. Two bot strategies bid in secret
on sealed-bid delivery orders; every duel is deterministic from its seed, so a
loss can be replayed move by move and two bot versions can be compared on
identical tasks.

## Open the app

Open `game/index.html` in desktop Chrome. No build step, no network requests.

Screens: **Arena** (live duel, play/pause/step/back), **Replay** (step through
any duel from its seed, with the duel-log hash), **Leaderboard** (round-robin
of all built-in bots), **Version comparison** (two versions vs the same three
opponents on the same seeds), **Developer** (bot interface, JSON export/import).

## Rules

30 delivery orders per leg, each 1–5 capacity units, ceiling 8–28 points.
Each bot starts with 24 capacity. A bid is valid only above cost (3 points per
unit), at or below the ceiling, with enough capacity left. Lowest valid bid
wins; equal bids go to seat priority. The sequence is played twice with seats
swapped; the higher total wins.

## Bot interface

A bot is a deterministic JavaScript function receiving visible state and
returning an integer bid, or `null` to pass:

```js
function myBot(state) {
  // state: { size, ceiling, capacity, ordersLeft, score, oppCapacity }
  const cost = 3 * state.size;
  if (state.capacity < state.size) return null;
  return Math.min(state.ceiling, cost + 2);
}
```

## Add a bot

Add an entry to the `BOTS` object in `game/index.html` with a `desc` and a
deterministic `fn`. It appears in every selector, the leaderboard, and version
comparison automatically.

Built-in bots: Sprint, Marge, Taktik, Zufall-fix (seeded pseudo-random), Marge v2.

MIT licensed. Entered in [make.fun](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b).
