# D0：HTML 报告必须转义扫描值

Legacy ID: WinstyleS-9tr.4.3

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.4](20-winstyles-9tr-4.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:29Z

Updated at: 2026-06-18T10:36:31Z

Started at: 2026-06-18T10:27:46Z

Closed at: 2026-06-18T10:36:31Z

Source labels: html, phase-d, report, review-2026-06-18, security, web

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

The original task was closed without a recorded reason. Verify evidence before relying on this result.

## Original scope

修复 review finding F-6c89d826：ReportGenerator._inline_md 未做 HTML escaping，配置值中的 <script> 会原样进入本地 HTML 报告。

## Acceptance criteria

所有来自 ScannedItem/current_value/default_value/metadata 的 HTML 输出均被转义；链接 href 做基本协议过滤；新增恶意配置值报告测试。

## Notes

Started minimal patch for HTML escaping and unsafe href filtering.
Implemented HTML escaping before inline markdown rendering, unsafe href protocol filtering, and malicious report value tests. Targeted tests and ruff passed.
