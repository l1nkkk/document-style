# Notion Callout

## 采用的规则

- [高亮块的共同要求](../../../common/components/callout.md)

## 平台呈现

使用 Notion 的 Callout 块。标签和正文放在同一块内，允许单独给标签加粗。按主题选择接近的背景色和适量图标，靠文字传达完整条件。

以下为清爽蓝灰主题的单个块示例。写入工具支持原生块时可使用对应字段。

```json
{
  "object": "block",
  "type": "callout",
  "callout": {
    "icon": { "type": "emoji", "emoji": "💡" },
    "color": "blue_background",
    "rich_text": [
      { "type": "text", "text": { "content": "离线阅读" }, "annotations": { "bold": true } },
      { "type": "text", "text": { "content": "　等书架显示“已下载”，再断网阅读整本书。" } }
    ]
  }
}
```

回读验证类型为 `callout`，正文和图标可见，后续解释与高亮块同级。若当前工具只能生成普通段落，则使用独立段落加粗标签，并说明最终效果。

[Notion 官方字段](https://developers.notion.com/reference/block#callout) · [平台总览](../README.md) · [跨平台对照](../../../common/components/README.md)
