# Implementation Plan — LinkTrail

- **Status:** Ready to execute after the next explicit implementation prompt
- **Companion documents:** [PRODUCT_SPEC.md](PRODUCT_SPEC.md) · [HIGH_LEVEL_DESIGN.md](HIGH_LEVEL_DESIGN.md) · [LOW_LEVEL_DESIGN.md](LOW_LEVEL_DESIGN.md) · [TESTING_STRATEGY.md](TESTING_STRATEGY.md)

> **Current phase is documentation only.** No implementation code is written in this phase.
> This plan is the ordered checklist for the next phase.

---

## 0. Preconditions

- [ ] **Resolve the empty-repository gap.** `C:\Users\sush\OneDrive\Documents\LinkTrail` contained
      no files at documentation time. The scaffold must be created from the official WXT React +
      TypeScript starter before Phase 1.
- [ ] Reconcile the commands in [AGENTS.md §4](../AGENTS.md#4-build-and-test-commands) with the
      generated `package.json`; update that section if script names differ.
- [ ] Confirm generated `wxt.config.ts` declares exactly `storage`, `tabs`, `webNavigation` and
      no `host_permissions`.
- [ ] Confirm the generated `manifest.json` in `.output/chrome-mv3` contains only those permissions.

**Exit criterion:** `npm run dev` builds and the unpacked extension loads in Chrome with no
manifest errors.

---

## 1. Phase 1 — Domain, storage and errors (foundation)

Goal: a versioned, validated, persisted store with no browser-event logic yet.

| # | Task | Files | Acceptance |
|---|---|---|---|
| 1.1 | Define domain types and initial store | `src/domain/models.ts`, `src/domain/ids.ts` | Types match LLD §1 exactly; no imports from other layers |
| 1.2 | Define `AppError`, `Result`, error codes | `src/shared/errors.ts` | Codes match LLD §12; no thrown errors across boundaries |
| 1.3 | Implement store validator | `src/storage/schema.ts` | Rejects malformed shapes; accepts a valid v1 store; ignores unknown fields |
| 1.4 | Implement migration policy | `src/storage/migration.ts` | Missing key → empty; v1 → validated; unknown version → error + reset |
| 1.5 | Implement single-key repository | `src/storage/repository.ts` | `load`/`save` wrap all API failures; no other key used |
| 1.6 | Unit tests for 1.1–1.5 | `*.test.ts` beside sources | See TESTING_STRATEGY §4; all pass |

**Exit criterion:** `npm run compile` and `npm test` pass; no browser required for these tests.

---

## 2. Phase 2 — Navigation pipeline and mutation queue

Goal: turn browser events into validated, deduplicated, persisted stops.

| # | Task | Files | Acceptance |
|---|---|---|---|
| 2.1 | URL normalization + eligibility | `src/navigation/filter.ts` | All schemes in PRODUCT_SPEC FR-7 rejected; http(s) canonicalized; subframes rejected |
| 2.2 | Classification | `src/navigation/classify.ts` | `tabs-updated` enriches; other sources append |
| 2.3 | Dedupe | `src/navigation/dedupe.ts` | Same URL inside window suppressed; revisit after window accepted |
| 2.4 | Processor composition | `src/navigation/processor.ts` | Pure; returns `ignore` / `append` / `enrich-title` |
| 2.5 | Reducer + serialized queue | `src/background/mutations.ts` | All five operations in LLD §7; read-modify-write never interleaves |
| 2.6 | Unit tests for 2.1–2.5 | `*.test.ts` beside sources | Fixture-driven; injected clock and IDs |

**Exit criterion:** Given a fake repository, a scripted event sequence produces the exact expected
`JourneyStore`, with no duplicates and correct title enrichment.

---

## 3. Phase 3 — Background wiring and lifecycle

Goal: connect real Chrome events to the queue.

| # | Task | Files | Acceptance |
|---|---|---|---|
| 3.1 | Event listeners | `src/background/handlers.ts`, `entrypoints/background.ts` | All seven events from PRODUCT_SPEC §6 registered at module scope |
| 3.2 | Startup/installed/removed lifecycle | `src/background/lifecycle.ts` | Initial stops seeded; gone tabs pruned; removed tab journey deleted |
| 3.3 | Message dispatch | `src/messages/dispatch.ts`, `src/messages/contract.ts` | All four request types; typed responses; unknown type rejected |
| 3.4 | Mocked integration tests | `tests/background.test.ts` | Listeners register; events enqueue; startup reconciles; messages return typed results |

**Exit criterion:** With `wxt/browser` mocked, install/startup/navigation/removal produce the
expected store; manifest permission check still passes.

---

## 4. Phase 4 — Popup UI and export

Goal: a polished, small, fully local popup.

| # | Task | Files | Acceptance |
|---|---|---|---|
| 4.1 | Typed message client | `src/messages/client.ts` | Bad responses become `MESSAGE_BAD_RESPONSE`; no raw `sendMessage` in UI |
| 4.2 | View model | `src/ui/view-model.ts` | Current-stop marker, relative time, all status states |
| 4.3 | State hook | `src/ui/hooks/useJourney.ts` | Load, save note, clear, open stop; replaces state from responses |
| 4.4 | Components | `src/ui/components/*.tsx` | One concern per component; no giant component |
| 4.5 | Popup entry + CSS | `entrypoints/popup/index.html`, `main.tsx`, `src/ui/styles.css` | ~360×600, local assets only, empty/error/unsupported states visible |
| 4.6 | Markdown export | `src/export/markdown.ts` | Escaping tests; Blob download in popup; no `downloads` permission |

**Exit criterion:** Popup shows a journey for the active tab; note edits survive close/reopen;
export writes a valid `.md`; no external network request appears in DevTools.

---

## 5. Phase 5 — Verification and hardening

Goal: prove the quality attributes, not just the happy path.

| # | Task | Acceptance |
|---|---|---|
| 5.1 | Full test suite | `npm test` green; coverage recorded for pure modules |
| 5.2 | Typecheck, lint, production build | `npm run compile`, `npm run lint`, `npm run build` all green |
| 5.3 | Manual browser checklist | Every item in TESTING_STRATEGY §5 checked on the unpacked build |
| 5.4 | Service worker restart test | Reload worker in `chrome://extensions`; notes and stops persist; no duplicates |
| 5.5 | Permission audit | Final manifest contains exactly three permissions and no host permissions |
| 5.6 | Privacy audit | No `fetch`/XHR/WebSocket/content script/remote asset in source or bundle |

**Exit criterion:** AC-1 … AC-11 in PRODUCT_SPEC §9 all demonstrably pass.

---

## 6. Dependency order and parallelism

```
Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4 ──▶ Phase 5
              │
              └── (2.6 tests can run while 1.6 tests are reviewed)
```

Do not start Phase 3 before the reducer is stable: event handlers are thin adapters over it, and
changing the reducer later forces rework of every handler test.

## 7. Scope guardrails during implementation

- Do not add features from PRODUCT_SPEC §3 (non-goals).
- Do not add dependencies. If one seems necessary, stop and ask.
- Do not touch permissions beyond the three approved.
- Do not write to storage outside `createMutationQueue`.
- Do not introduce a content script, a background page, or a network call.
- If a documented contract in LLD must change, update LLD and the other docs that reference it in
  the same change, and call it out in the change description.

## 8. Definition of done for the implementation phase

1. Every acceptance criterion in PRODUCT_SPEC §9 passes.
2. Every check in AGENTS.md §6 has been run and its real result reported.
3. Tests cover each pure module and each background event path.
4. The final diff contains only what the implementation prompt requested.
5. Any deviation from this plan or the design docs is explained explicitly.
