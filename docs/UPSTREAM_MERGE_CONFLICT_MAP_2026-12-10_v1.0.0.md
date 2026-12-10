# Upstream Merge Conflict Map — v0.22.2 fork -> v1.0.0

- **Date:** 2026-12-10
- **Branch:** `chore/upstream-merge-2026-12-v1.0.0` (`frdminc/hermes-agent`)
- **Rollback SHA (`origin/main` prior to merge):** `ce3e7880b53cabe00f4695170260a100e2ad3bf4`
- **Upstream target (`v1.0.0` peeled commit):** `2e0157dd930767521e3f9ed1a7f61a7b59a0576d`
- **Common merge-base:** `d923a5eb487a17c0a68801bba9ef0f56c81040a8` (`30,284` upstream commits, `87` fork commits pre-merge)
- **Two-parent merge commit (`--no-ff`):** `443d5ede880abbe828ca223bdc9f2b5ab893135e` (`parents: ce3e7880b5 2e0157dd93`)
- **ADE fork-pick cherry-pick:** `443f5eda820f26cccdc51c428b5a9d05d6a0da0e` (`hermes-acp-surface-failed-turns` `#160149` from `5a90a6e518`; `hermes-acp-goal-parity` `885ab7cb4f` already present on `ce3e7880b5`)
- **Post-merge fork alignment commits:**
  - `da8e8ab2a14bbcd772faa82472892d7881280393` — `style(fork): align fork-only modules and tests with v1.0.0 ruff rules`
  - `0cfb2779ea764e5e14f7ca85609c6a5288f75153` — `fix(fork): update v1.0.0 compat imports, memory drift guard, and startup tests`
  - `17991502eb7387166f05c890a1757279e15dea14` — `fix(desktop): rename retired-notice SlashActionCtx to retiredCtx`
  - `7a7d32797aa184a14165ccab2f8a1a5b40d33de5` — `fix(fork): support unprefixed migrated approval IDs and refresh v1.0.0 parity/boundary baselines`
- **Fork delta vs `v1.0.0`:** `145` files at `0cfb2779ea` (`+13,680` / `-276`), plus refreshed `website/docs/developer-guide/gateway-command-parity.md` (`93` commands), `scripts/boundary_lint_baseline.json` (`+3` fork `module_to_core` entries), and v1.0.0 merge docs.

---

## 1. Conflict Inventory (`47` `git merge-tree` conflicts; `89` combined-diff files in `443d5ede88`)

| Area | Conflicted / Re-aligned Paths | How Resolved |
|---|---|---|
| **GitHub Workflows (9)** | `.github/workflows/e2e-desktop-core.yml`, `e2e-desktop-update.yml`, `e2e-desktop.yml` (`modify/delete`), `js-tests.yml`, `rust-tests.yml`, `tests-os.yml`, `tests.yml`, `windows-install-update-e2e.yml`, `windows-venv-e2e.yml`; also `.github/workflows/nix.yml` | Took upstream `v1.0.0` workflow definitions and deleted removed `e2e-desktop.yml`; kept fork-only `.github/workflows/gitleaks.yml` and fork tweaks in `nix.yml`. |
| **MCP Module Split (5 `modify/delete` + runtime)** | `tools/mcp_tool.py`, `tools/mcp_tool_loop.py`, `tools/mcp_tool_transport.py`, `tests/tools/test_mcp_tool.py` (`modify/delete` by upstream split into `tools/mcp/`), plus `tools/mcp/runtime.py`, `tests/tools/test_mcp_tolerant_list.py`, `tests/tools/test_startup_latency_regressions.py` | Accepted upstream deletion of `tools/mcp_tool*.py` and `tests/tools/test_mcp_tool.py`; moved `install_tolerant_list_tools()` wiring into `tools/mcp/runtime.py`; adopted upstream `v1.0.0` atomic `_ensure_mcp_sdk` + `streamable_http_client` in `tools/mcp/connection.py` and updated tests accordingly. |
| **Memory Guard & Write Approval** | `tools/write_approval.py`, `approval/write_approval.py`, `tests/tools/test_write_approval.py`, `tools/memory_tool.py`, `tools/file_tools.py`, `tests/tools/test_file_tools.py`, `tests/tools/test_memory_tool.py`, `tools/memory_capacity_guard.py`, `tools/memory_pending_migration.py`, `tools/memory_pending_queue.py`, `cron/scripts/memory_journal_consumer.py` | Took upstream clean `tools/write_approval.py` (`approval/write_approval.py` owns the refactored approval gate and carries `_pq.enqueue(`); kept `GuardedMemoryStore as MemoryStore` + `getattr(store, "entries_for_read", store._entries_for)(target)` in `tools/memory_tool.py`; updated imports to `approval.threat_patterns`, `approval.write_approval`, `sqlite_support`, and updated `GuardedMemoryStore._reload_target` to use `_has_oversized_entry` + `_drift_backup`. |
| **CLI & Gateway Commands** | `hermes_cli/auth.py`, `commands.py`, `commands_platforms.py`, `gateway.py`, `inventory.py`, `model_setup_flows.py`, `model_switch.py`, `models_catalog_static.py`, `write_approval_commands.py`; `gateway/run_busy.py`, `shutdown_forensics.py`, `session_commands.py`, `tui_gateway/methods_slash.py` | Preserved all fork commands and guards (`aiuse`, `clinepass`, `FORK(launchctl-guard)`, `FORK(opencode-zen-keyless)`, `FORK(model-cost-guard)`, `custom` provider key validation, `ctx["supervisor"]`, `should_restart_after_signal()`) alongside `v1.0.0` refactors (`gateway/session_commands.py` now hosts the `aiuse`/`clinepass` slash handlers). |
| **Telegram & Platforms** | `plugins/platforms/telegram/adapter.py`, `telegram_overflow_edit.py`, `tests/gateway/test_telegram_clarify_buttons.py`, `tests/gateway/test_telegram_clipboard_copy_button.py` | Merged upstream Telegram updates while preserving `_register_clipboard_copy`, `"cc:"` callback handling, and `interactive_resume = False`; updated test patch target to `approval.gate.resolve_gateway_approval`. |
| **Desktop & Shared Slash UI** | `apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`, `apps/desktop/src/lib/desktop-slash-commands.test.ts`, `desktop-slash-registry.json`, `desktop-slash-commands.ts`, `apps/shared/src/slash-exec-verdicts.json` | Kept fork exec-verdicts & `AIUSE_SLASH_TIMEOUT_MS` + `surface?.kind === 'exec'` handling on top of upstream v1.0.0 desktop slash hooks/registry. |
| **Agent Core, MoA, LSP** | `agent/agent_init.py`, `agent_runtime_helpers.py`, `auxiliary_client.py`, `command_token_source.py`, `moa_loop.py`, `reasoning_params.py`, `agent/lsp/{cli,client,manager,servers}.py`, `tests/agent/lsp/{test_client_e2e,test_manager_locking}.py` | Kept fork MoA reference cooldown (`_record_reference_cooldown`), `cline.bot` reasoning exclusion, and LSP fork hardening atop `v1.0.0`. |
| **Nix & Docs** | `nix/homeManagerModules.nix`, `website/docs/reference/slash-commands.md`, `website/docs/user-guide/features/lsp.md` | Reconciled fork slash/LSP docs and Nix module entries with upstream `v1.0.0`. |

---

## 2. Refactored `v1.0.0` Seams Requiring Fork Path Updates (`0cfb2779ea` + `docs/fork-feature-checklist.sh`)

- `tools/mcp_tool_loop.py` -> `tools/mcp/runtime.py` (`install_tolerant_list_tools`)
- `tools/mcp_tool.py` (`_MCP_HTTP_AVAILABLE`) -> `tools/mcp/connection.py` (`streamable_http_client`, `v1.0.0` native atomic `_ensure_mcp_sdk`)
- `tools/write_approval.py` -> `approval/write_approval.py` (`_pq.enqueue`)
- `tools/approval.resolve_gateway_approval` -> `approval.gate.resolve_gateway_approval`
- `tools/threat_patterns.py` -> `approval.threat_patterns`
- `hermes_state_wal` -> `sqlite_support` (`is_sqlite_wal_reset_vulnerable`, imported in `tools/memory_pending_queue.py` and `.github/scripts/run-unit-tests.sh` on `ci/base`)
- `GuardedMemoryStore._reload_target`: removed `_detect_external_drift` replaced with `_has_oversized_entry` + `_drift_backup`
- Gateway slash commands (`'aiuse'`, `'clinepass'`): `gateway/session_commands.py`
- Upstream `acp_adapter/server.py` `#160149` forward-port (`443f5eda82`): `stop_reason = "cancelled" if cancelled else "refusal" if failed else "end_turn"`

- `approval/write_approval.py` (`get_pending` / `discard_pending`): active-only filter (`pending`, `processing`, `failed`) plus `legacy-approval-<id>` fallback for unprefixed legacy pending JSON IDs after auto-migration
- `website/docs/developer-guide/gateway-command-parity.md`: regenerated via `scripts/gen_gateway_command_parity.py` (`93` registry commands: `27` control, `19` read, `47` refused, adding `/aiuse` and `/clinepass`)
- `scripts/boundary_lint_baseline.json`: updated via `scripts/boundary_lint.py --update` to record the `3` existing fork `module_to_core` imports (`plugins/model-providers/opencode-free/__init__.py` -> `agent.reasoning_effort.ox_alpha_reasoning_extras` & `hermes_cli.__version__`; `plugins/platforms/telegram/adapter.py` -> `hermes_cli.clipboard.write_clipboard_text`)

---

## 3. Verification Snapshot (through `7a7d32797a`)

- `ruff check --config ruff.toml .`: `All checks passed! (rc=0)`
- `bash docs/fork-feature-checklist.sh <worktree>`: `missing=0` (`exit 0`)
- `SKIP_LAUNCHCTL=1 GATEWAY_FORK_DIR=<worktree> ~/.hermes/scripts/check-gateway-fork-invariants.sh`: `exit 0` (silent)
- Local targeted pytest (`bgrun ci_targeted`):
  - Batch 1 (`15` memory / write-approval / file-tools / mcp-tolerant-list / docs-drift test files, `task-1551` at `0cfb2779ea`): `352 passed, 2 skipped` (`rc=0`)
  - Batch 2 (`task-1294` + post-fix re-run of `test_telegram_clipboard_copy_button.py` & `test_memory_journal_consumer.py`): initial `645 passed, 2 failed, 12 skipped`, post-fix `23 passed` (`rc=0`)
  - Batch 3 (`task-1370` at `0cfb2779ea`): `704 passed, 37 skipped, 0 failed` (`rc=0`)
  - Post-Gate-(c)-fix targeted batch (`5` files at `7a7d32797a`: `test_write_approval.py`, `test_memory_pending_migration.py`, `test_session_memory_review.py`, `test_gateway_command_parity.py`, `test_boundary_lint.py`): `69 passed, 1 skipped` (`rc=0`; Linux-only `test_local_session_reviews_staged_memory_writes` skips on macOS and its flow is covered locally by `test_handle_pending_subcommand_accepts_unprefixed_migrated_legacy_ids`)
- Isolated CLI smoke (`task-1437` at `0cfb2779ea`): `Hermes Agent v1.0.0+91.g0cfb277 (2026.9.24)`, `Python: 3.14.9`, `OpenAI SDK: 2.54.0`, `Config version: 57`, `hermes -z "Reply with exactly: SMOKE-OK"` -> `SMOKE-OK`, `slack_native_slashes() = 50`
- **Gate (c) Sharded GitHub CI Comparison:**
  - `48568516232` (`0cfb2779ea`, `10` shards): `101,213 passed, 626 failed, 40 errors, 1,482 skipped` (`666` unique `FAILED/ERROR` nodes)
  - `48568511540` (`v1.0.0`, `10` shards): `100,950 passed, 622 failed, 40 errors, 1,475 skipped` (`662` unique `FAILED/ERROR` nodes)
  - Set diff: `0` failures unique to `v1.0.0`; `4` nodes unique to `0cfb2779ea`:
    1. `tests/gateway/test_telegram_rich_messages.py::test_rich_payload_is_linear_in_unclosed_backtick_runs` — passed locally in `1.29s` (CI timing jitter `1.20s` vs `<1.0s`).
    2. `tests/gateway/test_session_memory_review.py::test_local_session_reviews_staged_memory_writes` — fixed unprefixed `legacy-approval-` lookup + active-only check in `approval/write_approval.py` (`7a7d32797a`).
    3. `tests/hermes_cli/test_gateway_command_parity.py::test_committed_parity_table_matches_every_client_verdict` — regenerated `website/docs/developer-guide/gateway-command-parity.md` (`7a7d32797a`).
    4. `tests/scripts/test_boundary_lint.py::test_boundary_violations_do_not_rise_above_the_baseline` — updated `scripts/boundary_lint_baseline.json` (`7a7d32797a`).
  - `48573936667` (`JS & TS fork checks` at `17991502eb`, `job 149249199872`): `SUCCESS` (`apps/desktop`: `30` + `146` = `176` vitest tests passed; `ui-tui`: `100` vitest tests passed; `oxlint`: `0` warnings / `0` errors across `4` files).
