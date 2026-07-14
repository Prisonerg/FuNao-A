# 个人知识库 Spec

## Why
融合 LLM Wiki、GBrain、WeKnora、RAGFlow、Karpathy LLM Wiki 和 FuNao-JiLu 六大仓库的优秀设计，构建一个以 LLM Wiki 为核心骨架、兼具笔记管理、RAG 检索、AI 辅助写作的综合型个人知识库。支持 GitHub Pages 静态部署，同时可无缝迁移到本地运行。

## What Changes
- 以 LLM Wiki 的两步思维链摄入 + 知识图谱为核心引擎
- 融合 Karpathy/FuNao-JiLu 的三层架构（raw/ → wiki/ → scripts/）和双区结构（编译真相 + 时间线）
- 融合 GBrain 的合成层（synthesis with citations）和内容质量门
- 融合 WeKnora/RAGFlow 的 RAG 管道和多格式文档解析
- 融合 Obsidian 的 Wikilink 双向链接和图谱视图
- 存储层：Markdown 文件 + Git 版本控制（天然 GitHub Pages 兼容）
- 前端：Next.js 静态导出（SSG），部署到 GitHub Pages
- 向量嵌入：Transformers.js（浏览器端 WASM，无需后端）
- AI 推理：OpenAI 兼容 API（用户自带 Key），支持一键切换本地模型
- 多格式解析：Markdown + PDF + 网页
- **BREAKING**：从 LLM Wiki 的 Rust+React 全栈架构迁移到纯静态 Next.js 架构

## Impact
- Affected specs: 全新项目，无现有 spec 受影响
- Affected code: 全新代码库，目录结构如下
  ```
  knowledge-base/
  ├── raw/                  # 不可变原始源
  ├── wiki/                 # LLM 维护的扁平 Markdown wiki
  ├── scripts/              # 体检脚本
  ├── src/                  # Next.js 前端源码
  │   ├── app/              # App Router 页面
  │   ├── components/       # UI 组件
  │   ├── lib/              # 核心逻辑
  │   │   ├── ingest/       # 摄入引擎
  │   │   ├── rag/          # RAG 管道
  │   │   ├── graph/        # 知识图谱
  │   │   ├── search/       # 向量搜索
  │   │   └── parser/       # 文档解析
  │   └── styles/           # 样式
  ├── public/               # 静态资源
  ├── AGENTS.md             # LLM Schema 规范
  ├── CLAUDE.md             # Schema 同步副本
  └── next.config.js        # Next.js 配置（静态导出）
  ```

## ADDED Requirements

### Requirement: 三层架构数据组织
系统 SHALL 采用三层架构组织数据：`raw/`（不可变原始源）、`wiki/`（LLM 编译的扁平 Markdown wiki）、`scripts/`（自动化体检脚本）。

#### Scenario: 用户添加原始资料
- **WHEN** 用户将文档放入 `raw/` 目录
- **THEN** 系统将该文档视为不可变来源，LLM 只读不写

#### Scenario: LLM 维护 wiki
- **WHEN** LLM 摄入 raw 文件后
- **THEN** 在 `wiki/` 下创建或更新扁平 Markdown 页面，不分子目录

### Requirement: 双区结构
每个 wiki 页面 SHALL 包含「编译真相」与「时间线」两个区域，用 `## 时间线` 二级标题分隔。

#### Scenario: 编译真相区更新
- **WHEN** 新证据与旧结论冲突
- **THEN** 编译真相区被重写以反映最新综合，旧结论保留在时间线区

#### Scenario: 时间线追加
- **WHEN** 任何摄入操作发生
- **THEN** 时间线区追加新条目，永不编辑既有条目

### Requirement: 六种类型与三种领域
系统 SHALL 支持六种页面类型（entity、concept、summary、source-note、media、original）和三种领域（ai、personal、hobby），通过 frontmatter 声明。

#### Scenario: 类型自动判定
- **WHEN** LLM 摄入新资料
- **THEN** 按 MECE 判定测试确定页面 type，并在 frontmatter 中声明

#### Scenario: 领域隔离
- **WHEN** 用户查询 personal 领域内容
- **THEN** 系统确保 personal 领域内容不被公开访问

### Requirement: 两步思维链摄入
系统 SHALL 实现两步思维链摄入流程：第一步 LLM 分析文档提取实体与概念，第二步生成或更新 wiki 页面并建立交叉引用。

#### Scenario: 摄入 Markdown 文件
- **WHEN** 用户触发 ingest 操作
- **THEN** 系统读取文件 → 分析内容 → 判定类型 → 提取实体 → 创建/更新 wiki 页 → 刷新 index → 追加 log

#### Scenario: 摄入 PDF 文件
- **WHEN** 用户摄入 PDF 文件
- **THEN** 系统使用 PDF.js 解析文本和图片，支持内嵌表格和公式

### Requirement: 知识图谱
系统 SHALL 构建四信号知识图谱（直接链接、来源重叠、Adamic-Adar、类型亲和），支持 Louvain 社区检测和图谱洞察。

#### Scenario: 图谱可视化
- **WHEN** 用户打开图谱视图
- **THEN** 系统渲染节点（wiki 页面）和边（交叉引用），支持社区高亮

#### Scenario: 知识空白检测
- **WHEN** 图谱中存在弱连接区域
- **THEN** 系统标记为知识空白，建议 Deep Research

### Requirement: 向量语义搜索
系统 SHALL 支持基于 Transformers.js 的浏览器端向量嵌入和语义搜索，无需后端服务。

#### Scenario: 语义搜索
- **WHEN** 用户输入自然语言查询
- **THEN** 系统在浏览器端生成查询向量，与本地向量索引做相似度检索，返回相关 wiki 页面

#### Scenario: 向量索引构建
- **WHEN** wiki 页面被创建或更新
- **THEN** 系统自动为该页面生成嵌入向量并存入本地向量索引

### Requirement: RAG 问答
系统 SHALL 支持基于检索增强生成的问答，检索相关 wiki 页面后调用 AI API 生成综合回答，附引用来源。

#### Scenario: AI 问答
- **WHEN** 用户提问
- **THEN** 系统先检索相关 wiki 页面（关键词 + 向量混合检索），再调用 AI API 生成带引用的综合回答

#### Scenario: 知识空白暴露
- **WHEN** 检索结果不足以回答用户问题
- **THEN** 系统明确告知「知识库尚未覆盖此内容」，而非编造答案

### Requirement: 合成层
系统 SHALL 实现 GBrain 风格的合成层：跨多页面综合回答，附带精确引用，并标注知识空白。

#### Scenario: 跨页面综合
- **WHEN** 用户问题涉及多个 wiki 页面
- **THEN** 系统综合多页编译真相区内容，生成连贯回答，每个论断附引用链接

### Requirement: 内容质量门
系统 SHALL 在摄入时执行内容质量检查：检测低质量、重复或垃圾内容，标记为待审核。

#### Scenario: 质量检测
- **WHEN** 新内容被摄入
- **THEN** 系统评估内容质量（长度、重复度、信息密度），低质量内容进入隔离区

### Requirement: 自动化体检
系统 SHALL 提供 `wiki-lint.sh` 脚本执行 8 项机器化检查：frontmatter 完整性、双区结构、孤岛页、悬空引用、sources 对齐、index 对齐、时间线格式、反向链接矩阵。

#### Scenario: 定时体检
- **WHEN** 每周一 09:00（Beijing time）
- **THEN** 系统自动触发 lint 检查，报告写入 `log.md`

#### Scenario: 手动体检
- **WHEN** 用户运行 `bash scripts/wiki-lint.sh`
- **THEN** 系统输出 8 项检查结果，标注错误/警告/信息

### Requirement: Obsidian 兼容
系统 SHALL 使用 `[[wikilink]]` 双向链接语法，兼容 Obsidian 图谱视图。

#### Scenario: 在 Obsidian 中打开
- **WHEN** 用户用 Obsidian 打开 wiki 目录
- **THEN** 图谱视图展示所有页面链接关系，枢纽页和孤岛页一目了然

### Requirement: GitHub Pages 部署
系统 SHALL 构建为纯静态站点，支持一键部署到 GitHub Pages。

#### Scenario: 部署
- **WHEN** 用户推送到 GitHub main 分支
- **THEN** GitHub Actions 自动构建 Next.js 静态导出，部署到 GitHub Pages

### Requirement: 本地运行
系统 SHALL 支持本地运行，与 GitHub Pages 版本行为一致，无需额外服务。

#### Scenario: 本地开发
- **WHEN** 用户运行 `npm run dev`
- **THEN** Next.js 开发服务器启动，所有功能可用

#### Scenario: 本地静态预览
- **WHEN** 用户运行 `npm run build && npm run start`
- **THEN** 系统生成静态文件，本地预览与线上一致

### Requirement: 原创捕获
系统 SHALL 在对话中主动识别用户的原创框架、命名或洞见，提示用户记录为 original 类型页面。

#### Scenario: 原创洞见识别
- **WHEN** 用户在对话中提出原创想法
- **THEN** LLM 主动询问「这听起来是一个原创洞见，要记进 wiki 作为 original 页吗？」

### Requirement: AI 模型切换
系统 SHALL 支持在外部 AI API 和本地模型（如 Ollama）之间一键切换。

#### Scenario: 切换到本地模型
- **WHEN** 用户在设置中选择本地模型
- **THEN** 系统将 API 请求指向本地 Ollama 端点