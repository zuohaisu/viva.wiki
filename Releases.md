# Releases

版本与发布流程：主仓库 [`.github/workflows/release.yml`](https://github.com/zuohaisu/viva/blob/main/.github/workflows/release.yml)（`v<version>` tag 触发）+ [`packaging/npm/README.md`](https://github.com/zuohaisu/viva/blob/main/packaging/npm/README.md)。所有 [GitHub Releases](https://github.com/zuohaisu/viva/releases) 是发布物的权威来源；本页保留各版本 release notes 的镜像。

**当前状态（2026-10-06）**：npm latest 与最新 tag 为 `v0.3.0`；0.3.1 release 准备在 [PR #67](https://github.com/zuohaisu/viva/pull/67)。

---

## v0.3.0（2026-10-04 · [GitHub Release](https://github.com/zuohaisu/viva/releases/tag/v0.3.0)）

> Migrated from `docs/releases/v0.3.0.md` @ 871a00a。

The V15 workbench-deepening series, grown from a day of real herdr use ([[V15-Workbench-Deepening]]), plus the QA-hardening fixes it went through.

### Added

- **File browser (V15-1)**: `f` in the workbench opens a worktree's file inventory (porcelain statuses, changed files first). `Enter` views a modified file as a diff against the worktree's recorded base SHA, or bounded content for clean/untracked files; the binary verdict is honest; paths are validated (relative, no `..`); `e` opens the file with the system opener.
- **PR cleanup (V15-2)**: worktree rows show PR state via `gh` (60s cache; unknown stays unknown). `D` twice — naming the exact path — releases and removes a worktree whose PR is MERGED, re-checked live and audited; closed/unknown states refuse.
- **Agent handoff (V15-3)**: `h` hands a worktree to another agent. The brief carries the task goal, the branch and the departing agent's last controlled summary, delivered into the new terminal; the departing terminal keeps running; the handoff lands in task history and the audit log.
- **Auto-sync (V15-4)**: `viva sync auto-pull on|off` (default OFF, persists) and `viva sync status`. When on, active projects' MAIN checkouts fast-forward (`--ff-only`, clean tree only, 5-minute TTL, off-thread, pause-gated, audited); task worktrees are fetched, never merged; rows show ahead/behind vs origin; failures degrade to a status note.
- **Rate-limit recovery (V15-5)**: agents report `rate_limited` with a required RFC3339 `reset_at`; the resident server sweeps due plans once a second and prompts the terminal to continue. Plans persist across restarts; overdue ones expire with a record instead of executing blindly. `viva recovery list | schedule --terminal <id> --at <rfc3339> [--task <id>] | cancel --id <n>`.

### Hardening

The series went through six QA rounds; notable fixes: char-boundary-safe diffs, single-flight sync and fetch-gate splitting, owner-only toggles, cleanup lock split, protocol timeouts carried through, and a terminal reader that survives `EINTR`/`EAGAIN` (the CI high-volume flake root cause).

### Safety and limitations

- All socket-mutating V15 requests sit behind the existing grant gate ([[ADR-0007]]); every outcome lands in the office event log.
- Auto-sync never merges task worktrees and never runs on dirty trees; member-initiated dispatch and stopping still require a live grant.
- `gh`-derived PR state is cached for 60s and unknown when `gh` is absent; cleanup refuses on unknown state.
- No schema migration: existing VIVA_HOME state opens as-is.

---

## v0.2.1（2026-10-01 · [GitHub Release](https://github.com/zuohaisu/viva/releases/tag/v0.2.1)）

> Migrated from `docs/releases/v0.2.1.md` @ 871a00a。设计记录见 [[CLI-Update-Validation]]。

### Added

- `viva update`: upgrade this installation to a newer stable version.
- `viva update --check`: check the installation's release channel without replacing the executable or installing packages.
- Global npm installations upgrade through npm at their original prefix, keeping the wrapper and platform package in sync.
- Standalone macOS installations use official GitHub Release artifacts: bounded HTTPS download, SHA-256 verification, version probe and atomic executable replacement. Failed native validation preserves the old binary; equal/older versions are not installed.

### First upgrade from v0.2.0 or earlier

Older binaries do not have `viva update`; install v0.2.1 once first:

```bash
npm install --global @zuohaisu/viva@0.2.1
viva --version
viva update --check
```

For standalone installations, download `viva-macos-arm64.tar.gz` (Apple Silicon) or `viva-macos-intel.tar.gz` (Intel) and its SHA-256 checksum from [this release](https://github.com/zuohaisu/viva/releases/tag/v0.2.1).

### Safety and limitations

- Updates do not open/migrate VIVA_HOME, alter member/task/history records, stop agents or restart servers. Activate the installed server explicitly with `viva server-restart`, then reconnect the TUI.
- Native updates replace only the executable; refresh bundled Pi extension sources separately if needed. Checksums provide integrity, not an independent publisher signature.
- Local npm installs update with `npm install @zuohaisu/viva@latest` inside their project. npm owns its installation/failure behavior; native atomic replacement guarantees do not apply to npm package installation.
- No sudo, automatic background upgrades or overwrite of Cargo build outputs.

---

更早版本：[v0.2.0](https://github.com/zuohaisu/viva/releases/tag/v0.2.0)、[v0.1.x](https://github.com/zuohaisu/viva/releases)（notes 以 GitHub Release 页为准）。
