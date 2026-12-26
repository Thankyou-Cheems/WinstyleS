# T0：归一 bd 1.0.5 工作流与 .beads 权限

Legacy ID: WinstyleS-9tr.9

Category: enhancement

Execution: in-progress

Task view: historical

Parent: [WinstyleS-9tr](01-winstyles-9tr.md)

Source type: task

Priority: P2

Created at: 2026-06-18T10:06:44Z

Updated at: 2026-06-18T10:43:55Z

Started at: 2026-06-18T10:24:39Z

Assignee: codex

Source labels: bd, planning, review-2026-06-18, roadmap, tooling

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

参考 codex://threads/019ed5c6-18bf-7580-9ed9-2d85540c85f5：本仓库需固定使用 WSL /home/cheems/dev/Beads/bd 1.0.5；本轮 auto-import 后 bd where 指向 .beads/embeddeddolt，但 .beads 权限仍为 0777。

## Acceptance criteria

AGENTS/README 或维护文档记录 canonical bd 命令；chmod 700 .beads 后无权限警告；bd status/list/ready 无需 --db 可用；bd sync/backup 状态明确。

## Notes

2026-06-18: Auto-discovery now resolves to .beads/embeddeddolt after 1.0.5 auto-import. Existing warning remains: .beads permissions are 0777; canonical command is /home/cheems/dev/Beads/bd from WSL.
2026-06-18: Started T0 in main thread. Found .gitattributes only configured bd merge and did not enforce text EOL; adding LF normalization rules before integrating worker changes.
2026-06-18: Added .gitattributes LF normalization and ignored local bd 1.0.5 embedded backend/backup/auto-import artifacts. Repo-local git config set core.autocrlf=false and core.eol=lf.
