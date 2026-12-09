# LinkTrail — Product Specification

- **Status:** Draft for implementation
- **Companion documents:** [AGENTS.md](../AGENTS.md) · [HIGH_LEVEL_DESIGN.md](HIGH_LEVEL_DESIGN.md) · [LOW_LEVEL_DESIGN.md](LOW_LEVEL_DESIGN.md) · [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) · [TESTING_STRATEGY.md](TESTING_STRATEGY.md)
- **Tagline:** Your browsing, connected.

---

## 1. Problem statement

When a user lands on an interesting page, the path that led there is lost. Browser history is a
flat, global list: it does not show *which tab* followed which trail, ignores in-page SPA
navigation, and offers no place to attach a thought. LinkTrail makes the path visible and
reusable, one tab at a time.

## 2. Goals

1. Automatically build a chronological trail of pages per tab, without user action.
2. Let the user see where they are in that trail and return to any earlier stop in the same tab.
3. Let the user annotate stops and take the trail with them as Markdown.
4. Be private, local and lightweight: no account, no backend, no telemetry, no page content.
5. Survive popup closes, service worker restarts and browser restarts.

## 3. Explicit non-goals (MVP)

- Cross-tab or cross-session journey merging; journeys are per tab and die with the tab.
- Cross-device sync, cloud storage, sharing or collaboration.
- Full browser-history replacement, search across all journeys, or a full-page UI.
- Page content capture, screenshots, DOM scraping, reading list or bookmarking.
- AI summarisation, recommendations, or any external service.
- Automatic categorization, tagging, or "interestingness" scoring.
- Archiving journeys after a tab closes.
- Firefox/Edge support (Chrome MV3 only for MVP).
- Undo/redo, reordering stops, or editing URLs/titles.

## 4. Users and primary jobs

- **Researcher:** traces how a source was discovered; adds notes on why a stop matters.
- **Learner:** retraces a tutorial path after a distraction.
- **Privacy-conscious user:** wants the above with zero data leaving the device.

## 5. Functional requirements

### 5.1 Navigation tracking

| ID | Requirement |
|---|---|
| FR-1 | Record normal main-frame webpage navigations (links, typing a URL, bookmarks, form submits, reloads). |
| FR-2 | Record browser back/forward navigations within a tab. |
| FR-3 | Record SPA navigation caused by History API `pushState`/`replaceState` (via `webNavigation.onHistoryStateUpdated`). |
| FR-4 | Record in-page URL fragment changes where applicable (via `webNavigation.onReferenceFragmentUpdated`). |
| FR-5 | Process **only** main-frame navigations (`frameId === 0`). |
| FR-6 | Track only `http:` and `https:` URLs. |
| FR-7 | Ignore Chrome internal pages (`chrome://`, `chrome-extension://`, `devtools://`, `edge://`, `about:`), extension pages, DevTools, and all unsupported schemes (`file:`, `data:`, `blob:`, `javascript:`, etc.). |
| FR-8 | Ignore subframe navigations entirely. |
| FR-9 | Do not create duplicate stops for one user-visible navigation, even when several browser events describe it. |
| FR-10 | Capture the initial page of tabs that already exist at install time or browser startup. |

### 5.2 Journey data

| ID | Requirement |
|---|---|
| FR-11 | A journey belongs to exactly one browser tab (`tabId`). |
| FR-12 | A journey contains an ordered list of stops (chronological, oldest first). |
| FR-13 | Each stop contains: unique `id`, `url`, `title`, `hostname`, `visitedAt`, `source`, optional `transitionType` (and optional qualifiers), and `note`. |
| FR-14 | `id` is stable for the lifetime of the stop and is used for note edits. |
| FR-15 | `visitedAt` is an ISO 8601 timestamp captured at the time of navigation. |
| FR-16 | `note` defaults to an empty string and is user-editable. |
| FR-17 | The title may be empty at commit time and is enriched when the browser reports it. |

### 5.3 Popup

| ID | Requirement |
|---|---|
| FR-18 | Show the journey for the currently active tab of the current window. |
| FR-19 | Show all stops chronologically, with a clear marker for the current webpage. |
| FR-20 | Let the user open any earlier stop **in the same tab**. |
| FR-21 | Let the user add and edit a note on any stop, persisted across popup close/reopen. |
| FR-22 | Let the user export the journey as Markdown. |
| FR-23 | Let the user clear/reset the current tab's journey. |
| FR-24 | Provide explicit empty, no-eligible-tab and error states; never show a blank popup. |
| FR-25 | Work at a small popup size (~360×600 max) with plain CSS and no remote assets. |

### 5.4 Persistence and concurrency

| ID | Requirement |
|---|---|
| FR-26 | Persist all journeys in `chrome.storage.local` under a single versioned key. |
| FR-27 | The background service worker is the only writer; all mutations are serialized. |
| FR-28 | No in-memory global is authoritative; a service worker restart must lose no data. |
| FR-29 | Reads from the popup are routed through the background message API. |
| FR-30 | Delete a tab's journey when the tab is removed. |

### 5.5 Privacy

| ID | Requirement |
|---|---|
| FR-31 | No backend, no analytics, no external API/AI calls, no network egress of any kind. |
| FR-32 | No content scripts, no DOM access, no collection of page content. |
| FR-33 | Store only URL, title, timestamp, navigation metadata and user notes. |
| FR-34 | Request only `storage`, `tabs` and `webNavigation`; no host permissions. |
| FR-35 | No broad host permissions, no `history`, `cookies`, `downloads`, `scripting` or `unlimitedStorage`. |

## 6. Navigation event matrix

The browser emits several events for what a user perceives as one navigation. LinkTrail treats
them as follows (exact algorithm in LLD §5–6):

| Browser event | Role | Action when it describes a new eligible navigation |
|---|---|---|
| `webNavigation.onCommitted` | Primary source for new-document navigations | Append a stop (`source: 'committed'`). Title may be empty. |
| `webNavigation.onHistoryStateUpdated` | SPA transitions | Append a stop (`source: 'history-state'`) if URL differs from last stop. |
| `webNavigation.onReferenceFragmentUpdated` | Fragment-only transitions | Append a stop (`source: 'fragment'`) if full URL differs from last stop. |
| `tabs.onUpdated` | Enrichment + fallback | Fill in a missing title on the newest matching stop; append only as a fallback when `changeInfo.url` is present and no webNavigation event covered it. |
| `tabs.onRemoved` | Lifecycle | Delete that tab's journey. |
| `runtime.onStartup` | Lifecycle | Reconcile: seed existing eligible tabs, drop journeys for gone tabs. |
| `runtime.onInstalled` | Lifecycle | Same as startup, plus establish initial empty store. |

## 7. User experience outline

1. Click the toolbar icon → popup shows the active tab's trail, newest last.
2. The current webpage row is visually marked; stops show hostname, title, relative time and
   optional note preview.
3. A row action opens that URL **in the same tab** (tab ID is resolved by background) and closes
   the popup.
4. A note editor saves on blur/explicit save; there is no autosave race because the background
   queue serializes writes.
5. Toolbar: **Export Markdown**, **Clear journey**.
6. Empty state: "No stops recorded yet — browse to a page to start your trail."
7. Non-eligible tab state: "LinkTrail doesn't track this page" (e.g. `chrome://`).

## 8. Quality attributes

| Attribute | Target |
|---|---|
| Privacy | Zero bytes leave the device; no content scripts; no host permissions. |
| Reliability | No lost writes on service worker restart; no duplicate stops. |
| Performance | O(1) storage keys; at most one read-modify-write per event; UI renders from one view model. |
| Simplicity | Pure, small modules; no state-management or schema library. |
| Testability | Filtering, dedupe, parsing, export and view-model logic are pure and unit tested. |

## 9. Acceptance criteria (testable)

- **AC-1:** Navigating `A → B → back → forward` yields the expected ordered stops with back and
  forward recorded as separate stops where URLs differ.
- **AC-2:** `history.pushState` and a `location.hash` change each produce a stop; a subframe
  navigation produces none.
- **AC-3:** `chrome://extensions`, `about:blank`, `file://` and extension pages produce no stops.
- **AC-4:** One navigation never produces two stops even when `onCommitted` and `tabs.onUpdated`
  both fire.
- **AC-5:** Repeating a URL later creates a new stop; repeating it within the dedupe window does not.
- **AC-6:** Notes survive popup close/reopen and a service worker restart.
- **AC-7:** Export produces valid, escaped Markdown containing all stops and notes.
- **AC-8:** Clear removes only the active tab's journey; closing a tab removes its journey.
- **AC-9:** On install/startup, pre-existing eligible tabs get an initial stop; gone tabs are pruned.
- **AC-10:** Manifest requests exactly `storage`, `tabs`, `webNavigation` and no host permissions.
- **AC-11:** `npm run compile`, `npm test`, `npm run build` and `npm run lint` all pass.

## 10. Risks and deferred questions

- **Tab ID reuse after browser restart** — mitigated by startup reconciliation (LLD §7).
- **Title arrives late** — enrichment via `tabs.onUpdated`; initial title may be blank.
- **Rapid navigation to the same URL** — bounded dedupe window (LLD §6); a trade-off is accepted.
- **Fragment noise** — every distinct fragment is a stop; configurable collapsing is deferred.
- **Large journeys** — no cap in MVP; revisit if storage quota or popup rendering becomes an issue.
- **Incognito sessions** — behaviour depends on extension access setting; out of scope for MVP.
