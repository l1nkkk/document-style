# Lark documents

Apply these defaults to Lark output unless the task or project specifies a different treatment. Keep a short announcement as short as its content permits. For a local edit, preserve the surrounding structure.

## Adopted rules

Follow the matching row only for elements used in this document.

| Element | Lark default and implementation |
| --- | --- |
| [Heading](../../components/heading.md) | Use native dynamic numbering for section headings and up to three outline levels. See the numbering example below. |
| [Quotation](../../components/blockquote.md) | Use native quote blocks. For optional extended background, use regular weight and default text color. Keep essential context outside the inset. |
| [Table](../../components/table.md) | Use editable native rows and cells. Preserve headers and verify spans after editing. |
| [Code block](../../components/code-block.md) | In Lark document XML, place `code` inside `pre`. Set `lang` when known and escape literal XML characters inside the code. |
| [Caption](../../components/caption.md) | Prefer the image's native `caption`. Read it back before consolidating an old standalone caption. Keep any unique explanation next to the image. |
| [Callout](components/callout.md) | Follow the dedicated guide for adoption and rendering. |

## Platform preferences

Use levels one, two, and three for chapters, topics, and substantial subtopics as needed. For parallel questions that belong outside the outline, place the question on its own bold line in the theme's emphasis color when available. Put the answer on a new line in regular weight. Use native dividers between adjacent peer groups when extra separation helps. A parent heading already provides separation.

Keep numbering in the native heading fields. Start each sequence at one and let peers increment automatically. Retain meaningful stable IDs in heading text. For tools that support `seq-level`, this example yields 1, 1.1, 1.2, and 2.

```xml
<h1 seq="1" seq-level="auto">Prepare to read</h1>
<h2 seq="1" seq-level="auto">Choose a book</h2>
<h2 seq="auto" seq-level="auto">Check the download</h2>
<h1 seq="auto" seq-level="auto">Start reading</h1>
```

Verify the actual outline, including collapsed sections, numbering, and link targets. If the editor lacks numbering controls, retain semantic headings and report the gap. Avoid typing generated numbers into titles.

## Editing

Follow the [editing guide](../../common/editing.md). Before replacing a commented block, recheck the original phrase and comment anchors. After writing, confirm relevant components, image positions, links, and discussion threads in the returned document.
