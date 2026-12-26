# A3：CI 关闭 mypy continue-on-error

Legacy ID: WinstyleS-9tr.1.3

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.1](02-winstyles-9tr-1.md)

Blocked by: 04

Source type: task

Priority: P2

Created at: 2026-02-10T04:24:24Z

Updated at: 2026-02-11T01:06:15Z

Closed at: 2026-02-11T09:06:15Z

Source labels: ci, quality-gate

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

在 CI 中将 mypy 从软失败改为硬门禁。

## Acceptance criteria

CI 对 mypy 失败会阻断。

## Outcome

CI 已移除 mypy continue-on-error，mypy 失败将直接阻断

## Prerequisites

[WinstyleS-9tr.1.2](04-winstyles-9tr-1-2.md)
