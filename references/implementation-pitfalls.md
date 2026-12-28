# Implementation Pitfalls & Structural Invariants

Consolidated field-tested engineering pitfalls, AST invariants, and host/environment gotchas encountered across complex implementation runs.

---

## 1. Concurrency & Workspace Hygiene

- **Dual-agent workspace conflict**: When multiple agents or editor instances target the same repo, `git` lockfiles (`index.lock`) or untracked temp edits collide silently. Check active agent processes during `DISCOVER` (`ps aux | grep -E 'opencode|antigravity|agy'`), verify git status/branches, and never kill or overwrite another active agent's checkout without explicit user coordination.
- **Orphaned dev/preview servers**: Long-running servers left on test ports cause Playwright, curl checks, or E2E runs to hit stale code. Inspect listening ports and stray server processes (`lsof -i :<port>` or `ss -ltnp`, `ps aux | grep serve_dist`) before launching verification suites.
- **Git checkout confusion & untracked files**: Two local clones of the same project cause edits in the wrong tree or lost commits. Follow [Git Recovery and Scan](git-recovery-and-scan.md) (`git remote -v`, `git status -sb`, `git worktree list`) before modifying code.

---

## 2. Architecture, Scope & Policy Integrity

- **A tunable rule belongs in one pure policy module**: Never scatter magic numbers, feature thresholds, rate limits, or allowlists across React components, route handlers, and background workers. Extract one pure, unit-tested policy module and import it everywhere so tweaks happen in one place.
- **Single-source contract alignment**: Schema enums, template examples, and state tables drift easily when edited separately. Validate all structured docs against Draft 2020-12 JSON Schemas (`check-jsonschema` / `pytest`) as part of verification.
- **Silent mock/stub fallbacks & placeholder leaks**: Never hide unimplemented paths behind dummy objects, bare `except Exception: pass`, `TODO` / `FIXME` stubs, or mock returns in production code. Use `ast-grep` (e.g., `sg -p 'except Exception: pass' -l python`) or static linters to catch silent fallbacks before `FINAL_AUDIT`.
- **Plan-scan & shell flag precision**: `rg` expects `-g` (not `--glob` in compact rules unless consistently supported), and quoted glob patterns prevent shell expansion bugs; see [Plan Scan Dispatcher](plan-scan-dispatcher.md).
- **Non-POSIX shell & environment quoting**: Fish shells, active Conda environments, and Windows/WSL bridges alter PATH and globbing (`$status` vs `$?`, unquoted `$()`). Prefer explicit interpreter invocations (`python3 -B`, `bash -lc`) and quote variable expansions (`"$var"`).
- **Prefer targeted enhancement over rewriting a green baseline**: A file that already passes every gate encodes an implicit API contract that tests, schemas, and docs depend on; a from-scratch rewrite silently breaks that contract and can introduce hangs or type errors the original never had. Save the WIP (`git diff > <scratch>/wip.patch`), restore the baseline (`git checkout -- <files>`), confirm the gates green, then apply contract-preserving fixes; salvage untracked work via [Git Recovery and Scan](git-recovery-and-scan.md).
- **Author escaping-heavy code with `write_file`, not shell heredocs**: Write files containing nested quotes, regex literals, or backslash-heavy strings (SARIF/JSON templates, lexer patterns) with `write_file`, which stores content literally. Shell heredocs and `python3 -c "..."` add escaping layers that mangle those literals into `SyntaxError`s masquerading as code bugs; reserve `-c`/heredocs for short, quote-free probes.
- **Isolation-loaded scripts stay self-contained**: Scripts loaded via `importlib.util.spec_from_file_location` (plugin/probe/test-harness loaders) have no package or `sys.path` context, so a bare `import sibling_module` fails at load time. Keep such scripts self-contained, or explicitly bootstrap `sys.path` from `__file__` before importing siblings, and re-verify the loader path after adding any cross-import.

---

## 3. Domain, Build & Asset Pipelines

- **Convex array index vs accumulating mutations**: Indexing a `v.array()` field and querying with exact equality (`.eq("deviceIds", [id])`) returns zero rows once a mutation appends a second element. Keep mutations exact-replace or filter with array inclusion; see [Convex Array Index Match](convex-array-index-match.md).
- **Places API (New) `radius` vs legacy `radiusMeters`**: The Places API (New) `places:searchNearby` endpoint requires `"radius"` inside `locationRestriction.circle` — passing legacy `"radiusMeters"` returns HTTP 400. Verify against the live endpoint, not a mock fallback; see [Places API Radius](places-api-radius.md).
- **Webpack bundle budget vs Three.js / heavy 3D assets**: Default asset size hints (`244 KiB`) fail CI or silently bloat builds when bundling `three` and WebGL chunks. Configure tree-shaken ES imports (`three/examples/jsm/...`), split async dynamic `import()` chunks for scenes/loaders, and tune `performance.hints` / chunk budgets consciously.
- **Blender headless pipeline for game assets**: Never assume a GUI display server exists during asset export. Run `blender --background <scene.blend> --python <export_script.py>`, pin output format (`.glb`/`.gltf`), normalize scale/axis orientation (`+Y` up), and verify exported file presence and vertex/material counts from CLI.

---

## 4. Browser, Verification & Definition of Done

- **Real-profile Chromium & DevTools inspection**: Headless inspection should prefer `chrome-devtools` MCP (`--executablePath /usr/bin/brave-browser`) when inspecting real browser profiles, cookies, or DOM/network traces, falling back cleanly when no GUI profile exists; see [Browser Real Profile](browser-real-profile.md).
- **"Done" means committed and, when it ships, deployed and read back**: Passing local unit tests does not finish a deployable change. When the task involves shipping, commit clean changes (never `git push` unless explicitly requested), verify the deployed/installed target (or synced skill mirror), and read back the live endpoint/file from disk/HTTP to confirm what actually landed. Sync skill mirrors only from a gate-green tree — mirroring a broken WIP propagates the breakage to every install; re-sync after restoring a passing baseline.
- **Post-edit test integrity & fresh runs**: Always re-run full verification (`pytest`, `ruff`, `mypy`, builds) after the *final* edit; never relax, skip, or comment out assertions to force green builds — a gutted test passes vacuously and is worse than a failing one because it hides the defect while reporting success. Never rely on pre-edit outputs or a prior completion summary; re-run the gates fresh and report only observed counts and exit codes.
- **Diagnose a hanging test suite with faulthandler**: When `pytest` times out rather than fails, run `pytest -o faulthandler_timeout=<seconds> -x <test>` to dump the stuck thread's stack — it pinpoints infinite loops/recursion (e.g. an AST visitor that re-visits its own node) that a plain timeout only reports as a hang. Pair it with a fast direct import (`timeout 10 python3 -c 'import mod'`) to isolate the fault to the call rather than module load.
- **Negative/PII-scan tests use self-avoiding generic invariants**: A test that bans private strings must not embed those literals (it leaks them into the repo and git history) and must not exempt its own `tests/` directory. Assert generic invariants instead — RFC-2606 email-domain allowlists, placeholder home-path allowlists, and token-shaped secret regexes (`ghp_[A-Za-z0-9]{36}`, `AKIA[0-9A-Z]{16}`) whose own pattern text cannot self-match because the character after the prefix is `[`, not a token character. Construct any unavoidable literal needle via concatenation so the full string never appears in source.
