# Notion callouts

## Adopted rules

- [Shared callout guidance](../../../components/callout.md)

## Platform rendering

Use a Callout block. Keep the optional label and main point together. Choose a supported background and, if useful, an icon consistent with the selected theme.

The following example represents one block using Clean Blue Gray.

```json
{
  "object": "block",
  "type": "callout",
  "callout": {
    "icon": { "type": "emoji", "emoji": "💡" },
    "color": "blue_background",
    "rich_text": [
      { "type": "text", "text": { "content": "Offline reading" }, "annotations": { "bold": true } },
      { "type": "text", "text": { "content": " Wait until the bookshelf says “Downloaded” before going offline." } }
    ]
  }
}
```

Verify the block type, wording, and intended styling. Keep any longer explanation in an adjacent block. If the tool only supports ordinary paragraphs, use a bold label in its own paragraph with the message and report the difference.

[Notion reference](https://developers.notion.com/reference/block#callout) · [Platform guide](../README.md) · [Component map](../../../components/README.md)
