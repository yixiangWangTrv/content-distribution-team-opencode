---
name: wechat-article-search
description: |
  搜索微信公众号文章。通过微信搜索获取文章列表（标题、摘要、发布时间、来源公众号、链接）。
  当需要查找微信公众号文章、整理参考资料时使用。
  触发词：搜索公众号文章、微信文章、公众号搜索
---

# 微信公众号文章搜索

## 功能说明

按关键词搜索微信公众号文章，返回标题、摘要、发布时间、来源公众号和链接。

## 使用方法

```bash
# 基本搜索
node scripts/search_wechat.js "关键词"

# 限制数量
node scripts/search_wechat.js "关键词" -n 15

# 保存到文件
node scripts/search_wechat.js "关键词" -n 20 -o result.json

# 解析真实链接
node scripts/search_wechat.js "关键词" -n 5 -r
```

## 参数说明

- `query` — 搜索关键词（必填）
- `-n, --num` — 返回数量（默认10，最大50）
- `-o, --output` — 输出JSON文件路径（可选）
- `-r, --resolve-url` — 解析微信文章真实链接（额外请求）

## 依赖

```bash
npm install -g cheerio
```

## 输出字段

- 文章标题
- 文章地址
- 文章概要
- 发布时间
- 来源公众号名称

## 注意事项

- 仅用于学习研究，勿大规模爬取
- 过度使用可能导致 IP 被封
- 解析真实 URL 可能因反爬失败
