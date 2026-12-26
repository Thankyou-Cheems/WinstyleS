# A-R.1：修复 checksum 生成/验证 round-trip

Legacy ID: WinstyleS-9tr.8.1

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.8](32-winstyles-9tr-8.md)

Source type: bug

Priority: P2

Created at: 2026-06-18T10:06:40Z

Updated at: 2026-06-18T10:27:32Z

Closed at: 2026-06-18T10:27:32Z

Source labels: hashing, planning, platform, quality, review-2026-06-18, roadmap, tests

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review finding F-598e3f8c：generate_checksum_file 会把 checksums.sha256 自身纳入哈希；verify 在 POSIX 上把 / 强制换成反斜杠导致嵌套文件 missing。

## Acceptance criteria

test_checksum_roundtrip 通过；checksum 文件自身不参与生成；存储的 POSIX 相对路径在 Windows/WSL/Linux 都能正确验证。

## Outcome

Implemented non-Windows font_utils import fallback and checksum round-trip fix. Verified targeted hashing/font tests pass, full collection succeeds; full test run still has unrelated Windows path expectation failures.
