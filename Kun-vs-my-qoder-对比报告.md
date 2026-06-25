# Kun vs my-qoder 项目架构与技术栈对比报告

> 生成日期：2025-06-25 | 分析范围：全项目代码库

---

## 一、项目概览

| 维度 | Kun | my-qoder (ZT Work) |
|------|-----|--------------------|
| **定位** | 本地桌面 Agent 工作台 | 企业内部 AI 助手 |
| **品牌** | Kun（原 DeepSeek GUI） | 纵腾AI助手 (ZT Work) |
| **仓库** | github.com/KunAgent/Kun | 内部项目 |
| **许可证** | PolyForm Noncommercial 1.0.0 | 未声明 |
| **版本** | 0.2.15（稳定发布） | 未版本化 |
| **开发语言** | TypeScript 全栈 | TypeScript + Go |
| **代码规模** | ~80,000+ 行（渲染层） + 50,000+ 行（运行时） | ~17,000 行（前端） + ~9,000 行（后端） + ~3,000 行（Go 网关） |

---

## 二、整体架构对比

### Kun — 四层 Agent 工作台架构

```
渲染进程 (React 19 + Zustand 5)         ← Chromium
    ↕ window.kunGui (typed IPC)
预加载层 (contextBridge)                 ← 沙箱隔离
    ↕ ipcRenderer.invoke
主进程 (Electron main)                   ← Node.js
    ↕ spawn + HTTP/SSE
Kun 运行时 (TypeScript ESM)              ← 子进程
    HTTP server :18899
    /health  /v1/*  SSE /v1/threads/{id}/events
```

**关键特征**：自研 Agent 运行时，端口-适配器（六边形）架构，单运行时边界，所有 Agent 逻辑在 Kun 进程内完成。

### my-qoder — 三层客户端-服务器架构

```
React SPA (单文件 9,761 行)              ← 浏览器/Electron
    ↕ HTTP REST + SSE
Express API Server (:4317)              ← Node.js
    ↕ spawn Claude Code CLI
Claude Code 子进程                       ← 外部 Agent 引擎
    ↕ PostgreSQL + Redis
外部基础设施                             ← 数据持久化
    ↔ Go IM Gateway (:8080)             ← 飞书桥接
```

**关键特征**：将 Claude Code CLI 包装为 Agent 引擎，依赖 PostgreSQL/Redis 外部服务，Go 语言 IM 网关实现飞书集成。

---

## 三、Agent 运行时深度对比

这是两个项目最核心的差异所在。

### 3.1 Agent 循环架构

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **Agent 引擎** | **自研** — AgentLoop 类，~2,990 行 | **外部依赖** — Claude Code CLI (v2.1.173) |
| **循环控制** | 完全自主：最大 64 步/轮，可中断，可转向 | 零控制权：完全委托给 Claude Code |
| **架构模式** | 端口-适配器（6 个抽象端口） | 子进程包装器 |
| **代码量** | agent-loop.ts 2,990 行 + 15+ 支持模块 | claudeRuns.ts ~700 行 + claudeCode.ts |

**Kun 的优势**：
- 完全控制 Agent 推理循环的每一步
- 可以在任意步骤注入用户转向指令（SteeringQueue）
- 精细的工具调用并行度控制（只读工具最多 3 并发，变更工具串行）
- 计划模式的工具白名单（Step 0 只读，Step 1 只允许计划工具）
- 支持子 Agent 委派（delegation）

**my-qoder 的优势**：
- 直接受益于 Claude Code 的持续演进和优化
- 无需维护复杂的 Agent 循环逻辑
- 可使用 Claude Code 的所有内置功能（工具、权限、MCP）

### 3.2 工具系统

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **工具定义** | ToolHost 端口，5 种 ProviderKind | 完全委托给 Claude Code |
| **工具控制** | 白名单、允许列表、计划模式作用域 | 无控制 |
| **并行执行** | 只读 3 并发，变更工具中断批处理 | Claude Code 内部控制 |
| **工具风暴防护** | ToolStormBreaker（窗口=8，阈值=3） | 无 |
| **MCP 集成** | 内置 MCP ToolProvider + 工具搜索 | 通过 CLI 参数 `--mcp-config` 传递 |
| **工具数量** | 30+ 内置工具（bash、文件、编辑、Web、技能、委派、计划、计算机使用、图像生成等） | Claude Code 内置工具集 |

**Kun 的优势**：
- 可以在运行时动态切换工具集（根据线程模式、计划模式、技能激活状态）
- 内置工具风暴防护，防止重复调用炸上下文
- 工具目录指纹（Tool Catalog Fingerprint）支持缓存
- 可扩展的工具提供者架构

**my-qoder 的劣势**：
- 工具审批需要通过文本解析检测（正则匹配 "等待命令审批"），然后重新启动一个全新进程
- 审批是无状态的——重新启动进程时上下文全部重建

### 3.3 上下文管理

这是两个项目差距最大的维度之一。

| 能力 | Kun | my-qoder |
|------|-----|----------|
| **提示缓存** | 不可变前缀指纹 + SHA-256 验证，支持 Anthropic 式缓存 | 依赖 Claude Code 内部缓存 |
| **上下文压缩** | ContextCompactor（软 16k / 硬 24k tokens），支持启发式 + LLM 摘要 | 无 |
| **Token 经济** | 请求历史卫生、工具结果图片截断、空白规范化 | 无 |
| **Token 跟踪** | 完整的 Token 计数和成本估算 | 完全不可见 |
| **预算门控** | 每步前检查预算 | 无 |

**Kun 的优势**：
- 目标缓存命中率 ≥90%（实测 94.7-95.2%）
- 上下文压缩后保留关键约束和技能定义
- 可实现跨轮的持续性上下文管理

**my-qoder 的劣势**：
- 完全不可见上下文大小和 Token 消耗
- 无法压缩历史或管理上下文增长
- 交互式跟进必须手动拼接提示文本
- 审批触发全新 Claude Code 进程，丢失所有上下文

### 3.4 模型提供商抽象

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **多提供商** | ✅ ModelClient 端口，MultiProviderModelClient | ❌ 硬编码 Claude Code CLI |
| **模型路由** | AutoModelRouter（每轮自动选择） | ❌ 手动切换 |
| **流式处理** | 进程内 AsyncIterable<ModelStreamChunk> | 子进程 stdout JSON-lines 缓冲解析 |
| **提供商扩展** | 实现 ModelClient 接口即可 | 需增加新 CLI 工具集成 |

---

## 四、前端架构深度对比

### 4.1 代码组织

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **源文件数** | ~403 个（tsx/ts/css） | 5 个（tsx/ts/css） |
| **主应用文件** | App.tsx 26 行 + Workbench.tsx 2,752 行 | App.tsx **9,761 行**（整个应用） |
| **组件架构** | 深度分层，15+ 子目录 | 单文件，无组件拆分 |
| **代码分割** | React.lazy + Suspense（8+ 边界） | 无 |
| **测试文件** | 134 个（Vitest） | 0 个 |

### 4.2 状态管理

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **方案** | Zustand v5（可组合存储） | React useState（内联） |
| **存储结构** | 中央 chatStore + 7+ 领域切片 + 独立领域存储 | 单组件内 ~30 个 useState |
| **持久化** | electron-store（主进程） + 运行时持久化 | localStorage |
| **可测试性** | 14 个存储测试文件 | 无法独立测试 |

### 4.3 UI 技术栈

| 能力 | Kun | my-qoder |
|------|-----|----------|
| **React 版本** | React 19 | React 18 |
| **CSS 方案** | Tailwind CSS 3 + 设计令牌系统 | 纯手写 CSS（7,201 行单文件） |
| **明暗模式** | ✅ 完整主题系统（`--ds-*` 变量） | ❌ 无 |
| **国际化** | i18next（中/英双语） | 硬编码中文 |
| **富文本编辑** | TipTap v3（ProseMirror） | ❌ 无 |
| **代码编辑器** | CodeMirror 6（差异/编辑） | ❌ 无 |
| **终端** | xterm v6 | ❌ 无 |
| **工作流画布** | @xyflow/react（节点式编辑器） | ❌ 无 |
| **Markdown 渲染** | react-markdown + Shiki 语法高亮 + streamdown（流式） | 纯文本显示 |
| **浮动 UI** | @floating-ui/dom | ❌ 无 |
| **图标** | lucide-react v0.544 | lucide-react v0.468 |

### 4.4 前端功能丰富度

**Kun 独有功能**：
- 可视化工作流编辑器（n8n/Dify 风格节点编辑器）
- 写入工作区（富文本 Markdown 编辑器 + 内联 AI 补全）
- SDD（规格驱动开发）编辑器
- 计划模式 UI（需求澄清 → 设计 → 规划 → 编码 → 验证）
- UI 插件市场（Plugin Marketplace）
- 可视化 MCP 服务器配置表单
- Web 浏览器面板（内嵌开发浏览器）
- 文件差异查看器（DiffView + ChangeInspector）
- 终端面板（集成 PTY）
- 包含 10+ 个设置页面的完整设置系统
- 语音转文字（Whisper 集成）

**my-qoder 功能**：
- 对话式 AI 聊天
- 任务规划与执行
- 工作区文件变更追踪
- 飞书 IM 集成（消息/频道绑定/事件）
- 定时任务调度
- IM 投递趋势告警和故障摘要
- CLI 技能注册表
- IAgent Hub Token 同步

---

## 五、后端架构深度对比

### 5.1 服务器架构

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **HTTP 框架** | 自研（54 行 Router，纯 Node HTTP） | Express v4 |
| **API 版本** | `/v1/` 前缀 | 无版本化 `/api/` |
| **路由组织** | 17 个独立路由处理器文件 | 单文件 1,470 行内联注册 |
| **错误模型** | 严格类型化封包 `{code, message, details}` | ad-hoc `{error: string}` |
| **认证** | Bearer Token | 无（本地服务） |
| **SSE** | 全部线程事件流 + Last-Event-ID 重放 | 仅 Claude Code 运行实时流 |

### 5.2 数据持久化

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **数据库** | 嵌入式 SQLite (better-sqlite3) 或 JSONL 文件 | PostgreSQL (pg) + Redis |
| **外部依赖** | **零**外部基础设施 | 需要 PostgreSQL + Redis 运行 |
| **持久化抽象** | 接口端口（ThreadStore, SessionStore） | 直接 SQL（pg.Pool 单例） |
| **部署复杂度** | 子进程即开即用 | 需启动 PostgreSQL + Redis 服务 |
| **ORM** | 无（直接 SQL/文件操作） | 无（手写 SQL） |

### 5.3 模块化

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **架构模式** | 端口-适配器（六边形） | 面向功能模块 |
| **端口定义** | 13 个 TypeScript 接口 | 无抽象层 |
| **适配器** | 文件/SQLite/MCP/Web/ComputerUse 等多实现 | 无适配器概念 |
| **契约层** | 16 个 Zod Schema 文件定义 DTO | Zod Schema 内联在 index.ts 顶部 |
| **新能力扩展** | 通过 CapabilityRegistry 注册工具提供者 | 新增模块文件 + 在 index.ts 注册路由 |

---

## 六、测试对比

| 维度 | Kun | my-qoder |
|------|-----|----------|
| **测试框架** | Vitest v4 | 无 |
| **测试文件数** | ~184 个（含运行时 50+ 个） | 0 个 |
| **测试类型** | 单元测试 + 集成测试 | Playwright 验证脚本（129 个） |
| **测试覆盖范围** | Agent 循环、工具、服务、存储、路由、IPC、UI 组件、状态 | E2E 页面验证 |
| **可测试性设计** | 端口抽象支持内存实现 | Express/PostgreSQL/Redis 紧密耦合 |

**Kun 的测试优势**：
- 端口-适配器架构使单元测试无需真实基础设施
- 每个操作模块都有对应的测试文件
- Agent 循环有专门的测试覆盖

**my-qoder 的测试特点**：
- 129 个 Playwright 验证脚本覆盖了几乎所有功能的端到端行为
- 但没有单元测试，逻辑变更的安全网薄弱
- Express 请求对象的紧密耦合使单元测试困难

---

## 七、优势与劣势总结

### Kun 的优势

1. **自研 Agent 运行时** — 完全控制 Agent 循环、工具执行、上下文管理
2. **卓越的上下文管理** — 提示缓存（>90% 命中率）、压缩、Token 经济
3. **零外部基础设施** — 嵌入式 SQLite/JSONL，单进程部署
4. **前端工程化水平极高** — Tailwind + 设计令牌 + i18n + 代码分割 + 多编辑器集成
5. **全面的测试覆盖** — ~184 个单元/集成测试
6. **可扩展性强** — 端口-适配器架构，新能力通过接口实现
7. **功能丰富** — 工作流编辑器、写入模式、SDD、UI 插件市场、Whisper 语音
8. **国际化** — 中英双语全支持
9. **完整的设计系统** — DESIGN.md + CSS 自定义属性 + 明暗主题

### Kun 的劣势

1. **复杂度高** — 自研 Agent 循环维护成本高，需要持续优化
2. **运行时依赖** — Agent 运行时 bug 直接影响核心体验
3. **生态依赖少** — 无法直接受益于 Claude Code 等成熟工具的演进
4. **不支持外部数据库** — 无法做分布式部署或多用户共享
5. **无 IM 集成** — 缺少飞书/微信等企业 IM 对接能力
6. **单 Agent 运行时** — 用户不能切换其他 Agent 引擎

### my-qoder 的优势

1. **Claude Code 驱动** — 直接受益于 Anthropic 的持续优化和功能更新
2. **企业 IM 深度集成** — 飞书对接（Go 网关），支持消息、频道绑定、事件
3. **PostgreSQL + Redis** — 支持持久化查询、消息队列、分布式部署
4. **任务调度** — 内置 Redis 定时任务队列、死信处理、IM 告警升级
5. **IM 可观测性** — 投递趋势分析、故障摘要、渠道指标
6. **CLI 技能生态** — 独立的 CLI 工具注册和发现机制
7. **Playwright E2E 覆盖** — 129 个端到端验证脚本
8. **部署简单** — 单仓库全栈（前端 + 后端 + Electron + Go 网关）

### my-qoder 的劣势

1. **前端严重单体化** — 9,761 行单文件 App.tsx，难以维护和扩展
2. **无前端测试** — 零单元测试，状态管理不可测试
3. **无上下文管理** — Token 消耗不可见，无压缩机制，审批丢失上下文
4. **Agent 控制力弱** — 完全依赖 Claude Code，审批需重启进程
5. **需要外部基础设施** — PostgreSQL + Redis 增加部署复杂度
6. **无国际化** — 硬编码中文
7. **无设计系统** — 纯手写 CSS，无主题支持
8. **无状态管理层** — 30+ useState 内联在巨型组件中
9. **无现代前端特性** — 无代码分割、无懒加载、无 Suspense
10. **编辑器能力薄弱** — 仅基本 textarea，无代码/富文本/终端编辑能力

---

## 八、技术栈速查表

| 层次 | Kun | my-qoder |
|------|-----|----------|
| **UI 框架** | React 19 + Suspense | React 18 |
| **状态管理** | Zustand v5 | React useState |
| **CSS** | Tailwind CSS 3 + 设计令牌 | 手写 CSS |
| **类型验证** | Zod v4 | Zod v3 |
| **构建** | Vite 6 + electron-vite | Vite 4 |
| **桌面** | Electron 34 | Electron 28 |
| **Agent 引擎** | **自研** (AgentLoop + ToolHost) | Claude Code CLI |
| **HTTP 框架** | 自研 Router (纯 Node) | Express v4 |
| **数据库** | SQLite (better-sqlite3) / JSONL | PostgreSQL + Redis |
| **测试** | Vitest (~184 测试文件) | 无单元测试（129 Playwright E2E） |
| **i18n** | i18next (zh/en) | 无 |
| **编辑器** | TipTap + CodeMirror + xterm | 仅 textarea |
| **工作流** | @xyflow/react | 无 |
| **IM 集成** | 飞书/微信/Telegram | 飞书（Go 网关） |
| **MCP** | @modelcontextprotocol/sdk v1.29 | 通过 CLI 参数传递 |
| **文档** | 33+ 双语文档 | 4 个文档 |
| **GitHub** | 公开仓库 + CLA | 内部项目 |

---

## 九、建议

### 对 Kun 项目
1. **保持自研运行时的优势** — 上下文缓存和压缩是核心竞争力
2. **考虑增加 IM 集成** — 企业场景需要飞书/钉钉/企微对接
3. **丰富发布渠道** — 目前 GitHub Release 流程完善，可增加自动更新提示
4. **优化首次启动体验** — InitialSetupDialog 可进一步简化配置流程
5. **考虑支持 PostgreSQL 后端** — 为多用户/分布式部署留出空间

### 对 my-qoder 项目
1. **紧急拆分 App.tsx** — 9,761 行单文件是不可持续的，建议迁移到 Kun 的模块化模式
2. **引入状态管理** — Zustand 是最小成本的方案，可逐步替换 useState
3. **引入前端测试** — 至少对核心状态逻辑添加单元测试
4. **引入 Tailwind CSS** — 替换 7,201 行手写 CSS，提高开发效率
5. **增加 Token 可观测性** — 至少暴露 Claude Code 的 Token 使用情况
6. **优化审批流程** — 避免审批时重启进程导致上下文丢失
7. **考虑 i18n** — 如果未来需要国际化，应尽早引入 i18next

---

## 十、结论

**Kun** 是一个工程化水平极高的 AI Agent 工作台，在架构设计（端口-适配器）、前端工程化（组件化+懒加载+设计系统）、Agent 能力（自研循环+上下文管理）方面均处于领先水平。它的主要代价是自研 Agent 运行时的维护成本和对成熟 Agent 生态的利用不足。

**my-qoder** 是一个面向企业内部的实用型 AI 助手，其优势在于与 Claude Code 生态的无缝集成、企业 IM 深度对接、以及定时调度等企业级功能。但前端架构的单体化问题严重制约了其可维护性和扩展能力，在代码规模继续增长时将成为瓶颈。

两个项目在 Agent 引擎策略上形成了有趣的对照：**自研（Kun）vs 包装（my-qoder）**。Kun 获得了精细控制和优化能力，my-qoder 获得了低维护成本和生态红利。哪种策略更优取决于团队规模和长期目标——大型团队或追求极致体验的产品应倾向自研路径，而小团队或内部工具可优先利用成熟生态。
