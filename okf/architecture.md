---
type: Architecture
description: How serp-oriz-highlight fetches the links index and badges search results.
tags: [userscript, serp, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `serp-oriz-highlight.user.js`, wrapped in an IIFE.

1. Startup waits 250 ms: after DOMContentLoaded, or from script start if the page is already `interactive`/`complete`.
2. `currentAdapter()` picks an adapter by `location.hostname`. If none matches, the script stops.
3. `getList()` reads the cache (`oriz_links_cache_v1`, timestamp `oriz_links_cache_ts`). If it is newer than 24h, it is used.
   Otherwise `fetchList()` GETs `https://oriz.in/links/search-index.json` (8 s timeout). On failure it uses the stale cache, or an empty list.
4. `indexByHost()` builds a Map of hostname (no `www.`, lowercase) to the first item for that host.
5. `scan()` walks adapter rows and gets the result URL. It matches the exact host first, then a suffix match (`a.b.com` matches `b.com`). It appends a star with a tooltip to the title anchor.
6. A `MutationObserver` on `document.body` rescans for rows that load later. `data-oriz-scanned` and `data-oriz-marked` stop it from doing the same row twice.

GM API: it uses `GM_*` when present, otherwise `GM.*`.
Tooltip fields: `name`, `tier`, `review` or `why`, `stack_match`, `slug`. `name`, `review`/`why` and `slug` pass through `escapeHtml`; `slug` is not URL-encoded (no `encodeURIComponent`) in the href.
[VERIFIED] `tier` is put into the HTML without escaping, so it relies on trusted data.
