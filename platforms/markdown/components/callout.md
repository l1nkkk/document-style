# Markdown callouts

## Adopted rules

- [Shared callout guidance](../../../components/callout.md)

## Portable rendering

Use a separate paragraph with a short bold label. Surround it with blank lines. Reserve ordinary blockquotes for quotations or an established convention for supplementary material.

```markdown
**Offline reading** Wait until the bookshelf says “Downloaded” before going offline.
```

## GitHub rendering

For a critical condition on GitHub, consider an alert. Choose its type by meaning. Keep the block outside lists or other nested structures.

```markdown
> [!IMPORTANT]
> Wait until the bookshelf says “Downloaded” before going offline.
```

Use the portable form when several renderers must work or when the preview exposes raw extension syntax.

[GitHub alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) · [Platform guide](../README.md) · [Component map](../../../components/README.md)
