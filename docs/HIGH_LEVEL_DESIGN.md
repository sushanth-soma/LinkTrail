# High-Level Design — LinkTrail

- **Status:** Draft for implementation
- **Companion documents:** [PRODUCT_SPEC.md](PRODUCT_SPEC.md) · [LOW_LEVEL_DESIGN.md](LOW_LEVEL_DESIGN.md) · [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)

---

## 1. System in one paragraph

LinkTrail is a single Chrome MV3 extension with two runtime contexts: a background service worker
that listens to `webNavigation` and `tabs` events and commits stops to `chrome.storage.local`
through a serialized mutation queue, and a React popup that reads a view model from the worker
over a typed message contract and renders the active tab's trail. There is no content script, no
server and no network traffic. All filtering, deduplication and normalization are pure functions
in a shared navigation layer; all persistence is one versioned object under one storage key, so
the worker can be killed and restarted at any time without losing or corrupting data.

## 2. Runtime context diagram

```
                         ┌──────────────────────────────┐
                         │        Chrome browser         │
                         │  webNavigation / tabs / runtime│
                         └──────────────┬───────────────┘
                                        │ events (main frame only)
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  Background service worker — entrypoints/background.ts                      │
│                                                                              │
│   src/background/handlers.ts   →  src/navigation/{filter,classify,dedupe}    │
│                                        │                                    │
│                                        ▼                                    │
│              src/background/mutations.ts (serialized queue)                  │
│                                        │                                    │
│                                        ▼                                    │
│              src/storage/repository.ts → storage.local["linktrail:store:v1"] │
└───────────────────────────────┬──────────────────────────────────────────────┘
                                │ typed messages (src/messages/contract.ts)
                                ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  Popup — entrypoints/popup/*                                                 │
│   src/messages/client.ts → src/ui/hooks → src/ui/components → src/export/*   │
│   Blob + <a download> for Markdown (no downloads permission)                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 3. Layer map

Dependencies point downward only; nothing lower imports upward.

```
┌───────────────────────────────────────────────────────────────────────────────┐
│ entrypoints/          WXT entrypoints: background.ts, popup/index.html,     │
│                       popup/main.tsx. Wiring only, no business logic.       │
└──────────────┬──────────────────────────────┬────────────────────────────────┘
               │ background                   │ popup
┌──────────────▼──────────────┐  ┌────────────▼────────────────────────────────┐
│ src/background/             │  │ src/ui/                                     │
│  handlers.ts (listeners)    │  │  hooks/useJourney.ts                       │
│  mutations.ts (queue)       │  │  components/{JourneyList,StopRow,           │
│  lifecycle.ts (startup)     │  │    NoteEditor,Toolbar,States}.tsx          │
└──────────────┬──────────────┘  │  view-model.ts (pure mapping)               │
               │                 └────────────┬────────────────────────────────┘
┌──────────────▼──────────────┐  ┌────────────▼────────────────────────────────┐
│ src/navigation/             │  │ src/messages/client.ts (typed sendMessage)  │
│  filter.ts  classify.ts     │  │ src/export/markdown.ts (pure)              │
│  dedupe.ts  processor.ts    │  └────────────┬────────────────────────────────┘
└──────────────┬──────────────┘               │
┌──────────────▼──────────────┐               │
│ src/storage/               │               │
│  repository.ts schema.ts   │◀──────────────┘ (via message boundary only)
│  migration.ts              │
└──────────────┬──────────────┘
┌──────────────▼──────────────┐
│ src/domain/  models.ts, ids.ts        (depends on nothing)                  │
│ src/messages/contract.ts              (types only, shared)                  │
│ src/shared/errors.ts                   (types only, shared)                  │
└───────────────────────────────────────────────────────────────────────────────┘
```

**Why these seams.** `navigation/` owns the question *"is this a stop?"* and is pure, so it can be
tested from fixtures without a browser. `background/` owns *"when and how do we write?"* and is
the only context allowed to call `storage`. `messages/` is the single typed boundary, so the popup
cannot accidentally bypass the single-writer rule. `export/` and `view-model.ts` are pure
presentation helpers, so no component needs business logic.

## 4. Component responsibilities

| Component | Owns | Must not |
|---|---|---|
| `entrypoints/background.ts` | Register WXT background entry; attach all listeners once | Compute filtering/dedupe or call storage directly |
| `src/background/handlers.ts` | Translate raw browser events into typed mutation intents | Decide URL validity or create stops itself |
| `src/background/mutations.ts` | Serialize operations; read-modify-write; emit results | Interpret URL schemes or render UI |
| `src/background/lifecycle.ts` | Install/startup reconciliation and tab removal cleanup | Mutate storage outside the queue |
| `src/navigation/filter.ts` | Scheme/frame/tab eligibility predicate | Mutate anything; know about storage |
| `src/navigation/classify.ts` | Map an event kind to a source + intent (`append` vs `enrich`) | Write or read storage |
| `src/navigation/dedupe.ts` | Decide whether an intent is a repeat of the last stop | Know about browser APIs |
| `src/navigation/processor.ts` | Compose filter → classify → dedupe into a pure decision | Call storage or browser APIs |
| `src/storage/schema.ts` | Persisted shape, default value, runtime validator | Know about navigation or UI |
| `src/storage/migration.ts` | Version checks and upgrade/fallback policy | Interpret stops semantically |
| `src/storage/repository.ts` | Single-key load/save with error wrapping | Interpret domain meaning |
| `src/messages/contract.ts` | Request/response union and type map | Runtime behaviour |
| `src/messages/client.ts` | Typed `sendMessage` wrapper with error decoding | Business rules |
| `src/ui/view-model.ts` | Journey → renderable rows, current-stop marker, relative time | Mutate journeys |
| `src/ui/hooks/useJourney.ts` | Fetch state, loading/error flags, invoke commands | Call storage directly |
| `src/export/markdown.ts` | Pure Markdown serialization + escaping | Download or mutate state |
| `src/shared/errors.ts` | `AppError`, stable codes, `Result` helpers | Browser API knowledge |

## 5. Data flow

### 5.1 Navigation capture path

```
webNavigation event (frameId 0, tabId >= 0)
        │
        ▼
filter ── reject internal / unsupported scheme / subframe
        │
        ▼
classify ── { kind: 'append', source, transitionType? }
        │
        ▼
queue.enqueue(tabId, operation)
        │
        ▼
load store (storage.local.get) ── validate + migrate
        │
        ▼
dedupe against last stop (same normalized URL + time window)
        │  ├─ repeat → optionally enrich title, no new stop
        │  └─ new   → append JourneyEntry with fresh id + ISO timestamp
        │
        ▼
save store (storage.local.set)
```

`tabs.onUpdated` follows the same path but usually produces an **enrich** operation: when a title
arrives for the URL of the newest stop, only the `title` field changes. It produces an append only
as a fallback for a URL change that no `webNavigation` event covered.

### 5.2 Popup read path

```
popup opens → useJourney → client.send('journey:getActive')
        → background resolves tabs.query({ active: true, currentWindow: true })
        → repository.load() → validate → return { tabId, currentUrl, journey }
        → view-model.ts builds rows + current marker → React renders
```

### 5.3 Popup command path

```
note edit / clear / open stop
        → client.send(typed request)
        → background queue.enqueue(operation)
        → repository load → mutate → save → return updated journey
        → popup replaces local view from the response (no optimistic local writes)
```

`open stop` uses `tabs.update(tabId, { url })` from the background; the resulting navigation is
then tracked normally as its own stop.

### 5.4 Export path

```
journey → export/markdown.ts → string → Blob → URL.createObjectURL
        → <a download="linktrail-<hostname>.md">.click() → revokeObjectURL
```
Pure and popup-local; no background message and no `downloads` permission.

## 6. Runtime and lifecycle model

- **Distribution:** unpacked MV3 extension built by WXT into `.output/chrome-mv3`; packaged with
  `npm run zip` for release.
- **Background:** WXT `defineBackground` entry, non-persistent service worker. Listeners are
  registered at module top level so every wake re-registers them.
- **Termination:** Chrome may stop the worker at any time. No state is kept in module globals:
  the queue holds only the currently awaited operation; dedupe compares against the persisted
  last stop and its timestamp. A restart therefore loses nothing and produces no duplicates.
- **State:** exactly one `storage.local` key holding a versioned `JourneyStore`. One key avoids
  multi-key race windows and keeps quota usage tiny.
- **Startup:** `runtime.onStartup` and `runtime.onInstalled` reconcile the store with the tabs
  that actually exist: seed an initial stop for each eligible open tab, prune journeys for tabs
  that no longer exist.
- **Tab close:** `tabs.onRemoved` deletes the tab's journey through the queue.
- **No timers as state:** dedupe uses timestamps, not `setTimeout`; no periodic jobs.

## 7. Permission design

Minimum required set: **`storage`, `tabs`, `webNavigation`**. No `host_permissions`.

| Permission | Requested? | Reason | Rejected alternative |
|---|---|---|---|
| `storage` | Yes | `storage.local` is the only durable store for journeys, notes and schema version. | In-memory globals — lost on MV3 worker termination. |
| `tabs` | Yes | Needed to resolve the active tab in the current window, read `url`/`title` for initial capture and title enrichment, and call `tabs.update(tabId, { url })` to reopen a stop in the same tab. | `activeTab` only grants temporary access after a user gesture and cannot read the active tab on popup open or write its URL; host permissions would be far broader. |
| `webNavigation` | Yes | Only API that provides `onCommitted`, `onHistoryStateUpdated` and `onReferenceFragmentUpdated` with `frameId`, `tabId` and transition metadata — including SPA and fragment navigations. | `tabs.onUpdated` alone misses SPA/history-state navigation and gives no frame or transition info; `webRequest` needs host permissions and is the wrong layer. |
| `downloads` | No | Markdown is exported with a `Blob` + `<a download>` clicked by the user in the popup; no background download is needed. | `downloads` permission — unnecessary privilege. |
| `unlimitedStorage` | No | Stored data is a few strings per stop; normal `storage.local` quota is ample. | Requesting it preemptively. |
| `cookies` / `history` | No | LinkTrail records the navigations it observes from now on; it never reads browser history or cookies. | `history` API — broad, sensitive, and redundant. |
| `scripting` / content scripts | No | Titles come from `tabs` metadata. No page DOM is read. | Content script injection — violates privacy goal. |
| `activeTab` | No | Superseded by `tabs`, which is needed even when no gesture is available. | Adding it as well — redundant. |
| `host_permissions` | No | `webNavigation` events do not require host access, and `tabs` permission exposes URL/title for tracking without broad web access. | `<all_urls>` — explicitly forbidden by the product. |

Manifest shape (illustrative; generated by WXT config, not hand-written into `.output/`):

```ts
export default defineConfig({
  modules: ['@wxt-dev/module-react'],
  manifest: {
    permissions: ['storage', 'tabs', 'webNavigation'],
    host_permissions: [],
  },
});
```

## 8. Major decisions

| # | Decision | Rejected alternative |
|---|---|---|
| D1 | One versioned store object under one storage key | One key per tab — interleaved read-modify-write races and quota key sprawl |
| D2 | Single writer: background queue owns all mutations | Popup and background both writing to storage — last-write-wins data loss |
| D3 | Pure navigation pipeline (filter → classify → dedupe) | Event handlers directly appending stops — untestable, duplicated rules |
| D4 | Dedupe from persisted last stop + timestamp window | In-memory `Set` of seen URLs — lost on worker restart and wrong for revisits |
| D5 | Enrich title via `tabs.onUpdated` instead of reading page DOM | Content script — privacy violation and extra permission |
| D6 | Typed message contract as the only cross-context API | Direct storage access from popup / untagged messages |
| D7 | Markdown export via Blob in popup | `downloads` permission or a background-side file write |
| D8 | Hand-written validator, no schema library | Zod dependency — unnecessary for one small shape |
| D9 | WXT's `browser` API (promise-based, typed) | Mixing raw `chrome.*` callbacks — inconsistent error handling |
| D10 | Plain CSS, no UI framework or component library | Tailwind/MUI/remote fonts — extra deps, remote assets, larger popup |

## 9. Key risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| MV3 worker termination mid write | Lost or partial update | Single atomic `storage.local.set` of whole store inside serialized queue; no in-memory truth |
| Multiple events for one navigation | Duplicate stops | Normalized-URL + time-window dedupe against persisted last stop; enrichment path avoids append |
| Revisit same URL quickly | Legitimate stop suppressed | Narrow window (LLD §6) and only compare against the last stop |
| Tab IDs reused after restart | Journey attached to wrong tab | `onStartup`/`onInstalled` prune gone tabs and seed current ones; `onRemoved` deletes |
| Late/unavailable title | Empty title in UI | Store empty string, then enrich on `tabs.onUpdated`; UI falls back to hostname |
| SPA libraries firing redundant history events | Noise | Classifier + dedupe treat history-state events as appends only when URL changed |
| Popup opened on non-eligible page | Confusing blank UI | Explicit no-eligible-tab / unsupported-page state from view model |
| Unbounded journey growth | Slow popup / quota pressure | Out of MVP scope; revisit with a cap if needed (PRODUCT_SPEC §10) |
| Documented commands may not match future `package.json` | Wrong verification instructions | AGENTS.md caveat; reconcile scripts when scaffold lands |

## 10. What this architecture deliberately does not do

No content scripts, no DOM or page-content capture, no network calls, no analytics, no AI, no
cross-tab merging, no browser-history import, no cloud sync, no database, no persistent background
page, no host permissions. These are product limits from
[PRODUCT_SPEC.md §3](PRODUCT_SPEC.md#3-explicit-non-goals-mvp), restated so their absence is not
mistaken for an oversight.
