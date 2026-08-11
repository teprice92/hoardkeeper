# Hoardkeeper

*There and Back Again — a tournament tale.*

A double-elimination tournament manager and prize wheel for Magic: The Gathering, themed after *The Hobbit*. Built for running a shop event off one laptop: track the bracket, keep the round clock, settle who plays first, throw a live scoreboard on the shop TV, and spin the winner's prize on a screen the whole table can see.

Two pages, no build step, no dependencies, no network. Open it and it works.

```sh
open index.html
```

- **`index.html`** — the control panel you drive.
- **`display.html`** — a read-only scoreboard for a second screen (see [Presentation mode](#presentation-mode)).

## What it does

### Bracket

- **Any number of players.** Type names in (or paste a comma/newline-separated list), and the bracket sizes itself to the next power of two. Byes go to the top seeds and advance on their own — including the cascade into the redemption bracket, so you never have to click a phantom match.
- **True double elimination.** Losers drop into a redemption bracket; a second loss ends their run. Winner's-bracket dropouts are cross-placed on alternate rounds so players don't immediately rematch whoever knocked them out.
- **Grand final with bracket reset.** The winner's-bracket champion has to be beaten twice. If the redemption champion takes game one, a reset match appears automatically.
- **Click a name to advance them.** That's the whole interaction.

### Undo

Every decided match carries its own **↺** button, and the toolbar undoes the most recent result (`Ctrl`/`Cmd` + `Z`).

Undo is not a patch — it's a replay. Each click is appended to a log of `{matchId, winnerId}`, and any undo rebuilds the bracket from scratch and replays that log, silently dropping entries that no longer make sense. So undoing a round-one match correctly invalidates everything downstream it fed, with no special-casing. Misclicks are cheap.

### Smaug's Hoard — the prize wheel

- Add, rename in place, or delete prizes; the wheel redraws as you type.
- Optionally mark a prize claimed once it's won, so it dims out and can't repeat.
- **Full-screen mode** for the crowd moment — `Space` to spin, `Esc` to leave.
- The wheel can't lie about where it lands: it picks the winning wedge *first*, then computes the exact final angle to park that wedge under the pointer.

### Champion celebration

The final click sets off a gold shockwave from the clicked name, three waves of tumbling coins with a few Arkenstone-blue gems mixed in, a rising fanfare, and the banner arriving with a thump. Ordinary advances get a short gold flare instead — the big one is reserved for actually winning.

### Presentation mode

Hit **▢ Presentation Mode** in the bracket toolbar to open `display.html` in a second window — drag it to the shop TV or projector and press **F** for full screen. It's read-only: nobody can misclick the bracket by leaning on the display machine.

It shows, and keeps updating as you work:

- **Now Playing** — every match currently on a table, in big type, tagged with its bracket and match number.
- **Round timer** — mirrors the control panel's clock, with a paused indicator and an overtime count-up.
- **Still on the Quest** — everyone still alive, with two loss pips each so players can see at a glance who's on their last life. Flows into columns so a big field is never clipped.
- **Latest Results** — the most recent reports, newest first. A genuinely new result flashes gold once as it lands.
- **Fallen** — knocked out.
- **Champion takeover** — when the tournament ends the whole screen goes over to the winner's name, with coins, and the prize they claimed.

The display holds no tournament logic. It renders whatever snapshot the control panel sends, over three channels at once, because none of them works everywhere:

| Channel | Covers |
| --- | --- |
| `postMessage` to the opened window | The `file://` case, where separate documents get opaque origins and share no storage. This is the one that makes the button work from a bare double-clicked file. |
| `BroadcastChannel` | A display tab you opened by hand over `http://`. |
| `localStorage` + a 1s poll | The safety net when neither of the above fires. |

Because the clock publishes once a second, the display only rebuilds a section when that section's contents actually change — otherwise the lists would churn constantly and the new-result flash would be wiped before anyone saw it. The clock extrapolates between snapshots so it ticks smoothly even if a message is dropped.

If you open `display.html` on its own with nothing feeding it, it says so rather than showing a stale board.

### Side panel

| Tool | Notes |
| --- | --- |
| **Round timer** | Defaults to 50:00. Start/pause/reset, ±1m and ±5m nudges, and presets for casual (45:00), draft pods (25:00), deck building (10:00) and turns (5:00). Chimes at the five-minute warning and at time, then counts up into overtime. |
| **Who goes first?** | Coin flip or d20 roll. |
| **Life tracker** | Two players, ±1/±5, poison counters, configurable starting total. Warns when someone hits 0 life or 10 poison. |

### Save / load

**Save** writes the roster, results and prize list to this browser's `localStorage` under `hobbitTourney.v1`. It will not survive a different browser, a different machine, or a cleared cache — for a real event, save after each round.

## Keyboard

| Key | Does |
| --- | --- |
| `Ctrl`/`Cmd` + `Z` | Undo the most recent result |
| `Esc` | Close a pop-up; if none is open, leave full screen |
| `Space` | Spin the full-screen wheel |

Shortcuts are ignored while you're typing in a field.

On the presentation display: **F** toggles full screen, and the cursor hides itself after four seconds of stillness.

## How the bracket engine works

Every match is created up front with explicit "winner goes here / loser goes there" pointers, so running the tournament is just writing player IDs into slots and following pointers.

For a bracket of size `S` with `k = log2(S)` winner's-bracket rounds:

- Winner's round `r` has `S / 2^r` matches.
- The redemption bracket has `2k − 2` rounds, alternating between **minor** rounds (two redemption survivors meet) and **major** rounds (a survivor meets a fresh winner's-bracket dropout).
- Redemption round `t` has `S / 2^(ceil(t/2) + 1)` matches.

A complete tournament is exactly **2n − 2** games, or **2n − 1** when the bracket reset is played. Players are stored as `{id, name}` objects rather than raw names, so two players called Tom never confuse the bracket or the undo log.

Verified across 14 roster sizes (2–32) plus 400 randomised tournaments with undos interleaved mid-run, checking that nobody is eliminated on fewer than two losses, nobody plays on after two, and the game count always lands on 2n−2 / 2n−1.

## Design notes

- **Palette**: Shire greens, tavern browns and Smaug-hoard gold, as CSS custom properties at the top of the `<style>` block.
- **Textures**: entirely procedural — layered gradients plus SVG `feTurbulence` noise as data-URIs, so the wood grain and aged parchment need no image files.
- **Logo**: the eye of the dragon set in a gold coin, inline SVG. The coin's riveted rim deliberately echoes the rim on the prize wheel. The favicon is a zoomed crop of the same eye, inverted so the almond is the bright shape — the detailed coin version turns to mush at 16px.
- **The wheel is resolution-independent.** Every measurement multiplies through a scale factor against the original 380px design, so one code path renders correctly on a retina backing store and on a 1200px full-screen wheel. Without it the rim would be a hairline when blown up.
- **Full screen moves the DOM.** A browser in native full screen paints only descendants of the full-screen element, so the wheel, the prize pop-up and the particle canvas are physically relocated into the layer and back out again. Native full screen is a bonus, not a requirement — if the request is refused, the CSS overlay already covers the viewport.
- **Reduced motion** is respected: `prefers-reduced-motion` suppresses the ambient loops and the celebration particles while keeping the banner, the toast and everything that carries actual information.

## Known limits

- **Fonts are Mac-flavoured.** Headers ask for Luminari, Papyrus and Trattatello before falling back to Georgia. On Windows and Linux the layout is unchanged but the rustic character is mostly lost. Swapping in a webfont means giving up the single-file, works-offline property.
- **Saves are per-browser** (see above).
- **Re-forging the bracket clears all results** — it asks first. Use *Reset All Results* to keep the same pairings.
- **Seeding hands byes to the top seeds**, which is standard. If you'd rather byes go to late signups, hit *Shuffle Seeds* before forging.
- Sound uses WebAudio, so it only starts after your first click — browsers block audio before a user gesture.
- **The presentation window must be opened by the button** if you're running from `file://`. Opening `display.html` by hand in a separate window works over `http://`, but on `file://` the two documents can't see each other's storage, and only the button establishes the direct link. Pop-up blockers will stop the button; allow pop-ups for the page if nothing opens.
- **Keep the control window open.** The display is fed by the control panel; if you close or reload it, the board freezes on its last snapshot.

## Layout

```
mtg_hobbit_tournament/
├── index.html     ← the control panel: bracket, wheel, utilities
├── display.html   ← the read-only presentation scoreboard
└── README.md
```

`index.html`'s `<script>` block is sectioned and commented end to end: helpers, roster, the double-elimination engine, the decision log and undo, rendering, save/load, the presentation broadcast, the prize wheel and full screen, celebration, timer, coin and dice, life tracker, then event wiring.

`display.html` is a pure renderer — receive snapshot, draw snapshot. Keeping the bracket logic out of it means there is exactly one place where the tournament can be wrong.
