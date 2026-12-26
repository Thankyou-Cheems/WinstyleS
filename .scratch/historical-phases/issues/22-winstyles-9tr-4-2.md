# D2：前端 loading/error/success 状态统一

Legacy ID: WinstyleS-9tr.4.2

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.4](20-winstyles-9tr-4.md)

Blocked by: 21

Source type: task

Priority: P2

Created at: 2026-02-10T04:24:27Z

Updated at: 2026-06-18T11:13:30Z

Started at: 2026-06-18T11:01:10Z

Closed at: 2026-06-18T11:13:30Z

Assignee: codex

Source labels: frontend, ux

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

将扫描/导出/导入/报告流程状态反馈统一。

## Acceptance criteria

关键页面有一致的加载和错误交互。

## Notes

2026-06-18: User requested implementation of roadmap items 1-4 (C2/C3, Phase D, Phase E) and explicitly excluded T0 bd tooling work.

## Outcome

Frontend invokeWeb now unwraps the envelope, surfaces error codes/messages consistently, and checks API status on startup.

## Prerequisites

[WinstyleS-9tr.4.1](21-winstyles-9tr-4-1.md)
