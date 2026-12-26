# C2：统一管理员权限检查与提示

Legacy ID: WinstyleS-9tr.3.2

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.3](12-winstyles-9tr-3.md)

Source type: task

Priority: P1

Created at: 2026-02-10T04:24:26Z

Updated at: 2026-06-18T11:13:09Z

Started at: 2026-06-18T11:01:07Z

Closed at: 2026-06-18T11:13:09Z

Assignee: codex

Source labels: import, permissions

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

导入 apply 前统一检查管理员权限并给出明确错误码/提示。

## Acceptance criteria

无管理员权限时流程可预测且提示清晰。

## Notes

2026-06-18: C2 now owns three concrete review follow-ups: restore point failure gating (3.2.1), config parse no-overwrite for Terminal/VSCode (3.2.2), and safe zip import (3.2.3).
2026-06-18: Completed child regression fixes 3.4, 3.2.1, 3.2.2, 3.2.3. Default apply now aborts on restore point failure; --skip-restore-point remains the explicit override path. Related tests: test_engine_import_routing, test_import_asset_resolution, test_terminal_apply, test_vscode_apply.
2026-06-18: User requested implementation of roadmap items 1-4 (C2/C3, Phase D, Phase E) and explicitly excluded T0 bd tooling work.

## Outcome

Implemented admin permission preflight for apply: admin_required aborts before writes, dry-run flags admin requirements, and tests cover non-admin Windows behavior.

## Subtasks

[WinstyleS-9tr.3.2.1](15-winstyles-9tr-3-2-1.md), [WinstyleS-9tr.3.2.2](16-winstyles-9tr-3-2-2.md), [WinstyleS-9tr.3.2.3](17-winstyles-9tr-3-2-3.md)
