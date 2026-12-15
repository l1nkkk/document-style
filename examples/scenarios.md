# 同一套规范，不同的写法 · Writing for different goals

[中文](#中文) · [English](#english)

## 中文

以下场景使用虚构材料。每个示例只展示与当前任务有关的选择。

### 飞书短通知

> 周五下午三点的读书会改到二楼阅览室。请带上上次借阅的书。

一段话已经交代时间、地点和准备事项。飞书的标题编号偏好只在出现章节时生效。

### 技术讲解

**为什么更新封面后，刷新还能看到旧图？** 假设阅读器按书号缓存封面十分钟。编辑替换源文件后，原缓存仍在有效期内。此时刷新，同一书号会命中旧副本。缓存到期后首次请求才会重新取图。

### 技术方案

**拟在书架列表里加入封面版本号。** 阅读器发现版本变化时再请求图片。这样可以减少重复传输，同时需要编辑服务在换图时维护版本号。试运行时同时记录图片请求量和旧封面出现次数。

### 调研报告

12 名参与者中，8 人先打开目录。参与者均来自同一个读书社群。要判断更广泛的新读者是否也有这一习惯，还需覆盖其他招募渠道。

### 会议纪要

- 已决定周五试用新的借阅流程。
- 馆员负责在周四闭馆前准备试用名单。
- 是否扩大试用范围，留到下次会议讨论。

### 局部改稿

如果只要求把“周四前”改为“周四闭馆前”，只调整相关句子。若原句带有批注，回读时确认讨论仍指向相应文字。

[操作指南的完整示例](offline-reading.md) · [设置只在飞书技术方案中生效的样式](../themes/README.md)

## English

These fictional examples show the choices relevant to each task.

### Short Lark announcement

> Friday's 3 pm book club meeting has moved to the second-floor reading room. Please bring the book you borrowed last time.

The paragraph covers timing, location, and preparation. Lark's heading-numbering preference applies when the document has sections.

### Technical explanation

**Why does the old cover survive a refresh?** Suppose the reader caches covers by book ID for ten minutes. An editor replaces the source image while the old entry is valid. A refresh with the same ID returns that cached copy. The first request after expiry fetches the new image.

### Technical design

**Add a cover version to the bookshelf listing.** The reader would request an image when its version changes. This can reduce duplicate transfers and requires the editing service to maintain versions. Measure both image requests and stale covers during the trial.

### Research report

Eight of twelve participants opened the contents first. All participants came from the same book club. Assessing whether the pattern holds for new readers more broadly requires other recruitment channels.

### Meeting minutes

- The team agreed to trial the lending process on Friday.
- The librarian will prepare the participant list by closing time on Thursday.
- The team will discuss expanding the trial at the next meeting.

### Local correction

If the request is to change “by Thursday” to “by closing time on Thursday,” edit the affected sentence. If it carries a comment, verify that the discussion still points to the relevant text.

[Full how-to example](offline-reading.md) · [Apply a style only to Lark technical designs](../themes/README.md)
