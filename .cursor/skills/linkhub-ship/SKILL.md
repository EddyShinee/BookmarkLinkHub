---
name: linkhub-ship
description: >-
  Ships LinkHub code changes with a fixed request-check, output-verify, and
  version-bump workflow. Use when adding or changing LinkHub features, fixing
  bugs, optimizing Supabase or fetch paths, bumping package.json version, or
  finishing a change that touches request logic or user-facing behavior.
---

# LinkHub ship

Run this before ending any change that adds user-facing behavior or touches Supabase, `fetch`, or `chrome.storage`. Version rules and `npm run pack` after push stay in the `linkhub` skill; do not invent a second version policy.

Do not rewrite cache-first hooks (`useBookmarks`, `useCategories`, `useBoardColumns`) into fetch-blocking loads. Do not fix every old hotspot in the same turn unless the user asked for that optimization. If this change edits a hotspot file, do not add a new sequential request of the same shape.

For known slow paths, read [hotspots.md](hotspots.md).

## Required order

Copy and track:

```
Ship checklist:
- [ ] 1. List requests
- [ ] 2. Parallelize / batch
- [ ] 3. No needless refetch
- [ ] 4. Narrow select
- [ ] 5. Verify output
- [ ] 6. Version bump (if required)
```

### 1. List requests

Name every request this change adds or edits: table (or URL), `select` columns, and which requests depend on which. Independent requests must be called out as parallelizable.

### 2. Parallelize / batch

- Independent reads or writes: `Promise.all` (see `src/lib/loadSpotlightItems.ts`).
- Child rows that need parent ids: nested `select` (e.g. categories with `bookmarks(...)`) or one `.insert(rows)` after the parent exists.
- Do not `await` inside a `for` over the same table when a batch or `Promise.all` works.

### 3. No needless refetch

After an optimistic local update that already matches the server result, do not `refetch` on success. Refetch only on error (or when local state cannot represent the result).

### 4. Narrow select

Do not `select('*')` when the UI needs a few columns. Never pull `authenticator_entries.secret` outside the authenticator flow, into unrelated snapshots, logs, or UI.

### 5. Verify output

- Typecheck: `tsc` via project `tsconfig.json`.
- Extension UI: `npm run dev`, reload unpacked extension from `dist` at `chrome://extensions`.
- Web UI: `npm run build:web` (or web Vite config), then `npm run preview:web` at `http://localhost:4173`.
- Shared state (settings, boards, bookmarks, auth): check new tab, popup, and web.
- Exercise the exact flow just changed, including empty and error states.

### 6. Version bump

Follow the `linkhub` skill Version section. Bump only `package.json`.

- New feature: raise minor, reset patch (`0.4.0` → `0.5.0`).
- Bug fix or user-visible optimization only: raise patch (`0.4.0` → `0.4.1`).
- One bump per build, even if several features ship together.
- Do not bump for skill/docs-only edits, refactors with no user-facing change, rebuilds of the same feature, or unfinished work.
- Run `npm run pack` only after a successful `git push`, per the `linkhub` skill.
