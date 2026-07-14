# Tasks

- [ ] Task 1: 项目脚手架搭建
  - [ ] SubTask 1.1: 初始化 Next.js 项目（App Router + TypeScript + Tailwind CSS），配置 `next.config.js` 为静态导出模式
  - [ ] SubTask 1.2: 创建目录结构（raw/、wiki/、scripts/、src/ 各子目录）
  - [ ] SubTask 1.3: 创建 AGENTS.md 和 CLAUDE.md Schema 规范文件
  - [ ] SubTask 1.4: 配置 GitHub Actions 工作流（构建 + 部署到 GitHub Pages）
  - [ ] SubTask 1.5: 配置 .gitignore（忽略 .obsidian/、node_modules/、.next/）

- [ ] Task 2: 数据层与 wiki 文件系统
  - [ ] SubTask 2.1: 实现 wiki 页面 Markdown 读取/解析器（frontmatter + 双区结构解析）
  - [ ] SubTask 2.2: 实现 wiki 页面 Markdown 生成器（frontmatter 写入 + 双区结构组装）
  - [ ] SubTask 2.3: 实现 index.md 自动维护（页面列表 + 按 domain 分类）
  - [ ] SubTask 2.4: 实现 log.md 操作日志追加
  - [ ] SubTask 2.5: 实现 raw/ 目录文件扫描与 MD5 增量检测

- [ ] Task 3: 向量嵌入与语义搜索
  - [ ] SubTask 3.1: 集成 Transformers.js，加载轻量 embedding 模型（如 all-MiniLM-L6-v2）
  - [ ] SubTask 3.2: 实现浏览器端向量索引（IndexedDB 持久化 + 余弦相似度检索）
  - [ ] SubTask 3.3: 实现 wiki 页面批量嵌入构建（构建时预生成 embeddings.json）
  - [ ] SubTask 3.4: 实现混合检索（关键词 BM25 + 向量语义融合）

- [ ] Task 4: AI 摄入引擎
  - [ ] SubTask 4.1: 实现 AI API 客户端（OpenAI 兼容接口，支持自定义 Key 和 endpoint）
  - [ ] SubTask 4.2: 实现两步思维链摄入 Prompt（分析 → 生成 wiki 页面）
  - [ ] SubTask 4.3: 实现类型自动判定（MECE 判定测试，6 种 type）
  - [ ] SubTask 4.4: 实现实体提取与交叉引用生成
  - [ ] SubTask 4.5: 实现摄入 UI（拖拽/选择文件 → 预览 → 确认摄入 → 进度展示）

- [ ] Task 5: RAG 问答引擎
  - [ ] SubTask 5.1: 实现 RAG 问答 Prompt（系统提示 + 检索上下文 + 引用格式）
  - [ ] SubTask 5.2: 实现流式回答（SSE streaming）
  - [ ] SubTask 5.3: 实现合成层（跨多页面综合 + 精确引用 + 知识空白标注）
  - [ ] SubTask 5.4: 实现问答 UI（聊天界面 + 引用卡片 + 来源跳转）

- [ ] Task 6: 知识图谱
  - [ ] SubTask 6.1: 实现四信号关联度计算（直接链接、来源重叠、Adamic-Adar、类型亲和）
  - [ ] SubTask 6.2: 实现 Louvain 社区检测算法
  - [ ] SubTask 6.3: 实现图谱可视化（D3.js 或 ECharts 力导向图）
  - [ ] SubTask 6.4: 实现知识空白检测与提示

- [ ] Task 7: 文档解析
  - [ ] SubTask 7.1: 实现 Markdown 文件解析（frontmatter + 正文 + wikilink 提取）
  - [ ] SubTask 7.2: 实现 PDF 文件解析（PDF.js 文本提取 + 图片提取）
  - [ ] SubTask 7.3: 实现网页内容抓取（URL 输入 → 正文提取，Readability 算法）

- [ ] Task 8: 自动化体检
  - [ ] SubTask 8.1: 编写 wiki-lint.sh 脚本（8 项机器化检查）
  - [ ] SubTask 8.2: 实现前端体检 UI（运行脚本 → 展示报告 → 一键修复）
  - [ ] SubTask 8.3: 配置 GitHub Actions 定时体检（每周一 09:00 Beijing time）

- [ ] Task 9: 设置与配置
  - [ ] SubTask 9.1: 实现设置页面（AI API Key / endpoint / 模型选择 / 本地 Ollama 切换）
  - [ ] SubTask 9.2: 实现设置持久化（localStorage 存储，不提交到 Git）
  - [ ] SubTask 9.3: 实现领域可见性控制（personal 领域内容脱敏）

- [ ] Task 10: UI 与交互
  - [ ] SubTask 10.1: 实现主布局（侧边栏导航：wiki 浏览 / 摄入 / 问答 / 图谱 / 设置）
  - [ ] SubTask 10.2: 实现 wiki 页面浏览器（列表 + 搜索 + 按 domain/type 筛选）
  - [ ] SubTask 10.3: 实现 wiki 页面阅读器（双区渲染 + Wikilink 跳转 + 反向链接面板）
  - [ ] SubTask 10.4: 实现首页仪表盘（统计概览：页面数、类型分布、最近更新）

# Task Dependencies
- Task 2 依赖 Task 1（需要项目结构）
- Task 3 依赖 Task 1（需要项目结构）
- Task 4 依赖 Task 2（需要 wiki 文件系统）
- Task 5 依赖 Task 3（需要向量检索）
- Task 6 依赖 Task 2（需要 wiki 页面数据）
- Task 7 依赖 Task 1（需要项目结构）
- Task 8 依赖 Task 2（需要 wiki 文件系统）
- Task 9 依赖 Task 1（需要项目结构）
- Task 10 依赖 Task 2, 4, 5, 6（需要核心功能就绪）