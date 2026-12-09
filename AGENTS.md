# AGENTS.md — LinkTrail repository conventions

Durable instructions for any coding agent (or human) working in this repository. Follow these
unless a task explicitly overrides them; if it does, say so in the change description.

**Read before working:** [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md) for scope,
[docs/HIGH_LEVEL_DESIGN.md](docs/HIGH_LEVEL_DESIGN.md) for layering,
[docs/LOW_LEVEL_DESIGN.md](docs/LOW_LEVEL_DESIGN.md) for exact contracts,
[docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) for what is in scope *now*, and
[docs/TESTING_STRATEGY.md](docs/TESTING_STRATEGY.md) for verification expectations.

---

## 1. Project description

LinkTrail is a Chrome Manifest V3 extension that automatically records the user's browsing
journey **per browser tab** as a chronological timeline of "stops". It exists so a user can
answer *"how did I get here?"* by opening any earlier stop in the same tab.

Tagline: **Your browsing, connected.**

Built with WXT, React, TypeScript, Vitest and plain CSS. Local-first and private by design:
no backend, no analytics, no external API calls, no content scripts, no page-content capture.
The only persisted data is URL, title, timestamp and user notes in `chrome.storage.local`.

---

## 2. Project shape and architecture conventions

- One WXT package, ESM, strict TypeScript, Chrome MV3 only. **Not** a monorepo.
- WXT owns the build. Do not introduce a second bundler, a custom `webpack`/`vite` config, or a
  separate framework. `wxt.config.ts` is the single build configuration file.
- Entries live in `entrypoints/` (`background.ts`, `popup/`). Shared code lives under `src/`.
- Layers, top to bottom:

  ```
  entrypoints/popup  →  src/ui  →  src/messages/client  →  [runtime message boundary]
  entrypoints/background  →  src/background  →  src/navigation  →  src/storage  →  src/domain
                                              ↘  src/export (popup-side, pure)
  ```

- Imports point **down only**. `src/domain/` imports nothing from any other layer.
  `src/storage/` never imports navigation or UI. `src/ui/` never touches `browser.storage`
  or `browser.webNavigation` directly.
- **Single writer rule:** every mutation of persisted journeys happens in the background
  service worker through the serialized mutation queue in `src/background/`. No popup, hook,
  component or content script writes to storage. Popup *reads* also go through the background
  message API so there is one authoritative view.
- `src/domain/` is the single source of truth for persisted types. Do not re-declare an
  equivalent interface in another layer.
- Small, focused modules with one exported responsibility. No giant components; split a React
  component once it owns more than one concern (list / row / note editor / toolbar).
- No unnecessary abstractions. Do not add a dependency-injection framework, a state-management
  library, a schema library, or an event bus unless the task genuinely requires one and the
  user approves it.

---

## 3. Coding standards

1. Strict TypeScript. Keep `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`
   and `noImplicitOverride` enabled in `tsconfig.json`.
2. **No `any`.** If a browser API type is genuinely unusable, use `unknown`, narrow it with a
   type guard, and document why at that line. No `as` casts used purely to silence the compiler.
3. Validate at boundaries: parse data read from `storage.local` with the validator in
   `src/storage/`, and parse message payloads with the guards in `src/messages/`. Never trust
   a `JSON.parse` result or a message from another extension context.
4. Errors are `AppError` values (`{ code, message }`) from `src/shared/errors.ts`, with stable
   codes from LLD §11. Use `Result<T, AppError>` for fallible operations. Do not throw across
   the message boundary and do not swallow failures silently — log the code in the background
   and return a typed error to the popup.
5. Never log URLs, query strings, fragments or notes. Log error codes and messages only.
6. Keep functions pure where the layer allows it: filtering, classification, deduplication,
   normalization, view-model building and Markdown export must be pure and synchronously
   testable. Inject `Date.now()`/ID generation as parameters or tiny injectable functions so
   tests are deterministic.
7. No duplicated business logic. A rule exists in exactly one module and is imported elsewhere.
8. Use the WXT-provided `browser` API (`import { browser } from 'wxt/browser'`) for all
   WebExtension API access. It gives promise-based methods and typed events while mapping 1:1
   to `chrome.*` under MV3. Do not mix `chrome.*` and `browser.*` in the same module.
9. Comments explain **why**, not what. Prefer a clear function name over a comment.
10. Match surrounding style: 2-space indent, single quotes, semicolons, trailing commas,
    `type` imports where possible.

---

## 4. Build and test commands

> **Important caveat:** at the time this document was written the repository was empty — there
> was no `package.json` to read. The commands below follow the official WXT React + TypeScript
> starter. When the scaffold is added, **verify these against the real `package.json` and update
> this section if any script name differs** before telling anyone they are correct.

```bash
npm install          # install dependencies (use the lockfile; do not mix package managers)
npm run dev          # WXT dev build; load .output/chrome-mv3 as an unpacked extension
npm run build        # production MV3 build into .output/chrome-mv3
npm run compile      # TypeScript typecheck (tsc --noEmit)
npm test             # Vitest unit/integration tests
npm run lint         # lint + format check (Biome in current WXT templates)
npm run zip          # package the production build for distribution
```

Rules:

- Never edit files under `.output/`, `.wxt/` or any generated directory by hand.
- Never edit a lockfile by hand or install a dependency without explicit user approval.
- Do not add `pnpm`/`yarn` files; the project uses npm.

---

## 5. Critical browser extension implementation rules

1. **Manifest V3 service worker is ephemeral.** It can be terminated after ~30 seconds of
   inactivity and restarted at any time. No in-memory global may be the source of truth for
   journeys, dedupe state, or pending writes. All durable state lives in `storage.local`.
   Event listeners must be registered at the top level of `entrypoints/background.ts` so they
   are re-registered on every wake.
2. **Main frame only.** For every `webNavigation` event, require `frameId === 0` and
   `tabId >= 0`. Never process subframe navigations.
3. **Track only `http:` and `https:` URLs.** Parse with `new URL()`; reject everything else,
   including `chrome://`, `chrome-extension://`, `edge://`, `devtools://`, `about:`, `file:`,
   `data:`, `blob:` and `javascript:`.
4. **Permissions are fixed:** `storage`, `tabs`, `webNavigation`. Do **not** add `downloads`,
   `unlimitedStorage`, `cookies`, `history`, `scripting`, `activeTab`, content scripts or any
   `host_permissions` without a demonstrated technical requirement and explicit approval.
   Markdown export uses a `Blob` + `<a download>` in the popup, so `downloads` is not needed.
5. **No content scripts and no page injection.** Titles come from `tabs.onUpdated` /
   `tabs.get`; nothing reads page DOM or page content.
6. **No network egress from any extension context.** No fetch/XHR/WebSocket, no analytics, no
   AI APIs, no remote fonts or images. All UI assets are local.
7. **All events are idempotent.** Replaying a `webNavigation` event after a service worker
   restart must not create a duplicate stop. Dedupe is derived from persisted state plus a
   timestamp, never from an in-memory `Set`.
8. **Serialize writes.** The mutation queue processes one operation at a time using
   `await browser.storage.local.get/set`. Concurrent context writes are forbidden; a
   read-modify-write pair must not interleave.
9. **Message contract is the API.** Popup and background communicate only through the typed
   requests in `src/messages/contract.ts`. Never call another context's internals, and never
   send an untagged or ad-hoc message shape.
10. **Tab lifecycle hygiene.** Delete a tab's journey on `tabs.onRemoved`. Reconcile on
    `runtime.onStartup` and `runtime.onInstalled`: seed journeys for existing eligible tabs and
    discard journeys for tabs that no longer exist.
11. **Popup is a view.** It resolves the active tab, requests a view model, renders it, and
    sends typed commands. It does not decide what is a valid URL or whether an event is a
    duplicate.
12. **MV3-compatible APIs only.** No `chrome.extension`, no persistent background page, no
    blocking listeners, no `webRequest` blocking, no `setTimeout`-based persistence.

---

## 6. Verification before declaring a task complete

Run the project's checks and report the **real** results. Never describe a failed or skipped
check as passing.

```bash
npm run compile
npm test
npm run build
npm run lint
```

Then, for any change touching UI or runtime behaviour:

1. Load the unpacked extension from `.output/chrome-mv3` in Chrome (`chrome://extensions` →
   Developer mode → Load unpacked).
2. Verify the popup against the manual checklist in
   [docs/TESTING_STRATEGY.md](docs/TESTING_STRATEGY.md) §5: normal navigation, back/forward,
   SPA pushState, fragment change, subframe suppression, `chrome://` suppression, note edit
   persistence across popup close, export, clear, and reload of the service worker.
3. Confirm `chrome://extensions` shows no errors and the service worker restarts cleanly.
4. Confirm the diff is limited to the requested change. If a check cannot run, say so and state
   why; that is a limitation, not a pass.

Completion means: the requested behaviour exists, corresponding tests exist and pass, all four
checks pass, the manual checklist is satisfied, and no scope was added beyond the request.

---

## 7. Scope discipline

- Do the task asked, completely, and nothing else. No "while I'm here" refactors.
- Do not implement features listed as non-goals in
  [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md) without an explicit request.
- Do not change `docs/` when changing code unless the change contradicts a documented contract —
  then update only the affected section and mention it in the change description.
- This is currently a **documentation-only phase**. Do not write implementation code until the
  next explicit implementation prompt.
