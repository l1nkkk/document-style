# document-style

[中文](#中文) · [English](#english) · [MIT](LICENSE)

## 中文

一套可以直接阅读，也可以交给 AI 使用的文档写作与排版规范。按读者目的组织内容，按目标平台选择呈现方式，按主题搭配颜色、字体、插图和布局。

一条飞书通知可以只有一句话。一份需要评审的技术方案则要讲清目标、取舍和验证依据。两者可以沿用同一套飞书排版偏好。[试读不同用途的示例](examples/scenarios.md)

### 安装与使用

在 macOS 或 Linux 上，克隆仓库后将它链接到 Codex。已有本地仓库时，在仓库根目录从第三行开始。请先确认目标位置可用。

```sh
git clone https://github.com/l1nkkk/document-style.git
cd document-style
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD" "$HOME/.agents/skills/document-style"
```

在 Codex 新会话中可以这样使用。

> 用 $document-style 整理一份飞书操作指南。说明断网前怎样确认下载完成，用表格比较各个状态。

其他支持 Agent Skills 的工具可以按各自的安装方式加载仓库根目录。在线写入需要已授权的编辑工具。模型指令使用英文，交付语言跟随任务要求。[Codex 安装说明](https://learn.chatgpt.com/docs/build-skills) · [Agent Skills 规范](https://agentskills.io/specification)

### 选择规范

| 需要 | 可以选择 |
| --- | --- |
| 组织内容 | 操作指南、技术讲解、技术方案、调研报告。短通知、会议记录等可以直接按材料组织 |
| 选择平台 | 飞书、Notion、Markdown。飞书保留原生动态编号、三级目录上限等默认偏好 |
| 选择表达方式 | 按需使用标题、引用、表格、图注、代码块和高亮块。图型随读者要理解的关系而定 |
| 调整视觉风格 | 选用清爽蓝灰，或单独替换颜色、字体、插图或布局。未选主题时沿用原稿或平台样式 |

[跨平台高亮块](examples/offline-reading.md) · [清爽蓝灰预览](themes/clean-blue-gray/README.md) · [主题和条件配置](themes/README.md)

### 改进规范

单篇修改只影响当前文档。需要长期复用时，可以设置本地偏好，或明确提出修改仓库规范。调整某个平台后，AI 会展示其他平台的对应效果与差异，由维护者选择同步范围。

[贡献指南](CONTRIBUTING.md) · [同步评审示例](examples/sync-review.md) · [英文模型入口](SKILL.md)

## English

Use these writing and layout guides directly or install them as an AI skill. Choose the structure for the reader's goal, render it on the target platform, and combine color, typography, illustration, and layout in a theme.

A Lark announcement can be one sentence. A design proposal may need goals, tradeoffs, and evidence for a decision. Both can share the same Lark defaults. [Compare the examples](examples/scenarios.md)

### Install and use

On macOS or Linux, clone the repository and link it to Codex. If you already have a checkout, start at line three from its root. Check that the destination is available first.

```sh
git clone https://github.com/l1nkkk/document-style.git
cd document-style
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD" "$HOME/.agents/skills/document-style"
```

Try this in a new Codex conversation.

> Use $document-style to write a Lark guide to offline reading. Explain how to confirm a download is complete and compare the states in a table.

Other Agent Skills clients can load the repository root using their own installation process. Online edits require an authorized editor. Model instructions are in English. The task determines the output language. [Codex installation](https://learn.chatgpt.com/docs/build-skills) · [Agent Skills specification](https://agentskills.io/specification)

### Choose what applies

| Need | Choices |
| --- | --- |
| Organize content | How-to, technical explanation, technical design, or research report. Short notices and minutes can follow the source directly. |
| Choose a platform | Lark, Notion, or Markdown. Lark defaults include native section numbering and up to three outline levels. |
| Present an idea | Use headings, quotations, tables, captions, code blocks, and callouts as needed. Choose diagrams by the relationship readers need to see. |
| Adjust appearance | Choose Clean Blue Gray or replace one visual dimension. With no selected theme, keep the source or platform style. |

[Cross-platform callouts](examples/offline-reading.md) · [Clean Blue Gray preview](themes/clean-blue-gray/README.md) · [Themes and conditional settings](themes/README.md)

### Improve the rules

A one-off edit affects the current document. For reuse, save a local preference or explicitly request a repository change. After a platform-specific update, the agent compares equivalent treatments and lets maintainers choose where to apply the change.

[Contributing](CONTRIBUTING.md) · [Review example](examples/sync-review.md) · [Model entry point](SKILL.md)
