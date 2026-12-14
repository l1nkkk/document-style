# Markdown 文档

优先保证源文件与渲染结果都能顺畅阅读。目标渲染器未知时采用通用 Markdown，明确在 GitHub 等环境显示时再使用已支持的扩展。

- 使用语义标题和连续的层级。标题前后留空行，保持已有链接、标题锚点和仓库相对路径有效。
- 用列表拆开条件与动作，顺序重要时用有序列表。目标支持表格时，用表格比较多个方案。基础语法环境可改用各项顺序一致的列表。
- [高亮提醒](components/callout.md)与引用原文使用不同表达。代码围栏尽量标明语言。示例里出现围栏时，外层使用更长的围栏。
- 图片写出能独立表达关键关系的替代文字，图下注明必要前提和来源。优先选择仓库可访问的相对路径。
- 字体、精确字号和背景由渲染器控制。沿用主题的层级、间距和插图风格，在目标预览中检查正文、链接、列表、代码块与图片。

[CommonMark 语法](https://spec.commonmark.org/0.31.2/) · [GitHub 书写语法](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
