---
kind: issue
title: 下载阶段文字产物
type: ff
status: closed
created: 2026-12-07
---

# 下载阶段文字产物

单任务和批量子任务的「阶段文字产物」：`[选择产物] [复制内容] [下载]`。窄屏换行时两个按钮保持相邻。下载当前选中且已加载的内容，类型标记 `text`、`markdown`、`json` 分别对应 `.txt`、`.md`、`.json`。

- 改动：`frontend/src/components/JobArtifactsViewer.vue` 复用预览内容生成下载文件，刷新时重新加载首个产物，切换时忽略上一项迟到的响应；`frontend/src/api/client.ts` 明确产物的三种类型。
- 验证：`.venv/bin/python -m pytest`（1038 项通过），`npm --prefix frontend run build` 通过。用任务 `e2fc31bdb562` 和批量子任务 `f590771e2e4a` 的真实产物验证文件名与内容，检查了切换、刷新、复制及桌面和 390px 的按钮布局。
- codestable：现有规格无需修改；未改动后端接口、流水线阶段或原产物。
