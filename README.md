> Maintained in [chirag127/serp-oriz-highlight-userscript](https://github.com/chirag127/serp-oriz-highlight-userscript). [Install](https://raw.githubusercontent.com/chirag127/serp-oriz-highlight-userscript/main/serp-oriz-highlight.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# SERP: highlight oriz-recommended sites

Adds a small gold star next to search results when the site appears in [links.oriz.in](https://links.oriz.in) — the curated 2026 dev-sites directory. Hover the star for why we picked it, its tier, and whether it matches our stack.

## Install

- Direct raw: open [`serp-oriz-highlight.user.js` (raw)](https://raw.githubusercontent.com/chirag127/serp-oriz-highlight-userscript/main/serp-oriz-highlight.user.js) with Tampermonkey / Violentmonkey / ScriptCat installed

- Badge: [![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/serp-oriz-highlight-userscript/main/serp-oriz-highlight.user.js)

## Run and test

There is no build step and no test suite. Install the script in a userscript manager and open a supported search page. Syntax check: `node --check serp-oriz-highlight.user.js`.

## Configuration

Constants at the top of the script: `DATA_URL`, `CACHE_KEY` (`oriz_links_cache_v1`), `CACHE_AGE_KEY`, `CACHE_TTL_MS` (24h), and palette colors. There is no settings UI.

## Project layout

- `serp-oriz-highlight.user.js` - the whole userscript (metadata block, data, adapters, UI, main loop).
- `okf/` - knowledge bundle. Start at [`okf/index.md`](okf/index.md).
- `LICENSE` - MIT.

## Supported search engines

| Engine | URL pattern | Adapter |
|---|---|---|
| Google | `www.google.com/search*`, `www.google.co.in/search*` | `div.g`, `div[data-hveid]` |
| DuckDuckGo | `duckduckgo.com/*` | `article[data-testid="result"]`, `li[data-layout="organic"]` |
| Bing | `www.bing.com/search*` | `li.b_algo` |

Adding another engine is one entry in the `ADAPTERS` array — see the source. PRs welcome.

## Data source

Fetches [`https://links.oriz.in/search-index.json`](https://links.oriz.in/search-index.json) once per 24h, caches in `GM_setValue`. On fetch failure, falls back to stale cache. While the cache is fresh, SERP loads make no fetch; with no cache and failing fetches, it retries on every load.

The JSON is a flat list produced by the [`chirag127/links-site`](https://github.com/chirag127/links-site) Astro build. Includes: `name`, `url`, `tier`, `review`, `why`, `stack_match`, `slug`, `category` (`category` and `url` are not read by the tooltip; `url` hosts are used for matching).

## Design

- Palette matches `links.oriz.in` — navy `#0a1929` tooltip on gold `#ffb700` accent, blush `#ff8a95` tier chip
- Star is 14px, non-intrusive, appended to the result-title anchor
- Tooltip is z-index max, positioned below the anchor
- No React, no dependencies, no build step — pure userscript

## Privacy

- One HTTP GET per 24h to `links.oriz.in`
- Zero analytics, zero telemetry, zero third-party
- `@connect links.oriz.in` in the metadata block (Tampermonkey enforces)

## Cross-refs

- Companion site: [links.oriz.in](https://links.oriz.in)
- Repo: [`chirag127/links-site`](https://github.com/chirag127/links-site)
- Rules: [`userscript-author-handle` rule](https://knowledge.oriz.in/rules/development/userscript-author-handle.html) ([GUESS] link not verified), [`userscript-prototype-via-tweeks` pattern](https://knowledge.oriz.in/decisions/apps/userscript-prototype-via-tweeks.html)

## License

MIT — see [`LICENSE`](LICENSE).
