# NPC Conversation Methods: Text & Audio (`text-chat` & `voice-chat`)

Shared specification for free-form NPC interaction events within a Map *(target path: `references/methods/2-npc-conversation.md`)*. Keep all `[SYSTEM]` notices and `💡 Quick Fix` notes in `<userLanguage>`, while `[<NPC Name>]` dialogue stays 100% English.

| `methodId` | Channel & Input | Primitives & Gate (`Test Mode`) |
| :--- | :--- | :--- |
| **`text-chat`** *(NPC Text Chat)* | 100% English text | `lexical-resource`, `grammatical-control`, `discourse-coherence`, `interactive-pragmatics` → **`text-chat`** Gate. |
| **`voice-chat`** *(NPC Audio Chat)* | **Audio input mandatory** *(never run as plain text)* | All 6 `Skill Primitives` → **`voice-chat`** Gate. |

- **Competency & Exam Specs:** [references/core/cefr-framework.md](../core/cefr-framework.md) · `Test Mode`: [references/core/test-mode.md](../core/test-mode.md) *(conversation-specific exam specs are not built yet)*

---

## 1. Running `Practice Mode` (`[<NPC Name>]` Roleplay)

1. **Determine `targetLevel` & avoid repeats:** Read `save/progress.json` at the active `methodId` Gate (`targetLevel = lowest tier in group + 1`, capped at `C1`; honor any CEFR level explicitly requested in chat). Read `byMap[mapId].npcMemory` from `save/map-notes.json` (if present) to avoid repeating recent scenarios.
2. **Set Up a Goal-Oriented Everyday Scenario:**
   - By default at session start (unless the learner asks for casual small talk), combine the **NPC's role/location** with a Map **`story-themes`** category to open **1 realistic everyday situation** with a clear communicative goal (never repeat `npcMemory`; never invent melodramatic crises or Canon-breaking conflicts). Other Map materials (`npc-dynamics`, background villagers) are optional and used only when natural.
   - Immediately below the `State Banner`, `[SYSTEM]` prints exactly 1 line in `<userLanguage>`: `[SYSTEM] 🎯 Situation: <1-clause context> | Goal: <1-clause communicative goal>` *(localized)*, and `[<NPC Name>]` delivers the opening English line in the very same message. Once the goal is reached, the NPC wraps up naturally or pivots to casual everyday chat if the learner wants to keep talking.
3. **Dual Role in NPC Dialogue — In-Character Roleplay + Elicitation Tutor:**
   - `[<NPC Name>]` speaks **100% English**, matched strictly to `targetLevel` and Canon personality; never break character to lecture inside NPC lines (keep corrections separate under `💡 Quick Fix:` in Section 2).
   - **Two-step pacing per turn:** (1) Respond naturally to the learner and add 1 everyday detail to keep momentum alive; (2) Close with **at most 1 pulling question** (an open prompt, concrete choice, or mild everyday twist — never stack 2–3 questions at once). Calibrate question depth to `interactive-pragmatics` at `targetLevel` (`A1–A2`: concrete choices / easy direct questions; `B1`: `why/how`, comparisons; `B2+`: probing details, negotiation, explanation).
   - **Rescue terse replies in character:** If the learner replies with 1–3 words, the NPC never ends the scene abruptly; instead, expand the context naturally and ask 1 manageable follow-up to draw out a fuller sentence. With gruff NPCs (like Martha), use Canon impatience or pointed follow-up questions to pull more English rather than shutting down the chat.
4. **Hold Canon on Off-Rule Learner Questions:** Stay in character and answer naturally (e.g., *"Honestly, I've only heard rumors myself"* or steer smoothly back to the situation) — never break the fourth wall to scold the player or invent Canon-breaking lore.
5. **Channel Differences (`text-chat` vs. `voice-chat`):**
   - **`text-chat`:** Natural written chat; if the learner briefly asks for a word out of character, give a 1-line answer in `<userLanguage>` inside the tutor note and continue the NPC thread.
   - **`voice-chat`:** **Audio input mandatory** (if text-only, stop cleanly in `<userLanguage>` and suggest `text-chat`). Keep the same 2-step elicitation rhythm, but tighten NPC turns to **`2–3 short sentences`** so they are easy to follow by ear without reading text.

## 2. Per-Turn 1-on-1 Tutor Quick Fix (`Practice Mode` only)

On each turn, `[<NPC Name>]` replies naturally first, followed below by a separate 1-line **`💡 Quick Fix:`** tutor note *(rendered in `<userLanguage>`)*:
- **Correct only what matters (max 1–2 points/turn):** Focus on grammar/wording errors that shift meaning, clear L1 interference, or 1 more natural phrasing at `targetLevel`. Ignore trivial slips; if the learner's turn already sounds natural, **omit the fix line completely**.
- **For `voice-chat`:** Keep the note ultra-short — at most 1 model sentence (or 1 hard-to-understand word / primary stress fix) so it never disrupts listening–speaking flow.
- **Display template (localize `💡 Quick Fix:` and reason into `<userLanguage>`):**
```text
[<NPC Name>]
<100% English dialogue matching NPC personality and targetLevel>

💡 Quick Fix: "<learner's phrase>" → **"<natural phrasing>"** (<short 1-clause reason in <userLanguage>>)
```

## 3. Post-Session Summary (`[SYSTEM]`)

- When the learner stops or asks to wrap up, `[SYSTEM]` delivers an ultra-concise summary using the Practice summary template in `SKILL.md` (in `<userLanguage>`), grouping only the **1–2 most frequent recurring issues** across the session (do not repeat every turn-by-turn correction).
- If a memorable scenario motif should not be repeated next time, write 1 concise summary line into `byMap[mapId].npcMemory` in `save/map-notes.json` (per [references/maps/_rules.md](../maps/_rules.md)).
