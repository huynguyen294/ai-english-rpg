# AI English RPG

AI-powered English communication learning RPG aligned with **CEFR (`Pre-A1` to `C1`)** across virtual worlds (`Maps`). Combines unpressured **Practice Mode** (storytelling, translation, pronunciation, and NPC text or voice roleplay) with structured **Test Mode** progression, multi-language player guides (`en` and `vi`), and Local Disk or Gemini Web Notebook save storage.

## Project

`ai-english-rpg` is an AI-assisted English communication learning RPG project.

- Project instruction source of truth: `README.md`
- Current repository stage: Skill v2 implemented and standardized in English (`skills/ai-english-rpg/` contains 12 Markdown files covering the core CEFR framework, dynamic `<userLanguage>` runtime localization, `schemaVersion: 2` storage protocol with optional `settings.language`, Lazy-Loaded UI launcher, 5 Practice methods across 2 method files, Map 1 `starter-village`, and `Test Mode` specs with detailed exam specs for `translation`; exam-specific specs for `text-chat`, `voice-chat`, and `pronunciation` remain placeholders in `references/core/test-mode.md`). Public multi-language player-facing content is implemented at `catalog.json` (`catalogVersion: 1`) and `guides/{en,vi}/` (`overview.md` plus 7 `starter-village` NPC profiles per locale, 16 Markdown files total), ready for `english-game-ui` to consume. The thin single-file UI host wrapper lives at `host/index.html` and targets the production React UI App deployed at `https://english-game-ui.huynguyen2942000.workers.dev/` (maintained separately in the private `english-game-ui` repository); no backend runtime code exists yet.

## Read first

Before analyzing or changing anything in this repository, read the existing files in this order:

1. `AGENTS.md` for workspace rules, scope discipline, and role responsibilities.
2. `README.md` for current repository state, active invariants, ownership boundaries, and validation steps.
3. `docs/PHILOSOPHY.md`, `docs/ARCHITECTURE.md`, and `docs/GAME_DESIGN.md` for product intent, system architecture, and core game design.
4. `skills/ai-english-rpg/SKILL.md` (and only the relevant files under `skills/ai-english-rpg/references/`) when inspecting or changing the live Skill.

If product intent, documentation, and the Skill implementation disagree, call out the conflict and resolve it deliberately. Do not silently preserve or introduce contradictory behavior.

## Critical invariants

- `AGENTS.md` and `README.md` govern repository engineering only and must never contain English Tutor or Game Master roleplay prompts.
- `README.md` records only files, components, invariants, and workflows that currently exist in the repository; do not pre-register planned files or unimplemented architectural constraints here before they are finalized.
- `skills/ai-english-rpg/` is the sole source of truth for the live Skill. Its `references/storage-protocol.md` isolates the `schemaVersion: 2` 3-file JSON contract (`profile.json`, `progress.json`, `map-notes.json`), strict write permissions (`Practice Mode` must never write `progress.json`), and both storage modes (Local Disk `save/` and Gemini Web `Notebook-Only Gate`).
- `host/index.html` and the HTML wrapper template embedded in `skills/ai-english-rpg/references/ui-launcher.md` must stay synchronized 1:1 (`APP_URL`, `INLINE_DATA`, and the `postMessage` sync bridge).
- `catalog.json` (`catalogVersion: 1`) and `guides/<locale>/` hold player-facing multi-language UI content only (relative repository paths only, pure Markdown without raw HTML, and no AI-only prompt spoilers or guardrails) and remain strictly decoupled from `skills/ai-english-rpg/`.
- `.gitignore` ignores local save/launcher test artifacts (`host/save/`, `/save/`, `/index.html`), `works/` (owner's draft area), OS/editor artifacts, and `.env` files; treat content under `works/` as draft material and not finalized requirements unless the user says so.

## Change guidelines

- Do not perform file or code modifications outside the explicitly requested task scope.
- Ask the user before updating `README.md` or files under `docs/` when architectural, behavioral, or ownership boundaries change.
- Update `README.md` incrementally as new Maps, `Test Mode` specs, or UI/runtime components are actually created in the repository.

## Ownership map

- `.gitignore`: Repository ignore rules (ignores `host/save/`, `/save/`, `/index.html`, `works/`, OS/editor artifacts, and `.env` files).
- `AGENTS.md`: Workspace agent rules, role responsibilities, and entry pointer to `README.md`.
- `README.md`: Canonical project instructions reflecting the live state of the repository.
- `catalog.json`: Multi-language public content catalog (`catalogVersion: 1`) declaring supported locales (`en`, `vi`), `defaultLocale` (`en`), relative path templates (`overview`, `npc`), and `starter-village` metadata (localized descriptions, `availableMethods`, locations, and NPC list).
- `guides/`: Player-facing multi-language Markdown guides (`en` default fallback, `vi` translation):
  - `guides/<locale>/overview.md`: Concise player guide for the UI `Guide` tab.
  - `guides/<locale>/maps/starter-village/npcs/*.md`: 7 Pine Village NPC profiles (`henry`, `ben`, `mia`, `max`, `lily`, `leo`, `martha`) for Map/NPC info drawers.
- `host/`:
  - `host/index.html`: Thin single-file UI host wrapper containing one full-viewport `<iframe>`, production `APP_URL` (`https://english-game-ui.huynguyen2942000.workers.dev/`), `?app=...` local dev override, and `INLINE_DATA` / `./save/*.json` `postMessage` sync.
  - `host/save/`: Local test save files (gitignored).
- `docs/`: Finalized project documentation synced with Skill v2.
  - `docs/PHILOSOPHY.md`: Product philosophy, goals, and guiding principles.
  - `docs/ARCHITECTURE.md`: Current two-repo & two-mode JSON architecture, progressive-disclosure Skill layout, write permissions, and future Architecture Bank (Backend + MCP + Database Adapter).
  - `docs/GAME_DESIGN.md`: Lean GDD v2.0 covering `Maps → Methods → 6 Skill Primitives × 3 Evidence Tiers (CEFR)`, `Practice Mode` vs. `Test Mode`, `schemaVersion: 2` data model, UI-derived progression boundaries, and Idea Bank scope.
- `skills/`: Live Skill source.
  - `skills/ai-english-rpg/`: Canonical Skill v2 bundle (12 Markdown files, standardized in English with dynamic `<userLanguage>` runtime localization):
    - `SKILL.md`: Master Skill Router (role boundaries, `<userLanguage>` contract, priority order, entry routing, mode switching, post-session summary).
    - `references/storage-protocol.md`: `schemaVersion: 2` 3-file JSON contract (including optional `settings.language`) and Local Disk / Gemini Web Notebook rules.
    - `references/ui-launcher.md`: Lazy-Loaded UI launch instructions for Local Disk (`./index.html` + static server) and Gemini Web Canvas (`INLINE_DATA`), containing the 1:1 HTML template matching `host/index.html`.
    - `references/core/`: `cefr-framework.md`, `setup-repo.md`, `start-run.md`, `test-mode.md`.
    - `references/methods/`: `1-story-methods.md` (`storytelling`, `translation`, `pronunciation`) and `2-npc-conversation.md` (`text-chat`, `voice-chat`).
    - `references/maps/`: `_rules.md`, `_template.md`, `starter-village.md` (Pine Village).
- `works/`: Owner's working area for ideas, optimization notes, and drafts; not a source of truth and not binding on implementation until promoted into `docs/` or `skills/`.
  - `works/ideas/`: Draft notes and Idea Bank (`works/ideas/bank/`).
  - `works/optimize/`: Optimization working notes.
  - `works/archived/`: Ideas and plans that have been achieved.

## Validation

No automated build or test suite exists in this repository yet. Verify updates by:
1. Reading the modified Markdown files directly, confirming all referenced paths exist on disk, and checking consistency across `SKILL.md`, `references/`, and `docs/`.
2. Checking the inline `<script>` syntax of `host/index.html` (e.g. `node --check`), confirming `APP_URL` / `INLINE_DATA` configuration, and verifying 1:1 parity with the HTML template in `skills/ai-english-rpg/references/ui-launcher.md`.
3. Validating `catalog.json` syntax (`catalogVersion: 1`), confirming all referenced files under `guides/` exist and are non-empty Markdown files free of raw HTML tags, and checking ID parity (`mapId`, `availableMethods`, `locations`, `npcs`) against `skills/ai-english-rpg/references/maps/starter-village.md`.
