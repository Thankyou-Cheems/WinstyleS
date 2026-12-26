# B5：鼠标指针扫描补齐（CursorSize/路径归一化）

Legacy ID: WinstyleS-9tr.2.5

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.2](06-winstyles-9tr-2.md)

Source type: task

Priority: P3

Created at: 2026-02-10T04:24:25Z

Updated at: 2026-02-11T03:09:39Z

Closed at: 2026-02-11T11:09:39Z

Assignee: chebbb

Source labels: cursor, scanner

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

补充 CursorSize、环境变量路径归一化与边界处理。

## Acceptance criteria

cursor 结果结构稳定，导出导入可复现。

## Outcome

新增 cursor.size 与路径归一化（保留 raw_value），并补导入复现相关测试
