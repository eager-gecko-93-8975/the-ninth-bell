# the-ninth-bell

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/eager-gecko-93-8975/the-ninth-bell/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/eager-gecko-93-8975/the-ninth-bell/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

The Ninth Bell is a complete, original one-room escape game in a single static file: a clockmaker's workshop at midnight, a heavy door with three locks (keypad, brass dial, rusty keyhole), and the clue to the first hiding in plain sight in the stopped clock. Built for the make.fun bounty "Make the best escape room game".

## Run it

```sh
# play: open game/index.html in a desktop browser (offline, no build step)
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # Node 22+: writes out/game, out/screenshots, out/dossier.json
```

## How to play

Search the room with the mouse. Everything you need is visible in the first
frame: the door and its three locks, the stopped clock, the calendar, the
photo, the music stand, the workbench, the bookshelf, and the cat.
Found items land in the inventory bar at the bottom; click an item to hold
it, then click where it belongs.

| Control | Action |
| --- | --- |
| Mouse click | Search / use / open locks |
| `1`–`4` | Select inventory item |
| `H` or **Ask the cat** | Escalating hint from the cat |
| `P` / `Esc` | Pause |
| `M` | Mute |
| `R` | Restart the night |
| Digits / `⌫` | Keypad entry (when open) |
| `1`–`3` / `Enter` | Turn dials / try combination (when open) |

## Puzzle chain (spoilers)

1. **Keypad lock** — the clock stopped at 11:57 → code **1157**.
2. **Dial lock** — the music sheet "Bell Order" marks three bells
   **III · I · IV** → dials **3 · 1 · 4**.
3. **Keyhole lock** — take the **screwdriver** from the workbench, unscrew
   the drawer, take the **brass key** and read the **torn note**; take the
   **oil can** from the bookshelf, oil the rusty keyhole, then turn the key.
4. Click the door. Dawn, the ninth bell, and a grade (S/A/B/C from time
   and cat hints).

Wrong codes buzz and shake, the cat gives two levels of hint per stage,
and every lock announces itself in the HUD chips at the top.

## Tech notes

- **Single file, zero network requests.** Canvas 2D scene art (room, clock,
  cat, door, dawn ending), DOM overlays for keypad/dial/note/pause/ending,
  WebAudio-synthesised clicks, bells and meows after first input.
- Icons are inline SVG paths in the Lucide style; no runtime dependencies,
  no CDN, no external fonts — it plays identically offline from `file://`.
- Design pass followed the owner's references selectively: Playwright for
  screenshot acceptance, Taste Skill / UI UX Pro Max / Impeccable / Emil
  Kowalski motion norms for palette, spacing and easing. React component
  kits were deliberately left out of this offline single-file game.
- `main.ts` runs directly under Node 22 type-stripping, refuses to build if
  the game ever gains a network call, and writes `game/`, `screenshots/` and
  `dossier.json` (via `buildDossier` from `vendor/makefun-game.ts`) to
  `$MAKEFUN_OUTPUT_DIR` or `/output`.
- A small `window.__ninthBell` test hook exposes state/hotspots for the
  automated acceptance pass; it does not affect play.

## Screenshots

`screenshots/` holds four real 1280×800 renders captured with Playwright:
opening frame, keypad in use, mid-game inventory, and the door-open ending.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nv4htddw&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
