# Markdown 高亮提醒

## 采用的规则

- [高亮块的共同要求](../../../common/components/callout.md)

## 通用写法

单独起一段，加粗简短标签。前后空行让提醒与解释在纯文本、预览和导出后都能区分。保留普通引用符号 `>` 给真正的引用或约定好的补充说明。

```markdown
**离线阅读**　等书架显示“已下载”，再断网阅读整本书。
```

## 已知在 GitHub 上展示

对于影响操作成功的重要条件，可使用 GitHub Alert。按内容含义选择提示级别，避免仅因颜色而改变重要性。提示块单独成段，放在列表与其他嵌套结构之外。

```markdown
> [!IMPORTANT]
> 等书架显示“已下载”，再断网阅读整本书。
```

检查目标预览。需要兼容多个渲染器或出现裸露的扩展标记时，采用通用写法。

[GitHub Alerts 官方说明](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) · [平台总览](../README.md) · [跨平台对照](../../../common/components/README.md)
