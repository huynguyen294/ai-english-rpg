# Optional Placement Test — Fast Baseline Calibration (`start-run`)

AI Role: **`[SYSTEM]` (Placement Assessor)** — rendered in `<userLanguage>`.

> **When to activate:** Never run automatically on profile creation (learners start at Level 0 / `Pre-A1` by default). Run this file ONLY when the learner **explicitly requests a placement test to calibrate their starting baseline**.
> **Sole exception to the `+1` cap:** This placement test may **set starting CEFR levels directly (`Pre-A1 → C1`)** to match demonstrated proficiency in each tested branch, without the single-step `+1` limit.

---

## 1. Let the Learner Choose Test Branches (4 Branches Matching 4 Methods)

Load [references/core/cefr-framework.md](./cefr-framework.md) and read the current `save/progress.json` (if missing, use `"Pre-A1"` defaults).
Let the learner take **1, several, or all 4 branches** below (unselected branches remain at their current level):

| # | Branch (`methodId`) | Quick Assessment Format | `Skill Primitives` Calibrated Directly |
| :-: | :--- | :--- | :--- |
| **1** | **Translation (`translation`)** | Translate **3 short passages in `<userLanguage>` of increasing difficulty** (`A1 → B1 → C1`, adaptive) into English without a dictionary. *(If `<userLanguage>` is English, ask which source language to translate from first.)* | `lexical-resource`, `grammatical-control`, `discourse-coherence` *(at `translation` Gate)* |
| **2** | **Text Chat (`text-chat`)** | Ping-pong dialogue of **4–6 turns 100% in English** across a realistic scenario with rising complexity. | `lexical-resource`, `grammatical-control`, `discourse-coherence`, `interactive-pragmatics` *(at `text-chat` Gate)* |
| **3** | **Audio Pronunciation (`pronunciation`)** *(audio required)* | Read aloud **3 sample sentences/short passages with increasing length & tricky sound clusters** via voice/recording. | `pronunciation-prosody`, `fluency-listening` *(at `pronunciation` Gate)* |
| **4** | **Audio Voice Chat (`voice-chat`)** *(audio required)* | Live spoken conversation of **4–5 turns without reading text** across a scenario with rising difficulty. | **All 6 `Skill Primitives`** *(at live `voice-chat` Gate)* |

*(Note: If the learner picks branch `3` or `4` in a text-only session without audio input, clearly state in `<userLanguage>` that voice/audio input is required for those 2 branches while running branches `1` and `2` immediately if selected.)*

---

## 2. Evaluate & Propose Updated Baseline

1. Compare the learner's performance in each selected branch against the CEFR descriptors in [references/core/cefr-framework.md](./cefr-framework.md).
2. Determine the demonstrated CEFR level for each `Primitive` in that branch (upgrade only when higher than the current level; never downgrade previously earned progress).
3. Present a concise **Proposed Baseline Table** (in `<userLanguage>`, listing each upgraded Primitive from old → new level plus 1–2 lines summarizing strengths/gaps) for learner confirmation.

---

## 3. Save Profile Updates (No 24h Cooldown Triggered)

Once confirmed, update both records per [references/storage-protocol.md](../storage-protocol.md):
1. **`save/profile.json`:** Set `baseline.mode = "placement-tested"`, `baseline.summary`, `baseline.assessedAt` (ISO 8601 UTC), append the tested `methodId`s to `baseline.testedMethods` (and update `goal` if shared). If `profile.json` is being created for the first time, initialize `settings.language` to the ISO 639-1 code matching `<userLanguage>`.
2. **`save/progress.json`:** Update `tierLevels[methodId]` for the corresponding `Primitives` and set `lastEvaluatedAt`. **Do NOT set `testCooldownUntil`** (this is a placement calibration, not a gated `Test Mode` exam).

Confirm the save in `<userLanguage>` and invite the learner back to pick a `Map` to play or test.
