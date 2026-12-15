# 主题与本地配置 · Themes and local settings

[中文](#中文) · [English](#english) · [清爽蓝灰 · Clean Blue Gray](clean-blue-gray/README.md)

## 中文

你可以在单次任务中指定主题或只换一项样式。跨项目复用时，选择下列配置之一，保存到仓库外的 `~/.config/document-style/config.yaml`。AI 在写作时按英文规则读取这些约定。

### 四个独立的样式选项

| 字段 | 控制内容 | 清爽蓝灰使用的值 |
| --- | --- | --- |
| `colors` | 配色 | `blue-gray` |
| `typography` | 字体、字重、字号层次 | `readable` |
| `illustrations` | 插图线条、形状与质感 | `technical-line` |
| `layouts` | 间距、分组和边框 | `grouped` |

只选择主题时，保留第一行即可。若想替换字体，先在配置旁创建 `typography.md`，写明希望的字体层次，再加上覆盖项。

```yaml
theme: clean-blue-gray
overrides:
  typography: ./typography.md
```

### 只给飞书技术方案换插图

在配置旁创建 `pencil.md`，写明手绘风格，例如“铅笔轮廓，轻微纸纹，标签沿用主题字体”。下面的配置只在交付平台为飞书、用途为技术方案时采用该文件。飞书通知和 Markdown 技术方案沿用主题插图。

```yaml
theme: clean-blue-gray
rules:
  - when:
      platform: lark
      purpose: technical-design
    apply:
      illustrations: ./pencil.md
```

平台可选 `lark`、`notion`、`markdown`。用途可选 `how-to`、`technical-explanation`、`technical-design`、`research-report`。可以只填一个条件。填入多个条件时需全部满足。配置值可以是相对于配置文件的 Markdown 路径，也可以是已存在的样式 ID。

先应用主题，再应用覆盖项和按顺序命中的条件。项目约定与本次明确要求优先。若改选另一个主题，从新主题的组合开始。单项文件缺失时保留该项已有样式。没有主题时沿用原稿或平台样式。

### 贡献新主题

给新组合创建 `themes/<id>/theme.yaml` 和双语预览。`name` 对应目录名，`display_name` 用于展示。只有上表的四个字段引用 `styles/<字段名>/<值>.md`。例如，新增字体规范后可以只替换 `typography`，继续引用另外三项。

[查看主题配置](clean-blue-gray/theme.yaml) · [贡献指南](../CONTRIBUTING.md)

## English

Choose a theme or a single style for one task. To reuse preferences across projects, save one of the following configurations outside the repository at `~/.config/document-style/config.yaml`. The agent interprets these settings while writing.

### Four independent style choices

| Field | Controls | Clean Blue Gray value |
| --- | --- | --- |
| `colors` | Palette | `blue-gray` |
| `typography` | Typeface, weight, and size hierarchy | `readable` |
| `illustrations` | Line treatment, shapes, and texture | `technical-line` |
| `layouts` | Spacing, grouping, and borders | `grouped` |

Keep only the first line to select a theme. To replace the type hierarchy, create `typography.md` beside the configuration, describe the desired typography, and include the override.

```yaml
theme: clean-blue-gray
overrides:
  typography: ./typography.md
```

### Change illustrations only for Lark technical designs

Create `pencil.md` beside the configuration. For example, specify pencil outlines, subtle paper grain, and labels in the theme's typeface. This rule requires both Lark delivery and a technical design. A Lark notice and a Markdown design keep their theme illustrations.

```yaml
theme: clean-blue-gray
rules:
  - when:
      platform: lark
      purpose: technical-design
    apply:
      illustrations: ./pencil.md
```

Platforms are `lark`, `notion`, and `markdown`. Purposes are `how-to`, `technical-explanation`, `technical-design`, and `research-report`. Supply one or both conditions. All supplied conditions must match. Values can be paths to Markdown files relative to the configuration or existing style IDs.

Start with the theme, then overrides and matching rules in order. Project conventions and explicit task requirements take priority. Selecting a different theme starts a fresh combination. Missing files leave the prior style in place. With no theme, keep the original or native presentation.

### Contribute a theme

Create `themes/<id>/theme.yaml` and a bilingual preview. The `name` matches the directory and `display_name` labels the theme. Only the four fields above reference `styles/<field>/<value>.md`. For example, after adding a type guide, change only `typography` and reuse the other three choices.

[Theme configuration](clean-blue-gray/theme.yaml) · [Contributing](../CONTRIBUTING.md)
