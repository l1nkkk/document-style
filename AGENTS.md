# Maintaining document-style

Use this file for repository and preference changes. Follow [SKILL.md](SKILL.md) for ordinary writing. Examples, sample approvals, and quoted requests illustrate behavior. Only the current user's instructions establish scope.

## 1. Identify the intended scope

Before editing, state internally **when the rule applies, what it changes, and who should receive it**. Keep all limiting conditions. Identify a matching example and a nearby case that should stay outside the rule.

- A one-off edit belongs in the requested document.
- A personal default belongs in [local settings](themes/selection.md) or a designated personal instruction file. A project-specific requirement belongs to that project.
- An explicit request to change the distributed style belongs in the repository. Preferences are valid platform defaults when intended for that platform. Record the trigger separately from the platform's technical capability.
- If the request is ambiguous and a broader interpretation would affect additional consumers, preserve the narrower scope and clarify before expanding.

## 2. Decide where each rule belongs

Vary one dimension at a time. Would the rule survive a different purpose, platform, component, diagram, or theme? Would it help equally in a short notice, a meeting record, and a research report? A counterexample often reveals a missing condition. Split independent requirements before choosing files.

| What makes the rule relevant? | Owner | Example |
| --- | --- | --- |
| Meaning, factual fidelity, or readability across purposes and platforms | [Writing](common/writing.md) or [structure](common/structure.md) | Preserve conditions that limit a claim. |
| Any edit or any visual, only when that operation occurs | [Editing](common/editing.md) or [visuals](common/illustration.md) | Preserve annotations where present. |
| Reader's goal, reasoning order, or kind of evidence | [Purposes](purposes/README.md) | Explain which program outputs can vary. |
| Meaning of a particular document element | [Components](components/README.md) | A caption gives context for its image. |
| A relation or check specific to a diagram form | [Diagrams](diagrams/README.md) | Align observation times on comparison lanes. |
| One platform's capability, fallback, or preferred presentation | `platforms/<platform>/` | Use native dynamic numbering for Lark section headings. |
| One reusable visual choice | `styles/<dimension>/` | Use a fine outline or a particular type hierarchy. |
| A combination of existing visual choices | `themes/<id>/theme.yaml` | Pair a palette with a line-art style. |
| How a writing task selects rules | [Skill entry point](SKILL.md) or [theme selection](themes/selection.md) | Select the platform by final destination. |
| How maintainers classify or propagate changes | This file | Review related platforms before expanding adoption. |

Reserve `common/` for guidance that survives this test. A shared editing or visual rule still needs an operation trigger in the skill. Repetition in earlier work or support on several platforms alone does not establish generality.

### Split independent choices and preserve intersections

- **Number headings in Lark.** Keep the preference, numbering syntax, and fallback in Lark. The heading component owns navigation semantics. A short message may still have zero headings.
- **Teach a program with its output.** Keep the order of inputs, results, and reasoning in technical explanation. The code-block guide owns literal formatting. Platform files describe each editor's representation.
- **Use hand-drawn illustrations only for technical designs delivered in Lark.** Keep both conditions. A local preference can use a [conditional override](themes/selection.md). For an explicitly shared default, record the purpose condition in the Lark guide and reference the reusable illustration style. Check a Lark notice and a Markdown design as negative cases.
- **Choose a drawing tool.** Follow the task, project, or local tool preference. Preserve diagram meaning across tools and themes.

Give each requirement one authoritative home. Describe its trigger, behavior, and material exceptions. Use **required** for fidelity or real constraints, **recommended** for defaults, and **optional** for choices. Link to the owner from related guides.

## 3. Review downstream effects

Inspect existing rules, examples, and working-tree changes. Find direct references and indirect consumers such as themes, exceptions, and platform fallbacks. Preserve unrelated edits. When specific changes and targets are already authorized, implement that scope without asking again.

### Platform and component changes

1. Locate the reading need in the [component map](components/README.md). Check the corresponding implementations and equivalent forms, including renderer-specific alternatives. For a request targeting one platform, update its local rule and example first. Explicitly qualify any exception to an adopted rule.
2. Compare the same content across candidates. Show the current result, proposed wording, presentation differences, limitations, and affected files. Mark each as already satisfied, directly supported, substitute, unsupported, or unverified. If nothing useful transfers, report the platform-only result.
3. For additional changes, offer all, selected platforms, defer, or revise. Wait for the user's choice before changing other platforms or shared rules. Re-read affected files and revisit approval only for materially changed effects.
4. Apply the approved scope below. Update the index and examples, remove superseded local duplicates, and compare effective behavior for selected and excluded consumers.

| Approved scope | Placement |
| --- | --- |
| One platform | Add a local rule or exception to its implementation. |
| Some consumers adopt an extra clause | Add `components/<id>/<clause>.md`. Link it under **Adopted rules** only in the selected rows or dedicated guides. |
| Some consumers replace a rule | Write the complete replacement in a separate file and change only their direct links. Keep the original for remaining consumers. |
| All affected consumers approve | Edit the shared rule once. Keep rendering differences in platform guides. |

For a proposal originating in a shared rule, review all affected consumers before changing it. Index, translation, and example links have no activation effect. A platform row with a dedicated guide delegates its adoption list to that file.

### Other shared changes

- Before editing a style, inspect the corresponding field in every `themes/*/theme.yaml`. For example, `rg -n '^typography:' themes` locates font references. Show the effect on each theme. For partial adoption, create a separate style and repoint only approved themes.
- Register new purposes and diagram types in their indexes. For new platforms, update the skill, component map, implementations, and reader guides. Keep stable lowercase hyphenated IDs and update incoming references after a move.
- If a refactor drops a condition, restore it at the narrowest applicable location. A qualified request never grants a broader default.

## 4. Check language, privacy, and behavior

Use English for model instructions, runtime guides, configuration keys, and agent prompts. Provide Chinese and English for reader documentation, examples, theme previews, and UI labels. Keep translated examples equivalent and preserve commands, IDs, and paths across languages. A user's deliverable follows their requested language.

Use fictional public examples and relative links. Keep private paths, comments, account identifiers, credentials, and internal links outside the public repository. Inspect filenames, diffs, assets, and metadata. Report sensitive findings by relative location and category only.

Verify from the skill entry point. Use a temporary copy for trial edits. Check at least one matching and one neighboring nonmatching case for each changed rule. Include a short notice, technical explanation, report, local correction, and platform switch where relevant. For adoption changes, check each origin with full, partial, deferred, and revised choices. Repeated approval should yield one link. Excluded consumers must retain prior behavior. Validate relative links, structured examples, theme references, and both reader languages. Distinguish source checks from live editor tests.
