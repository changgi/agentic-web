# Weekly maintenance (WEEKLY_MAINTENANCE.md)

> Once a week. An agent may run the reading and measuring steps; commit, push, deploy and delete wait for the owner's approval. Results are written as numbers (for example, "217 → 217 tests").
> Last updated: 2026-12-25

## Checklist

- [ ] **Dead code** — list functions, files and exports no one imports in `skills/agentify-website/`, `examples/` and `tests/`, with line counts.
- [ ] **Unused dependencies** — there is no `package.json`; check every `import` resolves inside the repository and that no file expects an npm package. Note any new file that assumes one.
- [ ] **Flaky tests** — run `node --test "tests/**/*.test.mjs"` three times and compare pass/fail/skip counts; record any test that changes outcome, and read the skip reasons (4 skips are expected: 2 need a browser for the pizza page HTML, 1 needs Chrome, 1 is a fixture topology case).
- [ ] **CI time** — duration of the latest `ci` workflow on `main` (`gh run list -R changgi/agentic-web -w ci -L 5`) and the change from last week; compare the p90 with the `ci_p90_minutes` budget of 10.
- [ ] **Bundle · repository size** — `git count-objects -vH`, total repository size and the five largest tracked files; confirm the `examples/*/fonts/*.woff2` files and `runtime/` copies have not grown by accident.
- [ ] **Docs fresh** — README commands, the Node ≥22 requirement, the test counts in `docs/PRODUCT.md` and the example partner URLs still match the code; `build_network.mjs --check` passes for all three examples.
- [ ] **Dependencies · security (의존성·보안)** — Node ≥22 on the runner; review `docs/SECURITY.md` threats against the code; scan for secret-like strings (비밀 키·토큰); check upstream advisories and known 취약점 and the `d1d2c3f` CSPRNG code path.
- [ ] **Leftover markers** — count `TODO` and `FIXME` comments in code (`grep -rnE "TODO|FIXME" skills examples tests docs | wc -l`) and compare with last week.
- [ ] **Error log** — open the three example sites in a browser or run the Chrome linking check (`node tests/linking/chrome/run_linking_check.mjs`) and list the top three repeated console errors.
- [ ] **Standard gates** — run `agentic-repo-standard lint` and `run` on this repository and record the score and the measured `ready_ms`.

## Report format

| Item | Last week | This week | Action (done / owner decides) |
|---|---|---|---|
| e.g. test failures | 0 | 0 | none |
| e.g. CI duration | 1m 12s | 1m 05s | done |
| e.g. `ready_ms` | 420 | 380 | done |
