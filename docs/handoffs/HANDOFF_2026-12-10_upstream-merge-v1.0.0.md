---
schema_version: 1
handoff_id: a7e4
parent_handoff_ids: [59b0]
lineage: deterministic
chain: [standalone-f1f4]
repo: hermes-agent
workspace: wks_340e43b2604bb225 / ~/.cow/pastures/hermes-agent/upstream-merge-2026-12
branch: chore/upstream-merge-2026-12-v1.0.0
head_sha: 7a7d32797aa184a14165ccab2f8a1a5b40d33de5
created_at: 2026-12-10T15:37:00Z
writer: antigravity
---
# Handoff — Upstream `v1.0.0` Merge (`chore/upstream-merge-2026-12-v1.0.0`)

Parent `59b0` closed out the `v0.22.2` post-promotion queue on `ce3e7880b5`. This handoff records the `v1.0.0` upstream merge in CoW pasture `~/.cow/pastures/hermes-agent/upstream-merge-2026-12`, ready for PR merge (`--merge`, two-parent), live gateway promotion, and `/Applications/Hermes.app` `1.0.0` desktop installation.

## State Through `7a7d32797a`

1. **Git Lineage:**
   - Rollback `origin/main` tip: `ce3e7880b53cabe00f4695170260a100e2ad3bf4`
   - Upstream tag `v1.0.0` peeled commit: `2e0157dd930767521e3f9ed1a7f61a7b59a0576d`
   - True two-parent merge (`--no-ff`): `443d5ede880abbe828ca223bdc9f2b5ab893135e`
   - `ade-fork-picks` apply: `443f5eda820f26cccdc51c428b5a9d05d6a0da0e` (`#160149` `hermes-acp-surface-failed-turns` from `5a90a6e518`; `hermes-acp-goal-parity` `885ab7cb4f` already present)
   - Post-merge fork alignment commits: `da8e8ab2a1` (Ruff), `0cfb2779ea` (v1.0.0 compat imports/tests), `17991502eb` (`slash.ts` `retiredCtx`), `7a7d32797a` (`approval/write_approval.py` unprefixed legacy IDs + `gateway-command-parity.md` + `boundary_lint_baseline.json`)
   - Conflict details & fork delta inventory: `docs/UPSTREAM_MERGE_CONFLICT_MAP_2026-12-10_v1.0.0.md`
2. **Fork Invariant Watchdog & Checklist:**
   - `/Users/djbclark/.hermes/scripts/check-gateway-fork-invariants.sh` (`djbclark-hermes` `[master 12c3902]`) updated for `tools/mcp/runtime.py`; passes silently against both live `~/.hermes/hermes-agent` and the `v1.0.0` pasture (`SKIP_LAUNCHCTL=1`).
   - `docs/fork-feature-checklist.sh` updated for `v1.0.0` module paths (`missing=0`).
3. **ADE Forks System Integration:**
   - PR `https://github.com/frdminc/djbclark-ade/pull/1446` (`fix/hermes-fork-v1-enrollment`, head `dcbb05a347`, adversary `APPROVE` quoted) enrolls `hermes-agent` (`frdminc/hermes-agent`, `stable`) and adds `#160149` (`hermes-acp-surface-failed-turns`); intentionally held unmerged until `ade-merge-gate` is installed on `frdminc`.
4. **Verification:**
   - Lint/health: `ruff check --config ruff.toml .` `0` findings; `scripts/check_no_tmp_literals.py` clean across all new docs/code.
   - Local targeted batches (`bgrun ci_targeted`): Batch 1 (`15` memory/write-approval/file-tools/mcp/docs-drift files) `352 passed, 2 skipped`; Batch 2 + re-run of fixed files `645 passed, 2 failed` -> `23 passed` on fixed files; Batch 3 `704 passed, 37 skipped, 0 failed`; post-Gate-(c)-fix 5-file batch at `7a7d32797a` (`test_write_approval.py`, `test_memory_pending_migration.py`, `test_session_memory_review.py`, `test_gateway_command_parity.py`, `test_boundary_lint.py`) `69 passed, 1 skipped`.
   - Isolated CLI smoke (`HERMES_HOME` tmp): `v1.0.0+91.g0cfb277`, Python `3.14.9`, OpenAI SDK `2.54.0`, config version `57`, `hermes -z` -> `SMOKE-OK`, `slack_native_slashes() = 50`.
   - **Gate (c) Sharded GitHub CI Comparison:**
     - `48568516232` (`0cfb2779ea`, `10` shards: `101,213 passed, 626 failed, 40 errors, 1,482 skipped`, `666` unique `FAILED/ERROR` nodes) vs `48568511540` (`v1.0.0`, `10` shards: `100,950 passed, 622 failed, 40 errors, 1,475 skipped`, `662` unique `FAILED/ERROR` nodes).
     - `0` unique failures on `v1.0.0`; `4` nodes unique to `0cfb2779ea`: timing-jitter `test_telegram_rich_messages.py::test_rich_payload_is_linear_in_unclosed_backtick_runs` passed locally (`1.29s`), and the `3` fork deltas (`test_session_memory_review.py`, `test_gateway_command_parity.py`, `test_boundary_lint.py`) were fixed and verified at `7a7d32797a`.
     - `48573936667` (`JS & TS fork checks` at `17991502eb`, `job 149249199872`): `SUCCESS` (`176` desktop vitest tests, `100` `ui-tui` vitest tests, `oxlint` `0` warnings / `0` errors).

## Remaining Steps

1. Push `chore/upstream-merge-2026-12-v1.0.0` to `frdminc/hermes-agent`, open PR -> `main`, complete independent exact-head adversary review, and merge with **`gh pr merge --merge`** (never `--squash`).
2. Single-ticket Touch ID approval (`bgrun approve-local --for 2h --scope /Users/djbclark`): run `~/.local/state/hermes-promote/prewarm-v1.0.0.sh` -> `promote-run-v1.0.0.sh` -> Desktop app build (`source_completion.py --finish-update --desktop`) -> install `/Applications/Hermes.app` (`1.0.0`, `com.nousresearch.hermes`), verify codesign + slash commands + live gateway (`com.stayturgid.hermes-gateway`) + dashboard (`100.97.8.124:9119`), revoke ticket, retire pasture, and update `SESSION_LOG.md`.
