# Low-Level Design — LinkTrail

- **Status:** Draft for implementation
- **Companion documents:** [PRODUCT_SPEC.md](PRODUCT_SPEC.md) · [HIGH_LEVEL_DESIGN.md](HIGH_LEVEL_DESIGN.md)

> All interfaces in this document are normative. When implementation lands, these types are the
> contract; update this file in the same change if a contract must shift.

---

## 1. Domain model (`src/domain/models.ts`)

```ts
/** Which browser signal produced a stop. Stable, serialized values. */
export type NavigationSource =
  | 'committed'            // webNavigation.onCommitted
  | 'history-state'        // webNavigation.onHistoryStateUpdated (SPA)
  | 'fragment'             // webNavigation.onReferenceFragmentUpdated
  | 'tabs-updated'         // tabs.onUpdated fallback
  | 'initial-scan';        // runtime.onStartup / runtime.onInstalled

/** Subset of Chrome's transition types we may record (values mirror Chrome's API). */
export type NavigationTransitionType =
  | 'link' | 'typed' | 'auto_bookmark' | 'auto_subframe' | 'manual_subframe'
  | 'generated' | 'auto_toplevel' | 'form_submit' | 'reload' | 'keyword'
  | 'keyword_generated';

export type NavigationTransitionQualifier =
  | 'client_redirect' | 'server_redirect' | 'forward_back' | 'from_address_bar';

/** One user-visible stop in a tab's trail. Persisted as-is. */
export interface JourneyEntry {
  /** Stable unique ID (UUID v4 via crypto.randomUUID()). Never reused. */
  id: string;
  /** Full normalized URL, including fragment when present. */
  url: string;
  /** Document title at capture time; '' until tabs.onUpdated enriches it. */
  title: string;
  /** Hostname derived from url (no port, lowercased). */
  hostname: string;
  /** ISO 8601 UTC timestamp of the navigation. */
  visitedAt: string;
  /** Epoch milliseconds, used for dedupe; derived from visitedAt on read. */
  visitedAtMs: number;
  /** Signal that created this stop. */
  source: NavigationSource;
  /** Optional transition metadata from webNavigation.onCommitted. */
  transitionType?: NavigationTransitionType;
  transitionQualifiers?: NavigationTransitionQualifier[];
  /** User-authored note; always a string, default ''. */
  note: string;
}

/** All stops for one tab, oldest first. */
export interface TabJourney {
  tabId: number;
  entries: JourneyEntry[];
  /** ISO 8601 timestamp of the last mutation. */
  updatedAt: string;
}

/** The single value persisted under storage.local. */
export interface JourneyStore {
  schemaVersion: 1;
  /** Keys are tab IDs rendered as decimal strings (storage-friendly). */
  journeys: Record<string, TabJourney>;
}

export const INITIAL_STORE: JourneyStore = { schemaVersion: 1, journeys: {} };

/** Minimal tab projection needed by reconciliation and the popup. */
export interface TabSummary {
  tabId: number;
  url: string | null;
  title: string | null;
}
```

**Why `visitedAtMs` is stored:** dedupe needs an epoch comparison. Deriving it again from
`visitedAt` on every read would be slower and would diverge if timestamp formatting changed.
Both fields are always written together.

**Why no `currentEntryId`:** "current page" is computed by comparing the active tab's URL with
the last entry. A stored pointer would go stale when the user navigates outside the extension's
observation.

`src/domain/ids.ts`: `createEntryId(): string` wraps `crypto.randomUUID()` (available in MV3
service workers and popup). Tests inject a stub.

---

## 2. URL normalization and filtering (`src/navigation/filter.ts`)

`parseTrackableUrl(rawUrl: string, now: number): EligibleUrl | null`

Rules, applied exactly once, in this order:

1. Reject empty / non-string input.
2. `new URL(rawUrl)`; on throw → reject (`INVALID_URL` is a per-event warning, not a user error).
3. Require `protocol === 'http:' || 'https:'`. Everything else is rejected, including
   `chrome:`, `chrome-extension:`, `edge:`, `about:`, `file:`, `data:`, `blob:`, `javascript:`,
   `devtools:`.
4. Require a non-empty `hostname`.
5. Lowercase `protocol` and `hostname` (URL already does this), strip default ports (`:80` for
   http, `:443` for https) from the canonical form.
6. Build canonical `url` as `${origin}${pathname}${search}${hash}` using the URL object's
   serialization (no manual string concatenation of components).
7. `hostname` = `parsed.hostname` (no port, lowercase).
8. Return `{ rawUrl, url, hostname, occurredAt: now }`.

```ts
export interface EligibleUrl {
  rawUrl: string;
  url: string;
  hostname: string;
  occurredAt: number;
}
```

`filterNavigation(input: NavigationEventInput): EligibleNavigation | null`

```ts
export interface NavigationEventInput {
  tabId: number;
  /** null for tabs.onUpdated, which has no frame concept and is main-frame by definition. */
  frameId: number | null;
  url: string | null;
  title: string | null;
  source: NavigationSource;
  transitionType?: NavigationTransitionType;
  transitionQualifiers?: NavigationTransitionQualifier[];
  /** Injected clock value (epoch ms). */
  occurredAt: number;
}

export interface EligibleNavigation extends EligibleUrl {
  tabId: number;
  title: string;
  source: NavigationSource;
  transitionType?: NavigationTransitionType;
  transitionQualifiers?: NavigationTransitionQualifier[];
}
```

Reject when `tabId < 0`, when `frameId !== null && frameId !== 0`, or when `parseTrackableUrl`
returns null. `title` is `input.title ?? ''`.

**Note:** query strings and fragments are retained. They are part of the user's trail. We never
store page content, headers or POST bodies.

---

## 3. Event classification (`src/navigation/classify.ts`)

```ts
export type MutationIntent =
  | { kind: 'append'; navigation: EligibleNavigation }
  | { kind: 'enrich-title'; tabId: number; url: string; title: string; occurredAt: number };
```

| Source | Default intent | Condition for `enrich-title` |
|---|---|---|
| `committed` | `append` | — |
| `history-state` | `append` | — |
| `fragment` | `append` | — |
| `initial-scan` | `append` | — |
| `tabs-updated` | `enrich-title` | `title` is non-empty and matches the newest entry's URL |

`classify(input: EligibleNavigation, lastEntry: JourneyEntry | undefined): MutationIntent`

- For `tabs-updated`: if `input.title !== ''` and `lastEntry?.url === input.url`, return
  `enrich-title`; otherwise return `append` (fallback for URL changes not covered by
  webNavigation).
- For all other sources: `append`.

`enrich-title` never creates a new stop. This is how the late-arriving document title is attached
to the stop created by `onCommitted`.

---

## 4. Deduplication (`src/navigation/dedupe.ts`)

```ts
export const DEDUPE_WINDOW_MS = 1_500;

/**
 * True when `navigation` describes the same user-visible navigation as `last`.
 * Both inputs are pure; `now` is injected for deterministic tests.
 */
export function isDuplicateNavigation(
  nav: EligibleNavigation,
  last: JourneyEntry | undefined,
  now: number,
  windowMs: number = DEDUPE_WINDOW_MS,
): boolean;
```

Returns true only when **all** hold:

1. `last` exists and `last.tabId`-equivalent journey is the one being mutated,
2. `last.url === nav.url` (canonical full URL including fragment),
3. `now - last.visitedAtMs >= 0` and `now - last.visitedAtMs <= windowMs`,
4. the sources are not both `initial-scan` for different tabs (tab separation is handled by
   the journey key, so this is implicit).

Consequences:

- Redirect chains ending at the same URL inside the window are one stop.
- `onCommitted` followed by `tabs.onUpdated` for the same URL is one stop (and the title is
  enriched instead).
- A genuine revisit after more than 1.5 s creates a new stop.
- A genuine back/forward to a different URL always creates a new stop.

**No in-memory dedupe state.** The comparison uses `last.visitedAtMs` from storage. A service
worker restart therefore cannot create a duplicate nor forget a legitimately recent stop.

---

## 5. Processor (`src/navigation/processor.ts`)

```ts
export type ProcessorDecision =
  | { kind: 'ignore' }
  | { kind: 'append'; navigation: EligibleNavigation }
  | { kind: 'enrich-title'; tabId: number; url: string; title: string; occurredAt: number };

export function processNavigation(
  input: NavigationEventInput,
  lastEntry: JourneyEntry | undefined,
  now: number,
): ProcessorDecision;
```

Steps: `filterNavigation` → if null, `ignore`; `classify` → if `append` and
`isDuplicateNavigation` is true, downgrade to `ignore` (the caller may still enrich the title
via the separate `tabs-updated` path); otherwise return the intent as the decision.

---

## 6. Store schema, validation and migration (`src/storage/`)

`schema.ts` exposes the hand-written validator:

```ts
export function parseJourneyStore(raw: unknown): Result<JourneyStore, AppError>;
```

Validation rules:

- `raw` must be a non-null object, `schemaVersion === 1`, `journeys` a plain object.
- Each value must be an object with numeric `tabId >= 0`, an array `entries`, string `updatedAt`.
- Each entry must have: string `id`, string `url` that re-parses as an eligible http(s) URL,
  string `title`, string `hostname`, ISO-parseable `visitedAt`, finite numeric `visitedAtMs`,
  valid `source`, string `note`, and optional transition fields of the correct types.
- Unknown fields are ignored; invalid shapes return `STORAGE_VALIDATION_FAILED`.
- On validation failure the caller logs the code and falls back to `INITIAL_STORE` — never throws
  into the popup.

`migration.ts`:

```ts
export function migrateStore(raw: unknown): Result<JourneyStore, AppError>;
```

- `schemaVersion === 1` → `parseJourneyStore`.
- Missing/unknown version with an object shape → return `STORAGE_VERSION_UNSUPPORTED` and reset
  to `INITIAL_STORE` (v1 is the first version, so no prior migrations exist).
- Missing key entirely → `INITIAL_STORE` with `ok: true`.

`repository.ts`:

```ts
export interface JourneyRepository {
  load(): Promise<Result<JourneyStore, AppError>>;
  save(store: JourneyStore): Promise<Result<void, AppError>>;
}

export const STORAGE_KEY = 'linktrail:store:v1';
```

`load` = `browser.storage.local.get(STORAGE_KEY)` → `migrateStore(value[STORAGE_KEY])`.
`save` = `browser.storage.local.set({ [STORAGE_KEY]: store })`, wrapping rejections as
`STORAGE_WRITE_FAILED`. No other storage key is used.

---

## 7. Background mutation queue and reducers (`src/background/`)

```ts
export type MutationOperation =
  | { kind: 'navigation'; input: NavigationEventInput }
  | { kind: 'set-note'; tabId: number; entryId: string; note: string; occurredAt: number }
  | { kind: 'clear'; tabId: number; occurredAt: number }
  | { kind: 'remove-tab'; tabId: number }
  | { kind: 'reconcile'; tabs: TabSummary[]; occurredAt: number };

/** Pure reducer — no browser APIs, no I/O. */
export function applyOperation(store: JourneyStore, op: MutationOperation): JourneyStore;
```

Reducer rules:

| Operation | Behaviour |
|---|---|
| `navigation` | Get/create journey for `tabId`; run `processNavigation(input, lastEntry, occurredAt)`; `ignore` → unchanged; `enrich-title` → replace last entry's `title`; `append` → push new `JourneyEntry` with fresh id, `visitedAt`, `visitedAtMs`, source and transition fields; update `updatedAt`. |
| `set-note` | Find entry by `id` in that tab's journey; set `note`; update `updatedAt`. Missing entry → unchanged (no error: id may be stale after clear). |
| `clear` | Set that tab's journey to `{ tabId, entries: [], updatedAt }`. |
| `remove-tab` | Delete `journeys[String(tabId)]`. |
| `reconcile` | Delete journeys whose tabId is absent from `tabs`; for each eligible tab with no journey, create one with an `initial-scan` entry; leave existing journeys untouched. |

Queue (`mutations.ts`):

```ts
export interface MutationQueue {
  enqueue(op: MutationOperation): Promise<Result<JourneyStore, AppError>>;
}

export function createMutationQueue(repository: JourneyRepository, deps: {
  now(): number;
  createId(): string;
}): MutationQueue;
```

Implementation contract:

- A module-level `tail: Promise<unknown>` chains enqueued operations. Each step is
  `tail.then(() => run(op))`; `tail` is updated to the new chain's catch-safe result so one
  failure never breaks the queue.
- `run(op)` is exactly: `load()` → `applyOperation()` → `save(next)` → return `next`.
- The queue is created per service worker instance; because all state is in storage, a restart
  simply creates a fresh queue with no lost data.
- `deps` are injected so tests need no browser and no real clock/UUID.

---

## 8. Background event wiring (`src/background/handlers.ts`, `lifecycle.ts`)

Listeners are registered by `entrypoints/background.ts` at module scope. Every handler maps API
details to `NavigationEventInput` and enqueues a `navigation` operation.

| API event | Extracted fields | Enqueued input | Notes |
|---|---|---|---|
| `webNavigation.onCommitted` | `tabId`, `frameId`, `url`, `transitionType`, `transitionQualifiers` | source `committed`, `title: null` | Primary new-document signal; title arrives later. |
| `webNavigation.onHistoryStateUpdated` | `tabId`, `frameId`, `url` | source `history-state`, `title: browser.tabs.get(tabId).title ?? null` | SPA path; no transition metadata. |
| `webNavigation.onReferenceFragmentUpdated` | `tabId`, `frameId`, `url` | source `fragment`, title via `tabs.get` | Fragment-only path. |
| `tabs.onUpdated` | `tabId`, `changeInfo.url`, `changeInfo.title`, `tab.url`, `tab.title` | source `tabs-updated`, `frameId: null`, url from `changeInfo.url ?? tab.url ?? null` | Primary role is title enrichment; append is a fallback. |
| `tabs.onRemoved` | `tabId` | `remove-tab` | No URL needed. |
| `runtime.onStartup` | — | `reconcile` after `browser.tabs.query({})` | Prune gone tabs, seed survivors. |
| `runtime.onInstalled` | — | initialize store if missing, then `reconcile` | First-run capture of open tabs. |

Rules common to all:

- Convert WebExtension transition values to our union with a narrow guard; unknown values are
  omitted (`transitionType` is optional), never coerced.
- `title: null` is normalized to `''` in `filterNavigation`.
- A failed `tabs.get` used only for title enrichment must be swallowed as a warning
  (`TAB_QUERY_FAILED`), and the navigation must still be appended with an empty title.
- No listener awaits the queue before returning; enqueue is fire-and-forget for events. Failures
  are logged with error code only. Message handlers **do** await and return the result.

**Service-worker restart effect:** listeners are re-registered on wake; queued work that had not
completed is lost only if the worker is killed mid-operation. Because `load → apply → save` is a
single queued step and `save` is one atomic `storage.local.set`, the worst case is that an event is
not recorded; a partially written store is impossible. Re-delivered events are idempotent via the
dedupe rule. No data written before termination is lost.

---

## 9. Message contract (`src/messages/`)

### Requests

```ts
export interface GetActiveJourneyRequest { type: 'journey:getActive' }

export interface SetNoteRequest {
  type: 'journey:setNote';
  entryId: string;
  note: string;
}

export interface ClearJourneyRequest { type: 'journey:clear' }

export interface OpenStopRequest {
  type: 'tab:openStop';
  url: string;
}

export type MessageRequest =
  | GetActiveJourneyRequest
  | SetNoteRequest
  | ClearJourneyRequest
  | OpenStopRequest;
```

There is deliberately **no `tabId` in popup requests**: the background resolves the active tab
of the current window for every command. This prevents a popup from mutating another tab and
keeps "active tab" in one place.

### Responses

```ts
export interface ActiveJourneyView {
  tabId: number;
  currentUrl: string | null;
  currentTitle: string | null;
  journey: TabJourney;
  /** True when currentUrl is not an http(s) page. */
  unsupportedPage: boolean;
}

export interface MessageResultMap {
  'journey:getActive': ActiveJourneyView;
  'journey:setNote': TabJourney;
  'journey:clear': TabJourney;
  'tab:openStop': null;
}

export type MessageType = MessageRequest['type'];

export type MessageResponse<K extends MessageType> =
  | { ok: true; data: MessageResultMap[K] }
  | { ok: false; error: AppError };
```

### Client helper

```ts
export function sendMessage<K extends MessageType>(
  request: Extract<MessageRequest, { type: K }>,
): Promise<MessageResponse<K>>;
```

`sendMessage` uses `browser.runtime.sendMessage(request)`, validates that the response is a
non-null object with a boolean `ok`, and narrows to `MessageResponse<K>`. Anything else becomes
`{ ok: false, error: { code: 'MESSAGE_BAD_RESPONSE', message: '...' } }`.

### Background dispatch

```ts
export function handleMessage(
  message: unknown,
  deps: MessageHandlerDeps,
): Promise<MessageResponse<MessageType>>;
```

1. Guard `message` is an object with a string `type`.
2. Switch on `type`; unknown → `UNKNOWN_MESSAGE_TYPE`.
3. Resolve active tab with `browser.tabs.query({ active: true, currentWindow: true })`;
   no tab → `NO_ACTIVE_TAB`.
4. For `journey:getActive`: load store via the queue's read path, build `ActiveJourneyView`,
   set `unsupportedPage` when URL parsing fails the http(s) rule (reusing
   `parseTrackableUrl`), return it.
5. For `journey:setNote`, `journey:clear`: enqueue the matching operation and return the updated
   journey for that tab.
6. For `tab:openStop`: validate `url` with `parseTrackableUrl`; reject invalid URLs with
   `INVALID_URL`; call `browser.tabs.update(tabId, { url: normalized.url })`; return `null`.
   The resulting navigation is tracked through the normal event pipeline.

**Encoded example (note edit):**

```ts
const res = await sendMessage({
  type: 'journey:setNote',
  entryId: '9f1c…',
  note: 'Found via the keynote',
});
if (!res.ok) showError(res.error.code);
else setJourney(res.data);
```

---

## 10. Popup view model (`src/ui/view-model.ts`)

```ts
export interface StopViewModel {
  id: string;
  index: number;
  title: string;
  displayTitle: string;   // title || hostname
  hostname: string;
  url: string;
  visitedAt: string;
  relativeTime: string;   // e.g. '2 min ago', computed with injected now
  sourceLabel: string;    // human label for NavigationSource
  transitionLabel: string | null;
  note: string;
  isCurrent: boolean;
}

export interface JourneyViewModel {
  status: 'ready' | 'empty' | 'unsupported-page' | 'no-tab' | 'error';
  stops: StopViewModel[];
  currentUrl: string | null;
  activeTabId: number | null;
}
```

`buildJourneyViewModel(view: ActiveJourneyView | null, error: AppError | null, now: number):
JourneyViewModel` is pure. Current stop = last entry whose canonical URL equals the active tab's
canonical URL; if none matches, no row is marked and `currentUrl` is still shown in the header.
UI components never compare URLs themselves.

Component split (each file < ~120 lines):

- `StopRow.tsx` — one stop, hostname/title/time/source, actions.
- `NoteEditor.tsx` — local draft state, saves via `journey:setNote`.
- `JourneyList.tsx` — maps view-model stops to `StopRow`.
- `Toolbar.tsx` — Export + Clear buttons.
- `StatusMessage.tsx` — empty / unsupported / error states.
- `App.tsx` — composes the above and owns `useJourney` state.

`useJourney` hook state: `{ status: 'loading' | 'ready' | 'error', view: JourneyViewModel | null,
error: AppError | null }`; actions `refresh`, `saveNote`, `clear`, `openStop`. After an action it
replaces state from the response instead of mutating locally.

---

## 11. Markdown export (`src/export/markdown.ts`)

```ts
export function journeyToMarkdown(journey: TabJourney, now: number): string;
```

Format:

```markdown
# LinkTrail journey — example.com

Exported: 2026-12-09T10:15:00.000Z · 3 stops

1. **Example Domain** — https://example.com/
   - Visited: 2026-12-09T10:01:00.000Z
   - Source: Normal navigation
   - Note: Found via the keynote

2. **example.com** — https://example.com/docs?ref=a#intro
   - Visited: 2026-12-09T10:02:30.000Z
   - Source: Fragment change
```

Escaping (applied to title, hostname, note and URL): escape `\`, `` ` ``, `*`, `_`, `[`, `]`,
`<`, `>`, `#` at line starts, and convert newlines in notes to `<br>`. Never emit raw user text
into HTML or markdown structure unescaped. Empty journey → a header plus `_No stops recorded._`.

Filename: `linktrail-<hostname-or-tab>.md`; sanitized to `[a-z0-9.-]` only.

---

## 12. Error handling (`src/shared/errors.ts`)

```ts
export interface AppError {
  code: ErrorCode;
  message: string;
}
export type Result<T, E = AppError> =
  | { ok: true; value: T }
  | { ok: false; error: E };
```

| Code | Where | User-facing behaviour |
|---|---|---|
| `STORAGE_READ_FAILED` | repository.load | Popup shows generic error state; event logged by code |
| `STORAGE_WRITE_FAILED` | repository.save | Mutation response error; event logged by code |
| `STORAGE_VALIDATION_FAILED` | parseJourneyStore | Fall back to empty store, log code |
| `STORAGE_VERSION_UNSUPPORTED` | migrateStore | Reset to empty store, log code |
| `INVALID_URL` | filter / openStop | Skip event or show "Invalid link" |
| `TAB_QUERY_FAILED` | active tab resolution / title lookup | Popup error state; title enrichment skipped |
| `NO_ACTIVE_TAB` | message dispatch | Popup no-tab state |
| `ENTRY_NOT_FOUND` | set-note (optional strict mode) | Popup refreshes journey |
| `UNKNOWN_MESSAGE_TYPE` | dispatch | Popup error state |
| `MESSAGE_BAD_RESPONSE` | client | Popup error state |
| `QUEUE_FAILED` | queue catch-all | Popup error state, worker logs code |

Errors crossing `browser.runtime.sendMessage` must be plain objects: `Error` instances lose custom
fields during structured clone. Log only codes and messages — never URLs, fragments or notes.

---

## 13. Module map

| Path | Responsibility | Pure? |
|---|---|---|
| `entrypoints/background.ts` | WXT background entry; register listeners and message handler | No |
| `entrypoints/popup/index.html` | Popup HTML shell | — |
| `entrypoints/popup/main.tsx` | React root render | No |
| `src/domain/models.ts` | Persisted types and `INITIAL_STORE` | Yes |
| `src/domain/ids.ts` | `createEntryId` | Injected |
| `src/navigation/filter.ts` | URL normalization + eligibility predicate | Yes |
| `src/navigation/classify.ts` | Event → append/enrich intent | Yes |
| `src/navigation/dedupe.ts` | Duplicate detection | Yes |
| `src/navigation/processor.ts` | Compose the three above | Yes |
| `src/storage/schema.ts` | Validator + default | Yes |
| `src/storage/migration.ts` | Version handling | Yes |
| `src/storage/repository.ts` | `storage.local` I/O | No |
| `src/background/mutations.ts` | Queue + `applyOperation` reducer | Reducer pure, queue not |
| `src/background/handlers.ts` | Event → operation mapping | No |
| `src/background/lifecycle.ts` | startup/installed/removed mapping | No |
| `src/messages/contract.ts` | Request/response types | Types only |
| `src/messages/client.ts` | Typed send wrapper | No |
| `src/messages/dispatch.ts` | Background message handler | No |
| `src/ui/view-model.ts` | Pure view mapping | Yes |
| `src/ui/hooks/useJourney.ts` | Popup state + actions | No |
| `src/ui/components/*.tsx` | Presentation only | No |
| `src/export/markdown.ts` | Markdown serialization | Yes |
| `src/shared/errors.ts` | Error types + helpers | Yes |

---

## 14. Testability hooks

- Every clock read is `deps.now()` / an argument; no direct `Date.now()` in pure modules.
- Every ID comes from `deps.createId()` / an argument; no direct `crypto.randomUUID()` in reducers.
- `createMutationQueue(repository, deps)` accepts a fake repository for tests.
- `handleMessage(message, deps)` accepts fake `tabs`, queue and repository.
- `wxt/browser` is mocked at the module boundary in integration tests; pure modules have no
  import from it and need no mocking.
