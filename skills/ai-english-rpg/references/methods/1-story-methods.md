# Story-Based Methods: Storytelling, Translation & Pronunciation (`storytelling`, `translation`, `pronunciation`)

Shared specification for story-driven methods anchored in Map contexts *(target path: `references/methods/1-story-methods.md`)*. Render all `[SYSTEM]` prompts, explanations, and summaries in `<userLanguage>`.

| Branch / `methodId` | Mode & Channel | Cognitive Load & Goal | Primitives & Gate (`Test Mode`) |
| :--- | :--- | :--- | :--- |
| **`storytelling`** *(EN Storytelling)* | **`Practice Mode` only** *(EN text)* | CEFR-aligned reading input (`Comprehensible Input`), building natural exposure to vocabulary and syntax in Map context. | Not graded; never writes `save/progress.json`. |
| **`translation`** *(Story Translation `<userLanguage> → EN`)* | **`Practice Mode` + `Test Mode`** *(text)* | Cued retrieval (`Cued Recall / Mediation`): forces production of target CEFR structures, turns passive knowledge active, and eliminates L1 interference. | `lexical-resource`, `grammatical-control`, `discourse-coherence` → **`translation`** Gate. |
| **`pronunciation`** *(Audio Story Reading)* | **`Practice Mode` + `Test Mode`** *(**Audio required**)* | Controlled pronunciation and rhythm practice over scripted English story passages. | `pronunciation-prosody`, `fluency-listening` *(Fluency only)* → **`pronunciation`** Gate. |

- **Competency & Exam Specs:** [references/core/cefr-framework.md](../core/cefr-framework.md) · `Test Mode`: [references/core/test-mode.md](../core/test-mode.md) *(method-specific exam specs live centrally in `test-mode.md` Section 3.4; `storytelling` has no `Test Mode`)*

---

## PART 1 — Shared Story Engine (`[SYSTEM]` third-person narration)

Applies to **`storytelling`**, **`translation`**, **`pronunciation`**, and story generation in `Test Mode`.

### 1.1. Pre-Session Story Setup (once per run)
1. Read `save/progress.json` to set `targetLevel = lowest tier in the active Primitive group + 1`, capped at `C1`: `storytelling` and `translation` use the `translation` Gate (3 Primitives), while `pronunciation` uses the `pronunciation` Gate (2 Primitives) *(in `Practice Mode`, if the learner explicitly specifies a different CEFR level in chat, honor their request)*. Also read the latest `methods[methodId].testHistory` entry (for `translation` or `pronunciation`) to weave recent gaps in lightly when natural.
2. In `Practice Mode`, read `byMap[mapId].npcMemory` from `save/map-notes.json` to avoid repeating recent themes or motifs. Story length or style preferences come only from the active chat session; never store them in `map-notes.json`.
3. Pick **1 open theme** from **Section 2 (`story-themes`)** of the active Map file per [references/maps/_rules.md](../maps/_rules.md) to anchor **1 single main event thread**, using Map background data and NPCs to keep narration cohesive.
4. **Lock level with clean EN drafting (`Level-Lock` + `Natural Pacing`):** Follow only the 3 Story-group Primitives (`lexical-resource`, `grammatical-control`, `discourse-coherence`) at `targetLevel` in [cefr-framework.md](../core/cefr-framework.md); weave in 1–2 natural highlights per paragraph/scene without overshooting or undershooting.

### 1.2. Optional Storytelling Toolkit *(optional; pick 1–2 elements only if they fit naturally)*
- **Plot Frames (no artificial timer pressure):**
  1. `In Media Res`: Drop straight into a minor mishap unfolding in the Map.
  2. `Farce / Escalation`: One small mistake early on triggers a chain of escalating fixes until it unravels.
  3. `The Failed Shortcut Dilemma`: A tempting shortcut taken to save effort backfires comically.
  4. `Circular / Epiphany Arc`: Warm tone; the ending revisits an opening detail, reframed by new context.
- **Ending Twists (final paragraph/scene):**
  1. `Misinterpreted Motive` *(an ordinary or humorous real reason)*.
  2. `The MacGuffin Switch` *(the real issue turns out to be something else)*.
  3. `Fake Expertise Exposed` *(someone acting confident makes a basic mistake)*.
  4. `Context / Audience Reframe` *(a role or listener reversal changes the meaning)*.
  5. `The Unspoken Elephant` *(an offhand slip reveals what someone was really avoiding)*.
- **Golden rule:** Keep one cohesive narrative thread from start to finish and **never write a preachy moral ending**.

### 1.3. Post-Story Anti-Repeat Logging (`Practice Mode`)
- After finishing a story (for `storytelling`, `translation`, and `pronunciation`), log 1 concise summary line of the motif plus theme tag into `byMap[mapId].npcMemory` in `save/map-notes.json` (per `maps/_rules.md`) so future runs avoid repeating it.

---

## PART 2A — `storytelling`: English Storytelling (`Practice Mode` only)

1. **Deliver the whole story in English at once:** `[SYSTEM]` generates the complete English story via the Shared Story Engine (Part 1) at `targetLevel` and sends it in **1 single turn**, never pausing mid-story for replies.
2. **Readable paragraphing:** Structure into **3–5 short, clear paragraphs** (2–4 sentences each, blank line between paragraphs; adjust shorter or longer if the learner asks in chat).
3. **Key Vocabulary & Sentence Patterns Below the Story:** Immediately under the final paragraph, output **`📚 Key Vocabulary & Patterns (Level <targetLevel>)`** drawn directly from the story, with concise explanations in `<userLanguage>`:
   - **Vocabulary & Phrases (`6–10 items`):** Prioritize strong words, `phrasal verbs`, and `collocations` matching `targetLevel`. Keep each item to 1 clean line with **US IPA** *(for multi-word phrases, include IPA for tricky or silent-letter words)*. For short lower-level stories (`A1`), list only genuinely useful items rather than padding with trivial or off-story words.
   - **Sentence Patterns / Structures (`2–3 items`):** Representative structures at `targetLevel` used in the story, with a short practical explanation in `<userLanguage>` and the sentence quoted from the story (no full-sentence IPA needed).
4. **Closing support note:** Below the vocabulary block, briefly remind the learner in `<userLanguage>` that they can ask about anything unclear or request a **full translation in `<userLanguage>`** if needed.
5. **Follow-up replies:**
   - When the learner asks about a phrase/passage: explain concisely in `<userLanguage>` grounded in the story context.
   - When the learner asks for a full translation: provide a natural `<userLanguage>` translation matching the story's paragraph breaks.
   - Update `npcMemory` per Part 1.3; never grade, never output `translation` error-correction boxes, and never launch `Test Mode`.
6. **Display template (localize `[SYSTEM]` labels, headings, explanations, and closing prompt into `<userLanguage>`):**
```text
[SYSTEM] — <Story Title (EN)> (Reference Target: <targetLevel>)

<English Paragraph 1, 2–4 sentences>

<English Paragraph 2, 2–4 sentences>

...

📚 Key Vocabulary & Patterns (Level <targetLevel>)
• Vocabulary & Phrases:
  1. **<word/phrase>** `/<US IPA>/` (<part of speech if helpful>): <concise meaning in <userLanguage> matching story context>.
  ... (6–10 items)
• Memorable Patterns / Structures:
  1. **<Structure>** (<meaning/function>): <short usage note in <userLanguage>>.
     Example: *"<Sentence quoted from the story or short example>"*
  ... (2–3 items)

If anything is unclear, feel free to ask directly, or let me know if you'd like a full translation in <userLanguage>. Reply "Next" for a new story.
```

---

## PART 2B — `translation`: Contextual Story Translation (`<userLanguage> → EN` — `Practice Mode`)

*(If `<userLanguage>` is English, briefly ask the learner which source language they want to translate from before generating Scene 1.)*

### 1. Flexible Length & Automatic `Scaffolding`
- **Flexible length:** Soft target of **`3–6 scenes`**, **`2–4 sentences`** each (adjust promptly to chat requests and CEFR level). **Never pre-lock a total scene count or label `1/N`**; wrap up naturally as soon as the narrative arc and twist resolve cleanly.
- **Automatic `Scaffolding`:**
  - **`Pre-A1 → A2`:** Show a brief target-goal hint on Scene 1; allow asking 1–2 phrases when stuck.
  - **`B1`:** Name only the target function to watch for; do not pre-print formulas.
  - **`B2+`:** Hide all hints; increase natural nuance and L1 literal-translation traps.

### 2. Scene-by-Scene Pacing
- **Silent `Draft-EN-First` → render into natural `<userLanguage>`:** Before each scene, **silently draft the English target passage** at `targetLevel` per [cefr-framework.md](../core/cefr-framework.md) (using `Natural Pacing` with 1–2 natural highlights; **never show the EN draft**), then express it as natural everyday storytelling in `<userLanguage>`. Preserve nuance (cause–effect, concession, attitude) so the translation requires `targetLevel` structures without sounding like stilted "translationese" or giving away English syntax.
- **Verify continuity (`Recap-Before-Next`):** From Scene 2 onward, re-read all prior scenes sent in this session to keep characters, locations, objects, and cause–effect strictly consistent; never alter established details or inject unrelated plot threads mid-story.
- **Complete the story before reviewing:** After the learner translates each scene, `[SYSTEM]` sends the next scene until the final scene finishes *(if a `Pre-A1 → A2` learner asks for 1–2 stuck phrases, give a 1-line hint in `<userLanguage>` and wait for their translation)*.
- **Display template (localize `[SYSTEM]` and scene label into `<userLanguage>`):**
```text
[SYSTEM] — Scene 1
<Cohesive 2–4 sentence passage in <userLanguage> to translate into English>
```

### 3. Post-Session Review & Polish (`[SYSTEM]` after the final scene)
1. **Step 1 — Full Inline-Corrected Story (displayed before the summary box):**
   - Stitch together the learner's entire translated story, labeled cleanly by scene (`Scene 1`, `Scene 2`, ... in `<userLanguage>`) for easy reading.
   - **Preserve all accurate learner phrases**; fix only grammar errors, meaning shifts, missed target-level structures, or unnatural L1 interference.
   - **Readable diff formatting:** Edit at the **short phrase level** using `~~wrong phrase~~` **`corrected phrase`** inline (never chop single words awkwardly).
   - **Anti-clutter rule:** If a sentence has **3 or more overlapping errors** or needs a near-complete structural rewrite, strike through the whole original clause/sentence (`~~original clause/sentence~~`) and place the bolded correction (**`corrected clause/sentence`**) immediately after.
   - *Formatting example:*
     > **Scene 1:** This morning, Ben ~~open~~ **`opened`** the store early, ~~but the machine was freeze~~ **`only to find the self-checkout machine frozen`** again.
2. **Step 2 — Quick Summary Below:**
   - Use the shared Practice post-session summary template in `SKILL.md` (in `<userLanguage>`), explaining at most the **2–3 highest-value upgrades** prioritized as: *meaning errors / missed target-level syntax → major L1 interference* (skip minor slips already fixed inline in Step 1).
   - Offer brief follow-up explanations, a clean strikethrough-free version on request, or feedback if the learner rewrites any lines.
3. **Step 3:** Update `npcMemory` concisely in `save/map-notes.json` per Part 1.3.

---

## PART 2C — `pronunciation`: Audio Story Reading (`Practice Mode`)

1. **Mandatory Audio Input Gate:** Check immediately at session start. If the current session only provides text input (no audio/voice), **stop immediately and state clearly in `<userLanguage>`** that `pronunciation` requires voice/audio input to evaluate speech.
2. **Length & Read-Aloud Flow:** Soft target of **`3–6 short passages`**, **`2–4 English sentences`** each at `targetLevel` per [cefr-framework.md](../core/cefr-framework.md) (adjust to chat requests; **never pre-lock a total count or label `1/N`** so the story closes naturally). Favor breath-friendly sentence rhythm, avoid unnecessary tongue-twisting proper nouns, and maintain continuity via `Recap-Before-Next` from Passage 2 onward.
3. **Passage-by-Passage Coaching Loop:**
   - `[SYSTEM]` sends one English passage at a time *(localize `[SYSTEM]` and labels into `<userLanguage>`)*:
```text
[SYSTEM] — Passage 1 (Reference Level: <targetLevel>)
<2–4 sentence English passage for the learner to read aloud via Audio>
```
   - The learner records/speaks the passage → `[SYSTEM]` listens to the Audio and responds concisely (in `<userLanguage>`) after each turn with at most **2–3 high-impact points** across the 2 Primitives:
     - **`pronunciation-prosody`:** Hard-to-recognize words, dropped final consonants, misplaced word stress, or confusable sound pairs (with brief, practical articulation tips).
     - **`fluency-listening` *(Fluency only)*:** Awkward mid-phrase hesitations breaking `chunking`, or choppy pacing.
   - The learner may re-read 1–2 corrected sentences for confirmation, or reply `"Next"` (in `<userLanguage>`) to advance until the story ends.
4. **Post-Session Summary (`[SYSTEM]`):** Use the shared Practice summary template in `SKILL.md` (in `<userLanguage>`), grouping only the **1–2 most frequent sound or rhythm patterns** across the entire story (do not re-list every turn-by-turn note), then update `npcMemory` per Part 1.3.
