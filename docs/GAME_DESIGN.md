# Game Design Document (GAME_DESIGN.md)

- **Status:** Canonical System Framework (Lean GDD v2.0, synced with `ai-english-rpg` Skill v2)
- **Scope:** Gamified English communication learning system aligned with **CEFR (`Pre-A1` Level 0 to `C1`)** across virtual worlds (`Maps`), starting with Map 1: **`starter-village` (Pine Village)**.
- **Core Principle:** Virtual worlds and visual progression provide long-term motivation, while the learning engine (`Maps -> Events by Method -> 6 Skill Primitives x 3 CEFR Verification Tiers`) preserves real substance by strictly separating **unpressured practice (`Practice Mode`)** from **level-up assessment (`Test Mode`)**.

---

## 1. Vision, Genre & Core Aesthetics

### 1.1. Game Genre

- **Core Genre:**
  - **CEFR-Aligned Skill Progression:** Builds real communicative competence across **6 `Skill Primitives`** and **3 Verification Tiers (`tierLevels`)** along the `Pre-A1 -> A1 -> A2 -> B1 -> B2 -> C1` ladder.
  - **Run-Based Roguelite Structure:** Each chat session is a self-contained run adapted to the learner's available time, with no rigid daily streaks or mandatory minute quotas.
- **Sub-Genres:**
  - **Text-RPG / Situational Roleplay:** Learners interact directly with NPCs who have distinct personalities, background relationships, and everyday village contexts within each `Map`.
  - **Collection (UI Presentation Layer):** Verified CEFR milestones are visualized as tiered badges and character display items in the visual interface.

### 1.2. Core Aesthetics

- **Top Priority — Authentic Achievement & Mastery:** Every milestone a player earns must reflect genuine English capability in real contexts. Strictly avoid *Vanity Metrics* such as counting chat turns, word volume, or minutes spent.

### 1.3. Character Fantasy

- At the visual UI layer, provide **one central character profile space (`Full Profile`)** showcasing earned CEFR badges and level-unlocked accessories. Specific mascot themes and visual motifs are selected from the Idea Bank during UI design.

---

## 2. Core Mechanics & Learning–Play Architecture

### 2.1. Session Unit & Entry Flow

- **Convention:** `1 run = 1 session`.
- **Logical navigation flow:** `Select Map` -> `Select Event by Method` -> enter **`Practice Mode`** directly by default (without extra mode or length prompts), or enter **`Test Mode`** when explicitly requested. Learners can also jump straight in via a combined `Map + Event` prompt.
- Inside the AI chat, navigation runs through `[SYSTEM]` accompanied by a **1-line `State Banner`** whenever starting or switching Mode, Map, or Method.

### 2.2. Three-Layer Operating Axis: `Maps -> Methods -> 6 Skill Primitives`

```text
MAPS (Virtual Worlds) --> EVENTS by METHOD (5 Branches) --> 6 SKILL PRIMITIVES x 3 Verification Tiers (CEFR)
```

1. **`Maps` Layer (Virtual Worlds):**
   - Each `Map` defines a grounded everyday setting where **at least 90% of vocabulary belongs to practical real-life communication**, organized under shared operating rules (`_rules.md`): `World Anchors` (everyday locations, scenic landmarks, canon timeline), `story-themes` (open scenario categories), `npc-dynamics` (subtle background relationships), `guest-archetypes` (recurring or one-off visitors), `NPC Anchors`, and optional `Local Rules`.
   - All `Maps`, `Methods`, and events are **unlocked in parallel from the start**, with no linear progression walls.
   - Map 1 **`starter-village` (Pine Village)** is complete with 6 locations, 6 `story-themes`, 3 `npc-dynamics` pairs, 7 fixed NPCs (Henry, Ben, Mia, Max, Lily, Leo, Martha), and support for all 5 learning methods.

2. **`Methods` Layer (5 Branches Across 2 Pedagogical Groups):**

   | Pedagogical Group | `methodId` | Channel & Mode Support | Cognitive Load & Role |
   | :--- | :--- | :--- | :--- |
   | **Story Group**<br>*(`[SYSTEM]` third-person narration)* | **`storytelling`** *(EN Storytelling)* | English text · **`Practice-only`** | CEFR-calibrated comprehensible reading input; never graded and does not offer `Test Mode`. |
   | | **`translation`** *(`<userLanguage> -> EN`)* | Text · `Practice + Test` | **Tier 1 (Cued / Mediation):** Pulls CEFR vocabulary and structures from passive recognition into active English production without literal L1 phrasing. |
   | | **`pronunciation`** *(Audio Reading)* | **Audio required** · `Practice + Test` | **Tier 1 (Controlled):** Trains clarity, word stress, and clause chunking on scripted story passages. |
   | **NPC Conversation Group**<br>*(`[<NPC Name>]` 100% EN roleplay)* | **`text-chat`** *(NPC Text Chat)* | English text · `Practice + Test` | **Tier 2 (Spontaneous Text):** Independently forms ideas and retrieves CEFR language in unscripted written dialogue. |
   | | **`voice-chat`** *(NPC Voice Chat)* | **Audio required** · `Practice + Test` | **Tier 3 (Real-time Voice):** Listens and responds naturally in live speech without reading text. |

3. **`6 Skill Primitives` & `3 Verification Tiers` (`tierLevels`):**
   - All learner progression maps to **6 atomic `Skill Primitives`**, storing CEFR levels (`"Pre-A1" | "A1" | "A2" | "B1" | "B2" | "C1"`) per active Gate (`methodId`). Gates advance **independently per `Method`** so progress in one channel never blocks another:

   | # | `primitiveId` | Gates (`tierLevels`) | Core Competency Dimension |
   | :-: | :--- | :--- | :--- |
   | 1 | `lexical-resource` | `translation`, `text-chat`, `voice-chat` | Vocabulary breadth, phrasal verbs, collocations, and natural expression free of literal L1 interference. |
   | 2 | `grammatical-control` | `translation`, `text-chat`, `voice-chat` | Syntactic range, tense control, and error-free clause accuracy. |
   | 3 | `discourse-coherence` | `translation`, `text-chat`, `voice-chat` | Logical flow, paragraph or turn development, and natural discourse markers. |
   | 4 | `interactive-pragmatics` | `text-chat`, `voice-chat` | Achieving communicative goals with NPCs, sustaining interaction proactively, and maintaining appropriate `Register`. |
   | 5 | `pronunciation-prosody` | `pronunciation`, `voice-chat` | Immediate intelligibility, preserved final consonants, key word stress, and clean phrase `chunking`. |
   | 6 | `fluency-listening` | `pronunciation`, `voice-chat` | Natural pacing, clause-boundary pauses, and smooth `self-repair`; `voice-chat` also evaluates live listening comprehension. |

### 2.3. Zero-Pressure Practice Separation

- **In `Practice Mode`:**
  - Serves as a comfortable training space alongside an AI tutor or NPC. **No grading, no anti-farming gates, and strictly zero writes to `progress.json`.**
  - May only overwrite concise anti-repeat summaries per Map inside `map-notes.json`.
  - Supports flexible learner requests to change CEFR difficulty level or session length right inside the conversation.
- **In `Test Mode`:**
  - Serves as the **sole progression gate during ongoing play** (aside from the optional placement test `start-run`), administered at the **`Method` level** inside a `Map` context across the 4 gated Methods (`Practice-only` branches such as `storytelling` do not have `Test Mode`).
  - Runs independently with **zero hints and zero mid-test corrections**, on brand-new scenarios that never repeat recently practiced vocabulary or plots.
  - Grades each `Primitive` independently; every `PASS` Primitive upgrades by at most **`+1` CEFR tier** (no level-skipping).

---

## 3. Micro Loop & Pedagogical Techniques

Each Method group uses an interaction loop tailored to its skill nature while sharing three foundational rules:

- **Locked CEFR Calibration (`Level-Lock` + `Natural Pacing`):** Lock a single `targetLevel` (defaulting to `lowest tier in the Method's Primitive group + 1`, capped at `C1`). Generated content matches that tier cleanly without overshooting or undershooting, weaving in 1 to 2 natural highlights per paragraph or turn.
- **Selective Map Usage:** Each story or dialogue locks 1 main plot thread and activates at most 1 to 2 personality traits or 1 background dynamic naturally, with zero lasting consequences that break Canon.
- **Method-Specific Practice Loops:**
  - **`storytelling`:** `[SYSTEM]` narrates a complete 3 to 5 paragraph English story in one turn, followed by a **`📚 Key Vocabulary & Useful Patterns`** block calibrated to `targetLevel` (6 to 10 words/phrases with US IPA and 2 to 3 sentence patterns explained concisely in `<userLanguage>`), answering follow-up questions or providing a full translation on request.
  - **`translation`:** Applies **`Draft-EN-First`** (silently drafting the target-tier English version before rendering natural `<userLanguage>` source prose) paired with **`Recap-Before-Next`** across roughly 3 to 6 flexible scenes (no rigid `1/N` lock) and adaptive `Scaffolding` that tapers off at higher levels. Closes with a **full inline-corrected story** (`~~wrong phrase~~` **`natural phrase`**) before summarizing 2 to 3 highest-impact upgrades.
  - **`pronunciation`:** Requires Audio input; runs roughly 3 to 6 short readable passages (no rigid `1/N` lock), coaching 2 to 3 pronunciation or rhythm points after each turn and summarizing 1 to 2 recurring habits at the end.
  - **`text-chat` & `voice-chat`:** Opens a realistic goal-oriented everyday situation inside the Map (`[SYSTEM]` provides a 1-line `🎯 Situation | Goal` in `<userLanguage>`, unless casual small talk is requested). `[<NPC Name>]` roleplays 100% in English using a 2-step rhythm that advances the scene and offers at most 1 level-matched conversational hook (`voice-chat` stays concise at 2 to 3 short sentences), appending at most 1 separate **`💡 Quick Fix:`** tutor line underneath only when a turn has a high-value improvement.
- **Intra-session mode switching:** `Practice -> Practice` and `Completed Test -> Practice` switch immediately; `Practice -> Test` enforces a hard context reset; exiting an incomplete `Test` requires explicit forfeiture confirmation (no save, no 24h cooldown).

---

## 4. Modes, Evaluation & Failure States

### 4.1. Operating Modes

| Mode | AI Role | Purpose & Rules |
| :--- | :--- | :--- |
| **1. Initialization (`setup-repo`) & Optional Placement (`start-run`)** | `[SYSTEM]` | New profiles default to **Level 0 (`Pre-A1`)** across all skills so learners can play immediately. When explicitly requested, `start-run` tests 1 to 4 branches and **sets starting CEFR tiers directly** to match real proficiency (sole exception to the `+1` cap; triggers no 24h cooldown). |
| **2. `Practice Mode`** | `[SYSTEM]` or `[<NPC Name>]` | Unpressured practice across all 5 branches with hints and coaching tailored by group. **Never writes `progress.json`.** |
| **3. `Test Mode`** | `[SYSTEM]` / `[<NPC Name>]` delivers prompt -> `[SYSTEM]` Examiner | Zero-hint assessment per `Method` in a `Map` context. Executes the 2-step **`Audit-First`** grading protocol (Step 1 extracts verbatim evidence and metrics; Step 2 compares against thresholds to issue independent `PASS/FAIL` verdicts and enforce `+1`). |
| **4. Special Modes** *(Idea Bank)* | Game Master (GM) | Future adventure, mystery, or seasonal roleplay events for variety during expansion phases. |

### 4.2. `Test Mode` Assessment Standards

- **Quantitative thresholds by `examLevel` (`A1 -> C1`):** Minimum sample length per tier, target vocabulary density (`Target Hits` or `>= 75%` embedded targets in `translation`), `Subordination Ratio`, error-free clause rate (`EFC%`), weighted **`MQM Penalty / 100 words`** cap (Minor 1 pt, Major 3 pts, Critical 5 pts), and the **`Range over Accuracy`** safeguard (grammatically clean simple sentences alone cannot pass `B1+`).
- **Method-specific rules:**
  - `translation`: Checks `Fidelity` inside MQM and `>= 75%` embedded target coverage; delivers all 2 to 3 paragraphs at once using `Draft-EN-First`.
  - `text-chat`: Enforces binary **`FA Task Gate (YES/NO)`** specifically for `interactive-pragmatics`; counts unprompted spontaneous `Target Hits`.
  - `pronunciation`: Requires Audio input; applies strict phonetic scrutiny on the scripted passage (`fluency-listening` evaluates Fluency only).
  - `voice-chat`: Requires Audio input; strictly enforces `FA Task Gate = YES` and 0 Critical errors at `B1+`, while relaxing the **`MQM Penalty / 100 words`** cap by **`+30%`** to account for unscripted live speech load.
- **Current completion state in Skill v2:** Shared rubrics and the 2-step `Audit-First` protocol are complete for all 4 Methods. Dedicated exam prompt and scoring specs in Section 3.4 of `test-mode.md` are complete for **`translation`**, while **`text-chat`**, **`voice-chat`**, and **`pronunciation`** currently hold placeholder status awaiting dedicated exam specifications.

### 4.3. Failure State Handling in `Test Mode`

- **Independent Primitive grading (partial pass upgrades):** Within the same exam, any Primitive scoring `PASS` upgrades immediately in `tierLevels[methodId]` (up to `+1` tier), never held back by another failing Primitive.
- **Diagnostic logging & per-Method 24h cooldown:**
  - If **all Primitives score `PASS`**: clear cooldown (`testCooldownUntil = null`).
  - If **at least 1 Primitive scores `FAIL`**: append a diagnostic record to `methods[methodId].testHistory[]` (capped at the 20 most recent entries, including a quantitative `gapSummary`) and set **`testCooldownUntil`** (default `+24h` from `profile.settings.testCooldownHours`) for **that `Method` only**.
  - Cooldown **never blocks `Practice Mode`** and **never blocks testing other `Methods`**.
  - Learners may request changing or disabling `testCooldownHours` in `settings`; the system displays an unrecommended override warning and updates `settings` only after confirmation (`cooldownOverrideAcknowledged: true`).

### 4.4. In-Run Pressure

- No health bars (`HP`) or survival failure mechanics exist in `Practice Mode`. Light dramatic tension mechanics, if ever needed, stay parked in the Idea Bank.

---

## 5. Macro Progression & Player Profile

### 5.1. CEFR Progression & Separating Raw Data from Presentation

- **Source data (`progress.json`):** Stores only CEFR tiers per Gate (`tierLevels`) across the 6 `Skill Primitives`, plus cooldown timestamps and test history for the 4 testable `Methods`.
- **Presentation layer (`Full Profile` — computed dynamically in UI, never duplicated in JSON):**
  - **Mastered tier & badge per Primitive:** Derived from the **lowest CEFR tier** among that Primitive's active Gates (optionally noting when another Gate has pulled ahead, such as `A2 (Translation at B1)`).
  - **Badge materials by tier:** `Pre-A1` (Unranked) -> `A1` (Bronze) -> `A2` (Silver) -> `B1` (Gold) -> `B2` (Platinum) -> `C1` (Diamond).
  - **Fine-grained GSE-style score (10–90):** The UI layer can map CEFR levels onto smooth numeric bands to compute per-Primitive and overall averages *(technical note from parked UI specs: align summary band boundaries so an exact `A2` baseline does not drift into `A2+`)*.
  - **Character showcase (`characterShowcase`):** Kept completely outside core `profile.json` v2; visual themes and mascot display preferences belong strictly to the UI presentation layer.

### 5.2. Unlocking Model: Full Parallel Access

- All `Maps`, `Methods`, and events are open in parallel from day one. Learners choose any activity to practice or test without linear unlock gates.

---

## 6. Rewards & Collectibles Boundaries

- **100% of progression is tied to verified ability:** Every CEFR upgrade in `progress.json` (and every derived badge or collectible tier on `Full Profile`) is earned exclusively through **`Test Mode`** or the optional placement test **`start-run`**.
- **Zero cosmetic vanity points:** `Practice Mode` (including `storytelling`) grants no XP, no level-ups, and no virtual currency in the core game.

---

## 7. Conceptual Data Model (`schemaVersion: 2`)

The system uses exactly **3 JSON records (`schemaVersion: 2`)** separated by strict write permissions (exact schemas live in `skills/ai-english-rpg/references/storage-protocol.md`):

- **`profile.json` (Profile & Settings):**
  - `baseline`: `mode` (`"default-zero" | "placement-tested"`), `summary`, `assessedAt`, `testedMethods[]`.
  - `goal`: `summary`, `contexts[]`.
  - `settings`: `language` (optional ISO 639-1 code such as `"vi"` or `"en"` for UI language sync), `testCooldownHours` (default `24`), `cooldownOverrideAcknowledged`.
- **`progress.json` (CEFR Tiers & Test History — Forbidden in `Practice Mode`):**
  - `skillPrimitives`: 6 fixed Primitive keys, each storing `tierLevels` (mapping each Gate `methodId` to `"Pre-A1" -> "C1"`) and `lastEvaluatedAt`.
  - `methods`: 4 testable Method keys (`translation`, `text-chat`, `pronunciation`, `voice-chat`), each storing `testCooldownUntil` and `testHistory[]` (up to 20 recent entries containing `testedAt`, `mapId`, `eventId`, `examLevel`, `faTaskGate`, `primitiveResults`, and `gapSummary`).
- **`map-notes.json` (Practice Anti-Repeat Notes — No Dialogue Logs):**
  - `byMap[mapId]`: `npcMemory` (up to 3 ultra-short tagged lines so subsequent Practice sessions avoid repeating motifs).

---

## 8. Scope Separation: Current Skill v2 vs. Next Core Work & Idea Bank

| Area | Implemented Now (Current Skill v2) | Next Core Work | Expansion Idea Bank |
| :--- | :--- | :--- | :--- |
| **CEFR Framework & Storage** | 6 `Skill Primitives` x 3 Verification Tiers (`Pre-A1 -> C1`), `schemaVersion: 2` (3 JSON files), Local Disk + Gemini Web Notebook-Only Gate. | No open gaps in v2 core storage. | Core Backend + MCP + SQLite/PostgreSQL for multi-device sync. |
| **Practice Methods** | All 5 branches complete: `storytelling` (*Practice-only*), `translation`, `pronunciation`, `text-chat`, `voice-chat`. | Iterative tuning from real gameplay sessions. | Special Text-RPG scenarios (adventures, complex negotiations, puzzle mysteries). |
| **Assessment (`Test Mode`)** | Shared rubrics + `Audit-First` protocol for all 4 Methods + dedicated exam specs for **`translation`**. | Complete dedicated exam prompt and scoring specs (Section 3.4 of `test-mode.md`) for **`text-chat`**, **`voice-chat`**, and **`pronunciation`**. | Light, balanced dramatic pressure mechanics for special scenarios. |
| **Virtual Worlds (`Maps`)** | Shared rules (`_rules.md`), template (`_template.md`), and Map 1 **`starter-village` (Pine Village)** with 7 NPCs, 6 themes, and 5 method groups. | Design additional Maps for new real-life settings (workplace, travel, city life). | Seasonal events or multi-part event chains per Map. |
| **Visual UI & Collectibles** | Raw-vs-display separation rules (dynamic GSE, badge tiers, `characterShowcase`), thin single-file wrapper (`host/index.html` + `ui-launcher.md`), React Viewer deployed via private `english-game-ui` repo, and multi-language public guide layer `catalog.json` + `guides/{en,vi}/`. | Multi-language UI integration (`en`/`vi`), dynamic fetching of `catalog.json` + `guides/<locale>/`, `Default Map Placeholder`, and bespoke game art/layouts per Map in `english-game-ui`. | Central avatar fantasy, interactive companion mascot (e.g., a cat), collectible accessories, and cozy relaxation rewards. |
