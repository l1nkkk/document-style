# 飞书高亮块

## 采用的规则

- [高亮块的共同要求](../../../common/components/callout.md)

## 平台呈现

使用飞书原生高亮块。用一个短段落承载条件和动作，按需加粗标签。颜色和边框取自所选主题在飞书里最接近的可用颜色。

以下是支持 `callout` 的飞书文档 XML 示例，采用清爽蓝灰。

```xml
<callout emoji="💡" background-color="light-blue" border-color="gray">
  <p><b>离线阅读</b>　等书架显示“已下载”，再断网阅读整本书。</p>
</callout>
```

回读确认块类型、标签和条件完整，解释段落放在块外。编辑已有文档时保留读者的行内标注。只能写入普通富文本时，用独立段落和加粗标签保留提示并说明差异。

[平台总览](../README.md) · [跨平台对照](../../../common/components/README.md)
