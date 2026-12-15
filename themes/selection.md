# Resolving a visual theme

With no selected theme, preserve the original or native presentation. Apply explicit single-property choices independently.

## Resolve the combination

1. If available, read the optional local file `~/.config/document-style/config.yaml`. Its supported keys are `theme`, `overrides`, and `rules`. Resolve the theme from `themes/<id>/theme.yaml` by ID or display name. Recognize unambiguous localized names in the request.
2. Only `colors`, `typography`, `illustrations`, and `layouts` are style references. Each maps to `styles/<field>/<value>.md`. The metadata fields `name` and `display_name` identify the theme. Load only dimensions needed for the task.
3. Start with the original or native presentation. Apply the local theme, local overrides, matching local rules, project instructions, then task instructions. Selecting a different theme at a higher priority starts a fresh combination. An individual property changes only that property.
4. A missing override keeps the previous value for its dimension. Report the affected field when material. For an unavailable theme or unreadable configuration, use the last valid presentation and keep following independent instructions. Adapt unsupported styling to the closest available native treatment.

## Local overrides

Both `overrides` and `rules[].apply` accept the four style fields. A value ending in `.md` is a local path relative to the configuration file. Other values are style IDs resolved under the corresponding style directory. Read only explicitly referenced files needed for this task. Keep file locations and private material out of deliverables.

Each optional rule has a nonempty `when` and `apply`. Match `platform` and/or `purpose` by directory ID for the current output and section. All supplied conditions must match. Skip unknown or unresolved conditions. Process matches in order, with later values winning for the same field. The agent interprets these conventions while writing.
