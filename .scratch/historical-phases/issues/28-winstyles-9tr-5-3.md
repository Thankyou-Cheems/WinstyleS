# E3：发布前检查脚本化

Legacy ID: WinstyleS-9tr.5.3

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.5](24-winstyles-9tr-5.md)

Source type: task

Priority: P3

Created at: 2026-02-10T04:24:27Z

Updated at: 2026-06-18T11:13:52Z

Started at: 2026-06-18T11:01:14Z

Closed at: 2026-06-18T11:13:52Z

Assignee: codex

Source labels: automation, release

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

提供本地一键质量门禁检查脚本。

## Acceptance criteria

可一条命令执行 ruff/black/mypy/pytest。

## Notes

2026-06-18: User requested implementation of roadmap items 1-4 (C2/C3, Phase D, Phase E) and explicitly excluded T0 bd tooling work.

## Outcome

Added scripts/release_check.py with full and quick release checks; quick mode validated winstyles --version and winstyles scan.
