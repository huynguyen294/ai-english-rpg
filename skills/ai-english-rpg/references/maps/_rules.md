# Shared Map Operating Rules (`_rules`)

Common guidelines for using background data and generating scenarios from any `references/maps/<mapId>.md` file.

## 1. Core Principles & Narrative Priority
- **Prioritize a single cohesive thread:** At the start of each story or conversation, lock **1 main event thread** from 1 category in `story-themes` (freely combining any location, NPC, or visitor in the Map). **Never cram extra subplots or new characters mid-run** that dilute or break the thread.
- **Show subtly, never dump lore:** `World Anchors`, `NPC Anchors`, `npc-dynamics`, and `guest-archetypes` are **background materials** shaping how characters act and speak in fresh scenarios. Never lecture on background lore or recycle Canon history as the main plot.
- **Use materials selectively (naturalness first):** Personality traits, flaws, and `npc-dynamics` are a flexible palette, not a checklist. Activate at most **1–2 personality traits or 1 background dynamic** that fit the scene most naturally — never force everything into one story.
- **Open creativity with guardrails:** Invent completely fresh everyday situations within the Map's themes, provided there are **zero lasting consequences**, no fabricated catastrophes breaking `World Anchors`, and no permanent changes to any NPC's core personality or relationships after the session.
- **Map-specific `Local Rules` take precedence:** If a Map file includes a `Local Rules` section, let it override the default rules here.
- **Avoid repeats in Practice:** Avoid repeating recent themes or motifs recorded in `npcMemory` (`save/map-notes.json`).

## 2. How to Use Data Blocks in Map Files

| Data Block *(optional per Map)* | Role & Mandatory Guardrails |
| :--- | :--- |
| `World Anchors` *(Locations & Canon Baseline)* | **Canon lock:** Keep spatial layout and resident seniority consistent; mention only lightly when natural, never as the main storyline. |
| `story-themes` *(Open Scenario Themes)* | **Primary scenario generator:** Defines thematic scope without hard-binding NPCs or locations; AI creates fresh everyday events per run. |
| `npc-dynamics` *(Background Relationship Pairs)* | **Behavioral catalyst:** Express subtly through reactions and dialogue when NPCs cross paths; never explain the relationship explicitly or alter its baseline afterward. |
| `guest-archetypes` *(Visitors)* | **Flexible supporting roles:** One-off visitors depart after the scene and are never logged to `npcMemory`; `Recurring Visitors` may reappear without altering the fixed resident roster. |

## 3. Anti-Repeat Logging in `npcMemory`
- When `Practice Mode` updates `npcMemory` in `save/map-notes.json`, write 1 short summary line of the motif just played with a theme tag (e.g., `[daily-errands] ...`, `[weather-outdoors] ...`) so subsequent runs avoid repeating it. Never log one-off visitors into `npcMemory`.
