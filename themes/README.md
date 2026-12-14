# 选择和定制主题

[清爽蓝灰](clean-blue-gray/README.md)是首个内置主题。主题把四项样式组合在一起，文档用途和平台可独立切换。AI 按这里的约定读取 YAML，编辑器里的实际效果由目标平台的能力决定。

## 按任务或本地配置选择

单篇文档可以在任务中指定主题或单项样式。例如，只将插图换为线稿，其他三项沿用主题。

跨项目复用时，可在仓库外创建 `~/.config/document-style/config.yaml`。下面演示主题与两项覆盖的组合。只选主题时保留第一行即可。

```yaml
theme: clean-blue-gray
overrides:
  typography: ./typography.md
  illustrations: ./illustrations.md
```

字体文件描述标题、正文和代码的字体层次。插图文件描述线条、纹理和标签，颜色可以继续引用所选主题。

相对路径从配置文件所在目录解析。只读取明确指定的样式文件。若文件缺失，沿用主题中对应的样式并指出缺失字段。覆盖文件和参考素材均留在仓库外。

## AI 如何读取主题

1. 根据所选名称或目录名找到 `themes/<主题名>/theme.yaml`。本地配置仅使用 `theme` 和 `overrides`。
2. 主题中每个值对应 `styles/<字段名>/<值>.md`。例如 `typography: readable` 对应 [readable.md](../styles/typography/readable.md)。字段与路径见下表。
3. 对当前主题应用本地覆盖，再应用项目与本次的具体要求。明确点名另一个主题时从新主题的组合开始。明确指定的一次性样式只影响该项。没有主题时保留现有样式或平台默认值。
4. 主题不存在或配置无法读取时说明具体问题，其他有效规范继续生效。平台缺少精确字色或字体时保留信息层次，使用原生样式中最相近的选择。

| 字段 | 规定什么 | 清爽蓝灰的示例 |
| --- | --- | --- |
| `colors` | 各颜色角色和对比度 | [蓝灰](../styles/colors/blue-gray.md) |
| `typography` | 字体、字重、层级和最大字号观感 | [易读层次](../styles/typography/readable.md) |
| `illustrations` | 图形、线条、标签和质感 | [技术线图](../styles/illustrations/technical-line.md) |
| `layouts` | 间距、分组、边框与留白 | [阅读分组](../styles/layouts/grouped.md) |

## 贡献新的组合

例如要增加手绘主题，先添加 `styles/illustrations/pencil.md`，写明线条、纹理、标签和需要检查的效果。从现有主题复制一份配置到新目录，更改名称和插图字段，其他三项继续引用原样式。

```yaml
name: pencil-blue-gray
display_name: 蓝灰手绘
colors: blue-gray
typography: readable
illustrations: pencil
layouts: grouped
```

这是扩展示例。添加时让 `name` 与目录名一致，补上主题预览、这里的入口和[贡献检查](../CONTRIBUTING.md)。新增字体规范采用同样的方式，在 `styles/typography/` 增加文件，再由主题的 `typography` 引用。
