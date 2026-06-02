---
name: mp-draft-push
description: |
  将文章内容发布到微信公众号草稿箱。接收标题、摘要、正文HTML和封面图，通过微信API创建草稿。
  当用户说"发布到公众号"、"推送到草稿箱"、"发布文章"时触发。
  需配置环境变量：WECHAT_APPID、WECHAT_SECRET
---

# 微信公众号草稿箱发布

## 功能说明

接收文章内容，上传封面图（可选），发布到微信公众号草稿箱。

**不负责**：内容采集、AI写作、图片生成。

## 所需参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `title` | string | ✅ | 文章标题（≤64字节，约21个中文字） |
| `digest` | string | ✅ | 文章摘要 |
| `content_html` | string | ✅ | 正文HTML（内联样式） |
| `cover_image_path` | string | ❌ | 封面图本地路径 |

## 执行流程

```bash
# 1. 获取 access_token
source ./scripts/scripts.sh
TOKEN=$(get_wechat_token)

# 2. 上传封面图（如有）
MEDIA_RESPONSE=$(upload_wechat_image "$TOKEN" "$cover_image_path")
THUMB_MEDIA_ID=$(echo "$MEDIA_RESPONSE" | jq -r '.media_id')

# 3. 构建草稿 JSON
DRAFT_JSON="/tmp/draft_$(date +%Y%m%d%H%M%S).json"
jq -n \
    --arg title "$title" \
    --arg author "${WECHAT_AUTHOR:-koo AI}" \
    --arg digest "$digest" \
    --arg content "$content_html" \
    --arg thumb_media_id "$THUMB_MEDIA_ID" \
    '{articles: [{title: $title, author: $author, digest: $digest, content: $content, thumb_media_id: $thumb_media_id, need_open_comment: 1, only_fans_can_comment: 0}]}' > "$DRAFT_JSON"

# 4. 创建草稿
DRAFT_RESPONSE=$(create_draft "$TOKEN" "$DRAFT_JSON")
```

## 配置

- `WECHAT_APPID` — 微信公众号 AppID
- `WECHAT_SECRET` — 微信公众号 AppSecret
- `WECHAT_AUTHOR` — 作者名（可选，默认 "koo AI"）

## 注意事项

1. HTML 样式必须内联（微信过滤 `<style>` 标签）
2. 图片只能使用 `mmbiz.qpic.cn` 域名
3. access_token 有效期 2 小时
4. 标题最多 64 字节
