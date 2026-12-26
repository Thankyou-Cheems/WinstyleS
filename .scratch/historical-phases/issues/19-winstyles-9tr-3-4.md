# C1R：dry-run 必须彻底无写入副作用

Legacy ID: WinstyleS-9tr.3.4

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.3](12-winstyles-9tr-3.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:16Z

Updated at: 2026-06-18T10:33:35Z

Closed at: 2026-06-18T10:33:35Z

Source labels: dry-run, import, phase-c, regression, review-2026-06-18, safety

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review finding F-102e4d8d：dry-run 在生成计划前调用 _resolve_import_assets，当前会创建 ~/.winstyles/imported_assets/<scan_id> 并复制资产。

## Acceptance criteria

winstyles import <pkg> --dry-run 不创建目录、不复制文件、不写注册表；新增目录包和 zip 包资产重定位 dry-run 回归测试。

## Outcome

Phase C import safety regressions fixed: dry-run no longer resolves/copies assets; restore point failure aborts default apply; Terminal/VSCode parse failures no longer overwrite settings; zip import validates member paths and returns structured failures. Targeted tests and ruff checks passed.
