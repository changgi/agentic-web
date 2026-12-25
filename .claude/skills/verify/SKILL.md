---
name: verify
description: "Verify that a change to agentic-web actually works — run verify.recipe.json end to end (network file checks → serve a site → live partner check → Node tests) and compare the measured ready_ms with the numeric budget. Test output alone is not a pass."
---

# verify — run it, do not assume it

Before saying a change is done, use this skill. The commands, ports and numeric budgets are in the sibling `verify.recipe.json`.

## Rules

1. Follow the recipe's `build` → `launch` → `checks` order and actually execute it end to end (E2E). Unit tests alone do not replace it.
2. One command runs the whole recipe from the repository root:

   ```shell
   python3 <toolkit>/skills/agentic-repo-standard/scripts/repo_standard.py run --project .
   ```

   Requires Node.js 22 or newer on `PATH` (the repository has no npm dependencies).
3. A skip is a FAIL, never a pass. If the server did not start or a check could not run, report FAIL.
4. A `budgets` number (for example `ready_ms`) above its limit is a FAIL. A budget the tool cannot measure is left in `unmeasured_budgets` and written down as N/A — never as a pass.
5. On failure fix the cause and rerun; the result is written to `verify-report.json`.

## What the recipe runs

- **build** — `build_network.mjs --check` for the guesthouse, harbor tours and pizza sites (generated files up to date, network valid, no leftover markers).
- **launch** — `serve_site.mjs examples/marrow_point_pizza_agentified --host 127.0.0.1 --port 8083`, health `http://127.0.0.1:8083/`.
- **checks** — HTTP 200 on `/`; a live `check_partner.mjs` check of `little_oven_pizza` from another origin; `node --test "tests/**/*.test.mjs"`; `node --test "examples/*/tests/*.test.mjs"`.

## Manual equivalent

```shell
node skills/agentify-website/scripts/build_network.mjs examples/guesthouse_agentified/tidewhistle_guesthouse.hocon --manifest examples/guesthouse_agentified/agent-manifest.json --check
node skills/agentify-website/scripts/build_network.mjs examples/harbor_tours_agentified/marrow_point_harbor_tours.hocon --manifest examples/harbor_tours_agentified/agent-manifest.json --check
node skills/agentify-website/scripts/build_network.mjs examples/marrow_point_pizza_agentified/little_oven_pizza.hocon --manifest examples/marrow_point_pizza_agentified/agent-manifest.json --check
node skills/agentify-website/scripts/serve_site.mjs examples/marrow_point_pizza_agentified --host 127.0.0.1 --port 8083 &
node skills/agentify-website/scripts/check_partner.mjs http://127.0.0.1:8083/little_oven_pizza --origin http://127.0.0.1:8080
node --test "tests/**/*.test.mjs"
node --test "examples/*/tests/*.test.mjs"
```

## Budgets

Change `budgets` only with the recipe, and write one line saying why. `ready_ms` is measured by `run`; `ci_p90_minutes` is not measured by the tool and is reported as N/A.

## Out of scope (N/A, not pass)

- A real browser chat with a visitor's live LLM key is not in the recipe: it needs a key and network. The Node tests cover the same flows with a scripted router and a fake key.
- The headless Chrome linking check (`tests/linking/chrome/run_linking_check.mjs`) needs Chrome; without it the browser and topology tests skip and are reported as skipped, not passed.
- Deployment is not in the recipe; this repository is a static reference and is not deployed by default.
