# Testing Strategy — LinkTrail

- **Status:** Draft for implementation
- **Companion documents:** [PRODUCT_SPEC.md](PRODUCT_SPEC.md) · [LOW_LEVEL_DESIGN.md](LOW_LEVEL_DESIGN.md) · [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)

---

## 1. Principles

1. **Test rules, not the browser.** Filtering, classification, deduplication, validation,
   migration, the reducer, the view model and Markdown export are pure and must be fully covered
   without Chrome.
2. **Mock the boundary, not the business logic.** Only `wxt/browser` and `storage.local` are
   mocked in integration tests. Never stub `isDuplicateNavigation` to make a handler test pass.
3. **Determinism.** Inject `now()` and `createId()` everywhere. No test may depend on the real
   clock, a real UUID, iteration order of an object, or a live browser profile.
4. **No weakening.** Do not delete an assertion, skip a test, or add a suppression to make a run
   green. Fix the code or explain why the test was wrong.
5. **Small synthetic fixtures.** URLs use `example.com`, `example.org` and `localhost`; no real
   private data, tokens or customer domains.

## 2. Test pyramid

| Level | Scope | Needs Chrome? | Location |
|---|---|---|---|
| Unit | Pure modules (LLD §14) | No | `*.test.ts` beside each source file |
| Integration | Queue + handlers + dispatch with mocked `browser` | No | `tests/*.test.ts` |
| Manual | Real unpacked MV3 extension | Yes | Checklist in §5 |
| Build/perm | Typecheck, lint, build, manifest audit | No | Commands in §6 |

No end-to-end browser automation framework is introduced in the MVP. The manual checklist is the
browser-level gate.

## 3. Fixture patterns

```ts
const now = 1_735_000_000_000;                    // fixed epoch
const createId = () => 'fixed-entry-id';          // deterministic
const makeQueue = (initial = INITIAL_STORE) =>
  createMutationQueue(fakeRepository(initial), { now: () => now, createId });

const nav = (overrides: Partial<NavigationEventInput> = {}): NavigationEventInput => ({
  tabId: 1,
  frameId: 0,
  url: 'https://example.com/',
  title: null,
  source: 'committed',
  occurredAt: now,
  ...overrides,
});
```

`wxt/browser` is mocked with `vi.mock('wxt/browser', ...)` exposing typed fakes for
`storage.local.get/set`, `tabs.query/get/update`, `webNavigation.*.addListener` and
`runtime.onMessage.addListener`. Fakes record listeners so tests can invoke them directly.

## 4. Unit test inventory

| Module | Required cases |
|---|---|
| `src/navigation/filter.ts` | Accept http/https; reject `chrome://`, `chrome-extension://`, `about:blank`, `file:`, `data:`, `blob:`, `javascript:`, `devtools://`, malformed URL, empty string; reject `frameId !== 0`; accept `frameId: null`; lowercase host; strip default ports; preserve path/query/fragment; reject negative `tabId`; `title: null` → `''` |
| `src/navigation/classify.ts` | Each source maps to `append`; `tabs-updated` with matching title+URL → `enrich-title`; `tabs-updated` with changed URL → `append`; empty title → not enrich |
| `src/navigation/dedupe.ts` | Identical URL inside window → duplicate; same URL after window → not duplicate; different URL → not duplicate; different fragment → not duplicate; no last entry → not duplicate; boundary exactly `DEDUPE_WINDOW_MS` → duplicate; future timestamp → not duplicate |
| `src/navigation/processor.ts` | Rejected URL → `ignore`; duplicate append → `ignore`; new append → `append`; enrichment → `enrich-title` |
| `src/storage/schema.ts` | Valid v1 accepted; missing `schemaVersion` rejected; bad `journeys` rejected; malformed entry rejected; optional transition fields accepted/absent; unknown fields ignored; `visitedAtMs` must be finite |
| `src/storage/migration.ts` | `undefined` → empty store ok; v1 → parsed; unknown version → error; corrupt object → error |
| `src/storage/repository.ts` | Successful get/set; get rejection → `STORAGE_READ_FAILED`; set rejection → `STORAGE_WRITE_FAILED`; exactly one key used |
| `src/background/mutations.ts` | Append creates entry with all fields; duplicate event no-op; title enrichment changes only title; set-note changes only note; set-note on unknown id no-op; clear empties only one tab; remove-tab deletes only one journey; reconcile prunes gone tabs; reconcile seeds survivors; `updatedAt` touched on every real mutation; order preserved (oldest first) |
| `src/messages/client.ts` | Valid typed response returned; `{ ok: false }` returned as error; malformed response → `MESSAGE_BAD_RESPONSE`; thrown send → error |
| `src/messages/dispatch.ts` | Each of the four request types; unknown type → `UNKNOWN_MESSAGE_TYPE`; no active tab → `NO_ACTIVE_TAB`; `openStop` with invalid URL → `INVALID_URL`; `openStop` calls `tabs.update` with normalized URL; note/clear responses contain updated journey |
| `src/ui/view-model.ts` | Empty → `status: 'empty'`; unsupported page → `status: 'unsupported-page'`; error → `status: 'error'`; current row marked by canonical URL match; no match → no marker; relative time formatting; `displayTitle` falls back to hostname |
| `src/export/markdown.ts` | Header + counts; all stops in order; note rendering; escaping of `*`, `_`, backtick, brackets, angle brackets, leading `#`, backslash; newline → `<br>`; empty journey text; filename sanitization |
| `src/shared/errors.ts` | `ok`/error helpers narrow correctly; all documented codes present |

Type-level checks: add compile-time assertions that `MessageResultMap` keys equal
`MessageRequest['type']` and that `MessageResponse<K>` narrows on `ok`. These fail `npm run
compile` if the contract drifts.

## 5. Manual browser verification checklist

Perform on the unpacked build from `.output/chrome-mv3` after every UI or runtime change.

- [ ] Load unpacked extension; no errors or warnings in `chrome://extensions`.
- [ ] Visit `https://example.com/`, then `https://example.org/`; popup shows two stops in order.
- [ ] Back, then forward: both produce stops where URLs differ; current-page marker moves.
- [ ] On an SPA (e.g. a site using `history.pushState`), an in-page route change produces a stop.
- [ ] Change only `location.hash`; a fragment stop appears with the full URL.
- [ ] Open a page containing an iframe that navigates; no stop is created for the subframe.
- [ ] Visit `chrome://extensions`, `about:blank`, a `file://` URL and the extension page; none
      appear in any journey.
- [ ] Rapidly reload the same URL twice; only one stop appears inside the dedupe window. Navigate
      away and back after a few seconds; a new stop appears.
- [ ] Add a note, close the popup, reopen it: note is still there.
- [ ] Reload the service worker from `chrome://extensions`; stops and notes persist and no
      duplicate stop appears.
- [ ] Click an earlier stop: it opens in the **same** tab and becomes the current page.
- [ ] Export Markdown: file downloads without a `downloads` permission prompt, content matches
      the journey, special characters in a note do not break formatting.
- [ ] Clear journey: active tab's list empties; another tab's journey is untouched.
- [ ] Close a tab, restart the browser: no stale journey for the closed tab; pre-existing open
      eligible tabs have an initial stop.
- [ ] Open DevTools Network tab and use the popup: no external network requests.
- [ ] Inspect the built manifest: only `storage`, `tabs`, `webNavigation`; no host permissions.

Record any failure as a limitation; do not mark it checked.

## 6. Commands

```bash
npm run compile   # strict typecheck, including type-level contract assertions
npm test          # vitest run (add --coverage locally when reviewing)
npm run lint      # Biome lint + format check per starter
npm run build     # production MV3 build
npm run zip       # packaging sanity check (optional for local iterations)
```

> Commands reflect the WXT React + TypeScript starter; see the caveat in
> [AGENTS.md §4](../AGENTS.md#4-build-and-test-commands). Reconcile with the real `package.json`
> when the scaffold exists.

## 7. Coverage goals

| Area | Goal |
|---|---|
| Pure modules (`navigation/`, `storage/schema`, `migration`, `mutations` reducer, `view-model`, `export`) | High — every branch listed in §4 covered |
| Background handlers/dispatch | Every event type and every request type exercised with fakes |
| React components | Not unit tested in MVP; verified manually via §5 |
| Overall | No uncovered error path that can silently lose or corrupt a journey |

## 8. Definition of done for testing

1. All unit and integration cases in §4 pass.
2. All four commands in §6 pass with real, reported results.
3. Every applicable item in §5 is checked and any failure is documented.
4. A deliberately malformed stored value is shown to degrade to an empty journey without a crash.
5. No test depends on real time, real UUIDs, a real profile, or a network connection.
