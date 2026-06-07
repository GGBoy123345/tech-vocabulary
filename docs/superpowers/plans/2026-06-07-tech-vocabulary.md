# Tech Vocabulary Skill 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一个 Claude Code 技能，帮助缺乏开发经验的学生在使用 AI 编程时逐步建立专业术语体系

**Architecture:** 基于 Claude Code 技能系统，使用 markdown 指令定义触发条件、分析流程和输出格式。包含一个精选的高频问题模式库（patterns.json）用于快速匹配，AI 实时分析作为兜底。输出双重：聊天窗口显示简短版，MD 文档记录完整版。

**Tech Stack:** Claude Code Skills (Markdown), JSON

---

## 文件结构

```
skills/
└── tech-vocabulary/
    ├── skill.md           # 技能主文件（核心指令）
    ├── patterns.json      # 精选高频模式库（25 个问题）
    └── README.md          # 使用说明文档
```

---

### Task 1: 创建项目目录结构

**Files:**
- Create: `skills/tech-vocabulary/` (目录)

- [ ] **Step 1: 创建技能目录**

```bash
mkdir -p skills/tech-vocabulary
```

- [ ] **Step 2: 验证目录创建**

```bash
ls -la skills/tech-vocabulary
```

Expected: 目录存在，为空

- [ ] **Step 3: Commit**

```bash
git add skills/tech-vocabulary/
git commit -m "feat: create tech-vocabulary skill directory"
```

---

### Task 2: 创建模式库（patterns.json）

**Files:**
- Create: `skills/tech-vocabulary/patterns.json`

- [ ] **Step 1: 创建模式库文件**

创建包含 25 个高频问题模式的 JSON 文件：

```json
{
  "version": "1.0",
  "lastUpdated": "2026-06-07",
  "patterns": [
    {
      "id": "button-not-working",
      "keywords": ["按钮点不动", "按钮没反应", "点击没效果", "按钮失效", "点不了"],
      "category": "frontend",
      "terms": ["事件绑定失效", "onClick 事件未触发", "DOM 事件冒泡", "pointer-events 禁用"],
      "nextAsk": "如何调试按钮点击事件不触发的问题？",
      "context": "常见原因：事件未绑定、元素被遮挡、pointer-events: none、JavaScript 报错"
    },
    {
      "id": "white-screen",
      "keywords": ["页面白屏", "打开是空白", "页面加载不出来", "什么都没显示", "白屏了"],
      "category": "frontend",
      "terms": ["页面渲染失败", "JavaScript 运行时错误", "资源加载失败", "白屏排查"],
      "nextAsk": "页面白屏如何排查？请从控制台错误、网络请求、资源加载三个方面分析",
      "context": "常见原因：JS 报错、CDN 资源加载失败、路由配置错误"
    },
    {
      "id": "data-not-saving",
      "keywords": ["存不进去", "数据保存失败", "保存没反应", "提交不了", "数据丢了"],
      "category": "backend",
      "terms": ["数据持久化失败", "表单提交错误", "API 请求失败", "数据库写入异常"],
      "nextAsk": "表单数据提交失败如何排查？请检查网络请求、后端接口、数据库连接",
      "context": "常见原因：API 接口错误、数据库连接失败、表单验证不通过"
    },
    {
      "id": "page-not-loading",
      "keywords": ["页面打不开", "加载不出来", "进不去", "404了", "找不到页面"],
      "category": "frontend",
      "terms": ["路由配置错误", "404 Not Found", "页面资源加载失败", "路径错误"],
      "nextAsk": "页面 404 错误如何排查？请检查路由配置、文件路径、服务器配置",
      "context": "常见原因：路由路径错误、文件不存在、服务器未正确配置"
    },
    {
      "id": "styling-broken",
      "keywords": ["样式乱了", "布局歪了", "对不齐", "间距不对", "样式没生效"],
      "category": "frontend",
      "terms": ["CSS 布局问题", "盒模型计算错误", "Flexbox/Grid 布局异常", "CSS 优先级冲突"],
      "nextAsk": "CSS 布局异常如何排查？请检查盒模型、定位方式、优先级冲突",
      "context": "常见原因：CSS 选择器优先级、盒模型计算、浏览器兼容性"
    },
    {
      "id": "api-error",
      "keywords": ["接口报错", "请求失败", "返回错误", "接口不通", "500错误"],
      "category": "backend",
      "terms": ["API 请求异常", "HTTP 状态码错误", "接口超时", "服务器内部错误"],
      "nextAsk": "API 接口返回错误如何排查？请检查请求参数、服务器日志、网络连接",
      "context": "常见原因：参数错误、服务器异常、网络问题、权限不足"
    },
    {
      "id": "login-failed",
      "keywords": ["登录不了", "登录失败", "账号密码不对", "登不进去", "认证失败"],
      "category": "backend",
      "terms": ["身份认证失败", "Token 过期", "Session 失效", "OAuth 认证错误"],
      "nextAsk": "登录认证失败如何排查？请检查凭据、Token 状态、Session 配置",
      "context": "常见原因：密码错误、Token 过期、Session 配置、Cookie 问题"
    },
    {
      "id": "slow-performance",
      "keywords": ["页面很卡", "加载很慢", "反应迟钝", "性能差", "卡顿"],
      "category": "frontend",
      "terms": ["性能瓶颈", "页面加载优化", "渲染性能", "资源加载优化"],
      "nextAsk": "页面性能问题如何排查？请从网络请求、渲染性能、资源大小三个方面分析",
      "context": "常见原因：资源文件过大、未优化图片、阻塞渲染的脚本"
    },
    {
      "id": "form-validation",
      "keywords": ["表单验证失败", "输入不对", "提示错误", "提交不了表单", "格式不对"],
      "category": "frontend",
      "terms": ["表单验证", "输入校验", "正则表达式匹配", "前后端验证不一致"],
      "nextAsk": "表单验证问题如何排查？请检查验证规则、错误提示、前后端一致性",
      "context": "常见原因：验证规则错误、正则表达式问题、前后端验证逻辑不一致"
    },
    {
      "id": "database-connection",
      "keywords": ["数据库连不上", "连接失败", "数据库报错", "查询超时"],
      "category": "backend",
      "terms": ["数据库连接池", "连接超时", "SQL 语法错误", "数据库权限问题"],
      "nextAsk": "数据库连接问题如何排查？请检查连接配置、网络、权限、连接池状态",
      "context": "常见原因：连接字符串错误、数据库服务未启动、连接池耗尽"
    },
    {
      "id": "image-not-showing",
      "keywords": ["图片不显示", "图片加载失败", "图片裂了", "看不到图片"],
      "category": "frontend",
      "terms": ["图片资源加载失败", "路径错误", "CORS 跨域问题", "图片格式不支持"],
      "nextAsk": "图片不显示如何排查？请检查路径、网络请求、CORS 配置、图片格式",
      "context": "常见原因：路径错误、服务器未返回图片、CORS 限制"
    },
    {
      "id": "scroll-broken",
      "keywords": ["滚动不了", "滚动条不见了", "滚动异常", "无法滚动"],
      "category": "frontend",
      "terms": ["滚动容器配置", "overflow 属性", "滚动条样式", "滚动事件处理"],
      "nextAsk": "滚动问题如何排查？请检查 overflow 属性、滚动容器、事件监听",
      "context": "常见原因：overflow 设置错误、父容器高度限制、滚动事件冲突"
    },
    {
      "id": "modal-not-closing",
      "keywords": ["弹窗关不掉", "模态框关闭不了", "关不掉对话框", "弹窗卡住"],
      "category": "frontend",
      "terms": ["模态框状态管理", "事件冒泡阻止", "关闭事件绑定", "Z-index 层级问题"],
      "nextAsk": "模态框无法关闭如何排查？请检查状态管理、事件绑定、Z-index",
      "context": "常见原因：状态未更新、事件未绑定、Z-index 层级冲突"
    },
    {
      "id": "cors-error",
      "keywords": ["跨域报错", "CORS错误", "跨域问题", "被拦截了"],
      "category": "backend",
      "terms": ["CORS 跨域资源共享", "跨域请求被阻止", "Access-Control-Allow-Origin", "预检请求"],
      "nextAsk": "CORS 跨域错误如何排查？请检查服务器 CORS 配置、请求头、预检请求",
      "context": "常见原因：服务器未配置 CORS、请求头不正确、预检请求失败"
    },
    {
      "id": "undefined-error",
      "keywords": ["undefined错误", "未定义错误", "空指针", "读取不到属性"],
      "category": "frontend",
      "terms": ["Undefined is not a function", "Null reference", "空值处理", "可选链操作符"],
      "nextAsk": "Undefined 错误如何排查？请检查变量初始化、空值处理、属性访问",
      "context": "常见原因：变量未初始化、API 返回空值、异步数据未加载完成"
    },
    {
      "id": "async-issue",
      "keywords": ["异步问题", "数据还没加载", "先执行了", "顺序不对"],
      "category": "frontend",
      "terms": ["异步编程", "Promise 链", "async/await", "回调地狱", "竞态条件"],
      "nextAsk": "异步执行顺序问题如何排查？请检查 Promise 链、async/await 使用、竞态条件",
      "context": "常见原因：未正确使用 async/await、Promise 未等待、竞态条件"
    },
    {
      "id": "memory-leak",
      "keywords": ["内存泄漏", "越来越卡", "内存占用高", "页面越来越慢"],
      "category": "frontend",
      "terms": ["内存泄漏", "未清理的事件监听", "闭包引用", "DOM 节点未释放"],
      "nextAsk": "内存泄漏问题如何排查？请检查事件监听器、定时器、闭包、DOM 引用",
      "context": "常见原因：未移除事件监听器、定时器未清除、闭包持有大对象"
    },
    {
      "id": "responsive-broken",
      "keywords": ["手机上显示不对", "移动端适配问题", "响应式失效", "小屏幕乱了"],
      "category": "frontend",
      "terms": ["响应式设计", "媒体查询", "视口配置", "移动端适配"],
      "nextAsk": "响应式布局问题如何排查？请检查媒体查询、视口配置、断点设置",
      "context": "常见原因：媒体查询缺失、视口未配置、断点设置不合理"
    },
    {
      "id": "git-conflict",
      "keywords": ["代码冲突", "合并冲突", "git报错", "push失败"],
      "category": "devops",
      "terms": ["Git 合并冲突", "版本控制冲突", "分支合并", "冲突解决"],
      "nextAsk": "Git 合并冲突如何解决？请检查冲突文件、合并策略、分支状态",
      "context": "常见原因：多人修改同一文件、分支未及时同步、合并策略不当"
    },
    {
      "id": "build-error",
      "keywords": ["构建失败", "编译报错", "打包失败", "build失败"],
      "category": "devops",
      "terms": ["构建错误", "编译异常", "依赖冲突", "配置错误"],
      "nextAsk": "项目构建失败如何排查？请检查错误日志、依赖版本、配置文件",
      "context": "常见原因：依赖版本冲突、配置错误、语法错误、环境问题"
    },
    {
      "id": "env-config",
      "keywords": ["环境变量不对", "配置没生效", "环境配置问题", "变量读不到"],
      "category": "devops",
      "terms": ["环境变量配置", "dotenv 配置", "配置文件加载", "环境隔离"],
      "nextAsk": "环境变量配置问题如何排查？请检查 .env 文件、加载顺序、变量名",
      "context": "常见原因：.env 文件未加载、变量名拼写错误、配置文件优先级"
    },
    {
      "id": "test-failing",
      "keywords": ["测试失败", "测试不通过", "用例报错", "测试跑不过"],
      "category": "devops",
      "terms": ["单元测试失败", "测试用例异常", "Mock 数据问题", "测试环境配置"],
      "nextAsk": "测试用例失败如何排查？请检查测试代码、Mock 数据、环境配置",
      "context": "常见原因：测试代码错误、Mock 数据不正确、环境差异"
    },
    {
      "id": "dependency-error",
      "keywords": ["依赖报错", "包安装失败", "npm报错", "模块找不到"],
      "category": "devops",
      "terms": ["依赖管理", "包版本冲突", "模块解析失败", "依赖安装错误"],
      "nextAsk": "依赖安装失败如何排查？请检查 package.json、网络、版本冲突",
      "context": "常见原因：版本冲突、网络问题、缓存问题、权限问题"
    },
    {
      "id": "websocket-disconnect",
      "keywords": ["连接断了", "实时消息收不到", "WebSocket断开", "推送不生效"],
      "category": "backend",
      "terms": ["WebSocket 连接断开", "实时通信异常", "心跳检测", "重连机制"],
      "nextAsk": "WebSocket 连接断开如何排查？请检查网络、心跳配置、服务器状态",
      "context": "常见原因：网络不稳定、心跳超时、服务器重启、防火墙限制"
    },
    {
      "id": "file-upload-fail",
      "keywords": ["上传失败", "文件传不上去", "上传没反应", "文件太大传不了"],
      "category": "backend",
      "terms": ["文件上传异常", "文件大小限制", "MIME 类型验证", "存储空间不足"],
      "nextAsk": "文件上传失败如何排查？请检查文件大小、格式限制、服务器配置",
      "context": "常见原因：文件超过大小限制、格式不支持、服务器存储满"
    }
  ]
}
```

- [ ] **Step 2: 验证 JSON 格式**

```bash
cat skills/tech-vocabulary/patterns.json | python -m json.tool
```

Expected: 格式化后的 JSON 输出，无错误

- [ ] **Step 3: Commit**

```bash
git add skills/tech-vocabulary/patterns.json
git commit -m "feat: add patterns.json with 25 high-frequency problem patterns"
```

---

### Task 3: 创建技能主文件（skill.md）

**Files:**
- Create: `skills/tech-vocabulary/skill.md`

- [ ] **Step 1: 创建技能主文件**

创建包含完整指令的技能文件：

```markdown
# Tech Vocabulary Skill

> 技术词汇助手 - 帮助用户建立专业术语体系

## 触发条件

### 自动触发

当检测到用户使用非专业表述时自动启动。检查以下条件：

1. **关键词匹配** - 用户描述包含以下任意关键词：

**动作类：**
- 点不动、没反应、打不开、进不去、加载不出来
- 存不进去、删不掉、改不了、跑不起来

**状态类：**
- 白屏、黑屏、卡住、崩了、挂了、报错
- 不显示、不生效、没效果、不对

**描述类：**
- 那个东西、那个按钮、那个页面、那个功能
- 不知道怎么回事、突然就、莫名其妙

2. **术语缺失检测** - 用户描述中没有任何技术术语（如 API、组件、函数、CSS 选择器、数据库等）

### 手动触发

用户可以通过以下方式手动触发：
- `/tech-vocabulary` 或 `/tv`
- "这个问题用专业术语怎么说？"
- "帮我总结一下专业描述"
- "我不太会描述这个问题"

## 执行流程

### 步骤 1：提取关键信息

从用户输入和对话上下文中提取：
- 用户原话（原始描述）
- 问题场景（从对话上下文推断）
- 涉及的技术栈（从项目文件、代码语言推断）

### 步骤 2：匹配模式库

读取 `skills/tech-vocabulary/patterns.json`，在用户描述中查找匹配的 keywords。

**如果匹配成功：**
- 使用预置的 terms 作为专业术语
- 使用预置的 nextAsk 作为下次提问方式
- 使用预置的 context 作为背景说明

**如果匹配失败：**
- 进入步骤 3，使用 AI 实时分析

### 步骤 3：AI 实时分析（兜底）

如果模式库未匹配，使用 AI 分析用户问题：
- 分析问题本质，生成 3-5 个专业术语
- 生成下次遇到类似问题时的专业提问方式
- 推断问题的常见原因和背景

### 步骤 4：输出结果

#### 聊天窗口输出（简短版）

```
📚 专业术语提示

你刚才描述的问题，专业说法是：
• [术语1]
• [术语2]
• [术语3]

下次遇到类似问题，可以这样问：
"[专业提问方式]"
```

#### MD 文档输出（完整版）

**默认路径：** `technical-vocabulary.md`（用户可通过 `--path` 参数自定义）

**文档格式：**

```markdown
# 个人技术词汇知识库

> 自动生成，记录每次问题的专业术语和提问方式
> 最后更新：[当前日期]

---

## [当前日期]

### 问题 [N]

| 字段 | 内容 |
|------|------|
| **用户原话** | [用户原始描述] |
| **问题场景** | [从对话上下文推断的场景] |
| **涉及技术栈** | [推断的技术栈] |
| **专业术语** | [术语1]、[术语2]、[术语3] |
| **专业提问** | [下次提问方式] |
| **解决方案摘要** | [当前问题的解决方案] |
```

**追加逻辑：**
1. 检测文件是否存在，不存在则创建新文件
2. 查找文件末尾的最新日期标题
3. 如果是当天第一个问题，添加新的日期标题
4. 在当天部分末尾追加新问题记录
5. 更新文件顶部的"最后更新"日期

## 参数支持

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--save=false` | 只在聊天窗口显示，不保存到文档 | `true` |
| `--path=<路径>` | 指定自定义文档路径 | `technical-vocabulary.md` |
| `--brief` | 只显示术语，不显示提问方式 | `false` |

**参数解析：**
- 检查用户输入中是否包含参数
- 如果包含，按参数值调整输出行为
- 未指定参数时使用默认值

## 边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 用户已经使用专业术语 | 不触发技能，避免重复提示 |
| 问题描述过于模糊 | 提示用户补充信息，不强制生成术语 |
| 技术栈无法推断 | 使用通用术语，不指定特定技术 |
| 文档路径无写入权限 | 提示用户指定可写路径 |
| 模式库匹配到多个结果 | 返回最相关的 3-5 个术语 |

## 输出示例

### 示例 1：模式库匹配成功

**用户输入：** "按钮点不动了，点了没反应"

**输出：**

```
📚 专业术语提示

你刚才描述的问题，专业说法是：
• 事件绑定失效
• onClick 事件未触发
• DOM 事件冒泡
• pointer-events 禁用

下次遇到类似问题，可以这样问：
"如何调试按钮点击事件不触发的问题？"
```

### 示例 2：AI 实时分析

**用户输入：** "那个下拉菜单选了没反应"

**输出：**

```
📚 专业术语提示

你刚才描述的问题，专业说法是：
• 下拉组件选择事件未触发
• Select 组件 onChange 回调失效
• 受控组件状态未更新

下次遇到类似问题，可以这样问：
"下拉选择组件的 onChange 事件不触发如何排查？请检查事件绑定、状态管理和组件受控模式"
```
```

- [ ] **Step 2: 验证 Markdown 格式**

```bash
cat skills/tech-vocabulary/skill.md | head -50
```

Expected: 正确的 Markdown 格式，无语法错误

- [ ] **Step 3: Commit**

```bash
git add skills/tech-vocabulary/skill.md
git commit -m "feat: add skill.md with trigger conditions and execution flow"
```

---

### Task 4: 创建使用说明文档（README.md）

**Files:**
- Create: `skills/tech-vocabulary/README.md`

- [ ] **Step 1: 创建 README 文件**

```markdown
# Tech Vocabulary Skill

> 技术词汇助手 - 帮助缺乏开发经验的学生建立专业术语体系

## 简介

这个技能帮助你在使用 AI 编程时，逐步建立专业术语体系。当你使用大白话描述问题时，AI 会自动识别并提供专业术语和提问方式，让你下次遇到类似问题时能更高效地与 AI 沟通。

## 功能特性

- 🎯 **自动检测** - 智能识别非专业表述
- 📚 **专业术语** - 提供准确的技术术语
- 💡 **提问模板** - 生成专业的提问方式
- 📝 **知识积累** - 自动记录到个人词汇库
- ⚡ **快速匹配** - 高频问题秒级响应

## 使用方式

### 自动触发

当你使用大白话描述问题时，技能会自动启动：

```
用户：按钮点不动了，点了没反应
AI：[解决问题...]

📚 专业术语提示

你刚才描述的问题，专业说法是：
• 事件绑定失效
• onClick 事件未触发
• DOM 事件冒泡
• pointer-events 禁用

下次遇到类似问题，可以这样问：
"如何调试按钮点击事件不触发的问题？"
```

### 手动触发

你也可以手动触发技能：

```
/tech-vocabulary
/tv
这个问题用专业术语怎么说？
帮我总结一下专业描述
```

### 参数配置

| 参数 | 说明 | 示例 |
|------|------|------|
| `--save=false` | 只显示，不保存 | `/tv --save=false` |
| `--path=<路径>` | 自定义保存路径 | `/tv --path=./my-vocab.md` |
| `--brief` | 只显示术语 | `/tv --brief` |

## 输出说明

### 聊天窗口

显示简短版本：
- 专业术语列表
- 下次提问方式

### MD 文档

保存完整版本到 `technical-vocabulary.md`：
- 用户原话
- 问题场景
- 涉及技术栈
- 专业术语
- 专业提问
- 解决方案摘要

## 文件结构

```
skills/
└── tech-vocabulary/
    ├── skill.md           # 技能主文件
    ├── patterns.json      # 高频问题模式库
    └── README.md          # 本文件
```

## 常见问题

### Q: 为什么没有触发技能？

A: 可能原因：
1. 你已经使用了专业术语
2. 你的描述足够清晰，不需要术语提示
3. 技能未正确安装

### Q: 如何自定义术语库？

A: 目前不支持自动扩展模式库，但你可以：
1. 查看 `technical-vocabulary.md` 中的记录
2. 手动编辑 `patterns.json` 添加新模式

### Q: 文档保存在哪里？

A: 默认保存在项目根目录的 `technical-vocabulary.md`，可通过 `--path` 参数自定义。

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个技能！

## 许可证

MIT
```

- [ ] **Step 2: Commit**

```bash
git add skills/tech-vocabulary/README.md
git commit -m "feat: add README.md with usage instructions"
```

---

### Task 5: 验证技能完整性

**Files:**
- Verify: `skills/tech-vocabulary/skill.md`
- Verify: `skills/tech-vocabulary/patterns.json`
- Verify: `skills/tech-vocabulary/README.md`

- [ ] **Step 1: 检查所有文件存在**

```bash
ls -la skills/tech-vocabulary/
```

Expected: 3 个文件存在（skill.md, patterns.json, README.md）

- [ ] **Step 2: 验证 JSON 格式**

```bash
python -m json.tool skills/tech-vocabulary/patterns.json > /dev/null && echo "JSON valid" || echo "JSON invalid"
```

Expected: "JSON valid"

- [ ] **Step 3: 验证 Markdown 格式**

```bash
head -20 skills/tech-vocabulary/skill.md
head -20 skills/tech-vocabulary/README.md
```

Expected: 正确的 Markdown 格式

- [ ] **Step 4: 统计模式库数量**

```bash
python -c "import json; data=json.load(open('skills/tech-vocabulary/patterns.json')); print(f'Patterns count: {len(data[\"patterns\"])}')"
```

Expected: "Patterns count: 25"

- [ ] **Step 5: Final Commit**

```bash
git add -A
git commit -m "feat: complete tech-vocabulary skill implementation"
```

---

## 完成检查清单

- [ ] 所有文件创建完成
- [ ] JSON 格式验证通过
- [ ] Markdown 格式正确
- [ ] 模式库包含 25 个问题
- [ ] 技能主文件包含完整指令
- [ ] README 包含使用说明
- [ ] 所有 Commit 完成
