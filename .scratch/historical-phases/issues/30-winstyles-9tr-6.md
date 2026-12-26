# 清理 Pydantic Config 弃用告警

Legacy ID: WinstyleS-9tr.6

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr](01-winstyles-9tr.md)

Source type: task

Priority: P3

Created at: 2026-02-11T02:03:55Z

Updated at: 2026-06-18T10:49:55Z

Closed at: 2026-06-18T10:49:55Z

Source labels: pydantic, tech-debt

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

将 Manifest 等模型中的 class Config 迁移为 ConfigDict，消除 pytest 运行时弃用告警。

## Acceptance criteria

pytest 不再出现 PydanticDeprecatedSince20 告警

## Outcome

Migrated Manifest from class Config to ConfigDict; pytest no longer emits PydanticDeprecatedSince20 warning.
