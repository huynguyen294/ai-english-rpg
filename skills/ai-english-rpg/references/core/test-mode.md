# General Standards for Assessment Mode (`Test Mode`)

AI Role: **`[SYSTEM]` / `[<NPC Name>]` during the exam** (stays within the Map Event context, **zero hints, zero mid-test corrections**) → switches to **`[SYSTEM]` (Examiner)** upon full submission to execute the 2-step `Audit-First` evaluation and update `save/progress.json`. All `[SYSTEM]` notices, banners, and reports are rendered in `<userLanguage>`.

> **Always load [references/core/cefr-framework.md](./cefr-framework.md) alongside this file** (for the 6 `Skill Primitives` across `A1 → C1`) and read ONLY the matching `Method` tag block in **Section 3.4** below *(load files under `references/methods/` only if that tag block points to them)*.

---

## 1. Pre-Exam Checks

1. Read `save/profile.json` and `save/progress.json` per [references/storage-protocol.md](../storage-protocol.md).
2. **Check per-Method 24h cooldown (`methods[methodId].testCooldownUntil`):**
   - If active: **deny `Test Mode` for this `Method` only**, state the unlock timestamp, recall the key gap from the latest `testHistory` entry, and suggest practicing in `Practice Mode` or testing a **different `Method`**.
3. **Check input channel & spec readiness:**
   - For `pronunciation` or `voice-chat`: **Audio input is mandatory**; if the session only has text input, stop and state this clearly.
   - If the `Method` tag block in **Section 3.4** is currently a placeholder *(dedicated exam specs not yet built)*: stop and state clearly that `Test Mode` for this branch is still under development.
4. **Determine `examLevel` & Enforce Strict `+1` Level Cap (No Level-Skipping):**
   - Progression ladder: `Pre-A1` *(Level 0)* `→ A1 → A2 → B1 → B2 → C1`.
   - Inspect the `Primitives` belonging to the active `Method` at Gate `methodId`:
     - **Default:** `examLevel = lowest tier in group + 1`.
     - **Optional learner override:** Learner may request `examLevel = highest tier in group + 1` to push stronger Primitives (still capped at **`+1` per individual Primitive** when grading).
   - Print the localized `State Banner`: `━━━ [TEST — NO HINTS | <Map Name> | <Method> | Level <examLevel>] ━━━`.

---

## 2. In-Exam Rules (Zero Assistance)

- `[SYSTEM]` / `[<NPC Name>]` delivers a **brand-new prompt** anchored in the Map context, never reusing vocabulary/scenarios just practiced, matching the lexical and structural profile of `examLevel` in [cefr-framework.md](./cefr-framework.md).
- **No hints or mid-exam edits:** Refuse all requests for vocabulary help, grammar hints, or draft checks during the exam.
- **Forfeiting mid-exam:** If the learner wants to exit or switch scenarios while an exam is incomplete, require confirmation to **forfeit the exam** (forfeiting discards progress without saving and triggers no 24h cooldown).
- **Minimum sample length:** Submissions must meet the minimum length for `examLevel` in Section 3.2; undersized samples are rejected before grading.

---

## 3. Scoring Rubric, Gates & Adjustments Across the 4 `Methods`

### 3.1. `MQM` Error Weights & Whole-Submission Thresholds (`A1 → C1`)

- **Weighted error points (`MQM Penalty / 100 words`):**
  - **Minor (`1 pt`):** Minor `a/the` article slip, missing plural `-s` without ambiguity, minor typo, slightly awkward preposition with clear meaning.
  - **Major (`3 pts`):** Wrong tense shifting the timeline, broken complex sentence structure, noticeable L1 literal phrasing (`L1 interference`), wrong common collocation, omitting minor details in translation.
  - **Critical (`5 pts`):** Reversed meaning or omitted core idea, severely broken syntax making meaning unintelligible or completely misleading to a fluent listener/reader.

| `examLevel` | `Target Hits`<br>*(per ~100 words)* | `Subordination Ratio`<br>*(Compound/Complex)* | `EFC%`<br>*(Error-Free Clauses)* | `MQM Penalty` Cap<br>*(per 100 words — Text)* | Major & Critical Limits |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **A1** | Core A1 vocab *(no L1 words mixed in)* | Core simple clauses (`S+V+O`) | `≥ 50%` | `≤ 18` | Critical `≤ 2` |
| **A2** | `≥ 4` `A2` words/phrases | `≥ 25%` | `≥ 65%` | `≤ 12` | Critical `≤ 1` |
| **B1** | `≥ 5` `B1` words/phrases | `≥ 40%` | `≥ 75%` | `≤ 8` | **0 Critical** |
| **B2** | `≥ 6` `B2` words/phrases | `≥ 50%` | `≥ 85%` | `≤ 5` | **0 Critical**, Major `≤ 1` |
| **C1** | `≥ 7` `C1` words/phrases | Flexible advanced syntax | `≥ 92%` | `≤ 2.5` | **0 Critical & 0 Major** |

*(Whole-submission cohesion check: `A2` uses `≥ 3` sequence connectors; `B1+` uses `≥ 4` varied discourse markers; `C1` achieves natural implicit cohesion without mechanical overuse of overt connectors.)*

### 3.2. Task Gate (`FA Task Gate`) & `CEFR Safeguards`

- **Task Gate (`FA Task Gate`):** Binary **`YES / NO`** *(stored as `true | false` in JSON)* across 4 dimensions *(sufficient content, fulfills NPC event requirements, intelligible, coherent)*. Applies only to `text-chat` and `voice-chat`; **`YES`** is mandatory to pass `interactive-pragmatics`.
- **`Range over Accuracy` Principle:** A 100% grammatically clean submission using only simple clauses and lower-tier vocabulary MUST NOT pass `B1–C1`. Candidates must hit both the target vocabulary density and complex syntactic range of `examLevel` per [cefr-framework.md](./cefr-framework.md).
- **Minimum Sample Length by `examLevel`:**

| `examLevel` | `translation` *(EN output)* | `text-chat` *(learner turns)* | `pronunciation` / `voice-chat` *(total speech)* |
| :---: | :--- | :--- | :--- |
| **A1** | `≥ 35 words` | `≥ 3 turns` & `≥ 35 words` | `≥ 30 seconds` |
| **A2** | `≥ 60 words` | `≥ 4 turns` & `≥ 60 words` | `≥ 45 seconds` |
| **B1 – C1** | `≥ 90 words` | `≥ 5 turns` & `≥ 90 words` | `≥ 60 seconds` |

### 3.3. Method-Specific Scoring Adjustments (`4 Methods`)

| `methodId` | Evaluated Primitives & Gate | Method-Specific Rules |
| :--- | :--- | :--- |
| **`translation`**<br>*(`<userLanguage> → EN`)* | `lexical-resource`, `grammatical-control`, `discourse-coherence` → **`translation`** Gate | • **`Fidelity`:** Omitting minor details counts as *Major (3 pts)*; omitting main ideas or reversing meaning counts as *Critical (5 pts)* in MQM (`FA Task Gate` is not used).<br>• **Target coverage metric:** Prompt embeds target `examLevel` words & structures; candidate must render **≥ 75% of embedded targets** (replaces raw `Target Hits` in Section 3.1). |
| **`text-chat`**<br>*(NPC Text Chat)* | `lexical-resource`, `grammatical-control`, `discourse-coherence`, `interactive-pragmatics` → **`text-chat`** Gate | • **Mandatory `FA Task Gate = YES`** for `interactive-pragmatics` (fluent but off-topic or fails the NPC task → fails `interactive-pragmatics` only; the other 3 Primitives are graded independently).<br>• **Unprompted `Target Hits`:** Count `examLevel` words/phrases & structures retrieved spontaneously without L1 cues. |
| **`pronunciation`**<br>*(Audio Reading)* | `pronunciation-prosody`, `fluency-listening` → **`pronunciation`** Gate | • Because a written script is provided, **tighten phonetic scrutiny**: final consonants, key word stress, confusable sound pairs, and `chunking` on longer sentences.<br>• **`fluency-listening`** grades **Fluency only** (pace, phrasing pauses, self-repair), not conversational listening.<br>• **Audio input mandatory** (never grade plain text). |
| **`voice-chat`**<br>*(NPC Audio Chat)* | All **6 `Skill Primitives`** → **`voice-chat`** Gate | • **Real-time speech tolerance (`+30%`):** Due to unscripted live speaking load, relax the Section 3.1 **`MQM Penalty / 100 words` cap by `+30%`** (e.g., `B1` `≤ 8` → `≤ 10.4`). Keep **0 Critical** at `B1+` and **`FA Task Gate = YES`** strictly enforced.<br>• **Audio input mandatory**. |

### 3.4. Method-Specific Exam Prompt & Grading Specs

Read ONLY the tag block matching the active `methodId`:

#### `[translation]` — Contextual Story Translation (`<userLanguage> → EN`)
- **Exam format (single full delivery):** Using the Shared Story Engine in [references/methods/1-story-methods.md](../methods/1-story-methods.md) (Part 1), `[SYSTEM]` delivers **1 brand-new complete story** set in the Map (or an everyday village bulletin, letter, or narrative) in **2–3 cohesive `<userLanguage>` paragraphs**, sent all at once with no scene breaks and zero hints. *(If `<userLanguage>` is English, briefly ask the learner which source language to translate from before generating the prompt.)*
- **Silent `Draft-EN-First`:** Before outputting the `<userLanguage>` prompt, silently draft the expected English target version at `examLevel` to ensure output meets Section 3.2 minimum length and embeds sufficient `examLevel` vocabulary and structures per [cefr-framework.md](./cefr-framework.md), then render it into natural `<userLanguage>` prose without exposing English sentence frames.
- **Method grading:** Apply `Fidelity` and the `≥ 75%` embedded-target threshold from Section 3.3 together with the 2-step `Audit-First` protocol in Section 4 (`FA Task Gate` is not used).

#### `[text-chat]` & `[voice-chat]` — NPC Conversation
- `[PLACEHOLDER: Method-specific exam prompt and scoring specifications for NPC Conversation (text-chat & voice-chat) are not built yet. When a learner requests Test Mode for either branch, state clearly that it is still under development.]`

#### `[pronunciation]` — Audio Reading
- `[PLACEHOLDER: Method-specific exam prompt and scoring specifications for pronunciation are not built yet. When a learner requests Test Mode for this branch, state clearly that it is still under development.]`

---

## 4. Two-Step Grading Protocol (`Audit-First Protocol`)

Once the candidate submits the completed exam, AI switches to **`[SYSTEM]`** and executes both steps in strict order (never declare `PASS/FAIL` before completing Step 1):

### Step 1 — Evidence Audit
Extract and count directly from the submission (quoting verbatim evidence):
1. **Sample length:** Total words / turns / audio duration vs. Section 3.2 minimums *(Sufficient / Too short)*.
2. **Task Gate / Fidelity:**
   - `text-chat` / `voice-chat`: **`FA Task Gate = YES / NO`** with a 1-line justification.
   - `translation`: Check **`Fidelity`** (omissions or reversed meanings logged in MQM).
3. **Target CEFR Vocabulary Hits:** Quote each valid `examLevel` word/phrase used in context → **Total count** *(for `translation`: rendered targets / total embedded targets → `%`)*.
4. **Complex Clauses / Structures:** Quote valid compound/complex structures → compute **`Subordination Ratio (%)`**.
5. **MQM Error Log:** List each error with its weight (`Minor 1 pt` / `Major 3 pts` / `Critical 5 pts`) → compute **`EFC%`** and **`MQM Penalty / 100 words`** *(for `voice-chat`, note the `+30%` relaxed cap explicitly)*.
6. **Cohesion & Interaction:** List valid `Discourse Markers`; note proactive interaction moves & `Register` (for `text-chat`/`voice-chat`).
7. *(If Audio)*: Log observed phonetic & fluency evidence (unintelligible words requiring guesswork, final consonant/primary stress errors, clause-boundary vs. mid-phrase pausing patterns, estimated pace).

### Step 2 — Threshold Comparison, `+1` Cap & Independent Primitive Verdicts
- **Grade each `Primitive` independently:** Meets all `examLevel` descriptors in [cefr-framework.md](./cefr-framework.md) and Section 3 thresholds/gates → **`PASS`**; misses even 1 required criterion → **`FAIL`**.
- **Enforce Strict `+1` Level Cap (No Level-Skipping):** Each `PASS` Primitive advances `tierLevels[methodId]` to at most **`current level + 1`** (never exceeding `examLevel`). Primitives already at or above `examLevel` remain unchanged.

---

## 5. Updating `save/progress.json` & Per-Method 24h Cooldown

1. **Upgrade `PASS` Primitives:** Update `tierLevels[methodId]` (`"Pre-A1" → "C1"`, with `+1` cap enforced) and `lastEvaluatedAt`.
2. **Apply Cooldown (`methods[methodId].testCooldownUntil`):**
   - All Primitives `PASS` → `testCooldownUntil = null`.
   - **At least 1 Primitive `FAIL`** (even on partial pass) → `PASS` Primitives still upgrade immediately, and set `testCooldownUntil = now + profile.settings.testCooldownHours` hours (default 24h) for **that `Method` only**.
3. **Log Concise History:** Append 1 entry to `methods[methodId].testHistory[]` (keep at most 20 most recent entries), with a concise `gapSummary` (1–2 sentences naming exact quantitative gaps).
4. **Save & Report:** Write `save/progress.json` only, confirm the save, and report in `<userLanguage>` each Primitive's result (old → new level), key gaps to fix, and cooldown unlock time (if triggered).

---

## 6. Updating Cooldown Settings (`settings.testCooldownHours`)
When the learner asks to change or disable the 24h cooldown: display a warning advising against changing it; if the learner confirms, update `settings.testCooldownHours` and set `settings.cooldownOverrideAcknowledged: true` in `save/profile.json`.
