# Map: <Display Name> (`<mapId>`)

- **`mapId`:** `<lowercase-slug>`
- **Display Name:** `<Map Name>`
- **Atmosphere & Pace:** `<1–2 concise sentences describing the setting's mood for [SYSTEM] when greeting the learner into the Map (rendered in <userLanguage>)>`
- **Available Methods (`availableMethods`):** `[...]` *(does not have to include all 4; may also list Practice-only branches like `storytelling`)*

## 1. World Anchors (Background Data)
- **Setting & Core Everyday Topics:** `<practical life topics tied to CEFR, >= 90% real-life conversational vocabulary>`
- **Main Everyday Locations (3–5 spots):**
  1. `<Location 1>` — `<role>`
- **Fixed Scenic Landmarks *(optional)*:**
  - `<Scenic Spot>` — `<role / orientation landmark>`
- **Canon Timeline & Daily Rhythms *(optional, 2–4 short lines)*:** `<resident seniority or recurring community routines for Canon reference; never recite repetitively>`

## 2. Open Map Materials *(used per `references/maps/_rules.md`)*
*(Select only blocks that fit the Map: `story-themes`, `npc-dynamics`, `guest-archetypes`. Never list fixed scripts or canned rumors.)*

- **`story-themes` (Open scenario categories — not locked to specific NPCs or spots):**
  - **<Theme Name (`<slug>`)>:** `<short description of everyday scope>`
- **`npc-dynamics` *(optional — behavioral background expressed subtly)*:** `<character pair & interaction flavor>`
- **`guest-archetypes` *(optional)*:** `<recurring visitor / open supporting roles>`

## 3. NPC Anchors

| `npcId` | NPC Name | Role & Residency | Personality / Everyday Habits | Tone & Sample Line |
| :--- | :--- | :--- | :--- | :--- |
| `<id>` | `<Name>` | `<Role (old-timer/newcomer if relevant)>` | `<Natural description of 1–2 traits or everyday habits>` | `<Tone + 1 short English sample line>` |

## 4. Map Events (Grouped by Method)
*(Create one subsection per individual Method listed in `availableMethods`; omit unsupported Methods. Never repeat rules from `_rules.md` or `Test Mode`.)*

### 4.x. `<Method Name>` (`<methodId>` *(note `Practice-only` if applicable)*)
| `eventId` | Event Name | Guide / Available NPCs | Context & Scope |
| :--- | :--- | :--- | :--- |
| `<id>` | `<Event Name>` | `[SYSTEM]` or `<Comma-separated NPC names>` | `<1 short sentence describing the event's scope within the Map>` |

## 5. Local Rules *(optional)*
*(Omit this section if using 100% defaults from `_rules.md`; otherwise keep to 2–3 lines of Map-specific rules.)*
