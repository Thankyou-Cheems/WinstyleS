# E0：打包产物必须包含运行时数据与 Web UI 资源

Legacy ID: WinstyleS-9tr.5.4

Category: bug

Execution: completed

Task view: historical

Parent: [WinstyleS-9tr.5](24-winstyles-9tr-5.md)

Source type: bug

Priority: P1

Created at: 2026-06-18T10:06:32Z

Updated at: 2026-06-18T10:49:58Z

Started at: 2026-06-18T10:27:42Z

Closed at: 2026-06-18T10:49:58Z

Source labels: data, docs, packaging, phase-e, release, review-2026-06-18, web-ui

> Historical record. The old instructions and phase states are retained for context. Follow [current guidance](../../../AGENTS.md).

## Original scope

修复 review finding F-c5b59935，并覆盖子代理发现的 PyInstaller data 缺失：wheel 只打包 src/winstyles，但运行时查找 repo-root data/defaults、data/opensource_fonts.json、start_web_ui.py、frontend。

## Acceptance criteria

pip wheel 安装后 scan/report/gui 能找到 defaults/font db/web UI；PyInstaller spec 包含 data；源码、wheel、frozen 三种路径用同一资源定位函数；新增 packaging smoke test。

## Notes

Started minimal patch for packaged runtime resource discovery.
Added packaged resource lookup for defaults/font DB, wheel force-includes runtime data/frontend/start_web_ui, PyInstaller spec includes runtime data, and wheel content/install smoke passed. Real PyInstaller executable build not run in this WSL check.

## Outcome

Wheel force-includes defaults/font DB/frontend/start_web_ui; PyInstaller spec includes runtime data and yaml; resource path smoke tests pass.
