---
type: Playbook
description: Checks available for serp-oriz-highlight; there is no build or test suite.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build, or tests.

## Syntax check

```sh
node --check serp-oriz-highlight.user.js && echo SYNTAX_OK
```

Healthy output (verified 2026-12-07):

```text
SYNTAX_OK
```

## Manual test

Install the script in Tampermonkey, Violentmonkey or ScriptCat. Search Google, DuckDuckGo or Bing for a site that is listed on links.oriz.in. Healthy result: a gold star next to the result title, with a tooltip when you hover it. Not run offline.
