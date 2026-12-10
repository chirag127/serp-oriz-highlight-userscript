---
type: Reference
description: Design decisions evident in the serp-oriz-highlight source.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- No dependencies and no build step. It is a single plain userscript.
- A 24h GM-storage cache, with fallback to the stale cache, so most SERP loads make no request.
- `@connect oriz.in` is the only network host. No telemetry.
- Engine support is data-driven: each engine is one `ADAPTERS` entry (`match`, `selector`, `urlFrom`, `titleAnchor`).
- The first entry per host wins, because the data can repeat a host across categories.
- The palette matches the old links directory: gold `#ffb700`, navy `#0a1929`, blush `#ff8a95`, cream `#f5efe0`.
- 2026-12-10: the data host moved from `links.oriz.in` (no longer resolves) to `https://oriz.in/links/search-index.json`, following the move from oriz subdomains to `oriz.in/<folder>/` paths. `@connect` is now `oriz.in`. On 2026-12-10 that JSON was not published yet (the URL returns the HTML site), so the script finds no matches until the links page publishes it.
