# A2：收敛 mypy 类型错误

Legacy ID: WinstyleS-9tr.1.2

Category: enhancement

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.1](02-winstyles-9tr-1.md)

Source type: task

Priority: P1

Created at: 2026-02-10T04:24:24Z

Updated at: 2026-02-11T01:05:46Z

Closed at: 2026-02-11T09:05:46Z

Source labels: mypy, typing

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

分模块修复 mypy 报错，优先 core/plugins/infra。

## Acceptance criteria

mypy src/winstyles 报错归零或仅剩明确豁免项。

## Outcome

mypy src/winstyles 已归零，修复 core/plugins/gui/utils/main 类型问题
