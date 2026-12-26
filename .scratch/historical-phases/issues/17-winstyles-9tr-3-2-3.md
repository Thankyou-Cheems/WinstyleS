# C2C：zip 导入安全解包与入口覆盖

Legacy ID: WinstyleS-9tr.3.2.3

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.3.2](14-winstyles-9tr-3-2.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:25Z

Updated at: 2026-06-18T10:33:36Z

Closed at: 2026-06-18T10:33:36Z

Source labels: import, permissions, review-2026-06-18, security, test-gap, zip

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

子代理发现：import_package 的 zip 分支使用 ZipFile.extractall，且现有测试主要覆盖目录包；缺少坏 zip、缺 scan.json、路径穿越和 assets 重定位入口测试。

## Acceptance criteria

zip 解包拒绝绝对路径和 ../ 条目；损坏 zip 返回结构化失败；真实 zip dry-run/import 覆盖 scan.json 与 assets 重定位。

## Outcome

Phase C import safety regressions fixed: dry-run no longer resolves/copies assets; restore point failure aborts default apply; Terminal/VSCode parse failures no longer overwrite settings; zip import validates member paths and returns structured failures. Targeted tests and ruff checks passed.
