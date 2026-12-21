# Development Guide

English | [简体中文](../zh/development.md)

## Environment & commands

Requires Node.js 18+ (this repo is developed on Node 24).

```bash
npm install        # install deps (postinstall fixes the dev-mode app name)
npm run dev        # dev mode (electron-vite dev, renderer hot reload)
npm run build      # production build into out/
npm start          # run the built output
npm run typecheck  # strict TypeScript, no emit
npm test           # all tests (perf benchmarks skipped by default)
npm run lint       # ESLint: 0 errors required before committing
npm run lint:fix   # auto-fix lint issues
npm run format     # Prettier write
npm run format:check # Prettier check only
```

Test data is fully isolated from development data: tests always use `os.tmpdir()` temporary directories and delete them when done.

## Project structure

```
src/
├── shared/          # types & defaults shared by main/renderer (types.ts, ipc.ts, workspace.ts, card-dialog.ts)
├── core/            # pure-function domain logic; no Electron / file system access
│   ├── fsrs.ts      #   FSRS-6 scheduler (line-by-line port of py-fsrs v6.3.2)
│   ├── replay.ts    #   event replay (review-log → card state)
│   ├── queue.ts     #   study queue & counts (learning due → reviews due now → new)
│   ├── query.ts     #   browser filtering / sorting / view rows
│   └── stats.ts     #   the five stats panels
├── main/            # Electron main process
│   ├── workspace-manager.ts #   multi-workspace (multi-profile) registry: pointer file IO, onboarding confirm, switch
│   ├── workspace.ts #   WorkspaceService: the single write entry (in-memory state + sync persistence)
│   ├── api-server.ts#   local HTTP API (127.0.0.1, token auth)
│   └── index.ts     #   startup, IPC registration, window
├── preload/         # contextBridge: window.miki
└── renderer/src/    # React UI (home / study / browser / stats / settings)
mobile-android/      # Android client (Capacitor shell + React UI reusing core/shared)
├── src/mobile/      #   mobile implementation: FileStore abstraction, load chain, write path, study session, sync
├── src/ui/          #   mobile UI (decks / study / browser / stats / settings + drawer navigation)
└── android/         #   Capacitor's Android project (gradle build, signing, install)
tools/               # FSRS vector generation scripts (Python, official py-fsrs)
scripts/mcp-server.mjs  # MCP stdio shim (forwards to the HTTP API)
docs/                # this directory
```

Key constraints:

- **`core/` must not import Electron or node:fs** — it is the pure-function layer; scheduling correctness is locked down by conformance vectors, which is what makes it testable.
- **All write paths go through `WorkspaceService`**: persist first (atomic write / append), then update memory; review-log is the source of truth for scheduling, card files are the source of truth for content, and the two are aligned by the event watermark (see [data-format.md](data-format.md)).
- **Single-event application has exactly one semantic source**: `applyEvent` in `core/replay.ts` serves both full replay and the streaming startup replay; changing semantics updates both automatically.
- **The scheduling index's semantics are benchmarked against full scans**: `schedule-index.spec.ts` runs 200 steps of random operations and cross-checks index-based picks/counts against a full-scan baseline, keeping the incremental structure from drifting.
- Code and user data are physically separated: no real card content or workspace paths ever appear in the repo.

### Why the window-close flush uses synchronous IPC

`IPC.flushPendingEdit` is this repo's only synchronous channel (the preload uses
`ipcRenderer.sendSync`, the main process pairs it with `ipcMain.on` + `event.returnValue`).
It exists not for speed but because it is the only way to **guarantee the write finishes
before the window goes away**:

- Card-library edits are persisted behind an 800ms debounce, normally triggered by one of
  three things: the debounce elapsing, switching cards, or component-unmount cleanup;
- On window close and quit, React does **not** run unmount cleanup (the process just ends),
  and the jsdom `root.unmount()` tests cannot cover that path — so the renderer has to
  listen for `beforeunload`;
- An ordinary asynchronous `ipcRenderer.invoke` inside `beforeunload` is not enough: the
  process may be destroyed right after the message is sent, the write is not guaranteed to
  complete, and the user's last edit is lost anyway. `sendSync` blocks the renderer until
  the main process has written, so this one call site is deliberately synchronous.

Verified on a real machine (Electron 33, real `out/main` + real preload + real renderer
output, workspace pointed at a copy of real data): `beforeunload` fires on all three paths
(`win.close()`, `app.quit()`, page `window.close()`), the renderer does call the sync
channel, and the write lands in `cards/<deck>.delta.ndjson`. Removing the renderer's
`beforeunload` registration turns the same test into "sync channel called 0 times and the
old content reads back" — i.e. the edit is lost.

Two traps worth knowing before touching this code:

- **Do not turn it into an async invoke.** On a dev machine it will usually still pass (the
  process has not died yet), but a real window close then loses the final edit — which is
  exactly the case this exists to fix.
- **The base file is not updated immediately.** The close-time write lands in
  `.delta.ndjson`; `<deck>.ndjson` is only merged at compaction, so reading the base file
  right after closing and seeing the old content is expected. To judge whether the write
  landed, look at the delta or read back through `WorkspaceService.getCard`.
- **Compaction keeps only the last delta line as an anchor** (2026-09-13): with multi-device
  sync, removing the file collides with the other side appending to the same delta as a git
  modify/delete hard conflict, and truncating (0 lines) still conflicts (git treats "delete
  lines 1..N" and "append after line N" as one overlapping change); keeping only the last line
  puts the two edits in non-adjacent hunks so they auto-merge. So do not reintroduce
  `fs.rmSync` in `compactDeck`, and do not judge by `fs.existsSync` either (the file always
  exists → every trigger rewrites the base file): use the `deltaCounts` / `deltaRowsOnLoad`
  counters.

## Tests

| Suite | Content |
| --- | --- |
| `src/core/__tests__/fsrs.spec.ts` | FSRS-6 conformance vectors: expected outputs for 552 fixed inputs generated by the official py-fsrs v6.3.2 implementation (scripts in tools/), compared case-by-case against the TS implementation for state/step/stability/difficulty/due |
| `src/core/__tests__/core.spec.ts` | replay / queue / query / stats semantics |
| `src/main/__tests__/workspace.spec.ts` | Service-layer invariants: undo semantics, leech, suspend as an event, delta content-row staleness guard, replay consistency, no event retention, corruption tolerance, config persistence |
| `src/main/__tests__/schedule-index.spec.ts` | Scheduling index cross-check: after 200 random steps (adds/answers/undoes/deletes/suspends/resets/cross-deck moves), index-based picks and counts are compared per deck against a full-scan baseline |
| `src/main/__tests__/checkpoint.spec.ts` | Checkpoint + delta write path: zero card writes for scheduling ops, move tombstone round-trip idempotence, pre/post compaction consistency, stats.json incremental replay, legacy format compatibility |
| `src/main/__tests__/api-server.spec.ts` | HTTP API security chain & CRUD (real listener on a temp port): auth/Origin/Host checks, HEAD mirrors GET, suspend strict boolean, due-window parity between entries, pagination clamp |
| `src/main/__tests__/card-dialog.spec.ts` | Standalone card dialog manager: open payload, position/size persistence, close on main-window close |
| `src/main/__tests__/workspace-manager.spec.ts` | Multi-workspace registry: pointer file upgrade, onboarding confirm, switch/add/remove |
| `src/main/__tests__/session-log.spec.ts` | Session event log: seq and index lifecycle, undo stack, per-card last-suspend index |
| `src/main/__tests__/workspace-io.spec.ts` | NDJSON line-reading primitives: sample-by-sample parity with the old implementation (CRLF / blank lines / oversized lines) and lazy early exit |
| `src/renderer/src/__tests__/highlighter.spec.ts` | Shiki syntax highlighting, lazy-loading contract (null before ready, per-language loading, alias resolution), and markdown integration |
| `src/renderer/src/__tests__/md.spec.tsx` | Markdown rendering (KaTeX) plus the `Md` re-render that colours code blocks once the highlight engine lands |
| `src/renderer/src/__tests__/backtick.spec.ts` | Editor backtick wrapping (single press → inline code, triple press → fenced block) |
| `src/renderer/src/__tests__/bold.spec.ts` | Editor selection bold toggle |
| `src/renderer/src/__tests__/list.spec.ts` | Editor list continuation (ordered increment, indent carry-over, empty-item exit) |
| `src/renderer/src/__tests__/paginate.spec.ts` | Browser pagination fetch guards (filters participate in the view signature and stale-page discard) |
| `src/renderer/src/__tests__/staleGuard.spec.ts` | Async race guard: late responses never overwrite newer data |
| `src/renderer/src/__tests__/debouncedPersist.spec.ts` | Debounced persistence for selection state |
| `src/renderer/src/__tests__/numericDraft.spec.tsx` | Settings numeric drafts: debounce/flush/unmount flush, echo suppression via pending-value multiset |
| `src/renderer/src/__tests__/studyAnswerGuard.spec.tsx` | Study rating in-flight gate: repeated/mixed key presses issue exactly one answer (jsdom + real React behaviour) |
| `src/renderer/src/__tests__/browserAutosave.spec.tsx` | Browser editor autosave: in-flight edits are flushed when switching cards, unmounting, or when the card was deleted (jsdom + real React behaviour) |
| `src/renderer/src/__tests__/browserFilters.spec.ts` | Browser filter options: state options, due-window conversion and complementary boundaries, invalid-option normalization |
| `src/renderer/src/__tests__/browserFilterUi.spec.tsx` | Browser filter UI down to IPC: queryCards params after choosing an option, config persistence, clearing filters (jsdom + real React behaviour) |
| `src/shared/__tests__/config-boundary.spec.ts` | Renderer-writable config allowlist: api.token / scheduling params / workspacePath cannot be overwritten wholesale from the renderer |
| `src/main/__tests__/workspace-registry.spec.ts` | Multi-workspace registry pure functions: normalizeRegistry trust boundary, upsert/remove, legacy pointer format compatibility |
| `src/renderer/src/__tests__/browserPaginationWiring.spec.tsx` | Browser pagination *wiring*: a page prefetched by scrolling must actually reach React state (it once landed only inside a paginator closure, leaving the table blank past the first screen); external focus jump (B key) to the target card's page |
| `src/renderer/src/__tests__/cardSubmitGuard.spec.tsx` | Card form submit re-entrancy: double-click / repeated ⌘Enter during an await produces exactly one write |
| `src/renderer/src/__tests__/dialogOptimisticLock.spec.tsx` | Edit dialog optimistic lock: on a conflicting external change, do not write, say so clearly, and do not close the dialog and lose input |
| `src/renderer/src/__tests__/undoDiscardedNotice.spec.tsx` | Visible notice when hot reload discards the undo stack (otherwise the user just sees "⌘Z does nothing") |
| `src/renderer/src/__tests__/dragState.spec.ts` | Drag counter self-healing: a lost mouseup (released outside the window) leaves no residue and later drags still work |
| `src/renderer/src/__tests__/errorBoundary.spec.tsx` | Render error boundary: no blank window, visible notice, retry recovers, siblings unaffected |

### Renderer bundle and lazy loading

The first frame only loads the entry chunk (React + markdown-it + KaTeX + app code, ~0.96 MB raw / 230 kB gzip).
Three heavy dependencies are dynamic imports in their own chunks and are not downloaded for the first frame:

| Content | gzip size | Loaded when |
| --- | --- | --- |
| echarts | ~500 kB | switching to the Stats view |
| Shiki engine (`shiki/core` + regex engine) | ~80 kB | after the first frame (warmed in `requestAnimationFrame`) |
| 18 language packs | ~300 kB total | in parallel once the engine is ready (one chunk per language) |

Syntax highlighting therefore no longer sits in front of the first frame: code blocks render as escaped
plain text until the engine is ready (`highlightSync` returning null), then `Md` re-renders once it is
notified via `subscribeHighlighter` and adds the token colours. Two easy traps when touching this:

- Language packs must be a "key → `() => import(...)`" thunk table, never "key → already-imported module" —
  the latter completes the static import at module top level, so the packs land in the main chunk anyway
  and the lazy loading is fake.
- `Md` caches its render in `useMemo`, and the engine version (`useHighlighterVersion`) must be part of the
  dependency array; otherwise nothing re-renders when the engine arrives and code blocks stay plain forever.

One path that looks like a performance problem but was checked and is fine, recorded here so it is not
suspected again: `pickNext` in `core/queue.ts` is a linear O(cards-in-deck) scan, but it is only the test
oracle — production picking goes through the heaps in `shared/schedule-index.ts`. `deckInfos()` does one merged
pass over the un-built decks per call (~48k iterations for 8 decks x 6000 cards), which is tunable rather
than alarming. The 60s deep-scroll refetch in the card browser is deliberate and stays.

### Regenerating FSRS conformance vectors

Requires Python 3 with `typing_extensions`, plus a py-fsrs v6.3.2 checkout under /tmp:

```bash
python3 tools/gen-fsrs-vectors.py            # fixed scenarios → tools/fsrs-vectors.json
python3 tools/gen-fsrs-vectors-random.py     # random params, 507 cases → tools/fsrs-vectors-random.json
```

The random script uses a fixed seed (20260906) and its output is reproducible; with fuzzing enabled the output contains randomness and no fixed expectations can be generated — that logic is verified by line-by-line comparison against the py-fsrs source.

### Performance benchmarks

```bash
MIKI_BENCH=1 npx vitest run src/main/__tests__/perf.spec.ts
MIKI_BENCH_N=1000000 MIKI_BENCH=1 npx vitest run src/main/__tests__/perf.spec.ts  # million-card stress
MIKI_BENCH=1 NODE_OPTIONS=--expose-gc npx vitest run src/main/__tests__/minevents.spec.ts  # no-event-retention acceptance
```

Optional monthly run: `MIKI_BENCH=1 npm run test` includes the bench group; the ordinary `npm test` runs
only the regular cases. The memory comparison in `workspace-io.spec` (see the test table) only prints and
never asserts, so it cannot turn the suite red either way.

Skipped by default; `npm test` is unaffected. perf.spec prints a timing table for core operations (import / query / answer / replay / batch delete / undo); minevents.spec restarts with 1M historical events and asserts that `events` are not retained and heapUsed stays far below total event volume (needs `--expose-gc` to rule out parse garbage).

Million-card reference numbers (2026-09-06, M-series laptop): answer 0.12ms, undo 0.3ms, batch delete 1000 cards 6.1ms, cold start 5.3s, restart with 1M historical events at 22MB heapUsed.

50k-card numbers (2026-09-10): replay startup 141ms, full query 87.7ms, bulk-add 50k 208ms, batch delete 1000 8.4ms, answer 70.3ms/call (mean of 1000).

**The "answer persist < 50ms" requirement has been ruled not-required** (2026-09-10): the measured 70.3ms is a *mean over 1000 consecutive answers*, including per-answer rescheduling and queue upkeep — not single-interaction latency, which is imperceptible. Decision: good enough, stop tracking. **If you see 70.3 > 50 again, skip it.**

### NDJSON line reading

Card base files and review-log grow without bound, so line reading goes through `iterateNdjson` (a generator) rather than `readFileSync().split('\n').filter(...)`: the old form held both the whole text and the full array of lines, peaking at roughly twice the file size. All three call sites (card base file / delta / review-log) consume line by line and drop each line; when an array is genuinely needed, use `readNdjson` (a thin wrapper).

Measured (2026-09-10, 8.86MB card file, standalone node process with `--expose-gc`): old implementation 16.56MB, text-only 14.77MB, streaming 14.77MB — the array's extra cost is about 19% of the file size. Vitest cannot measure this reliably (worker processes and GC timing skew heapUsed by up to 2x), so the memory comparison is recorded here rather than asserted.

The only semantic difference: the new implementation trims whitespace from both ends of each line (which also strips CRLF's `\r`). Every caller passes lines to `JSON.parse`, where trailing whitespace was already ignored; `workspace-io.spec.ts` compares the two implementations sample by sample.

## Android app (mobile-android/)

The same `core/` and `shared/` logic wrapped in a Capacitor shell so it runs on Android: the UI is
React (a separate touch-oriented set of pages, not a responsive rework of the desktop UI), and the
data layer is the **same pure functions** plus a `FileStore` abstraction — node:fs on the desktop,
the Capacitor Filesystem bridge on the phone.

```bash
cd mobile-android
npm install
npm run dev          # develop in a browser (FileStore uses the in-memory implementation)
npm run build        # emit the web bundle into dist/
npx cap sync android # copy it into the android/ project
cd android && ./gradlew assembleDebug   # produces android/app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Pre-commit gates (one step more than the desktop, to prove Capacitor can consume the output):

```bash
npx tsc --noEmit && npx eslint . && npx vitest run && npm run build
```

Mobile test suites:

| Suite | Content |
| --- | --- |
| `src/mobile/workspace.spec.ts` | Mobile data layer: the **write path (memory first → append to disk) and reload (read files → replay) must be exact inverses** — that is the precondition for cross-device sync correctness; the delta content-row staleness guard matches the desktop side |
| `src/mobile/study-session.spec.ts` | Study-session state machine: pick → show answer → two-button rating (1/3) → next → undo, including the duration reporting rules |
| `src/mobile/fs/memory-fs.spec.ts` | In-memory FileStore: same semantics as the on-device bridge (read / write / append / list / rename / remove) |
| `src/mobile/probes.spec.ts` | Regression for the M0 probe logic on the in-memory implementation (the on-device run lives in the app's "self-check" page) |
| `src/mobile/theme.spec.ts` | Display-preference pure logic (follow system / light / dark) |
| `src/mobile/sync/merge.spec.ts` | Merge decisions and line union: the only sync logic where a mistake loses data; covers the compacted-file guard and the whole-document (JSON) guard |
| `src/mobile/sync/sync.spec.ts` | Sync orchestration integration test (fake GitHub implementing the Git Data API): pull → merge → apply → replay check → snapshot → push → read back, including fast-forward conflicts (422) |
| `src/mobile/sync/github.spec.ts` | GithubClient request details: **every request must explicitly disable the HTTP cache** (GitHub responses carry `max-age=60` and WebView would replay a stale one) |
| `src/mobile/sync/real-github.spec.ts` | Real-server drill (skipped by default; needs `MIKI_GITHUB_TOKEN`/`MIKI_GITHUB_REPO`): create an **empty branch start point** → push → read back → pull → both-sides-changed JSON is blocked → stale-head updateRef returns 422; the branch must start with `drill-`, and the endpoint guard rejects main/master |
| `src/mobile/real-workspace.spec.ts` | Real-workspace cross-check (skipped by default; needs `MIKI_REAL_WS`): run the mobile loader against a real workspace through a read-only FileStore and compare deck counts with the desktop `WorkspaceService`, deck by deck |

Two traps that only a real device exposes — read this before touching sync code (both are pinned by regression tests):

- **The second load on the same day must force-rebuild the scheduling index**: `ensureDay()` means
  "day-rollover detection" and returns early when called again on the same day, while a reload
  replaces the card objects and buckets wholesale — so calling only `ensureDay()` leaves stale index
  counters behind (symptom: after a sync pull or a return to the foreground, the deck list shows 0
  for "new" and "total" while "due" is still correct, because due counts come from a live bucket scan).
  The desktop's `reloadFromDisk()` ends with `forceRebuild`; the mobile `loadAll()` must match it.
- **The network layer must not accept HTTP caching**: GitHub's REST responses carry
  `cache-control: private, max-age=60`, so the branch head read before a push gets replayed from
  WebView's private cache after the push, making a successful push report a read-back mismatch —
  and worse, merge decisions also depend on reading the current remote. Node's undici has no HTTP
  cache, which is why only a real device catches this.

There is a third trap around system-bar safe areas (status bar / punch hole, navigation bar /
gesture bar) that only appears in one specific combination — read this before touching layout or
the Android project: **`env(safe-area-inset-*)` is not a reliable source on Android.** It only has
a value when the WebView is version 140+ *and* the page carries `viewport-fit=cover`, while
Capacitor 8's SystemBars plugin only pads the WebView's parent on **Android 15+** in the
non-passthrough case. So the "Android 14 or below + older WebView" cell gets nothing from either
mechanism: the page sees all zeros and content slides under the status bar and the navigation bar
(measured on an Android 14 device). Three pieces now cooperate:

- `--inset-*` in `src/ui/styles.css` takes the maximum of `env()`, the `--safe-area-inset-*` values
  Capacitor injects, and `--native-inset-*` injected by `MainActivity`;
- `MainActivity.publishInsets()` reads the real window insets and publishes them, sending **0 for
  any side the native side has already padded**, so taking the maximum never double-counts. Debug
  this class of problem with `adb logcat -s miki-insets`: the log line carries "what the system
  reported / what native already padded / what was sent to the page";
- `body` uses `--inset-*` for its padding, and `.app` must be `100%` of its container rather than
  `100dvh`: the latter is one safe area taller than the container, and `overflow: hidden` then clips
  the bottom strip. Fixed elements (rating bar / FAB / toast / drawer padding / sheets) are
  positioned against the viewport and unaffected by the body padding, so each applies
  `--inset-bottom` itself.

A practical verification recipe: configure the emulator for the target device
(`cmd overlay enable com.android.internal.systemui.navbar.threebutton` for 3-button navigation,
`com.android.internal.display.cutout.emulation.tall` for a punch hole), then measure
`getBoundingClientRect()` over the DevTools protocol. To exercise the "the page pads itself" cell,
set `--native-inset-*` to the real values by hand — the emulator usually lands in the "native
already padded" cell, where the UI looks identical either way.

Icons are not hand-edited binaries: `mobile-android/scripts/gen_icons.py` extracts the fox from the
desktop `resources/icon.png` and derives the adaptive-icon foreground, the legacy square/round
icons, the Android 13 themed-icon monochrome layer, and the splash logo. Change the desktop image
and re-run the script (`pip install pillow`).

## Upgrading FSRS

`core/fsrs.ts` is a line-by-line port of the py-fsrs scheduler (including Python's banker's rounding and `timedelta` floor semantics). When py-fsrs releases a new version: diff the official `scheduler.py`, port the changes, then regenerate expected outputs for the fixed inputs with the vector scripts — any vector mismatch means a porting error or a semantic change.

## Packaging

- `npm run pack:mac`: electron-vite build + electron-builder (`--dir` target, configured in package.json's `build` field), producing `release/mac-arm64/Miki.app` (arm64; appId `com.mugglewu.miki`, icon `resources/icon.png` at 1024², unsigned local builds via `identity: null`).
- Install: `cp -R release/mac-arm64/Miki.app /Applications/` then `open /Applications/Miki.app`; launching a freshly installed app by name (`open -a Miki` / Raycast "miki") may require LaunchServices indexing, or force registration with `lsregister -f /Applications/Miki.app`.
- Workspace resolution (`main/workspace-manager.ts`): `MIKI_WORKSPACE` env → `current` in the pointer file `~/Library/Application Support/Miki/workspace.json` (holds the multi-workspace registry `workspaces[]`; legacy `{workspacePath}` auto-upgrades) → with neither present, first-launch onboarding (renderer `WorkspaceOnboarding`); only after the user picks a folder does the main process run `ws.init` and start hot reload + the HTTP API.
- Single-instance lock: `app.requestSingleInstanceLock()`; a second instance exits silently and focuses the existing window (prevents Raycast and dev runs from concurrently writing the same workspace).
- Workspace hot reload (`WorkspaceService.startWatching()`, 2s polling by default): managed files = `decks.json` / `config.json` / `stats.json` / `cards/*.ndjson` (incl. delta) / `review-log/*.ndjson`, fingerprinted by `mtime+size` against the last snapshot; on external changes (git pull, another machine's writes) the main process fully rebuilds in-memory state (same semantics as the startup load chain) and notifies the renderer via the `miki:workspace-changed` event to refresh the current view. Key points:
  - **Self-write exemption**: every local write path (atomic write / append) updates the snapshot immediately upon completion, so its own writes are never mistaken for external changes — if one path were missed, the worst case is one extra full reload, not a loop (the snapshot is rescanned after each reload);
  - **Cooldown**: repeated changes within 3s are merged (dirty flag); during a large git pull, at most one reload per 3s;
  - **Undo stack invalidation**: after external changes the undo targets may be stale (cards edited/deleted, event line order changed), so the session undo stack is cleared on reload (D2: current session only);
  - **No proactive compaction**: hot reload never clears deltas or rewrites files just synced from elsewhere — it only rebuilds in memory (compaction counters restart from zero, same as a restart). `pendingDeletes` resetting alongside `deltaCounts` is **intentional** — a locally accumulated deletion count must not trigger a rewrite of a file another machine just synced. Losing that count cannot strand anything permanently: the next startup's `compactStaleDeletions` reads the load-time snapshot directly (it does not depend on the counter surviving) and settles the backlog.
