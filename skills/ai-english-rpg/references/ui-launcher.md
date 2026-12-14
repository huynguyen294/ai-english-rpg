# Visual UI Launcher (`ui-launcher`)

Workflow to open the visual UI (Maps, Profile, Guide) when requested by the learner, or to create `./index.html` when [setup-repo.md](./core/setup-repo.md) initializes a Local Disk learning space.

- **Read-only interface (`read-only`):** The UI App is deployed at `https://english-game-ui.huynguyen2942000.workers.dev/`, receives `schemaVersion: 2` data from the host wrapper via `postMessage` (`APP_READY` / `REQUEST_SYNC` ↔ `SYNC_DATA`), and never modifies `save/*.json` files.
- **Zero dependency on existing save files:** If `profile.json` or `progress.json` does not exist yet, the UI App still opens at default `Pre-A1` with default settings so the learner can browse Maps, pick events, and practice normally.

## 1. Mode A: Local Disk (IDE / CLI)

1. **Locate the learner's workspace** containing `./save/` (defaults to the active workspace or a learner-specified directory).
2. **Create or update `./index.html` alongside `./save/`** using the exact HTML template in Section 3 (`APP_URL = 'https://english-game-ui.huynguyen2942000.workers.dev/'`, `INLINE_DATA = null`). If `./index.html` already exists and matches the current template, do not overwrite it unless the learner asks to update.
3. **Do not force JSON pre-creation:** If `./save/profile.json` or `./save/progress.json` is absent, the wrapper handles HTTP 404 gracefully and passes `null` to the UI App so it renders at default `Pre-A1`.
4. **Instruct the learner to run a minimal static server** in the directory containing `./index.html`. Never open the file directly via `file://` (browsers block `fetch('./save/...')`), and always bind to `127.0.0.1` or `localhost` to match the UI App's allowed origins:
   - Python 3: `python3 -m http.server 8080 --bind 127.0.0.1`
   - Node.js: `npx --yes serve -l tcp://127.0.0.1:8080 .`
5. **Open `http://127.0.0.1:8080` in a browser** *(for local UI development, override the target app URL via `?app=http://localhost:5173`)*. After saving new progress to `./save/` via chat, simply refocus the open browser tab for automatic re-sync.

## 2. Mode B: Gemini Web (`Notebook-Only Gate`)

1. **Enforce the Notebook gate:** If the session is outside a Notebook, stop immediately and ask the learner to open their English-learning Notebook first (per [storage-protocol.md](./storage-protocol.md)).
2. **Read `profile.json` and `progress.json`** from the current Notebook (`map-notes.json` is not needed):
   - If an existing file has invalid JSON syntax or `schemaVersion` != `2`, stop and report clearly so the learner can fix it first; never embed broken payloads.
   - If `profile.json` and/or `progress.json` is missing from the Notebook, assign `null` to the corresponding key in `INLINE_DATA` (e.g., `var INLINE_DATA = { profile: null, progress: null };`). The UI App will open at default `Pre-A1` with default settings so the learner can browse Maps and practice normally without creating files upfront.
3. **Output a single self-contained `html` code block** based on Section 3: keep production `APP_URL` unchanged and replace `var INLINE_DATA = null;` with a valid JSON object literal `var INLINE_DATA = { profile: <actual JSON or null>, progress: <actual JSON or null> };` (no comments or Markdown markers inside the object) so the learner can launch it directly via **Gemini Web Preview / Canvas**.
4. **Remind the learner after output:** The Canvas HTML is a point-in-time snapshot. After finishing a `Test Mode` exam or updating `profile.json` / `progress.json` in the Notebook, ask to reopen the visual UI to receive an updated HTML snapshot.

## 3. Self-Contained HTML Wrapper Template (1:1 Parity with `host/index.html`)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>English Learning Game — Host</title>
    <style>
      *,
      *::before,
      *::after {
        box-sizing: border-box;
      }

      html,
      body {
        margin: 0;
        padding: 0;
        width: 100%;
        height: 100%;
        overflow: hidden;
      }

      #app-frame {
        display: block;
        width: 100vw;
        height: 100vh;
        border: 0;
      }
    </style>
  </head>
  <body>
    <iframe
      id="app-frame"
      title="English Learning Game"
      allow="clipboard-write"
    ></iframe>
    <script>
      (function () {
        // === HOST CONFIG ===
        // Production UI App URL (override with ?app=... during local dev).
        var APP_URL = 'https://english-game-ui.huynguyen2942000.workers.dev/';
        // Gemini Web Canvas inline save payload: { profile: {...}, progress: {...} }
        // Leave null on Local Disk to auto-fetch ./save/profile.json and ./save/progress.json.
        var INLINE_DATA = null;

        var frame = document.getElementById('app-frame');
        if (!frame) {
          return;
        }

        function resolveTargetUrl() {
          var params = new URLSearchParams(window.location.search);
          var requested = params.get('app');
          if (requested) {
            try {
              var parsed = new URL(requested);
              var isLocalHttp =
                parsed.protocol === 'http:' &&
                (parsed.hostname === 'localhost' || parsed.hostname === '127.0.0.1');
              if (parsed.protocol === 'https:' || isLocalHttp) {
                return parsed.toString();
              }
            } catch {
              // Ignore malformed ?app= and fall back to APP_URL / local dev.
            }
          }

          if (typeof APP_URL === 'string' && APP_URL.trim()) {
            return APP_URL.trim();
          }

          var defaultHost =
            window.location.hostname === '127.0.0.1' ? '127.0.0.1' : 'localhost';
          return 'http://' + defaultHost + ':5173';
        }

        var targetUrl = resolveTargetUrl();
        var appOrigin = new URL(targetUrl).origin;
        frame.src = targetUrl;

        async function readJsonFile(relativePath, fileName) {
          try {
            var response = await fetch(relativePath, { cache: 'no-store' });
            if (response.status === 404) {
              return { data: null, error: null };
            }
            if (!response.ok) {
              return {
                data: null,
                error: {
                  file: fileName,
                  reason: 'fetch-error',
                  message: 'HTTP ' + response.status,
                },
              };
            }

            var raw = await response.text();
            try {
              return { data: JSON.parse(raw), error: null };
            } catch {
              return {
                data: null,
                error: { file: fileName, reason: 'invalid-json' },
              };
            }
          } catch (err) {
            return {
              data: null,
              error: {
                file: fileName,
                reason: 'fetch-error',
                message: err instanceof Error ? err.message : 'Network error',
              },
            };
          }
        }

        function postSyncPayload(payload) {
          if (!frame.contentWindow) {
            return;
          }
          frame.contentWindow.postMessage(
            {
              type: 'SYNC_DATA',
              schemaVersion: 2,
              payload: payload,
            },
            appOrigin,
          );
        }

        async function syncSaveFiles() {
          if (!frame.contentWindow) {
            return;
          }

          if (INLINE_DATA && typeof INLINE_DATA === 'object') {
            postSyncPayload({
              profile:
                INLINE_DATA.profile !== undefined ? INLINE_DATA.profile : null,
              progress:
                INLINE_DATA.progress !== undefined ? INLINE_DATA.progress : null,
              errors: [],
            });
            return;
          }

          var results = await Promise.all([
            readJsonFile('./save/profile.json', 'profile.json'),
            readJsonFile('./save/progress.json', 'progress.json'),
          ]);

          var errors = [];
          if (results[0].error) errors.push(results[0].error);
          if (results[1].error) errors.push(results[1].error);

          postSyncPayload({
            profile: results[0].data,
            progress: results[1].data,
            errors: errors,
          });
        }

        frame.addEventListener('load', function () {
          void syncSaveFiles();
        });

        window.addEventListener('message', function (event) {
          if (event.origin !== appOrigin || event.source !== frame.contentWindow) {
            return;
          }
          if (!event.data || typeof event.data !== 'object') {
            return;
          }
          if (
            event.data.type === 'APP_READY' ||
            event.data.type === 'REQUEST_SYNC'
          ) {
            void syncSaveFiles();
          }
        });

        window.addEventListener('focus', function () {
          if (!INLINE_DATA) {
            void syncSaveFiles();
          }
        });

        document.addEventListener('visibilitychange', function () {
          if (!document.hidden && !INLINE_DATA) {
            void syncSaveFiles();
          }
        });
      })();
    </script>
  </body>
</html>
```
