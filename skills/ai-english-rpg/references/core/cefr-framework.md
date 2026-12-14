# Shared CEFR Competency Framework (`cefr-framework`)

This is the **single Source of Truth** for the **6 `Skill Primitives`**, **3 Evidence Tiers**, and **CEFR level descriptors (`Pre-A1` Level 0 → `A1 → A2 → B1 → B2 → C1`)**, used consistently for level-locked content generation and competency evaluation.

---

## 1. Profile of 6 `Skill Primitives` & 3 `Evidence Tiers`

All learner progress maps to exactly **6 `Skill Primitives`**. Differences in **cognitive load** across the 4 `Methods` are tracked via **Verification Gates (`tierLevels`)** stored by CEFR level (`"Pre-A1" → "C1"`) inside each Primitive. Gates advance **independently per `Method`** so progress in one channel is never blocked by another.

| Evidence Tier (Cognitive Load) | `Method` | Competency Meaning |
| :--- | :--- | :--- |
| **Tier 1: Cued / Controlled** *(Mediation / Controlled)* | `translation` *(`<userLanguage> → EN`)*<br>`pronunciation` *(Audio Reading)* | **Foundation:** Produces target-tier vocabulary, grammar, or sounds when prompted by `<userLanguage>` text or a written model. |
| **Tier 2: Spontaneous Text** | `text-chat` *(NPC Text Chat)* | **Active Recall:** Generates ideas and retrieves target-tier vocabulary/structures independently in writing with no L1 prompt. |
| **Tier 3: Real-time Voice** | `voice-chat` *(NPC Audio Chat)* | **Live Execution:** Understands and responds naturally in real-time speech without reading text. |

### The 6 `Skill Primitives` & Observation Focus

| # | `primitiveId` | Gates (`tierLevels`) | Competency Dimension | Observation & Content Design Focus |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **`lexical-resource`**<br>*(Vocabulary & Naturalness)* | `translation`<br>`text-chat`<br>`voice-chat` | Vocabulary range & natural expression | • Target-level words, `phrasal verbs`, and `collocations` used accurately in context.<br>• Varied phrasing rather than relying endlessly on safe `A1–A2` defaults.<br>• Avoids literal word-for-word L1 translation (`L1 interference`) or unnatural collocations. |
| **2** | **`grammatical-control`**<br>*(Grammar & Sentence Structure)* | `translation`<br>`text-chat`<br>`voice-chat` | Syntactic complexity & accuracy | • Accurate use of level-appropriate structures (from simple clauses to compound, subordinate, and advanced clauses).<br>• Tense control, subject–verb agreement, and clause-level cleanliness. |
| **3** | **`discourse-coherence`**<br>*(Cohesion & Flow)* | `translation`<br>`text-chat`<br>`voice-chat` | Coherence & logical linking | • Paragraph/turn length and development appropriate for the target tier.<br>• Logical `discourse markers` (sequence, cause–effect, contrast, concession).<br>• Consistent tense and register across a passage or conversation. |
| **4** | **`interactive-pragmatics`**<br>*(Interaction & Pragmatics)* | `text-chat`<br>`voice-chat` | Task completion & pragmatic control | • Achieves the communicative goal with the NPC.<br>• Sustains interaction proactively (clarifying, proposing, negotiating, adapting to twists) with appropriate `Register`. |
| **5** | **`pronunciation-prosody`**<br>*(Pronunciation & Intonation)* | `pronunciation`<br>`voice-chat` | Intelligibility & prosody | • Clear enough to be understood immediately without guessing (native accent is never required).<br>• Preserves final consonants, stresses key words accurately, and pauses cleanly by meaning group (`chunking`). |
| **6** | **`fluency-listening`**<br>*(Speaking Fluency & Listening)* | `pronunciation`<br>`voice-chat` | Fluency & live listening comprehension | • Natural speech pace, pausing at clause boundaries rather than mid-phrase, with smooth `self-repair`.<br>• Direct audio comprehension of the NPC without text *(applies only to `voice-chat`)*. |

---

## 2. `Level-Lock` & Content Generation Rules

1. Lock **one single `targetLevel`** before generating content or evaluating output.
2. **Follow only the matching `### Level <targetLevel>` block** in Section 3 below:
   - *Do not overshoot:* Never inject vocabulary or grammar above `targetLevel`.
   - *Do not undershoot:* Clearly embody the core vocabulary, syntax, and cohesion of `targetLevel`.
3. **Read only the `Skill Primitives` belonging to the active `Method`** per Section 1 (e.g., `translation` uses only the first 3 rows: `lexical-resource`, `grammatical-control`, `discourse-coherence`).
4. **Prioritize naturalness over metrics (`Natural Pacing`):** When generating individual scenes or short turns, do not count percentages or cumulative totals across the whole piece — weave in **1–2 natural highlights** (target-level words or structures) per paragraph or turn so the story/dialogue reads smoothly and fits the NPC's voice.
5. **All phrases and anchor lines are illustrative only:** Listed words, parenthetical structures, and `Anchor Example (EN)` lines in Section 3 calibrate linguistic depth, **not a closed word list** — always vary vocabulary/structures to fit the Map context without copying example sentences mechanically.

---

## 3. CEFR Descriptors by Level (`A1 → C1`)

### Level A1
- **Anchor Example (EN — level illustration only):** *"Today the shop has no fresh bread. It is raining, so I go to another store."*
- **`lexical-resource`:** Concrete everyday nouns, verbs, and adjectives (objects, places, times, direct actions). Simple, literal phrasing; no collocations or idioms; no L1 words mixed in.
- **`grammatical-control`:** Mainly **simple clauses (`S + V + O`)**, present simple, `to be`, `can`, basic questions (e.g., `What/Where/When`).
- **`discourse-coherence`:** Links **2–3 short sentences** around one simple topic using basic conjunctions (e.g., `and, but, because, so`).
- **`interactive-pragmatics`:** Answers direct NPC questions on familiar topics; completes simple single-step transactions.
- **`pronunciation-prosody`:** Familiar words/phrases are recognizable, though the listener still has to work to guess several parts.
- **`fluency-listening`:** Speaks in short isolated chunks with frequent pauses; understands slow, clear, short single-idea NPC lines.

### Level A2
- **Anchor Example (EN — level illustration only):** *"This morning, the shop had no fresh bread left. Because it started raining heavily, I grabbed an umbrella and went down the street to pick some up."*
- **`lexical-resource`:** Familiar daily-life vocabulary, basic everyday phrasal verbs (e.g., `pick up, look for, get back, wait for`), and expressions for routines and near-future plans. Avoids literal L1 translations that obscure meaning.
- **`grammatical-control`:** Mostly clean simple sentences mixed lightly with elementary compound/complex structures (e.g., past simple, `will / going to`, comparatives/superlatives, basic `when / because / if` type 1 clauses).
- **`discourse-coherence`:** Recounts a sequence of events chronologically; uses basic sequence connectors intermittently (e.g., `first, then, after that, so, however`).
- **`interactive-pragmatics`:** Sustains short exchanges, asks simple clarification questions when unsure, and achieves routine goals (shopping, asking directions, scheduling).
- **`pronunciation-prosody`:** Generally intelligible, starting to preserve basic final consonants; occasional repetition or clarification still needed.
- **`fluency-listening`:** Produces short complete sentences with noticeable mid-phrase pauses; catches main points when the NPC speaks slowly and clearly.

### Level B1
- **Anchor Example (EN — level illustration only):** *"Although the shop wasn't busy this morning, they ran out of fresh bread earlier than expected, so I had to figure out whether the bakery nearby still had any in stock."*
- **`lexical-resource`:** Common everyday `phrasal verbs` and `collocations` (e.g., `run out of, figure out, make sense, end up, deal with`), plus expressions for opinions, cause–effect, and comparing options. Natural phrasing with limited L1 interference.
- **`grammatical-control`:** Balances simple clauses steadily with subordinate clauses (e.g., relative clauses `who/which/where`, conditionals type 1–2, contrast `although/even if`, past continuous, present perfect, basic passives).
- **`discourse-coherence`:** Coherent flow with clear opening–development–closing or point–reason–example; varied `discourse markers`; consistent tense within a segment.
- **`interactive-pragmatics`:** Proactively **asks clarifying questions**, explains/compares options, or handles 1 unexpected complication raised by the NPC; maintains basic casual/polite `Register`.
- **`pronunciation-prosody`:** Consistently intelligible despite a noticeable L1 accent; accurate word stress on most familiar vocabulary and basic phrase chunking.
- **`fluency-listening`:** Sustains longer turns using simple fillers to maintain rhythm; directly understands main ideas and details at moderate speed.

### Level B2
- **Anchor Example (EN — level illustration only):** *"Caught off guard by the sudden morning rush, the owner realized they had run out of fresh bread, leaving customers no choice but to head elsewhere despite the pouring rain."*
- **`lexical-resource`:** Nuanced `collocations` (e.g., `catch someone off guard, take for granted, play it by ear, make up for`), precise synonyms, and natural hedging/concession. Virtually free of literal L1 phrasing (`L1 interference`).
- **`grammatical-control`:** Favors varied complex structures throughout (e.g., concession `whereas/even though/despite`, advanced conditionals, flexible passives, participle clauses `V-ing / V3`, smooth reported speech).
- **`discourse-coherence`:** Links multiple paragraphs or turns smoothly with clear stance and tone using natural transitions (e.g., `on the other hand, as a result, in terms of, that said`).
- **`interactive-pragmatics`:** Negotiates, pushes back politely, proposes backup plans, and adapts smoothly to multiple NPC twists or objections; shifts `Register` naturally to match the NPC's role.
- **`pronunciation-prosody`:** Natural pronunciation and intonation; clean `chunking` across complex clauses with few stress errors that impede comprehension.
- **`fluency-listening`:** Most pauses fall naturally at **clause boundaries** (not mid-phrase), with smooth `self-repair`; keeps pace with natural conversational speed.

### Level C1
- **Anchor Example (EN — level illustration only):** *"Hardly had the morning rush subsided when the owner noticed the fresh bread had sold out; rather than turning regulars away empty-handed, he arranged a quick delivery from a partner bakery."*
- **`lexical-resource`:** Natural idiomatic expressions, precise word choice matching implication and register (casual vs. formal), concise phrasing, and subtle distinction between near-synonyms in context.
- **`grammatical-control`:** Flexibly integrates complex and advanced syntax to convey natural nuance (e.g., light inversion, cleft sentences `It was... that`, subtle subjunctive/conditionals, reduced clauses) without sounding forced.
- **`discourse-coherence`:** Tightly structured reasoning with implicit cohesion that avoids mechanical overuse of overt connectors; handles multi-layered topics or sudden perspective shifts seamlessly.
- **`interactive-pragmatics`:** Leads complex conversations, navigates sensitive or implied cues tactfully, and shifts register subtly without stiffness.
- **`pronunciation-prosody`:** Strong control of both individual sounds and expressive intonation to convey subtle nuance and emphasis.
- **`fluency-listening`:** Smooth delivery with minimal word-search hesitation; accurately grasps implied meaning, nuance, and fast colloquial speech.

*(Note: In `pronunciation` — reading a model text aloud — `fluency-listening` evaluates speaking pace, chunking, and fluency only; conversational listening comprehension is not tested.)*
