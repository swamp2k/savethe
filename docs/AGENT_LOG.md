# Agent Log

## 2026-11-30
- **Agent used:** Antigravity (Gemini 4 Hydrogen)
- **Summary of changes:**
  - Consolidated `CLAUDE.md` and `AGENTS.md` into `AGENTS.md` as the single source of truth, fact-checked against `package.json`, `wrangler.jsonc`, `vitest.config.ts`, `tsconfig.json`, `tsconfig.worker.json`, `docs/DEPLOYMENT.md`, and `src/`.
  - Dropped the stale "do not pull Phase 2 mechanics forward" restriction (Phase 2 mechanics are already implemented in `src/server/engine/` and `src/shared/`), updated `npm run` command details (notably `deploy`, `typecheck`, `test:watch`, `preview`), documented `ROOM_REGISTRY` alongside `GAME_ROOM` and the `src/client/minigames/registry.ts` counterpart, and updated `PLAN.md` status note.
  - Replaced `CLAUDE.md` with `@AGENTS.md` pointer.
  - Created `docs/AGENT_LOG.md`.
- **Current project state:**
  - Branch `chore/unify-agent-docs` branched from `main` (`44885c6`, "Add gamble curses and harden minigame deadlines").
  - M0–M5 and Phase 2 mechanics (plushie rarities/abilities, cruelty events including `the_sacrifice`, gamble curses, `last_chance`, `runSaveTokens`, shuffle-bag selection across 13 selectable minigames + `debug` scaffold) are implemented in the codebase.
- **Gotchas / Decisions:**
  - `wrangler.jsonc` omits `assets.directory`; builds emit `./dist/savethe/wrangler.json`, so deployments must use `npm run deploy` (or `wrangler deploy -c ./dist/savethe/wrangler.json`), never bare `wrangler deploy`.
  - `PLAN.md` still contains stale milestone status text in its intro (e.g., mentioning only Reaction Test and Typing Challenge); left `PLAN.md` untouched as out of scope.
- **Next steps:**
  - Review and merge `chore/unify-agent-docs` into `main` when ready.
