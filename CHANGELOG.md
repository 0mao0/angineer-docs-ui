# Changelog

## 0.3.8

- feat: 接入 `angineer-docs-core@0.2.0` 的转曲表格真实矢量格：`table_cells_source=vector` 且带合法 `bbox` 的规范单元格也参与点击、键盘选择与 PDF 对应格高亮；仍只认真实坐标，`estimated` / 未定位 / 空框保持文字只读
- feat: `DocBlockNode.table_cells` 同步 `position_status`、`position_status_reason` 等未定位字段，并补充节点级未定位数量、原因、物理行对齐前缀与可见逻辑行数类型；配套 README 更新为 `angineer-docs-core >= 0.2.0`

## 0.3.7

- fix: 修复 `PDF_Viewer` 虚拟分页在容器缩放、侧栏开合及连续缩放时的高度与间距失步：`MIN_PAGE_HEIGHT` 仅用于未测量页的初始估算，已测量的页高按当前缩放比例同步，虚拟总高与页起点取自同一份布局快照；丢弃过期异步测量与渲染比例，保留当前页、引用定位和高亮框位置

## 0.3.6

- feat: 规范表格支持单元格级点击高亮。新增公开的 `buildNodeTableCellHighlights`、`getPositionedTableCells`、`getTableCellId`、`isTableCellHighlight`、`normalizeTableCellRect` 及 `TableCellHighlight` 类型；直接使用底层 `PDF_Viewer` 的宿主可以从包根导入这些 helper，自行组装 `highlights` 并通过 `@select-highlight` / `@hover-highlight` 消费稳定的格 ID
- feat: `PDFParsedWorkspace` / `PDFParsedViewerCombo` 完整工作区自动接入规范表格：规范 `table_cells` 带真实坐标时，点击/键盘选择树内单元格只高亮 PDF 对应格，点击 PDF 单元格时树自动滚动到同一格并回亮；无坐标或估算坐标保持文字只读，暗色主题同步适配
- fix: 加固单元格高亮点击锁与定位：鼠标移出不会清掉点击选中的格，PDF 视口在缩放/布局重算后仍会把当前单元格保持在可视区

## 0.3.5

- feat: `PDF_Viewer` 标题栏新增 `titlePrefix`、`titlePrefixTone`（`neutral` / `info` / `success` / `warning` / `danger`）及 `#title-prefix` 插槽，可同时显示语义徽标与文件名；长文件名省略并为工具栏保留空间，默认行为兼容
- feat: 悬停提示拆分 `hoverText`（展示全文）与 `matchText`（仅强调命中关键词），新增 `highlightHoverEmphasis: 'keyword' | 'none'`；`excerpt` 标记弃用，不再隐式充当命中词
- feat: 新增提示框、命中词、高亮框 active / hover 与标题徽标的 `--dp-*` 公开主题变量，亮暗主题自动适配并通过小字号 AA 对比度校验
- fix: PDF 预览副本加载前先探测并按 `web=1` 解析，快速切换文档时丢弃过期探测结果；引用定位页码改以 citation 自带 `page_idx` 驱动，修正跳转错一页

## 0.3.4

- perf: 树形/知识图谱页签套 `KeepAlive`——切走缓存实例、切回复用，修「加载完了来回切还是慢」（数据已在内存，慢的是每次销毁重建：1896 节点建树 + 图渲染，实测切回从秒级降到 1-2ms）；换文档仍由组件自带的 `[libraryId, docId]` watch 重新拉快照，数据不会陈旧
- perf: vis-network 从 unpkg.com CDN 改为宿主本地资产 `public/vis/vis-network.min.js`（按 `BASE_URL` 加载，失败回退 CDN），修国内首次打开知识图谱卡在等脚本；图形组件补 `onActivated` 重绘，修 KeepAlive 下切回 canvas 尺寸失效导致空白
- feat: 文本块数据按场景分流——`onLoadFullGraphData(reason)` 新增 reason（`'locate'` 引用定位走页级切片 / `'tab'` 页签走整本，不传兼容旧行为）；侧面板收起时定位回放不再后台拉整本（修「没看到树形打开却在耗资源」），面板展开时由新增 watch 补拉
- feat: PDF 加载遮罩改按需语义——去掉误导的百分比进度条（pdf.js range 模式进度天然长期停个位数），改「已取 X / Y MB」+「按需分块加载」说明；超 4 秒追加「大文件首次打开需生成预览副本，可能稍慢；再次打开会更快」

## 0.3.3

- fix: `@angineer/smartree` 依赖从 `github:0mao0/angineer-smartree-ui#v0.1.4` 临时引用换回 registry 版本号 `0.1.4`——0.3.2 期间 npm 渠道缺 `SmartTreeRemoteHit`/`search-hit` 类型导出才临时指 git tag（0.3.2 首推 publish 根因）；npm 0.1.4 已上架含这些导出，按当时预留收口换回正式引用


## 0.3.2

- perf: 知识库树数据层懒加载 + 全库搜索——admin 知识库页首屏 3-5s 根治；`buildTree` 新增 `BuildTreeOptions.loadedLibraryIds`（懒加载模式：仅已加载库根带 children，其余由宿主经 loadData 通道按库拉取后重建）
- breaking: 删除僵尸函数 `mapParseStageText(stage, parseError)`——其阶段词表属于已退役的 6 段流水线，与现行 9 阶段（source_prep/…/graph）不匹配，继续使用只会得到永远对不上的「步骤/6」假进度。仅直接 `import { mapParseStageText }` 的消费方构建报错；进度文案请直接用后端 `parse_stage` 字段自行映射
- feat: 引用一跳即跳页、图谱按需到点树才拉、PDF 副本后台构建；点引用角标后台补拉图谱、高亮框自动补现（开 PDF/展开面板不触发拉取）
- feat: 知识库「查看」抽屉恢复知识图谱页签（只读化）
- fix: 图谱浮层深色下白字白底——统计条/图例/提示/空态改走宿主主题变量（含浅色兜底）；实体抽屉硬编码色同步收口（hover/分隔线/次要文字）
- chore: 左树统一收口（四树默认全折叠）；doc_blocks_graph 中文口径定名「文本块」；许可统一 MIT


## 0.3.1

- feat: `KnowledgeTree` 支持虚拟滚动——新增 `virtual` / `height` 透传（默认 `false`，行为对既有消费方零变化），超大库（实测 2609 节点级）开启后只渲染视口内节点，修「越展开越慢」；组件内挂 `ResizeObserver` 实测容器高度，未给 `height` 时也能拿到视口高
- fix: 知识树每级先子文件夹后文件，不再交叉排列——`buildTree` 出口按单键 `isFolder` 稳定排序（组内保持 API 序＝`sort_order`，与日常维护文件夹下拉顺序同源）
- fix: 解析工作台大文档两处——① 跨文档迟到响应污染版本戳造成的 `build_id` 假告警（4 处收口）；② 解析对比整图改按需加载：改为展开面板/按块定位时才拉取，点击文档 0 次请求（此前整图重复拉 2~3 遍，单篇约 10.5MB）

## 0.3.0

- **BREAKING removed**: `mapParseStageText(stage, parseError)`（连同内部 `stageSteps`/`STAGE_TOTAL`）——其阶段词表属于已退役的 6 段流水线（`preparing`/`converting`/`popo_normalize`/`indexing`），与现行 9 阶段（`source_prep`/…/`figure_describe`/`fts`/`vectors`/`graph`）不匹配，继续使用只会得到永远对不上的「步骤x/6」假进度。仓内与文档已全量移除（README 同步删 3 处登记，含一处失真记载：组件依赖表声称 `DocumentParsedWorkspace.vue` 使用它，实际无 import）
  - 影响面：仅直接 `import { mapParseStageText } from '@angineer/docs-ui'` 的消费方会构建报错；阶段抽屉/进度条走组件内部逻辑，不受影响（0.2.4 的 `figure_describe` 阶段抽屉修复仍然有效）
  - 迁移：进度文案请直接使用后端 `parse_stage` 字段自行映射，或按现行 9 阶段词表自建映射

## 0.2.4

- fix: 解析阶段词表补齐 `figure_describe`——阶段抽屉此前整行不渲染该阶段（状态/耗时/错误都看不到，也没有它的启动按钮），PDF_Viewer 进度条会显示原始英文 key 且分母写死 8（现为 9）
- fix: `xlsx` 依赖换成 SheetJS CDN `0.20.3` tarball（npm 版 `0.18.5` 无修复，CVE-2023-30533 / CVE-2024-22363），与 monorepo 对齐

## 0.2.3

- perf: package.json 声明 sideEffects 仅样式文件，组件模块可被 bundler tree-shake（消费方知识库关键路径实测 -895KB）
- feat: 新增 ./composables/useKnowledgeParse 子路径导出，消费方可按需导入解析 composable
- perf: PDF_Viewer 与 workspace 预览链路更新（同步 monorepo 至 2026-09-12）

## 0.2.2

- fix: 去除 package.json 的 UTF-8 BOM（0.2.1 之前发布出去的包内 manifest 带 BOM；pnpm ≥10 读本地目录/git 形式的依赖时用严格 JSON.parse，会直接报 `Unexpected token '' … is not valid JSON` —— DredgeAI 升级到 pnpm 11 时实测踩到）

## 0.2.1

- feat: npm registry 正式上架（@angineer/docs-ui），smartree 依赖以 ^0.1.1 从 registry 解析（不再依赖 git 安装）

## 0.2.0

- refactor: 移除内置 SmartTree 组件，改为依赖 @angineer/smartree（^0.1.1），与 monorepo 结构统一，SmartTree 维护单一代码来源
- 对消费方：安装 @angineer/docs-ui 时会自动安装 @angineer/smartree，对外组件 API 不变

## 0.1.9

- feat: PDF 高亮定位统一居中——引用跳转、PDF 内点击、右侧索引树三个入口的 bbox 定位行为一致（同步 monorepo 0.2.16）

## 0.1.8

- feat: 引用定位逻辑共享化（useKnowledgeCitation 统一引用定位链路）
- fix: PDF 索引树懒加载修复（PDFParsedWorkspace 结构数据未全量加载时的处理）
- 同步 monorepo 0.2.14 改动

## 0.1.7

- feat: 溯源切换 activeHighlightId 时 bbox 纵向居中（centerActiveHighlight，DredgeAI 溯源需求）

## 0.1.6

- feat: PDF_Viewer 原生全文搜索回退（调用方未传 searchText/textContent 时逐页用 pdf.js 文本内容搜索）
- feat: PDF_Viewer 新增 title prop（替代“原文”标签显示文档标题）
- feat: 知识树库根虚拟节点、引用定位归一化、检索结果公式渲染等 monorepo 近期改动

## 0.1.5

- fix: PDF 搜索命中按文本+行距解析目标高亮块，修复编辑版/解析版 markdown 行号错位导致的错页定位
- fix: 文档加载时用 pdf.js 预取全部页真实高度种入虚拟布局，跳页/bbox 定位不再依赖估算收敛
- fix: 目标页未渲染时先跳页、渲染后按真实几何再次精确定位（一次点击完成两步）
- fix: 修复虚拟占位高度被 flex 容器压缩导致整篇不可滚动、需多次点击才到位的问题
- fix: 引用跳转只高亮目标块，不再展开整个章节
- chore: 清理 PDF 查看器损坏字符与调试日志

## 0.1.4

- feat: 流式加载 Loading aborted 静默降级为全量加载，并缓存失败源避免重复尝试
- chore: 移除文档切换/卸载调试日志

## 0.1.3

- feat: PDF_Viewer 支持 pdfPageRange 子集渲染（绝对页码、越界吸附）
- feat: 新增 pdf-loaded 加载完成事件

## 0.1.2

- feat: PDF 高亮悬停显示原文（hover 高亮命中项时展示对应原文片段）

## 0.1.1

- 同步 AnGIneer monorepo 最新代码：
  - 新增 citationTarget 引用目标归一化工具与测试；
  - 新增 highlightGroup 章节组高亮工具与测试；
  - PDF 查看器 / 解析工作区 / 知识树 / 知识引用等改进。
