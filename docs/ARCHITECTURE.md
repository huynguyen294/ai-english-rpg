# System Architecture for AI English RPG

This document describes the current implementation architecture (synced with the `ai-english-rpg` Skill v2 and `schemaVersion: 2`), responsibility boundaries across components, state storage across two operating environments, and the future infrastructure expansion plan designed to realize the product vision in `docs/PHILOSOPHY.md` and the game design in `docs/GAME_DESIGN.md`.

## 1. Current Stage Architecture: Two-Repo Model + `schemaVersion: 2` JSON Across Two Environments

At the current stage, the system prioritizes rapid real-world usage and minimal infrastructure, with no dedicated backend, MCP server, or database deployed yet. All pedagogical rules and game logic live inside the Skill bundle in the main repository (`ai-english-rpg`), the visual interface runs separately in a private repository (`english-game-ui`) deployed on Cloudflare Workers, and learner data is persisted separately as **3 JSON records (`schemaVersion: 2`)** in one of two operating modes:

```mermaid
flowchart LR
    Learner["Learner"] <--> Chat["AI Chat Interface (Loaded with ai-english-rpg Skill v2)"]
    Chat <-->|"Mode A: Local Disk (IDE / CLI)"| LocalSave["Personal Learning Space: save/ (3 JSON files)"]
    Chat <-->|"Mode B: Gemini Web (Notebook-Only Gate)"| Notebook["Gemini Notebook (3 fixed JSON sources)"]
    LocalHost["Local Disk Wrapper (index.html + 127.0.0.1 static server)"] -.->|"fetch ./save/*.json"| LocalSave
    LocalHost -.->|"postMessage SYNC_DATA"| Viewer["UI App - english-game-ui Repo (Cloudflare Workers)"]
    PublicGuides["Public Multi-Language Content (catalog.json + guides/)"] -.->|"public read source (ready for integration)"| Viewer
    CanvasHost["Self-Contained Canvas HTML (INLINE_DATA)"] -.->|"postMessage SYNC_DATA"| Viewer
    Notebook -.->|"AI outputs on UI open"| CanvasHost
```

- **Main Repo (`ai-english-rpg`):** The central repository containing the layered Skill bundle `skills/ai-english-rpg/` (standardized in English with dynamic `<userLanguage>` localization matching the learner's chat language), the public multi-language player content layer (`catalog.json` v1 and `guides/{en,vi}/`) decoupled from the Skill for `english-game-ui` (`overview`, Map descriptions, and NPC profiles), architectural documentation, and the single-file host wrapper template `host/index.html`.
- **Private UI Repo (`english-game-ui` — Private, Cloudflare Workers):** Holds the independent, read-only, stateless React + Vite + TypeScript viewer deployed in production at `https://english-game-ui.huynguyen2942000.workers.dev/`. The app receives `profile.json` (supporting optional `settings.language`) and `progress.json` via `postMessage` (`SYNC_DATA`), dynamically computes mastered tiers, fine-grained GSE-style scores, and cooldown status, and renders `Maps`, `Profile`, and `Guide`. The public multi-language source `catalog.json` and `guides/<locale>/` is ready in `ai-english-rpg` for UI integration.
- **Personal Learning Space (Two Storage Modes):**
  - **Mode A — Local Disk (IDE / CLI):** The learner's workspace contains a `./save/` folder with exactly 3 files: `profile.json`, `progress.json`, and `map-notes.json`. Learners may use Git or GitHub externally for personal backup if desired; the Skill itself neither depends on nor runs Git commands. When initializing a workspace (`setup-repo`) or launching the visual UI (`ui-launcher`), the Skill places a single-file `index.html` wrapper (`INLINE_DATA = null`) alongside `./save/` and serves it over a local static server (`127.0.0.1` or `localhost`) to pass JSON data to `english-game-ui`.
  - **Mode B — Gemini Web (`Notebook-Only Gate`):** On Gemini Web, the Skill operates strictly inside a **Notebook**; if invoked outside a Notebook, it stops immediately and asks the learner to open one first. Data is stored as 3 independent sources with fixed names (`profile.json`, `progress.json`, `map-notes.json`, with exactly one copy per name). When direct write tools exist, the AI writes directly; otherwise, it outputs complete valid JSON blocks labeled by filename for the learner to update and confirm. When opening the visual UI, the AI reads `profile.json` and `progress.json` from the Notebook (using `null` for missing files so the app opens cleanly at `Pre-A1`) and outputs one self-contained HTML block pre-populated with `APP_URL` and `INLINE_DATA` for Gemini Web Preview / Canvas.

## 2. Component Responsibilities and Boundaries

| Component | Owned Responsibilities | Strict Boundaries |
| :--- | :--- | :--- |
| **Main Repo: Skill Bundle `skills/ai-english-rpg/`** | Standardized 100% in English with a dynamic `<userLanguage>` runtime contract; acts as Coordinator (`[SYSTEM]`), Tutor, Examiner, and NPC (`[<NPC Name>]`): initializes default Level 0 (`Pre-A1`, including optional `settings.language`), runs optional placement tests (`start-run`), leads `Practice Mode` across 5 methods, runs 2-step `Audit-First` `Test Mode` evaluations across 4 gated methods, enforces 24h per-Method cooldowns, operates `Maps`, and installs or outputs the UI wrapper via `ui-launcher.md`. | Never hardcodes personal data into Skill files; never writes `progress.json` in `Practice Mode`; never auto-migrates non-`2` `schemaVersion` files; never runs Git commands; never mixes project engineering rules into study sessions; loads references lazily on demand. |
| **Main Repo: Public Multi-Language Content (`catalog.json` + `guides/<locale>/`)** | Stores the `catalogVersion: 1` manifest and player-facing Markdown guides (`overview.md`, concise Map descriptions, and localized NPC profiles with `en` as default fallback) for `english-game-ui` to read directly. | Uses relative repository paths only (no external URLs), pure Markdown only (no raw HTML), contains no AI-only rules or hidden backstage spoilers, and never replaces Map definitions inside `skills/`. |
| **Personal Storage: 3 JSON Records (`schemaVersion: 2`)** | Persists durable learner state cleanly separated by write permissions (`profile.json`, `progress.json`, `map-notes.json`). | Never stores chat transcripts or long written submissions; never stores UI-derived metrics such as GSE scores, badge tiers, or `characterShowcase` display settings. |
| **Private UI Repo (`english-game-ui` — Cloudflare Workers)** | Receives `profile.json` and `progress.json` via `postMessage` (`SYNC_DATA`), dynamically computes mastered tiers per Primitive, GSE-style scores, and cooldown status from `tierLevels` and `methods`, renders `Maps`, `Profile`, and `Guide`, and generates copyable chat prompts. | Never replaces the AI chat interface; never acts as primary state storage; stays read-only and compatible with `schemaVersion: 2`. |
| **Thin Single-File Wrapper (`host/index.html` / Canvas HTML)** | Minimal static shell containing one full-viewport `<iframe>` (`APP_URL`, `?app=...` dev override, `INLINE_DATA`), fetching `./save/profile.json` and `./save/progress.json` on Local Disk or forwarding embedded `INLINE_DATA` on Gemini Web Canvas to `english-game-ui`. | Contains zero grading logic, CEFR rubrics, or game rules. |

### Progressive Disclosure & Lazy-Loaded Skill Structure

The Skill bundle under `skills/ai-english-rpg/` is organized so the AI reads only the files required for the active step:

```text
skills/ai-english-rpg/
├── SKILL.md                              # Master Skill Router: roles, <userLanguage> contract, priorities, routing, mode switching, summaries
└── references/
    ├── storage-protocol.md               # schemaVersion: 2 3-file JSON contract & Notebook-Only Gate (Lazy Load)
    ├── ui-launcher.md                    # Visual UI launcher for Local Disk & Gemini Web Canvas + self-contained HTML template (Lazy Load)
    ├── core/
    │   ├── cefr-framework.md             # Source of Truth: 6 Skill Primitives, 3 Evidence Tiers, Level-Lock, A1 -> C1
    │   ├── setup-repo.md                 # Clean default Level 0 (Pre-A1) initialization + Local Disk index.html host (Lazy Load)
    │   ├── start-run.md                  # Optional placement test (4 branches, no +1 cap, no cooldown)
    │   └── test-mode.md                  # Test Mode standards, MQM/EFC%/FA Task Gate rubrics, Audit-First & Section 3.4 per Method
    ├── methods/
    │   ├── 1-story-methods.md            # Story Group: Shared Story Engine + storytelling (Practice-only), translation, pronunciation
    │   └── 2-npc-conversation.md         # NPC Conversation Group: text-chat & voice-chat (Practice Mode + 1-on-1 tutor)
    └── maps/
        ├── _rules.md                     # Shared Map operating rules & anti-repeat npcMemory
        ├── _template.md                  # Standard template for creating new Maps
        └── starter-village.md            # Map 1: Pine Village (6 locations, 6 story themes, 7 NPCs, 5 event groups)
```

- **Lazy loading `storage-protocol.md`:** Once valid `schemaVersion: 2` JSON exists and the learner enters **`Practice Mode`**, the AI reads `progress.json` and `map-notes.json` directly without loading `references/storage-protocol.md`. It loads `storage-protocol.md` only when initializing profiles (`setup-repo`), saving `Test Mode` or `start-run` results, handling invalid JSON or non-`2` `schemaVersion`, or verifying Gemini Web Notebook rules.
- **Lazy loading `ui-launcher.md`:** This file is never loaded during ordinary text or voice sessions; it is loaded only when the learner explicitly requests the visual UI (or when `setup-repo.md` creates `./index.html` on Local Disk). Its embedded HTML template stays synchronized 1:1 with `host/index.html` so the Skill works standalone without cloning the full repo.
- **Storage layer isolation:** All read/write mechanics are isolated inside `references/storage-protocol.md`. Migrating to an `MCP` backend later only requires swapping that file without touching `SKILL.md`, `core/`, `methods/`, or `maps/`.

## 3. Session Lifecycle & Strict Write Permissions

The system strictly separates temporary session dialogue from long-term accumulated state:

```text
Progress Lifecycle across 3 JSON Records (Persistent across runs)  >  Session Run Lifecycle in Chat (Ephemeral per session)
```

- **No conversation logs:** All dialogue turns, narrated stories, translation drafts, and detailed turn-by-turn corrections live strictly inside the current chat session like a self-contained game run.

### Strict Write Permissions for the 3 JSON Records (`schemaVersion: 2`)

| Logical Record | Read Allowed | Write Allowed | Mandatory Constraints |
| :--- | :--- | :--- | :--- |
| `save/profile.json`<br>*(Notebook: `profile.json`)* | All modes | `setup-repo`, `start-run`, `settings` updates | Never alter `settings` without learner request and confirmation, except initializing `settings.language` to the active chat's ISO 639-1 code upon fresh file creation. |
| `save/progress.json`<br>*(Notebook: `progress.json`)* | All modes | `setup-repo`, `start-run`, **`Test Mode`** | **`Practice Mode` MUST NEVER WRITE.** Never store GSE scores or badge tiers. Keep at most 20 `testHistory` entries per Method. |
| `save/map-notes.json`<br>*(Notebook: `map-notes.json`)* | `Practice Mode`, `start-run` | `setup-repo`, **`Practice Mode`** | Overwrite concise capped summaries only (`npcMemory <= 3` under `byMap[mapId]`); **never store dialogue logs**. Recreate cleanly if missing. |

### Safety Rules & Sync Cadence

- **No auto-migration:** If a file has invalid JSON syntax or `schemaVersion` other than `2`, the AI stops and asks the learner to clean up and reinitialize cleanly on v2.
- **Sync cadence by Mode:**
  - At the start of **`Practice Mode`**, the AI reads `progress.json` (current CEFR tiers at the active Method gate and recent `testHistory` to weave past gaps in naturally) and `map-notes.json` (to avoid repeating themes or motifs). After finishing a Practice run, it updates only `map-notes.json` and never touches `progress.json`.
  - In **`Test Mode`**, the AI reads `profile.json` and `progress.json` to check per-Method `testCooldownUntil` and lock `examLevel`. After completing the 2-step `Audit-First` evaluation, it writes only `progress.json` (upgrading `PASS` Primitives by at most `+1`, resetting `testCooldownUntil` when any Primitive scores `FAIL`, and appending a concise entry to `testHistory[]`).
- **Write format:** Always read the latest file before modifying, update `updatedAt` in ISO 8601 UTC format, and output 2-space indented JSON.

## 4. Operational Discipline

- **Separate learning sessions from engineering sessions:** Any changes to game design, Skill files, or `schemaVersion` happen strictly in engineering sessions governed by `AGENTS.md` and `README.md`, never mid-session while tutoring or roleplaying.
- **Current environment coverage:** Runs directly on both **Local Disk** (IDE or CLI agents with file access) and **Gemini Web** (via `Notebook-Only Gate`). When cross-device mobile sync or server-enforced Schema Validation and 24h cooldowns become necessary, the system activates the Architecture Bank plan in Section 5.

## 5. Future Infrastructure Expansion (Architecture Bank)

When multi-device online progress syncing or server-side enforcement of Schema Validation and `testCooldownUntil` is needed independently of the AI, the system expands into a **Core Backend + MCP + Database Adapter** architecture:

```mermaid
flowchart LR
    Learner["Learner"] <--> Chat["AI Chat Interface (Plugin & Skill Loaded)"]
    Chat <--> MCP["MCP Layer (stdio / HTTPS)"]
    MCP <--> Core["Core Backend (Definitions & Notebook Store)"]
    Core <--> Adapter["Database Adapter"]
    Adapter <--> DB[("SQLite / PostgreSQL")]
    UI["React Viewer (Web / Embedded)"] -.-> REST["REST Layer (Read-Only)"]
    REST -.-> Core
```

### Component Boundaries When Scaling Out

- **External Protocol Layers (`MCP Layer` & `REST Layer`):** Thin protocol adapters wrapping `Core Backend` (`MCP` for AI reads and writes, `REST` for read-only visual UI reads), containing no independent business logic.
- **Core Backend (Definitions & Learner Notebook Store):** Validates input schemas across all 3 data groups (`profile`, `progress` with `skillPrimitives`/`tierLevels`/`methods`, and `map-notes`), enforces Mode-based write permissions, and computes server-enforced `testCooldownUntil` per Method when saving failed attempts, without replacing the AI as language evaluator.
- **Database Adapter (Repository Interface):** Neutral data access interface hiding SQL dialect differences between SQLite and PostgreSQL.

### Three-Stage Expansion Roadmap

1. **Expansion Stage 1 (Local Backend + SQLite):** Run `Core Backend` on Node.js with a `SQLite Adapter` and local `stdio` `MCP` server packaged inside a plugin.
2. **Expansion Stage 2 (VPS Deployment):** Host `Core Backend` and SQLite on a personal VPS, exposing authenticated Remote MCP over HTTPS (`Streamable HTTP`) from the same Node.js process for multi-device and web AI access.
3. **Expansion Stage 3 (Managed Cloud Database):** Keep `Core Backend`, `MCP`, and the `Skill` unchanged; swap only the `Database Adapter` to managed cloud PostgreSQL (such as Neon) to decouple data from VPS local disk.

### Upgrade Bridge from JSON to Architecture Bank

- **Data migration:** Run an automated migration script reading the 3 `schemaVersion: 2` JSON files directly into SQLite or PostgreSQL with integrity verification.
- **Skill transition:** Update only `references/storage-protocol.md` from JSON / Notebook operations to `MCP` tool calls; `SKILL.md` and all files under `core/`, `methods/`, and `maps/` remain unchanged.
