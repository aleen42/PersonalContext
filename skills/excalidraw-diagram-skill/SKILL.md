---
name: excalidraw-diagram
description: Create, open and update editable Excalidraw diagrams, mind maps, workflows and local whiteboards (白板、脑图、即时页面). Default to Solarized Dark for new work. Use for diagram JSON, PNG exports and the reusable local viewer.
---

# Excalidraw 白板

以本文件所在目录为根目录。请求只涉及解释时直接回答。请求启动白板时实际启动并验证页面。

## 主题与绘制

- 新图先读 `references/themes.json`。默认主题由 `default` 指定，用户指定的主题优先。画布和图元使用同一套实际颜色值。已有图保留原配色，除非用户要求换色。旧版白底风格见 `references/color-palette.md`。
- canvas 用于 viewBackgroundColor，panel 用于代码块，title 和 text 用于标题和正文，secondary 用于注释。primary 表示主流程，human 表示人工介入，connection 表示连线，success、warning、error 表示状态。小字优先使用高对比度正文色。颜色搭配文字标签。
- 新图按需参考 `references/element-templates.md` 的结构，替换模板颜色。输出标准 Excalidraw v2 JSON，包含 elements、appState 和 files。按区域逐步绘制，使用稳定的语义 ID、唯一 seed，默认 roughness 0、opacity 100、fontFamily 3。中英文混排预留宽度。
- 用分支表示层级，用箭头表示因果或顺序，回环标明触发条件。少用无意义容器。技术图用核实过的输入输出举例，区分事实与推断。复杂图分区检查图元关联和箭头端点。
- 每次绘图或修改后导出 PNG 并查看，检查文字截断、对比度、遮挡与连线，修正后再导出。页面可用 `&render=1` 打开源文件的 PNG 预览，等图片加载后检查。不要把浏览器草稿的预览误当成文件内容。

## 本地页面

- 在 `viewer/` 下首次运行 `npm ci`，然后运行 `npm start`。默认仅监听 127.0.0.1:5174。复用已验证的本服务。端口冲突时换空闲端口并告知用户，浏览器草稿按来源隔离。
- 新白板用独立的小写英文、数字、短横线或下划线 ID。空白页用 `http://127.0.0.1:5174/?board=my-board`。需要预置图时先写入 `viewer/public/boards/my-board.excalidraw`。服务每次启动重新构建，运行中更新文件后重启或复制到 dist/boards/。仅放允许本机访问的图。不要复制临时项目或其他对话数据。
- 默认读取主题配置，浅色用 `&theme=solarized-light`。已有图切换主题需显式指定，按语义映射已知颜色，保留未知颜色。页面只读源文件，浏览器按画板、主题和版本保存草稿。Excalidraw 菜单可导出源文件及 PNG。
- 续作时沿用原 URL。AI 更新前优先使用用户最新导出的文件，保留手绘内容及未涉及的图元。若只能访问旧文件，保留原 URL 和文件，另存新 ID 并说明未合并浏览器草稿。不要清空本地存储。返回实际可用的 URL 和文件位置。
