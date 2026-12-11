# Critter Math

A single-file browser math app for kindergarten / 1st grade. All math stays
**within 10** (K/1 standard). No build step, no dependencies, no network, no
accounts, no storage — just open `index.html`.

## Run

```
open index.html        # macOS
```

Or double-click the file. Works in any modern browser; iPad-friendly.

## Modules

**Beginner** — numbers to 10
- Count 1–10 — tap critters, counting bubble per tap
- How Many? — see a group, pick the number

**Intermediate** — add within 10
- Add to 10 — two groups, pick the sum
- Doubles to 10 — `n + n`, same critter twice
- Make 10 — ten-frame, pick what fills the rest

**Expert** — strategies within 10
- Near Doubles — `a + (a+1)`, extra critter wiggles + hint
- Subtract from 10 — "take away" wiggly critters
- Missing Number — `3 + ? = 7`
- Make 10 Fast — pure recall, no visual

## Adding a game

Append one entry to `MODULES` in `index.html`:

```js
{ id: "myid", tier: "beginner|intermediate|expert",
  emoji: "🐥", title: "My Game", gen: myGen() }
```

`gen` must return a problem spec:
- `{ type: "count", target, animal }` → tap-to-count renderer
- `{ type: "mc", promptText, visualHTML, hint?, answer, choices }` → multiple-choice renderer
