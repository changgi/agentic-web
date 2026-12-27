# agentic-web — Product principles (PRODUCT.md)

> The shared baseline for deciding what to build in this repository. Read it before changing code or copy.
> Last updated: 2026-12-25 · Fork `changgi/agentic-web` (upstream `cognizant-ai-labs/agentic-web`, branch `main`)

## Problem

Personal AI agents are trapped inside the platforms that host them. Without an open contract, a business cannot make its site discoverable to an agent, and an agent cannot call another site's services. This repository is the reference implementation of the Open Agentic Web minimum viable specification: a public JSON agent network, a browser runtime that runs it on the visitor's own LLM key, the site's own functions exposed as `website_*` tools, and a consent-card link so one agentic site can call another. It also carries the `agentify-website` skill that turns an existing static site into a compliant one, three runnable Marrow Point examples, and the community list in `docs/agentic_websites.md`.

## Users

- **Site owner / developer** (hackathon participant or site maintainer): follows `skills/agentify-website/SKILL.md` to add a grounded assistant, expose the site's own actions, build the published network files and verify the result with Node.
- **Visitor**: chats with the embedded assistant in the browser using their own BYOK key or router; approves irreversible actions and cross-site calls on consent dialogs and cards.
- **Peer agentic site**: another origin whose network calls this site's network. It receives only the actions `bridge/bridge-actions.js` shares with its origin, runs on the visitor's model and step limit, and must be listed in `allowed_peers` unless the site sets `peer_policy: "open"`.
- **Fork maintainer (`changgi`)**: keeps the fork green, contributes list entries (`docs/agentic_websites.md`) and security fixes (`d1d2c3f`) upstream.

## Non-goals

- No server-side LLM proxy, visitor accounts, or billing in this repository. A visitor brings their own key (BYOK); publisher-funded inference runs on the site operator's separate proxy and key.
- No real payment, order or reservation. The Marrow Point examples keep all state in page memory.
- Not a hosting service and not a deployment pipeline: any static host with HTTPS and the CORS and worker headers in `skills/agentify-website/references/bundle_and_hosting.md` works.
- Not a general agent framework: networks are declarative JSON/HOCON data executed in the browser, not server-side code.

## Success metrics

- `node --test "tests/**/*.test.mjs"` → 0 failures. Measured 2026-12-25: 217 tests, 0 fail. Locally without Chrome: 213 pass and 4 skipped; on the Ubuntu CI runner with Chrome: 214 pass and 3 skipped. Skipped tests are browser or topology cases and are reported, never counted as pass.
- `node --test "examples/*/tests/*.test.mjs"` → 122 tests, 0 failures (guesthouse 35, harbor tours 55, pizza 32).
- `build_network.mjs --check` on the three agentified examples exits 0 with no ERROR and no file out of date.
- `check_partner.mjs http://127.0.0.1:8083/little_oven_pizza --origin http://127.0.0.1:8080` exits 0 against the locally served site (`OK: ... can be called from ...`).
- `serve_site.mjs` becomes ready (HTTP 200 on `/`) within the `ready_ms` budget of 3000 ms.
- Every push to `main` runs the `ci` workflow and ends in success.
- `python3 scripts/gate_selftest.py` → 4 cases pass (clean + public-file `Access-Control-Allow-Origin: *` removed · sandbox worker CSP weakened · plain-HTTP partner URL accepted). `python3 scripts/verify_doc_sync.py --gate` → 7/7 facts match the repository (217 tests · 122 example tests · guesthouse 35 · harbor tours 55 · pizza 32 · 3 `agentify-website` scripts · 3 agentified examples).
