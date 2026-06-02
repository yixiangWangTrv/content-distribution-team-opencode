# 全域内容分发专家团 (OpenCode 版)

一站式多平台内容分发解决方案，覆盖 12+ 全球社交媒体平台。适配 [OpenCode](https://opencode.ai) AI 编程助手的 Agent 和 Skill 系统。

## 从 CodeBuddy 版本改造说明

本项目从 [content-distribution-team](https://github.com/yixiangWangTrv/content-distribution-team)（CodeBuddy 格式）改造而来，主要变更：

1. **Agents** → OpenCode `.opencode/agents/` markdown 格式（含 frontmatter）
2. **Skills** → OpenCode `skills/` 目录格式（SKILL.md + references/）
3. **小红书操作** → 不再使用 MCP，改为引用已安装的 `xiaohongshu-skills`（xhs-auth/xhs-explore/xhs-publish/xhs-interact/xhs-content-ops）
4. **配置** → `opencode.json` 定义 agent 路由和权限

## 安装使用

### 方式一：作为项目配置

将本仓库内容复制到你的项目根目录：

```bash
git clone https://github.com/yixiangWangTrv/content-distribution-team-opencode.git
cp -r content-distribution-team-opencode/.opencode /your/project/
cp content-distribution-team-opencode/opencode.json /your/project/
```

### 方式二：作为全局 skills 安装

```bash
# 复制 skills 到全局目录
cp -r content-distribution-team-opencode/skills/* ~/.config/opencode/skills/

# 复制 agents 到全局目录
cp -r content-distribution-team-opencode/.opencode/agents/* ~/.config/opencode/agents/
```

### 前置要求

> **⚠️ 重要：小红书 Skill 必须使用风控分支**
>
> 小红书操作必须安装 `xiaohongshu-skills` 的 **`risk-control` 分支**，该分支包含完整的频率控制和反风控策略，可有效避免账号被限流或封禁。
>
> ```bash
> # 安装风控分支（必须）
> npx skills install https://github.com/yixiangWangTrv/xiaohongshu-skills#risk-control -g
> ```
>
> **不要使用 main 分支**，main 分支缺少风控保护，高频操作可能导致账号异常。

- **微信公众号发布**：需配置环境变量 `WECHAT_APPID` 和 `WECHAT_SECRET`
- **微信文章搜索**：需 Node.js 和 `cheerio` 包

## 团队成员

| Agent | 名字 | 模式 | 职责 |
|-------|------|------|------|
| `atlas` | 安拓(Atlas) | Primary | 分发策略制定、团队调度、数据复盘 |
| `ruby` | 晓红(Ruby) | Subagent | 国内平台（抖音/小红书/快手/B站/微信）适配 |
| `glow` | 格罗(Glow) | Subagent | 国际平台（TikTok/YouTube/IG/X/LinkedIn/Pinterest/FB/Threads）适配 |
| `calendar` | 凯历(Calendar) | Subagent | 排期管理、批量发布编排 |
| `davis` | 达维(Davis) | Subagent | 数据聚合分析、效果评估 |

## Skills

| Skill | 说明 |
|-------|------|
| `multi-platform-distribution` | 12+平台发布规则、排期策略、数据分析、账号管理知识体系 |
| `humanizer` | 文案去 AI 化处理 |
| `mp-draft-push` | 微信公众号草稿箱发布 |
| `wechat-article-search` | 微信公众号文章搜索 |

## 使用示例

在 OpenCode 中：

```
# 使用主 agent（Tab 切换到 Atlas）
帮我把这条视频同时发布到抖音、小红书和 TikTok

# 直接 @ 调用 subagent
@ruby 小红书笔记怎么布局关键词？
@calendar 为我制定一周的内容发布排期计划
@davis 分析上周各平台的发布数据表现
@glow YouTube视频标题怎么优化SEO？
```

## 工作流程

```
Phase 1: Atlas 制定分发策略（平台组合+优先级）
    ↓
Phase 2: Ruby + Glow 并行适配（国内+国际）
    ↓
Phase 3: Calendar 编排排期
    ↓
Phase 4: 执行发布（自动API + 手动提醒）
    ↓
Phase 5: Davis 数据分析 + Atlas 综合报告
```

## 目录结构

```
.
├── opencode.json              # OpenCode 配置（agent 定义）
├── .opencode/
│   └── agents/
│       ├── atlas.md           # 主理人/策略师 (primary)
│       ├── ruby.md            # 国内平台专家 (subagent)
│       ├── glow.md            # 国际平台专家 (subagent)
│       ├── calendar.md        # 排期专家 (subagent)
│       └── davis.md           # 数据分析师 (subagent)
├── skills/
│   ├── multi-platform-distribution/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── platform-publishing-rules.md
│   │       ├── scheduling-strategy.md
│   │       ├── platform-data-analytics.md
│   │       └── account-management-guide.md
│   ├── humanizer/
│   │   └── SKILL.md
│   ├── mp-draft-push/
│   │   └── SKILL.md
│   └── wechat-article-search/
│       └── SKILL.md
└── README.md
```

## 与 CodeBuddy 版本的差异

| 维度 | CodeBuddy 版 | OpenCode 版 |
|------|-------------|-------------|
| Agent 格式 | 自定义 frontmatter + AgentTool | OpenCode markdown agent (mode/permission) |
| 团队协作 | TeamCreate → SendMessage | @mention + Task tool 并行调度 |
| 小红书 | xiaohongshu-mcp (MCP) | xiaohongshu-skills (opencode skill) |
| 配置 | .codebuddy-plugin/ | opencode.json |
| Skills | CodeBuddy skill 格式 | SKILL.md + references/ |

## License

MIT
