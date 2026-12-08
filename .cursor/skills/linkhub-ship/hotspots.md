# LinkHub request hotspots

Known sequential or N-request paths. Prefer the patterns in `SKILL.md` when editing these files. Good reference for parallel independent reads: `src/lib/loadSpotlightItems.ts`.

## Dashboard cold open

Opening the dashboard waits on several sequential Supabase rounds:

1. Settings: storage → `getUser()` → `profiles`
2. Boards via `useBookmarks`
3. After board pick: `useBoardColumns` and `useCategories` (categories, then bookmarks)
4. Footer: category count, then bookmark count

Keep cache-first behavior in the board/category/column hooks.

## Slow reads

| Location | Problem | Prefer |
|----------|---------|--------|
| `src/hooks/useCategories.ts` (~134–157) | Categories fetch, then bookmarks with `.in('category_id', ...)` | One nested `select` with `bookmarks(...)` |
| `src/pages/Dashboard.tsx` `loadSearchData` (~340–358) | Categories then bookmarks, sequential | `Promise.all` or reuse shared load path |
| `src/pages/Dashboard.tsx` footer counts (~368–381) | Two independent `count` queries in series | `Promise.all` |
| `src/pages/Dashboard.tsx` `handleExportHtml` (~937–947) | Boards → categories → bookmarks; `select('*')` | Parallel where possible; select only export columns |
| `src/contexts/SettingsContext.tsx` `persist` (~147–163) | Extra `getUser()` on every setting change before profile `update` | Reuse session/user id already in app state |
| `src/contexts/SettingsContext.tsx` load (~89–134) | Waits for storage then profile; no snapshot can block paint (`return null`) | Keep snapshot fast-path; avoid blocking paint when cache exists |

## Slow writes (N requests + refetch)

| Location | Problem | Prefer |
|----------|---------|--------|
| `src/pages/Dashboard.tsx` board drag reorder (~1433–1438) | `for` + `await` each board `update`, then `refetchBoards` | `Promise.all`; skip success refetch if optimistic state is correct |
| `src/pages/Dashboard.tsx` bookmark drag reorder (~1506–1511) | Same pattern for bookmarks | Same as above |
| `src/pages/Dashboard.tsx` category drag (~916–923) | Already `Promise.all`, still one request per category | Keep parallel; avoid extra refetch |
| `src/pages/Dashboard.tsx` orphan column assign (~802–811) | Sequential `await` in loop | `Promise.all` |
| `src/pages/Dashboard.tsx` HTML import (~987–1022) | Insert each board/category/bookmark in nested loops | Batch `.insert(rows)` per table after parent ids exist |
| `src/pages/Dashboard.tsx` duplicate board (~1116–1155) | Sequential column/category/bookmark inserts | Batch inserts where ids allow |
| `src/pages/Dashboard.tsx` create board columns (~1072–1078) | Insert columns one-by-one | Single `.insert(rows)` |
| `src/pages/Dashboard.tsx` duplicate category (~1258) | Insert bookmarks one-by-one | Single `.insert(rows)` |
| `src/pages/Dashboard.tsx` `persistBoardColumnCount` / `persistBoardSortOrder` (~731–764) | Optimistic UI then `refetchBoards` on success | Refetch only on error |
| `src/hooks/useAuthenticatorEntries.ts` `updateOrder` (~145–154) | Sequential `await` per authenticator row | `Promise.all` |
