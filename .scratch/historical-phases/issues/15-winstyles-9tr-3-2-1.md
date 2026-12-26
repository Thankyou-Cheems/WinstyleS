# C2A：还原点创建失败必须阻止默认导入写入

Legacy ID: WinstyleS-9tr.3.2.1

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.3.2](14-winstyles-9tr-3-2.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:19Z

Updated at: 2026-06-18T10:33:34Z

Closed at: 2026-06-18T10:33:34Z

Source labels: import, permissions, restore-point, review-2026-06-18, rollback, safety

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review finding F-33549020：RestorePointManager.create_restore_point 返回值被忽略，默认导入可能在无回滚点时继续写注册表/文件。

## Acceptance criteria

默认导入在还原点创建失败时 abort 或要求显式 override；summary/CLI/Web 返回明确错误码；新增失败路径测试且 scanner.apply 不被调用。

## Outcome

Phase C import safety regressions fixed: dry-run no longer resolves/copies assets; restore point failure aborts default apply; Terminal/VSCode parse failures no longer overwrite settings; zip import validates member paths and returns structured failures. Targeted tests and ruff checks passed.
