# Save The... — project guide

Browser-based multiplayer party game (2–5 players): the group elects one player (the
MPC) to play a skill minigame that rescues a plushie from a cartoon doom machine;
the others actively support. Between rounds, players vote to **Bank** (lock in
unbanked plushies onto the trophy shelf) or **Risk** (push for another rescue at
escalating difficulty and hazards).

**Read [`PLAN.md`](./PLAN.md) for binding design decisions.** Its "Design decisions"
section is authoritative when gameplay intent questions arise. Note that `PLAN.md`'s
milestone status header predates the Phase 2 mechanics pass and newer minigames;
see [`README.md`](./README.md) and the codebase for current feature status.

## Stack & layout

- **Client SPA (`src/client/`):** React 19 + TypeScript + Vite 6 (`@cloudflare/vite-plugin`),
  with `@google/model-viewer` for 3D plushie `.glb` models in `public/models/`.
- **Cloudflare Worker (`src/server/index.ts`):** Static Assets (`ASSETS` binding with
  `not_found_handling: "single-page-application"` and `run_worker_first: ["/ws/*"]` in
  `wrangler.jsonc`) routing `/ws/<code>` WebSocket upgrades to `GAME_ROOM`.
- **Durable Objects (SQLite-backed via `new_sqlite_classes` in `wrangler.jsonc`):**
  - `GAME_ROOM` (`src/server/GameRoom.ts`): one instance per room code (`idFromName(code)`),
    SQLite tables (`meta`, `players`), hibernatable WebSockets (`acceptWebSocket`,
    socket attachments), and a single `alarm()` covering both engine deadlines and
    disconnected-player grace cleanup.
  - `ROOM_REGISTRY` (`src/server/RoomRegistry.ts`): singleton (`idFromName('singleton')`)
    enforcing the global `MAX_ROOMS` (300) room cap.
- **Shared protocol & types (`src/shared/`):** `protocol.ts` (`zod`-validated
  `ClientMessage` discriminated union + `ServerMessage`), `game.ts` (`GameView`, `Phase`,
  `Plushie`, cruelty/curse/last-chance types), `abilities.ts`, `constants.ts`, `room-code.ts`.
- **Pure engine & minigames (`src/server/engine/`, `src/server/minigames/`, `src/client/minigames/`):**
  deterministic state machine (`engine.ts`, `abilities.ts`, `cruelty.ts`, `plushies.ts`)
  and plugin minigames registered in `src/server/minigames/registry.ts` and
  `src/client/minigames/registry.ts`.
- **Tests (`test/`):** Vitest with `@cloudflare/vitest-pool-workers`. `vitest.config.ts`
  configures the test worker inline (`src/server/index.ts`, SQLite-backed `GAME_ROOM` and
  `ROOM_REGISTRY`, omitting the static-assets binding).

## Commands

```bash
npm run dev         # local dev (vite + @cloudflare/vite-plugin Worker/DO)
npm run test        # vitest run
npm run test:watch  # vitest (watch mode)
npm run typecheck   # tsc --noEmit -p tsconfig.json && tsc --noEmit -p tsconfig.worker.json
npm run lint        # eslint .
npm run build       # vite build (emits ./dist/savethe/wrangler.json)
npm run preview     # vite preview
npm run deploy      # npm run build && wrangler deploy -c ./dist/savethe/wrangler.json
```

All four of `typecheck`, `lint`, `test`, and `build` must pass before any commit.

> **Deploy note:** Do not run bare `wrangler deploy` against the root `wrangler.jsonc`.
> `wrangler.jsonc` omits `assets.directory` because `@cloudflare/vite-plugin` generates the
> resolved config at `./dist/savethe/wrangler.json` during `npm run build` (see
> [`docs/DEPLOYMENT.md`](./docs/DEPLOYMENT.md)).

## Architecture rules (non-negotiable)

1. **Server-authoritative.** Clients send actions (`minigame.action`, votes, etc.), never
   results ("my score is 100"). The server owns phases, timers, votes, and outcomes.
   Exception: reaction-style timing uses client-measured `elapsedMs` with server-side
   plausibility validation (see `PLAN.md` decision 3) — the server still issues the verdict.
2. **Pure engine.** `src/server/engine/` imports no Workers APIs, React, wall-clock
   (`Date.now`), or `Math.random`. `reduce(state, action, ctx)` receives `{ now, random }`
   and returns new state. Everything is deterministically testable.
3. **Minigames are plugins.** The engine and `GameRoom` contain zero minigame-specific
   branches (`if (game === "typing")` is a bug). Server and client registries
   (`src/server/minigames/registry.ts` and `src/client/minigames/registry.ts`) map IDs to
   implementations of `Minigame` (`src/server/minigames/contract.ts`) and `MinigameUIComponent`.
   Adding a minigame touches only: its server plugin module, the server registry, its client
   UI component, the client registry, and its tests.
4. **Per-player projections.** Minigames expose `getStateForPlayer(state, viewerId)` and the
   engine exposes `projectFor(state, viewerId, now)` — different players may legitimately see
   different state. Never broadcast raw internal `GameState` or raw minigame state.
5. **Alarms, not timers.** `GameRoom` hibernates; `setTimeout` state dies. Every deadline
   is persisted state plus a Durable Object `alarm()`.
6. **Identity from the connection.** Player identity (`playerId`) derives from the session
   attached to the WebSocket (`serializeAttachment`), never from message payloads.
7. **Validate at the boundary.** Every inbound message is `zod`-validated
   (`decodeClientMessage` in `src/shared/protocol.ts`, plus `game.actionSchema` in
   `GameRoom`) and phase-checked before touching state. Malformed input must never corrupt
   a room.

## Testing philosophy

Tests are part of feature development, not an afterthought. Priorities:
- Engine phase transitions, voting rules, and Phase 2 mechanics (abilities, cruelty events,
  curses, run save, last chance)
- Minigame thresholds and invalid/duplicate/out-of-phase actions
- Durable Object integration (persistence, reconnect, room isolation, alarm firing, room cap)
- Protocol fuzzing (malformed JSON, unknown types, spoofing attempts)
- Full-flow smoke tests (success path, failure path, reconnect path)

Deterministic timing: engine and minigame tests inject `now`/`random` — never sleep,
never rely on real clocks.

## Conventions

- Shared protocol types live in `src/shared/protocol.ts` and `src/shared/game.ts`, imported
  by both client and server; `ClientMessage` is a `zod` discriminated union validated at the
  boundary.
- Design intent lives in the game bible (external doc) as distilled into `PLAN.md`.
  When gameplay questions arise, `PLAN.md`'s "Design decisions" section wins.
- Tone: cartoon peril, absurd drama. Cute things in ridiculous danger. No horror, no gore.

## Agent development and validation workflow

### Test strategy

Optimize for fast iteration during implementation.

While actively modifying code:
- Run only targeted tests directly relevant to the files or features being changed
  (e.g., `npx vitest run test/engine.test.ts`).
- Prefer individual test files, test suites, or focused test filters over the full suite.
- Do not repeatedly run the full test suite, lint, typecheck, and production build after
  every code change.
- When a targeted test fails, fix the issue and rerun only that test or the smallest relevant
  test set.

### Final validation

Once implementation is complete, run the full validation suite:

1. `npm run typecheck`
2. `npm run lint`
3. `npm run test`
4. `npm run build`

Run each command once initially. If one fails:
- Investigate and fix the failure.
- Rerun the failed command first.
- Only rerun other validation commands if the fix could reasonably affect them.
- Ensure all four validation commands pass against the final code state before finishing.

### Manual testing

Do not attempt elaborate manual multi-player or multi-browser smoke tests unless the task
specifically requires agent-driven browser testing.

For features that require several real players, subjective gameplay evaluation, physical input
timing, or human UX judgement:
- Implement the feature.
- Verify it technically with targeted automated tests.
- Clearly describe what requires human playtesting in the final report.

### General principle

- During implementation: `edit → targeted test → edit → targeted test`
- At completion: `typecheck → lint → full test suite → build`
