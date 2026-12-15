# 贡献指南 · Contributing

[中文](#中文) · [English](#english)

## 中文

一条规则应该放在哪里，取决于它在什么条件下成立。先写出一个应该生效的例子，再换一个条件，找出一个应当排除的例子。

### 判断归属

一次修改留在当前文档。个人默认值保存在[本地设置](themes/README.md)，项目专属约定放入对应项目。对于希望公开复用的规则，逐项改变用途、平台、组件、图型或主题，看哪项变化会让规则失效。

| 适用范围 | 位置 | 例子 |
| --- | --- | --- |
| 各类文档的内容质量 | `common/` | 保留影响结论的前提。改稿与配图规范仅在相应任务中读取 |
| 读者目标与内容顺序 | `purposes/` | 技术讲解中，把代码、输出和解析放在一起 |
| 组件的表达目的 | `components/` | 图注补充图片的范围与来源 |
| 图中要保留的关系 | `diagrams/` | 对照图对齐观察时间 |
| 平台能力、替代方案和默认偏好 | `platforms/` | 飞书章节使用动态编号 |
| 单项视觉表现 | `styles/` | 线条、配色或字号层次 |
| 多项样式的组合 | `themes/` | 复用现有配色，只替换插图风格 |

**一条要求可能包含多个条件。** 例如“仅飞书里的技术方案用手绘图”，需要同时匹配用途和平台。个人需求使用条件配置。若明确作为飞书公共默认值，在飞书规范中保留技术方案这个条件，引用可复用的插图样式。用飞书通知和 Markdown 技术方案检查边界。

### 评审和验收

1. 写清何时适用、具体做法、例外，以及要求是必须、建议还是可选。每项规则只在一处维护。
2. 指定平台的变更先在该平台落实。用同一段材料展示其他平台修改前后的差异、限制和涉及文件。可选择全部同步、只选部分、暂缓或先修改建议。
3. 改共享条款前检查全部引用。部分采用时，新增独立条款，只有获批的平台直接引用。多个主题复用同一样式时，也按获批范围调整引用。
4. 同步中英文读者文档，模型规则使用英文。用虚构材料举例，检查路径、链接、素材和元数据。验证命中与未命中的场景，并说明实际回读了哪些结果。

[评审示例](examples/sync-review.md) · [英文维护规则](AGENTS.md)

## English

Place a rule according to the conditions that make it relevant. Give one example it should affect, then vary a condition to identify a case it should leave alone.

### Choose the owner

Keep a one-off change in its document. Save personal defaults in [local settings](themes/README.md) and project conventions in their project. For a public rule, vary purpose, platform, component, diagram, and theme one at a time.

| Scope | Location | Example |
| --- | --- | --- |
| Quality across documents | `common/` | Keep conditions with claims. Load editing and visual checks only for those operations. |
| Reader goal and content order | `purposes/` | Keep code, output, and reasoning together in a technical explanation. |
| Component meaning | `components/` | A caption provides context or attribution. |
| Relationships in a diagram | `diagrams/` | Align observation times in a comparison. |
| Platform capabilities, fallbacks, and preferences | `platforms/` | Use dynamic numbering for Lark sections. |
| One visual choice | `styles/` | Line treatment, palette, or type hierarchy. |
| Combination of styles | `themes/` | Reuse a palette and change the illustration style. |

**Keep every condition that limits a rule.** Hand-drawn illustrations for technical designs in Lark require both a purpose and a platform match. Personal choices use conditional settings. For an explicitly shared Lark default, keep the purpose condition in the Lark guide and reference the reusable style. Test a Lark notice and a Markdown design as neighboring cases.

### Review and verify

1. Record the trigger, behavior, exceptions, and whether the rule is required, recommended, or optional. Give each rule one authoritative home.
2. Apply a platform-specific change there first. Compare the same passage across other platforms, including differences, limitations, and affected files. Reviewers can choose all, a subset, defer, or revise.
3. Check all references before changing shared guidance. For partial adoption, add a separate clause and link it directly only from approved platforms. Apply the same principle to styles shared by multiple themes.
4. Update both reader languages and keep model rules in English. Use fictional examples and check paths, links, assets, and metadata. Test matching and excluded cases and state what was verified in a live editor.

[Review example](examples/sync-review.md) · [Model maintenance instructions](AGENTS.md)
