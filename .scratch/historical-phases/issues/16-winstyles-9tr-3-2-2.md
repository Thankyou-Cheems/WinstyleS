# C2B：配置文件解析失败不得覆盖 Terminal/VSCode 设置

Legacy ID: WinstyleS-9tr.3.2.2

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.3.2](14-winstyles-9tr-3-2.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:22Z

Updated at: 2026-06-18T10:33:35Z

Closed at: 2026-06-18T10:33:35Z

Source labels: data-loss, import, jsonc, permissions, review-2026-06-18, terminal, vscode

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review findings F-79825faf 与 F-569b180e：Terminal apply 在 json.loads 失败后写空对象，VS Code JSONC 正则会截断 https:// 字符串并返回空 dict。

## Acceptance criteria

Terminal/VSCode 解析失败时不写回原文件；JSONC parser 保留字符串中的 URL；apply 保留无关 key；新增 Terminal JSONC/损坏文件与 VS Code URL 回归测试。

## Outcome

Phase C import safety regressions fixed: dry-run no longer resolves/copies assets; restore point failure aborts default apply; Terminal/VSCode parse failures no longer overwrite settings; zip import validates member paths and returns structured failures. Targeted tests and ruff checks passed.
