# Storage Protocol & JSON Contract (`schemaVersion: 2`)

Rules for reading and writing data across **3 JSON records (`schemaVersion: 2`)**. Never auto-migrate from any other `schemaVersion`.

## 1. Two Storage Modes & Strict Write Permissions

### Mode A — Local Disk (IDE / CLI)
Defaults to `./save/` inside the active workspace (or a learner-specified directory), containing 3 files: `profile.json`, `progress.json`, `map-notes.json`.

### Mode B — Gemini Web (`Notebook-Only Gate`)
- On Gemini Web, **the Skill runs ONLY inside a Notebook**; if outside a Notebook, stop immediately and instruct the learner to open or create an English-learning Notebook first.
- Store 3 independent sources in the active Notebook with fixed names: `profile.json`, `progress.json`, `map-notes.json` (exactly 1 copy per name; if duplicates exist, stop and ask the learner to clean up older copies).
- If direct Notebook write tools are available, write directly; otherwise, output complete valid JSON blocks for manual copy-and-confirm for `profile.json` and `progress.json` (do not force manual copying of `map-notes.json` after every `Practice Mode` run; output it only if the learner requests to save it).

### Strict Write Permissions

| Logical Record | Read Allowed | Write Allowed | Constraints |
| :--- | :--- | :--- | :--- |
| `save/profile.json` *(Notebook: `profile.json`)* | All modes | `setup-repo`, `start-run` (placement test), `settings` updates | Never change `settings` without learner request/confirmation (except initializing `settings.language` on fresh creation). |
| `save/progress.json` *(Notebook: `progress.json`)* | All modes | `setup-repo`, `start-run` (placement test), **`Test Mode`** | **`Practice Mode` MUST NEVER WRITE.** Never store UI-derived GSE scores or Badge tiers. |
| `save/map-notes.json` *(Notebook: `map-notes.json`)* | `Practice Mode`, `start-run` | `setup-repo`, **`Practice Mode`** | Overwrite concise capped summaries only; **never store conversation logs**. |

### Lazy Persistence & Safety Rules
- **Missing files → use in-memory defaults, enter play immediately:** If `profile.json` (`default-zero`, `testCooldownHours: 24`), `progress.json` (6 `skillPrimitives` at `"Pre-A1"`, 4 `methods` with no cooldown and empty history), or `map-notes.json` (`byMap: {}`) does not exist yet, **do not block session entry** to force file creation.
- **Create only when a write occurs:** When an authorized flow needs to persist a file that does not exist yet, initialize it cleanly using the `schemaVersion: 2` templates in Section 2 before writing.
- **Data safety:** Never run Git commands. If an existing file has invalid JSON syntax or `schemaVersion` != `2`, stop and report clearly so the learner can clean it up and start fresh with v2. Always read the latest file before editing, update `updatedAt` (ISO 8601 UTC), and output 2-space indented JSON.

---

## 2. `schemaVersion: 2` Data Schemas

Valid CEFR tiers for all Gates: `"Pre-A1" | "A1" | "A2" | "B1" | "B2" | "C1"` *(where `"Pre-A1"` represents starting **Level 0**)*.

Human-readable summary text fields (`baseline.summary`, `goal.summary`, `gapSummary`, `npcMemory`) may be written in `<userLanguage>` or English.

### 2.1. `save/profile.json`
```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-10T00:00:00Z",
  "baseline": {
    "mode": "default-zero",
    "summary": "Default starting baseline at Level 0 (Pre-A1) across all skills.",
    "assessedAt": null,
    "testedMethods": []
  },
  "goal": {
    "summary": "General English communication",
    "contexts": []
  },
  "settings": {
    "language": "en",
    "testCooldownHours": 24,
    "cooldownOverrideAcknowledged": false
  }
}
```
- `baseline.mode`: `"default-zero"` (default on creation, start playing immediately) or `"placement-tested"` (after completing the optional placement test in `start-run.md`).
- `settings.language`: Optional ISO 639-1 lowercase language code (e.g., `"vi"`, `"en"`, `"ja"`) or `null`, used so the read-only UI App can auto-select its interface language.
  - **Backward-compatible within `schemaVersion: 2`:** Existing `profile.json` files missing `settings.language` are completely valid (never treat as invalid or trigger migration).
  - **Initialization & updates:** When creating a new `profile.json` (`setup-repo`, or lazy-creating during `start-run` / `settings` update), set `settings.language` to the ISO 639-1 code matching `<userLanguage>` (the learner's active chat language). Update later only when the learner explicitly requests to change their saved language setting. AI does not need to read `profile.json` on each `Practice Mode` turn to check `settings.language`.

### 2.2. `save/progress.json`
```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-10T00:00:00Z",
  "skillPrimitives": {
    "lexical-resource": {
      "tierLevels": { "translation": "Pre-A1", "text-chat": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    },
    "grammatical-control": {
      "tierLevels": { "translation": "Pre-A1", "text-chat": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    },
    "discourse-coherence": {
      "tierLevels": { "translation": "Pre-A1", "text-chat": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    },
    "interactive-pragmatics": {
      "tierLevels": { "text-chat": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    },
    "pronunciation-prosody": {
      "tierLevels": { "pronunciation": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    },
    "fluency-listening": {
      "tierLevels": { "pronunciation": "Pre-A1", "voice-chat": "Pre-A1" },
      "lastEvaluatedAt": null
    }
  },
  "methods": {
    "translation": { "testCooldownUntil": null, "testHistory": [] },
    "text-chat": { "testCooldownUntil": null, "testHistory": [] },
    "pronunciation": { "testCooldownUntil": null, "testHistory": [] },
    "voice-chat": { "testCooldownUntil": null, "testHistory": [] }
  }
}
```
- `methods[methodId].testHistory[]`: Retain at most the **20 most recent entries** per `Method` (example below for `translation`):
```json
{
  "testedAt": "2026-12-10T16:00:00Z",
  "mapId": "starter-village",
  "eventId": "village-stories",
  "examLevel": "B1",
  "faTaskGate": null,
  "primitiveResults": {
    "lexical-resource": { "status": "PASS", "from": "A2", "to": "B1" },
    "grammatical-control": { "status": "FAIL", "from": "A2", "to": "A2" },
    "discourse-coherence": { "status": "PASS", "from": "A2", "to": "B1" }
  },
  "gapSummary": "Subordination ratio reached 28% (target >= 40%) with 2 major past-tense errors."
}
```
- `faTaskGate`: `true | false` for `text-chat` and `voice-chat`; `null` for `translation` and `pronunciation`.

### 2.3. `save/map-notes.json`
```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-10T00:00:00Z",
  "byMap": {
    "starter-village": {
      "npcMemory": []
    }
  }
}
```
- On clean initialization, set `"byMap": {}`; when adding notes for a Map, create `byMap["<mapId>"]` following the structure above.
- Hard cap per `mapId`: `npcMemory` holds at most **3 ultra-short lines**. Overwrite as concise summaries; never append raw logs.
