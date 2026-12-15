# Markdown documents

Optimize for source readability and the final renderer. Use portable Markdown for an unknown renderer. Enable extensions when the target supports them. Preserve hierarchy, spacing, and illustration style within the renderer's typography and color controls.

## Adopted rules

| Element | Markdown default and implementation |
| --- | --- |
| [Heading](../../components/heading.md) | Use semantic heading levels with surrounding blank lines. Check existing anchors after renaming or reordering headings. |
| [Quotation](../../components/blockquote.md) | Prefix quoted lines with `>` and separate adjacent commentary from the quotation. |
| [Table](../../components/table.md) | Use aligned list entries for a basic renderer. Use pipe tables where supported, such as GitHub, and escape literal pipes. |
| [Code block](../../components/code-block.md) | Use a fenced block with a language identifier when known. Choose an outer fence longer than any matching fence in the example. |
| [Caption](../../components/caption.md) | Give the image meaningful alternative text. Put any visible caption or source in the adjacent paragraph. Prefer portable relative image paths. |
| [Callout](components/callout.md) | Follow the dedicated guide for adoption and rendering. |

## Editing and preview

Use numbered lists for dependent steps. Apply the [editing guide](../../common/editing.md) to existing content. Check links, nesting, fenced examples, and images in the intended preview.

[CommonMark](https://spec.commonmark.org/0.31.2/) · [GitHub tables](https://github.github.com/gfm/) · [GitHub writing syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
