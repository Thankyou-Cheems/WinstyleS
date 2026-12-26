# A-R：恢复本地质量门禁可运行状态

Legacy ID: WinstyleS-9tr.8

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr](01-winstyles-9tr.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:37Z

Updated at: 2026-06-18T10:49:55Z

Closed at: 2026-06-18T10:49:55Z

Source labels: planning, platform, quality, review-2026-06-18, roadmap, tests

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

本轮验证发现 ruff、black、mypy、pytest 均不稳定：font_utils 顶层 import winreg 阻塞非 Windows 测试收集，black/ruff/mypy 当前失败。

## Acceptance criteria

uv/CI 路径下 ruff、black --check、mypy、pytest 全部可运行并通过；非 Windows import 不因 winreg 崩溃；质量门失败项有回归测试或配置说明。

## Notes

Task D: path utility now expands Windows %VAR% syntax case-insensitively under WSL/Linux and normalizes backslash separators in src/winstyles/utils/path.py; focused pytest tests/unit/test_utils_path.py passes (4 passed). Recommended full pytest command now has 2 remaining failures in tests/unit/test_cursor_scanner.py and tests/unit/test_engine_defaults_flatten.py because src/winstyles/plugins/cursor.py and src/winstyles/core/engine.py still call os.path.expandvars directly for %SystemRoot%; those files are outside this worker's write scope.
Task D update: fixed the remaining %SystemRoot% path expansion failures by routing cursor scanner and defaults flatten through winstyles.utils.path.expand_path_vars. Verified focused path/cursor/defaults tests: 8 passed; full tests/unit command with PyYAML: 50 passed, 1 pydantic deprecation warning.
2026-06-18: Worker D fixed remaining %SystemRoot% path expansion unit failures. Main-thread verification pending full project quality gates after dependency contract update.

## Outcome

Quality baseline restored: pytest unit suite passes, ruff passes without config warning, black passes, mypy passes under explicit Windows-platform config; non-Windows winreg/hash/path regressions covered.

## Subtasks

[WinstyleS-9tr.8.1](33-winstyles-9tr-8-1.md)
