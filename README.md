# The Clockwork Conservatory

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600) [![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/newmrd0003-create/best-escape-room-game-20261221-1600/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard) [![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/newmrd0003-create/best-escape-room-game-20261221-1600/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

You wake beneath the glass roof of a moonlit conservatory. One room, one
frame, one door — with **three locks**: a keypad, a symbol dial, and a
brass-key lock. Everything you need is already in the room, some of it
hidden in plain sight: a code written in ink daylight cannot see, a
combination preserved by a stopped clock, an order remembered by three
emerald books.

One static file (`game/index.html`), canvas 2D + DOM, inline CSS/JS, no
libraries, no network requests — it plays fully offline in desktop Chrome.
Sound is synthesised live with WebAudio: keypad beeps, lock clunks, clock
chimes, a creaking vent, and Professor the cat.

## The puzzle chain

Every discovery unlocks the next; nothing is decorative (except the cat):

1. **Rug → iron key** — the oldest hiding place in the genre.
2. **Desk drawer → screwdriver + torn note** — "The moon keeps what the
   clock forgot. Read the green shelf. Trust no daylight."
3. **Wall vent → crank handle** — four brass screws between you and it.
4. **Grandfather clock** — fit the crank, wind it three turns: it chimes,
   settles at **11:47**, and a compartment opens with a **UV torch**.
5. **Wall safe** — four digits, and the clock just told you which four:
   inside, on green velvet, the **brass key**.
6. **The painting + UV torch** — *The Observatory, by Moonlight* blooms
   with violet digits: the **keypad code**, hidden in plain sight.
7. **The green bookshelf** — three emerald spines stamped 🍃 ☾ ⚙:
   the **symbol-dial order**, left to right.
8. **The door** — keypad, dial, brass key. Open all three and walk out
   into the dawn (Professor trots out behind you).

Wrong codes buzz and explain themselves; every lock you open stays open.

## How to play

- **Click** anything that catches your eye — furniture, locks, the cat.
  Hovering names what you are looking at.
- **Inventory** (bottom right) holds what you find; click an item to hold
  it, then click where it belongs. Most tools also work automatically
  when you click their target.
- **Hint (H)** whispers three tiers per step, from nudge to answer
  (−250 score each). **Journal (J)** tracks objectives and clues.
- Score starts at 10,000 and drains with time and hints; escape fast and
  unaided for three stars.

## Controls

| Input | Action |
|---|---|
| Mouse click | Search / examine / use |
| `1`–`6` | Select inventory item |
| `0`–`9` | Type on an open keypad |
| `H` | Hint |
| `J` | Journal |
| `M` | Mute |
| `Esc` | Close panel |

## Run it

Play locally (Node 22, no dependencies):

```sh
node serve.ts
# open http://localhost:8080
```

Build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are staged deterministically through the game's own renderer:
`game/index.html?shot=title|room|door|end` (see `shots.json`).

## License

MIT — see [LICENSE](LICENSE).
