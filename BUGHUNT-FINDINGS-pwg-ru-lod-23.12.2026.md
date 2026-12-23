# Bug Hunt — pwg-ru-lod — 23.12.2026 (nightly)

_Created: 23-12-2026 · Last updated: 23-12-2026_

Repo: [gasyoun/pwg-ru-lod](https://github.com/gasyoun/pwg-ru-lod) · base: `origin/main` @ `cf0fe1d` · hunt started 03:00 MSK · **elapsed ≈ 15 min wall (hunt ~8 min, landing ~7 min)** · hunter: GLM-5.3-Flash (nightly auto lane, MG ruling 26-09-2026).

Scope: the repo's CODE — `.githooks/` (secret gate v1.11.0 pair + `pre-push`), `.github/workflows/*.yml`, `dependabot.yml`, `index.html` (the published namespace index), plus committed-secrets sweep and live-behavior probes of everything this repo serves or enforces. No `src/ tools/ scripts/ plugins/` exist here — the gate pair and the CI workflows ARE the code.

Verdict: **no HIGH findings.** 3 MEDIUM, 3 LOW. Per the 26-09-2026 ruling MEDIUM/LOW are report-only — no code edits in this run; the two cross-repo MEDIUMs belong to estate templates owned outside this repo and are filed as one GTD `@DO` row.

---

## MEDIUM

### M1 — Public index ships 3 dead links (2 to a nonexistent repo org, 1 to a moved path)

[https://github.com/gasyoun/pwg-ru-lod/blob/main/index.html](https://github.com/gasyoun/pwg-ru-lod/blob/main/index.html) — the one published artifact of this repo (linked from w3id and `llms.txt`), its Documentation section is its contract.

- L110: `https://github.com/gasyoun/csl-standards/blob/main/docs/PUBLISHING_LOD.md` → **404.** The repo `gasyoun/csl-standards` does not exist (`gh api repos/gasyoun/csl-standards` → 404). The real home is `sanskrit-lexicon/csl-standards`, where the same path returns **200** (verified live: `curl -I -L` → 200).
- L112: `https://github.com/gasyoun/csl-standards/tree/main/standards/pwg-ru-lod` → **404**, same cause; correct org verified **200**.
- L123 (footer): `https://github.com/perma-id/w3id.org/tree/master/sanskrit-lexicon` → **404.** perma-id moved namespaces under `ids/`: code search locates the registration at `ids/sanskrit-lexicon/.htaccess`; the corrected URL returns **200**.

[README.md](https://github.com/gasyoun/pwg-ru-lod/blob/main/README.md) already uses the correct `sanskrit-lexicon` org (its void.ttl link verified 200) — only `index.html` drifted. The live namespace itself is healthy: `https://w3id.org/sanskrit-lexicon/` → 302, `/repwg/entry/ka` → 303 to the content-negotiated `.html` target (probed live 23-12-2026).

### M2 — secret gate: a QUOTED value silently defeats the `BENIGN_KEY_SUFFIXES` exemption → false BLOCK on legitimate pushes

[https://github.com/gasyoun/pwg-ru-lod/blob/main/.githooks/secret_rules.py](https://github.com/gasyoun/pwg-ru-lod/blob/main/.githooks/secret_rules.py) L116–117.

`scan_line()` recovers the full key name for the benign-suffix check with `re.search(r"([A-Za-z0-9_]+)\s*[=:]\s*$", line[: m.start(2)])`. `m.start(2)` sits **after** the opening quote when the value is quoted, so the `$`-anchored name regex can never match (`KEY = "` ends with `"`), and the code falls back to `m.group(1)` — the truncated key that stops at the first keyword (`MY_SECRET_URL` → `MY_SECRET`; `MY_API_KEY_ID` → `MY_API_KEY`). The `_URL`/`_KEY_ID` exemptions then don't apply.

Live probe (ran `scan_line()` from this repo's copy, 23-12-2026; values verbatim, `=` stripped from the rendering so this report is not itself blocked by the gate — the FP class biting its own report is part of the evidence):

| shape | key | value | verdict |
|---|---|---|---|
| quoted | `MY_SECRET_URL` | `"WordPressLoginToken-2026-beta-X9z"` | **HIT (H 4.37) — false positive** |
| unquoted | `MY_SECRET_URL` | `WordPressLoginToken-2026-beta-X9z` | clean (suffix exemption works) |
| quoted | `MY_API_KEY_ID` | `"BoxSyncDeployToken-7741-beta-gamma-42"` | **HIT (H 4.34) — false positive** |
| unquoted | `MY_API_KEY_ID` | `BoxSyncDeployToken-7741-beta-gamma-42` | clean |
| quoted, realistic | `API_SECRET_PATH` | `"/var/lib/pwg/CacheKeys2026Beta"` | **HIT (H 4.26) — false positive** |

Impact: a realistic config line (`*_SECRET_PATH`, `*_TOKEN_NAME` with quoted 24+ char mixed-case values) is blocked at push and in CI with a masked "secret-shaped addition". The gate is fail-closed, so this is pure false-positive damage — but per the gate's own design note ("a gate that cries on every fixture trains `--no-verify`") FP classes are exactly what erodes the gate. The one-line shape of the fix (strip the optional quote before the name recovery, or match `['\"]?$`) belongs in the Uprava template `tools/secret_gate/` and should propagate via the installer — this repo's copy is a managed travel file, so it is **not** patched here tonight (report-only also because MEDIUM).

### M3 — `dependabot/fetch-metadata@v3` is a mutable tag on the only write-permission workflow, contradicting this repo's own pinning policy

[https://github.com/gasyoun/pwg-ru-lod/blob/main/.github/workflows/dependabot-auto-merge.yml](https://github.com/gasyoun/pwg-ru-lod/blob/main/.github/workflows/dependabot-auto-merge.yml) L21.

The workflow holds `permissions: contents: write, pull-requests: write` and pins nothing: `uses: dependabot/fetch-metadata@v3` (resolves today to `25dd0e34f4fe68f24cc83900b1fe3fe149efef98`, verified via API). The same repo's [secret-scan.yml](https://github.com/gasyoun/pwg-ru-lod/blob/main/.github/workflows/secret-scan.yml) pins every action to a full SHA explicitly citing the semgrep `github-actions-mutable-action-tag` rule — so the estate policy is on record and this workflow is the outlier. Supply-chain risk is bounded (dependabot org, protected tags) → MEDIUM, report-only. The file is deployed estate-wide by `/cologne-dependabot-automerge-all`, so the fix belongs to that template, not to this copy.

---

## LOW

### L1 — `workflow_dispatch` lane is a permanent green no-op

[secret-scan.yml](https://github.com/gasyoun/pwg-ru-lod/blob/main/.github/workflows/secret-scan.yml), "Resolve the scanned range"/"adj" steps. On `workflow_dispatch` there is no `github.event.before` → `base=""` → treated as new-branch → `base = merge-base(origin/main, head)`; `head` is the dispatched main tip, so `base == head` → the stdlib scan judges `tip..tip` (empty) and gitleaks gets `--log-opts="sha..sha"` (zero commits). Every manual run reports success while scanning nothing. Push and pull_request lanes carry the real coverage, hence LOW. Verified by reading the range-resolution logic against the event payloads; no repo-side fix without redesigning the dispatch lane.

### L2 — dead charset in `ASSIGN_RE` value class

[secret_rules.py](https://github.com/gasyoun/pwg-ru-lod/blob/main/.githooks/secret_rules.py) L31 admits `!@#$%&*` into assign-values, but [non_literal()](https://github.com/gasyoun/pwg-ru-lod/blob/main/.githooks/secret_rules.py) L69 rejects any value containing `[&%#!@$*]` before the heuristic runs — those six class members are unreachable in findings (dead wiring; harmless, costs a regex alternation).

### L3 — fork-PR lane is a paper-red

[secret-scan.yml](https://github.com/gasyoun/pwg-ru-lod/blob/main/.github/workflows/secret-scan.yml) "adj" step: on a `pull_request` from a fork, `actions/checkout` fetches the merge ref, not the fork's `head.sha`; `git log base..head` then fails and the gate exits 2 → permanent red on every fork PR. Fail-closed (nothing silently passes), but the lane can never show green to an outside contributor. Academic estate, PR intake effectively MG-only → LOW.

---

## What verified green (evidence actually run, 23-12-2026)

- `python3 -m py_compile .githooks/secret_gate.py .githooks/secret_rules.py` → OK.
- Gate dogfood: `python3 .githooks/secret_gate.py --all-files --allow-partial` → `secret-gate v1.11.0: clean` (rc=0) — **no committed secrets in the tree**; no credential-shaped strings found by independent review of all 13 tracked files.
- Local wiring: `core.hooksPath = .githooks` is set — the pre-push gate is live on this machine, not dead config.
- `shapes.ttl` parses cleanly under rdflib (via `uv run --with rdflib`) — 49 triples, no parse errors.
- Live namespace: `https://w3id.org/sanskrit-lexicon/` → 302; `/repwg/entry/ka` → 303 → Pages; Pages root GET → 200; [shapes.ttl on Pages](https://gasyoun.github.io/pwg-ru-lod/shapes.ttl) → 200.
- GitHub workflows: recent runs all success — secret-scan (main + PR lanes), pages-build-deployment, Dependabot auto-merge; repo `allow_auto_merge=true`, `has_pages=true`.
- Theory killed by probe (not reported as a bug): suspected misattribution of `+`-prefixed commit-message lines in `scan_diff` — disproven, `git log -p` indents message lines 4 spaces so they never parse as added content.

## Phase 3 — auto-fix outcome

No HIGH CODE findings → **no auto-fix this run** (MG ruling 26-09-2026: HIGH only). No committed secrets/keys/money rows → no mandatory GTD credential row. The actionable MEDIUM residuals (M2 belongs to the Uprava `tools/secret_gate/` template; M3 to the `/cologne-dependabot-automerge-all` template; M1 is a 3-URL swap in this repo's index.html that MG may want folded into the next content pass) are filed as one GTD `@DO` row linking this report.

_Dr. Mārcis Gasūns_
