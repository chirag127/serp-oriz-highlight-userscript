> Maintained in [chirag127/serp-oriz-highlight-userscript](https://github.com/chirag127/serp-oriz-highlight-userscript). [Install](https://raw.githubusercontent.com/chirag127/serp-oriz-highlight-userscript/main/serp-oriz-highlight.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# SERP: highlight oriz-recommended sites

Adds a small gold star next to search results when the site appears in the curated links directory at [oriz.in/links](https://oriz.in/links/). Hover the star to see why the site was picked, its tier, and whether it matches our stack.

## Install

- Direct raw: open [`serp-oriz-highlight.user.js` (raw)](https://raw.githubusercontent.com/chirag127/serp-oriz-highlight-userscript/main/serp-oriz-highlight.user.js) with Tampermonkey, Violentmonkey or ScriptCat installed.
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

Adding another engine is one entry in the `ADAPTERS` array. See the source. PRs welcome.

## Data source

Fetches `https://oriz.in/links/search-index.json` once per 24h and caches it with `GM_setValue`. On fetch failure it falls back to the stale cache. While the cache is fresh, search pages make no request. With no cache and failing fetches, it retries on every load.

Expected format: a flat JSON array of items with `name`, `url`, `tier`, `review`, `why`, `stack_match`, `slug` and `category`. The `url` host is used for matching. `category` and `url` are not shown in the tooltip.

Status (checked 2026-12-10): the old `links.oriz.in` subdomain no longer resolves, and the directory moved to `oriz.in/links/`. That page is still a placeholder, and `oriz.in/links/search-index.json` is not published yet. Until it is, the script shows no stars.

## Design

- Gold `#ffb700` star and accent, navy `#0a1929` tooltip, blush `#ff8a95` tier chip.
- The star is 14px, non-intrusive, and appended to the result-title anchor.
- The tooltip uses the maximum z-index and sits below the anchor.
- No dependencies and no build step: a plain userscript.

## Privacy

- One HTTP GET per 24h to `oriz.in`.
- No analytics, no telemetry, no third parties.
- `@connect oriz.in` in the metadata block (Tampermonkey enforces it).

## License

MIT. See [`LICENSE`](LICENSE).
