# document-style

一套面向人和 AI 的文档写作与排版规范。用同一套写作原则组织内容，按用途选择结构，按平台选组件，再用主题搭配颜色、字体、插图和布局。

**离线阅读**　等书架显示“已下载”，再断网阅读整本书。

这句话用在飞书里，可以放进原生高亮块。在 Notion 里可以使用 Callout。在普通 Markdown 里，像上面这样写成独立段落，也能让读者一眼看见断网前要确认的条件。

[看同一份文档的三种写法](examples/offline-reading.md) · [试读清爽蓝灰主题](themes/clean-blue-gray/README.md) · [查看一次跨平台评审](examples/sync-review.md)

## 开始使用

**直接阅读**时，从[写作原则](common/writing.md)和[内容组织](common/structure.md)开始。要修改具体组件，按[跨平台对照表](common/components/README.md)找到目标实现。

**交给 Codex** 时，将仓库作为一个完整的 Skill 安装。macOS 或 Linux 上，在本仓库根目录执行以下命令。目标位置应当空闲，已有同名安装时先核对指向。

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD" "$HOME/.agents/skills/document-style"
```

符号链接让本地仓库与技能使用同一份文件。在新会话中，用 `$document-style` 指定这套规范。

> 用 $document-style 将离线阅读指南整理成飞书文档。标出断网前要检查的条件，用表格说明各个下载状态。

支持 Agent Skills 的其他工具可按各自的安装方式加载仓库根目录的 [SKILL.md](SKILL.md)。规范由 AI 按任务读取。写入在线文档时使用当前环境可用、已授权的编辑工具。

[Codex 技能安装说明](https://learn.chatgpt.com/docs/build-skills) · [Agent Skills 规范](https://agentskills.io/specification)

## 这些规范如何组合

| 要解决的问题 | 从哪里开始 |
| --- | --- |
| 需要保留哪些条件，怎样组织推导，什么时候配图？ | [写作](common/writing.md) · [结构](common/structure.md) · [配图](common/illustration.md) |
| 这份文档要帮助读者完成什么？ | [用途扩展方式](purposes/README.md) |
| 目标平台有哪些原生组件和替代形式？ | [飞书](platforms/lark/README.md) · [Notion](platforms/notion/README.md) · [Markdown](platforms/markdown/README.md) |
| 怎样换一项字体、插图、配色或布局？ | [样式与主题指南](themes/README.md) |

首版用高亮块完整演示组件对照。其他组件的梳理进度见[组件索引](common/components/README.md)。用途按实际需求增补，当前可直接采用通用结构。

## 选择主题

未指定主题时沿用原稿或平台默认样式。可以在任务中指定主题，也可以通过[本地配置](themes/README.md)长期选用某种配色、字体、插图或布局。四项样式可以分别替换。

## 如何改进仓库

编辑某一篇文档时，改动只作用于该篇。希望后续文档也沿用某个做法时，明确指出要更新的规范和适用范围。

> 更新飞书高亮块规范。遇到需要等待的提醒时，写明状态尚未达到时应采取的动作，并列出其他平台的同步建议。

AI 会先处理飞书，再展示 Notion、Markdown 的效果差异与候选改动。你可以全部接受、只选部分平台、修改建议或暂不同步。

[维护者与贡献者指南](CONTRIBUTING.md) · [仓库内的 AI 指引](AGENTS.md) · [MIT 许可证](LICENSE)
