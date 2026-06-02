---
name: multi-platform-distribution
description: |
  多平台内容分发完整知识体系，涵盖12+平台发布规则、排期策略、数据分析和账号管理。
  当用户需要了解各平台发布规格、最佳实践、排期方法、数据分析框架时使用。
  触发词：内容分发、多平台发布、排期管理、发布规则、数据分析、账号管理、平台规格
---

# 多平台内容分发技能包

## 功能说明

本技能为全域内容分发专家团提供完整的多平台分发知识体系，覆盖 12+ 全球社交媒体平台。

## 覆盖平台

**国内**：抖音、小红书、快手、B站、微信公众号、微信视频号
**国际**：TikTok、YouTube、Instagram、X (Twitter)、LinkedIn、Pinterest、Facebook、Threads

## 知识体系

### 1. 平台发布规则

参考 `references/platform-publishing-rules.md` 了解各平台内容规格、API能力、审核要点。

### 2. 排期策略

参考 `references/scheduling-strategy.md` 了解最佳发布时间、频率建议、批量编排策略。

### 3. 数据分析

参考 `references/platform-data-analytics.md` 了解指标体系、归一化方法、A/B测试。

### 4. 账号管理

参考 `references/account-management-guide.md` 了解多账号架构、OAuth认证、矩阵号运营。

## 使用场景

- 制定多平台分发策略
- 适配内容到不同平台格式
- 规划发布排期和节奏
- 分析跨平台发布效果
- 管理多平台账号矩阵

## 小红书操作说明

小红书相关的自动化操作（发布、搜索、互动等）请使用已安装的 `xiaohongshu-skills`：
- `xhs-auth` — 认证登录
- `xhs-explore` — 搜索笔记、浏览详情
- `xhs-publish` — 发布图文/视频
- `xhs-interact` — 点赞、收藏、评论
- `xhs-content-ops` — 复合运营任务

**不要使用 MCP 方式操作小红书**，直接通过 opencode 的 skill 系统调用上述已安装 skill。

## 注意事项

- 平台规则经常更新，以最新官方文档为准
- 数据基准仅为参考，需结合自身账号调优
- 跨境发布需关注当地法律法规合规性
