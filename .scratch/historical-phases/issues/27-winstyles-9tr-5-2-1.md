# E1A：CLI 输出与依赖契约对齐

Legacy ID: WinstyleS-9tr.5.2.1

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.5.2](26-winstyles-9tr-5-2.md)

Source type: bug

Priority: P2

Created at: 2026-06-18T10:06:33Z

Updated at: 2026-06-18T10:49:56Z

Started at: 2026-06-18T10:27:44Z

Closed at: 2026-06-18T10:49:56Z

Source labels: cli, dependencies, docs, readme, report, review-2026-06-18, yaml

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review findings F-96cfd510 与 F-74b6b301：YAML 是公开格式但 PyYAML 未声明；winstyles report 默认输出 JSON-encoded 字符串而不是可读报告。

## Acceptance criteria

默认安装下公开 CLI 格式均可用或文档明确 extra；winstyles report 输出可读 Markdown/HTML；README/docs 示例与行为一致。

## Notes

Started minimal patch for CLI report output and YAML dependency contract.
CLI report default stdout now prints plain content while Web mode keeps JSON string payload; PyYAML added to default dependencies. README/docs examples remain to be synced separately because this patch stayed in the requested narrow code/config/test scope.

## Outcome

PyYAML is a default dependency, pywin32 is Windows-only, winstyles report CLI stdout is plain Markdown, and README/docs examples were synchronized.
