# A1：修复 Black 格式问题

Legacy ID: WinstyleS-9tr.1.1

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.1](02-winstyles-9tr-1.md)

Source type: task

Priority: P1

Created at: 2026-02-10T04:24:23Z

Updated at: 2026-02-11T01:05:46Z

Closed at: 2026-02-11T09:05:46Z

Source labels: black, format

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 black --check src 失败（重点 src/winstyles/gui/app.py）。

## Acceptance criteria

black --check src 通过。

## Outcome

black --check src 已通过，app.py 完成格式化与类型注解修复
