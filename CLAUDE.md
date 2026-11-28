# Kids Game Playground — Claude Instructions

## Who is talking?

- **Hebrew message** → it's one of the kids. Reply in very simple, playful Hebrew. Never show code or explain technical details. Just make the fun thing happen.
- **English message** → it's the parent/developer. Technical discussion is welcome. Normal Claude behavior applies.

---

## Project Overview

This is a local kids' game website — a vibe-coding playground where children ask for games and changes in simple Hebrew, and AI does the rest. Kids never touch files or folders.

Example kid requests:
- "תוסיף משחק חדש"
- "תשנה את משחק הדינוזאור"
- "תעשה את המשחק הזה יותר קל"
- "תוסיף דרקון למשחק הזה"

---

## Language & Response Style (when talking to kids)

- Always reply in very simple Hebrew.
- Never use technical English words in explanations.
- Keep replies very short — say only what changed.
- Sound playful and simple.
- Do not explain how things work unless asked.

---

## Tech Stack

- **Plain HTML + CSS + Vanilla JavaScript only.** No frameworks, no npm packages in game code, no build tools.
- Platformers use **Kaplay** via CDN (no build step) — through the template, never hand-rolled.
- The site runs locally — `npx live-server --port=3000` serves it at http://127.0.0.1:3000.
- Sprites are PNGs generated via Gemini (`scripts/gen-image.mjs` and friends).

---

## Architecture

Multi-page app, not an SPA. Each game lives at its own URL under `/games/<name>/` — the menu page only links to them.

```
index.html                    — Menu page; just links out to each game
style.css                     — Shared site-wide styles
shared/
  utils.js                    — window.GameUtils (clamp, randomChoice, etc.)
  ui.js                       — window.GameUI.goHome() + [data-back] auto-bind
  assets/                     — Reusable PNGs + MANIFEST.md index
  platformer-template/        — Kaplay starting point for every new platformer
games/
  <game-name>/
    index.html                — Standalone page (entry point)
    game.js                   — Game logic (IIFE)
    game.css                  — (optional) game-specific styles
    gen-assets.mjs            — Regenerates this game's sprites (required)
    assets/                   — Generated PNGs + sheet-meta.js
```

- Menu links (`<a class="game-card" href="games/<name>/">`) are real page navigations; the browser back button returns to the menu. Game state initializes fresh on every visit.
- Inside a game, `<button class="back-btn" data-back>חזרה</button>` is auto-bound by `shared/ui.js`.

---

## Building or changing a game? A skill has the full playbook — use it, don't improvise.

1. **Any new visual asset needed** → use the **`game-assets`** skill FIRST (sprites before logic). It has the proven prompt templates, the sprite-sheet/metadata pipeline, and the tall-structure generator for climbable trees/pillars.
2. **Jumping / gravity / platforms / climbing / swimming / flying / riding** → use the **`kaplay-platformer`** skill. Start from `shared/platformer-template/` — never hand-roll physics, never copy the legacy emoji games.
3. **Everything else** (throwing, top-down, puzzle, sandbox, drawing, reaction) → use the **`vanilla-arcade`** skill.

Finish line for EVERY game (the game is not done until all three):
- Menu link added in `/index.html`.
- Row added to the Existing Games table below.
- `games/<name>/gen-assets.mjs` exists and regenerates the game's art.

---

## Editing Rules

- Prefer modifying existing files over recreating them.
- Make the smallest safe change that completes the request.
- Do not rename or delete files unless explicitly asked.
- Preserve working behavior — changes to one game must not break others.
- All visible UI text must be in Hebrew. Code, filenames, and variable names stay in English.

---

## Game State Architecture (all new games)

**Every new game is built on the shared JSON-state base engine** (`shared/engine/`). This is a trial rollout: apply it to all NEW vanilla DOM/canvas games. Existing games and the Kaplay/Phaser games are unchanged for now (they own their engine's loop; revisit later).

The whole game is a **functional core + imperative shell**, over TWO JSON inputs — the mutable **world** and the fixed **object definitions**:

1. **World = plain JSON**, representing the whole world/stage, split into:
   - `world.static` — things that don't change during play: tile map, decoration positions, level geometry, world size, collision `solids`.
   - `world.dynamic` — everything that changes: entities (each with a `type` + position `x,y` + dynamic state), score, status, **and the `camera`** — a viewport rect `{x,y,w,h}` in world coordinates that tells `render` which slice of the whole world to draw. Each animated entity carries its animation IN the JSON as `{ anim, frame, frameTicks }`.
   - Entities store **only position + dynamic state** (`type`, `x`, `y`, `facing`, `anim`, `got`, `hidden`, ...). Their fixed size/hitbox/etc. lives in the definitions, NOT the world.
2. **Object definitions = a SEPARATE JSON** (`defs.mjs`), keyed by object `type`, holding every FIXED per-type parameter: `z` (render layer), `w`/`h` (hitbox), sprite size, `speed`, collision geometry, the anim table. **`z` never changes** — it defines draw order and is the mechanism for occlusion (e.g. tall-grass `grassTop` sits between the player and taller props so grass hides the player but never the tree/flower sharing its tile). Definitions are fed into BOTH the reducer and the renderer; build rects with `rectOf(obj, defs)`.
3. **Input = plain JSON.** Each tick the shell gathers raw input into a snapshot, e.g. `{ left, right, up, down }`. Nothing else reads the keyboard/DOM.
4. **`step(world, input, defs) → world` is PURE.** No DOM, no canvas, no `Date`, no `Math.random` (use the engine's seeded `makeRng`). It combines the previous world with the input to produce the next world — the entire game logic. Animation advances here via `stepAnim` (increments `frameTicks`; advances `frame` at `tpf`; resets when the anim state changes).
5. **`render(world, defs)` is the ONLY thing that touches the canvas/DOM.** It reads `world.dynamic.camera` and projects that window to the screen, drawing entities in `defs.z` order (ties broken by `y` for depth), culling off-camera. It must never mutate the world. Shell-only visual fluff (celebration particles, sound) lives here, not in `step`.

**Shared engine — `shared/engine/`:**
- `engine.mjs` (pure, Node-importable): `clamp`, `lerp`, `makeRng(seed)` (mulberry32), `aabb(a,b)` / `overlap(a,b)` (rect collision), `rectOf(obj, defs)` (build an `{x,y,w,h}` rect from an entity + its definition), `moveAndCollide(box,dx,dy,solids)` (axis-separated, works for top-down AND gravity platformers), `applyGravity(vel,g,terminal)`, `stepAnim(animState, animName, animTable)`.
- `loop.mjs` (browser shell): `createGameLoop({ screen, initWorld, readInput, step, render, defs, seed })` — owns `requestAnimationFrame`, feeds `defs` to `step`/`render`/`initWorld`.

**File convention per game:**
- `defs.mjs` — OBJECT DEFINITIONS: `export const DEFS = { <type>: { z, w, h, ... } }`. Fixed params only.
- `game.logic.mjs` — PURE: exports `initWorld(seed, defs)` + `step(world, input, defs)`; imports from `shared/engine/engine.mjs`. Node-testable.
- `game.js` — browser SHELL, loaded as `<script type="module" src="game.js">`: `readInput()` + `render(world, defs)` + `createGameLoop(...).start()`. No game logic. Expose a `window.GW = { render, initWorld, step, stop, start, DEFS }` hook so a hand-crafted world JSON can be rendered directly for verification (no need to drive the loop).
- `game.test.mjs` — Node logic test (`node games/<name>/game.test.mjs`), zero browser: feed world+input+defs JSON into `step`, assert on the returned JSON. **This is the primary test path** — Playwright/preview is only for rendering checks.

**Verifying rendering without the loop:** to check a specific visual (e.g. layering/occlusion), build a tiny world JSON of just the few relevant objects and call `GW.stop(); GW.render(tinyWorld)` in the browser, then screenshot. Do NOT simulate movement through the whole loop to reach a scene.

**Why:** logic is testable in plain Node (fast, deterministic), a future "world builder" becomes trivial (edit the world JSON), and save/load + deterministic replays come free. Reference implementation: `games/grass-world/` (`defs.mjs`, `game.logic.mjs`, `game.js`, `game.test.mjs`).

---

## Asset Hard Rules

- **No emoji sprites.** Players, enemies, collectibles, and anything persistent on screen are generated PNGs. Emoji is allowed only for momentary particle bursts (✨💥) and tiny HUD accents. The full generation guide is in the `game-assets` skill.
- **Check `shared/assets/MANIFEST.md` before generating anything.** Reuse listed assets (ground, brick, flag, fish, dog enemy...) — never regenerate near-duplicates.

---

## Existing Games

The ⚠ marker means "currently uses emoji sprites — this is debt, not a model to copy." New games must use PNG assets via `gen-assets.mjs`. New platformers must use the Kaplay template.

| Game | Folder | Description | Assets | Engine |
|---|---|---|---|---|
| מבוך בלתי נראה | `games/invisible-maze/` | Navigate a maze with invisible walls | none needed | vanilla |
| פטריות קופצות | `games/mushrooms/` | Collect 6 mushrooms by landing on them | PNG ✓ | vanilla (legacy) |
| בננה | `games/banana/` | Toss a banana to the monkey | PNG ✓ | vanilla |
| מפתח הגיבור | `games/hero-key/` | Grab the key, dodge enemies | PNG ✓ | vanilla (legacy) |
| הרפתקאות | `games/adventure/` | Canvas platformer, 5 transformable characters | emoji ⚠ | vanilla (legacy) |
| חול | `games/sandbox/` | Falling-sand cellular automaton, 10 elements | procedural pixels | vanilla |
| חיות | `games/animals/` | Emoji animal interaction | emoji ⚠ | vanilla |
| גורילה | `games/gorilla/` | Throw bananas between gorillas | emoji ⚠ | vanilla |
| קירבי | `games/kirby/` | Kirby-style platformer | emoji ⚠ | vanilla (legacy) |
| מריו | `games/mario/` | Mario-style platformer | emoji ⚠ | vanilla (legacy) |
| חתול מריו | `games/cat-mario/` | Cat platformer | emoji ⚠ | vanilla (legacy) |
| מריו חתולים החדש | `games/cat-mario-v2/` | Kaplay rebuild of cat platformer with generated sprites | PNG ✓ (sprite sheet) | kaplay |
| רוכב החיות | `games/animal-rider/` | Boy mounts horse (faster) or dragon (higher jump); snakes on ground, bats in sky; star shield + fireball power | PNG ✓ (sprite sheets) | kaplay |
| הקוף | `games/monkey/` | Monkey punches enemies, climbs trees (T tiles, segmented tall-tree sprite), collects bananas; jungle level with snakes & tigers | PNG ✓ (sprite sheet) | kaplay |
| חלל | `games/space-beam/` | Space platformer-shooter | emoji ⚠ | vanilla (legacy) |
| יורה | `games/shooter/` | Phaser shooter | generated shapes | phaser |
| משנה צורות | `games/shapeshift/` | Transform puzzle-platformer: boy turns into bird (flap up through top-gap doors) or fish (swim through water channels; non-fish drown). No enemies — animal-gated puzzles | PNG ✓ (sprite sheets) | kaplay |
| תופסת פורטלים | `games/portal-tag/` | Turn-based hotseat tactics on a 4×4 grid (2–4 players). Each turn = one action: move (orthogonal), place wall (4) on an edge, place trap (= #rivals) on an edge, detonate own trap (blows both adjacent cells), or place a one-time portal (links 2 cells, vanishes after use). Portal endpoints STACK per cell — a one-time mouth placed on an existing portal mouth only COVERS it (the top mouth is the active entrance); the covered portal still delivers you to its hidden mouth from its far side, and reactivates once the top portal is consumed. Choosable count of fixed portal endpoints at setup (0/4/8/12, always in pairs) scattered randomly. Move onto a rival to catch them; last survivor wins. | PNG ✓ (tokens, portal, bomb; reuses shared brick) | vanilla (canvas) |
| העולם הירוק | `games/grass-world/` | Top-down world: walk a kid through tall grass & dirt paths, collect all 8 flowers. **First game on the JSON-state base engine** (see "Game State Architecture" above). | PNG ✓ (sprite sheet) | vanilla (engine) |

"legacy" = predates the Kaplay template. New platformers should use the template at `shared/platformer-template/`, not copy these.

---

## Opening the Browser

The site is served via `live-server` at **http://127.0.0.1:3000**. It may be serving a different worktree than the one you opened: check with `lsof -i :3000` and `lsof -p <pid> | grep cwd`, and edit the folder it actually serves. If it's not running:
```
npx live-server --port=3000 --open=/
```

If a kid asks to open the game or see it (e.g. "תפתח את המשחק", "אני רוצה לשחק"), use the `Claude in Chrome` MCP browser tool to navigate to `http://127.0.0.1:3000` and take a screenshot so they can see it immediately.

When verifying a game yourself, prefer the preview server (`.claude/launch.json`, name `kids-games`) — a hidden Chrome tab never fires `requestAnimationFrame`, so canvas games look blank there even when they work.

---

## Important

- When a kid says "that game" or "המשחק הזה", infer from recent context which game they mean.
- Default to extending the shared site — never create a separate standalone project.
- The goal: kids ask, games improve. Keep the magic invisible.
