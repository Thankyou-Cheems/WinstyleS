# 迁移 Ruff 配置到 lint.* 命名空间

Legacy ID: WinstyleS-9tr.7

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr](01-winstyles-9tr.md)

Source type: task

Priority: P3

Created at: 2026-02-11T02:03:55Z

Updated at: 2026-06-18T10:49:57Z

Closed at: 2026-06-18T10:49:57Z

Source labels: tech-debt, tooling

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

将 pyproject.toml 中 tool.ruff.select 迁移到 tool.ruff.lint.select，消除 ruff 运行时弃用提示。

## Acceptance criteria

ruff check 不再输出 top-level linter settings deprecated 提示

## Outcome

Moved Ruff select configuration to tool.ruff.lint.select; ruff check no longer emits top-level linter settings deprecation warning.
