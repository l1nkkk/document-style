# 只同步到选中的平台 · Selective platform adoption

[中文](#中文) · [English](#english)

## 中文

在这个虚构的评审中，维护者先更新飞书规范，要求在等待提示中补充可以观察到的完成信号。

**修改前**　文件传输完成后，请等待校验结束。

**修改后**　文件传输完成后，请等待校验结束。书架显示“已下载”时，就可以断网阅读。

| 平台 | 本轮建议 |
| --- | --- |
| 飞书 | 已按本次要求，在原生高亮块内增加第二句 |
| Notion | 在同一个 Callout 中追加第二句，沿用原图标和背景 |
| Markdown | 在独立段落内追加第二句。GitHub 可放入同一个 Alert |

维护者可以选全部、指定平台、暂缓，或先修改建议。如果只同意同步到 Notion，飞书和 Notion 共同采用“等待提示应指出完成信号”。新增独立条款 `components/callout/completion-signal.md`，仅在这两个平台高亮块的 `Adopted rules` 下加入链接。原有共同条款继续有效，Markdown 沿用原来的提示。

## English

In this fictional review, a maintainer updates Lark first so a waiting message includes an observable completion signal.

**Before** After the transfer finishes, wait for verification to complete.

**After** After the transfer finishes, wait for verification to complete. When the bookshelf says “Downloaded,” you can read offline.

| Platform | Proposed treatment |
| --- | --- |
| Lark | The requested change has added the second sentence to the native callout. |
| Notion | Append the sentence to the same Callout, preserving its icon and background. |
| Markdown | Append it to the same paragraph or GitHub alert. |

The maintainer can approve all, select platforms, defer, or revise. If only Notion is selected for synchronization, Lark and Notion adopt the additional rule that waiting messages identify a completion signal. Add `components/callout/completion-signal.md` and link it only in those two callout guides under `Adopted rules`. The original base rule stays active and Markdown keeps the original reminder.

[贡献指南 · Contributing](../CONTRIBUTING.md) · [对照平台 · Compare platforms](offline-reading.md)
