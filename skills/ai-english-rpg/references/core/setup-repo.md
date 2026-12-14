# Personal Learning Space Setup (`setup-repo`)

**Optional** command run only when the learner explicitly asks to pre-initialize their learning workspace (never required before playing; if files are absent, the system uses Level 0 defaults in memory and creates files only on first write). Always follow [references/storage-protocol.md](../storage-protocol.md).

## Clean Initialization Flow (Default Level 0 / `Pre-A1` Across All Skills)

1. **Determine storage target:**
   - **Local Disk (IDE / CLI):** Initialize inside the active workspace (or learner-specified directory), creating `./save/` (3 JSON files) and `./index.html` alongside `./save/`.
   - **Gemini Web (`Notebook-Only Gate`):** Verify the chat is inside a Notebook (if outside a Notebook, stop and ask the learner to open one first). Initialize only the 3 JSON sources in the Notebook (do not create `index.html`; use [references/ui-launcher.md](../ui-launcher.md) when the learner wants the visual UI).
   - Never overwrite valid existing `schemaVersion: 2` JSON files or a valid current `./index.html`; if an existing JSON file is malformed or has `schemaVersion` != `2`, stop and report clearly so the learner can clean it up and start fresh.
2. **Create the 3 `schemaVersion: 2` JSON records at Level 0 (`Pre-A1` across all skills)** using the templates in [references/storage-protocol.md](../storage-protocol.md):
   - `profile.json` (`baseline.mode: "default-zero"`, `settings.language` set to the ISO 639-1 code matching `<userLanguage>`, `settings.testCooldownHours: 24`).
   - `progress.json` (all 6 `skillPrimitives` at `"Pre-A1"`, 4 `methods` with empty history).
   - `map-notes.json` (`byMap: {}`).
3. **Create Host Wrapper `./index.html` (Local Disk only):**
   - Load [references/ui-launcher.md](../ui-launcher.md) and create `./index.html` alongside `./save/` from its exact HTML template (`INLINE_DATA = null`; never duplicate the HTML template inside this file; never overwrite a valid up-to-date `./index.html` unless the learner requests an update).
4. **Finish by environment (respond in `<userLanguage>`):**
   - **Local Disk (IDE / CLI):** Briefly confirm `./save/` initialized at **Level 0 (`Pre-A1`)** alongside `./index.html`, mention the static-server command to open `http://127.0.0.1:8080` when viewing the visual UI (plus the option to run the **placement test** later to raise their baseline), then continue directly with the learner's request or list available Maps concisely.
   - **Gemini Web with direct write tools:** Confirm in 1 line that the 3 JSON sources were initialized at **Level 0 (`Pre-A1`)** (mentioning they can take the **placement test** or ask to **open the visual UI** on Canvas), then continue directly with the learner's request or list available Maps concisely.
   - **Gemini Web without direct write tools:** Output all 3 valid JSON blocks labeled by filename (`profile.json`, `progress.json`, `map-notes.json`) for the learner to save into the Notebook and confirm before proceeding.
