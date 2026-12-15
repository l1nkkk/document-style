# 同一条提醒在三个平台的写法 · One reminder across three platforms

[中文](#中文) · [English](#english)

## 中文

**离线阅读**　等书架显示“已下载”，再断网阅读整本书。

在这款虚构的阅读应用中，进度到达 100% 表示传输结束。应用还要校验文件，因此要用书架状态判断能否离线阅读。

| 状态 | 读者可以怎么做 |
| --- | --- |
| 下载中 | 保持联网，等待传输结束 |
| 校验中 | 等待书架状态更新 |
| 已下载 | 可以断网打开整本书 |

同一句提醒放在飞书原生高亮块或 Notion Callout 中，可以给标签加粗。普通 Markdown 采用开头的独立段落。若只在 GitHub 上展示，也可以采用以下写法。

```markdown
> [!IMPORTANT]
> 等书架显示“已下载”，再断网阅读整本书。
```

## English

**Offline reading** Wait until the bookshelf says “Downloaded” before going offline.

In this fictional reading app, 100% means the transfer has finished. The app still has to verify the file, so check the bookshelf status before disconnecting.

| Status | What to do |
| --- | --- |
| Downloading | Stay connected until the transfer finishes. |
| Verifying | Wait for the status to change. |
| Downloaded | Open the complete book offline. |

In Lark or Notion, put the same reminder in a native callout with an optional bold label. For portable Markdown, use a separate paragraph like the one above. For GitHub only, an alert is another option.

```markdown
> [!IMPORTANT]
> Wait until the bookshelf says “Downloaded” before going offline.
```

[飞书 XML · Lark XML](../platforms/lark/components/callout.md) · [Notion JSON](../platforms/notion/components/callout.md) · [Markdown](../platforms/markdown/components/callout.md) · [同步评审 · Review](sync-review.md)
