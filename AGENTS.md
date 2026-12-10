# serp-oriz-highlight

A single userscript. It adds a gold star next to Google, DuckDuckGo and Bing
results whose site is listed on links.oriz.in. Hovering the star shows a
tooltip with the reason, tier and stack match.

It is a child repo of the `chirag127/userscripts` collection
(`scripts/serp-oriz-highlight`). The collection builds the install catalog.

## Layout

- `serp-oriz-highlight.user.js`: the whole script (metadata block, data,
  adapters, UI, main loop).
- `okf/`: knowledge bundle. Start at `okf/index.md`.
- `README.md`: user-facing install and usage notes.
- `LICENSE`: MIT.

## Commands

There is no package.json, build, test suite or linter.

Syntax check (the only automated check):

```sh
node --check serp-oriz-highlight.user.js && echo SYNTAX_OK
```

Healthy output:

```text
SYNTAX_OK
```

Manual test: install the script in Tampermonkey, Violentmonkey or ScriptCat,
then search for a site listed on links.oriz.in. A gold star appears next to
the result title, with a tooltip on hover.

## Constraints

- Keep it one plain userscript: no dependencies, no build step.
- The only network host is `links.oriz.in` (`@connect`). No telemetry.
- Bump `@version` in the metadata block for every user-visible change.
- Add a search engine as one entry in the `ADAPTERS` array.
- Escape every data field put into tooltip HTML (`escapeHtml`).
- Do not add floating launchers or unsolicited panels to search pages.
- Commit here first, then update the gitlink in the collection repo.

## Knowledge

Read `okf/index.md` for architecture, commands and design decisions.
