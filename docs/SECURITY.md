# agentic-web — Threat model (SECURITY.md)

> The baseline for weighing risk. When adding a feature, read the trust boundaries first. Detailed guardrail audits use the `agent-guardrail-gate` skill.
> Last updated: 2026-12-25

## Assets

- **Visitor LLM keys and setups** — held in browser `localStorage` (`nsweb-byok-profiles-v1`), the tab's `sessionStorage`, and, on loopback hosts only, a 180-day cookie (`nsweb_byok_profiles_v1`). A key buys model calls and must never reach a partner site or a URL.
- **Visitor page state** — cart, order, booking and reservation data kept in page memory, including booking confirmation codes (now drawn with `crypto.getRandomValues` through `randomIndex`, commit `d1d2c3f`).
- **The site's public agent files** — `agent-manifest.json`, `<network>.network.json`, `links.json`, `agent-mcp.json`, `.well-known/*` and `bridge/`, served with `Access-Control-Allow-Origin: *`.
- **Publisher-funded proxy key** — held only by the site operator's server-side proxy (for example a Cloudflare Worker), never in a static page.
- **Integrity of executed code** — the vendored browser runtime (`skills/agentify-website/runtime/`, copied byte for byte into every site), the coded-tool sandbox worker and the generated network files.

## Actors

- **Visitor** — owns the BYOK key and confirms irreversible actions and cross-site consent cards.
- **Site owner / developer** — writes the HOCON network, manifest, actions and bridge sharing rules.
- **Peer agentic site** — another origin calling this site's network; semi-trusted, allowed only when its origin is in `allowed_peers` (unless `peer_policy: "open"`).
- **LLM router / model** — receives the visitor's chosen conversation and the page data that tools return; its output is untrusted input.
- **Attacker** — a malicious page on the same loopback host name, a compromised or prompt-injected partner network, or a malicious coded-tool bundle.
- **AI agent running the skill** — may edit a site; its generated files are checked by `build_network.mjs --check`.

## Trust boundaries

1. **Browser ↔ LLM router** — the key goes only to the visitor's chosen router in the `Authorization` header; never in a URL, never to a partner site. `serve_site.mjs --log` records header names but not values.
2. **Calling site ↔ partner site** — nothing is sent before the visitor answers the consent card; the partner runs in a frame on its own origin with only the actions `bridge/bridge-actions.js` shares with the caller's origin; a write opens the partner's own window for confirmation; a partner cannot call back to the caller.
3. **Page ↔ model output** — every runtime value passes `escapeHtml`; model HTML goes only through `renderSafeHtml` (`runtime/cruse-render.js`); DOMParser output stays out of the live page; the Trusted Types policy is `agentify-website`; the only script URL is the runtime's sandbox worker.
4. **Host page ↔ coded-tool sandbox worker** — an isolated module worker with network APIs disabled; it requires the worker CSP `default-src 'none'; script-src blob:; connect-src 'none'; worker-src 'none'`; the host rejects bundles with static or dynamic `import`; the worker refuses to run when the CSP does not block code generation.
5. **Static host ↔ browser** — CORS `*` only on the six public agent files, never on business endpoints; HTTPS in production; `bridge/` must not send `X-Frame-Options` or a narrow `frame-ancestors`; injected form fields, HOCON/network JSON, partner responses and URL parameters are untrusted.
6. **Loopback development host** — the cookie mirror covers every port of the same host name; linked sites must use different host names (`127.0.0.1`, `localhost`, `[::1]`).

## Threats (STRIDE)

- **Spoofing** — a page pretending to be a partner: the partner origin must be in `allowed_peers`, and the consent card shows the partner's label, host and whole request before any contact.
- **Tampering** — hand-edited generated files or a changed runtime copy: `build_network.mjs --check` fails on out-of-date files, and linking test L8 checks `runtime/` is byte-identical to the skill's copy.
- **Repudiation** — irreversible actions show a confirmation dialog with the details; partner writes are confirmed in the partner's own window; the visitor can decline.
- **Information disclosure** — prompt injection through a partner network, a tool result or page text tries to read the key or unrelated data: the key is never sent to the partner, the sandbox worker has no network, page data reaches the selected router only through declared actions, and shared results carry no `sly_data` (the `remote_call` trace has empty `sly_data`). The loopback cookie is readable by any page on that host name — documented; use a low-limit key locally.
- **Denial of service** — runaway model loops: `max_steps`, the 90-second turn limit, and the caller's step limit for partner networks; time on a consent card does not count against the turn.
- **Elevation of privilege** — the model calling `website_*` writes: actions validate arguments against their JSON Schema; `read` and `write` run without a dialog only when the site marks them so; `irreversible` always asks the visitor; the model cannot change these marks; a partner gets only bridge-shared actions.
- **Supply chain** — no npm dependencies (Node standard library only); the runtime is a vendored copy of nsdeploy at `53a787c` (Apache-2.0, `runtime/LICENSE.txt`); fonts are self-hosted under the SIL Open Font License; no third-party scripts.
- **Weak randomness** — reservation and booking codes were drawn from `Math.random()`; fixed in `d1d2c3f` with `crypto.getRandomValues` and rejection sampling.

## Secrets

- Visitor keys stay in the browser (`localStorage`, tab `sessionStorage`, loopback cookie mirror only on `localhost`, `127.0.0.1` and `[::1]`); never put a key in a URL, a committed file, `docs/`, a network file or a log.
- `.env`, `.venv` and similar paths are gitignored; the repository has no `.env` or key file. Tests use a fake key and a scripted router, so no model is called.
- A publisher-funded site keeps its provider key in its server-side proxy secret and sets a hard spending cap; the static manifest carries only `publisher_funded: true` and the proxy URL, and a visitor's key is never sent to that URL.
- Before commit, run the standard lint (RS-10 scans for AWS, GitHub, Slack, OpenAI, Google and private keys, resident numbers and mobile numbers) and review `git diff` for keys.
- If a key leaks, revoke it at the provider at once, delete the saved setup in the browser and rotate the affected proxy secret.

## Reporting a vulnerability

Report privately through the upstream GitHub security advisories: https://github.com/cognizant-ai-labs/agentic-web/security/advisories — do not open a public issue. The root `SECURITY.md` holds the reporting policy (acknowledgement within 48 hours, a fix, then public disclosure after a fix is released). For this fork, mention `changgi/agentic-web` in the advisory if the issue is in the fork's list entry or the `d1d2c3f` change.
