# Technical design

Use when readers need to evaluate a proposed technical choice. Distinguish current behavior, planned changes, and outcomes that still require verification.

1. Describe the problem, decision criteria, and constraints. Give the scope of any baseline measurements.
2. Explain responsibilities and choices in light of those constraints. Compare realistic alternatives on equal terms, covering benefits, cost, limits, and conditions that would change the decision.
3. For deployments or migrations, include relevant failure handling, verification signals, and recovery options. An early proposal may identify open issues.
4. For a long proposal with cross-references, consider section numbering. A short decision can give its rationale and impact directly.

## Example

To reduce requests when opening a bookshelf, cache covers on the device. If connected readers must see updates on refresh, return the cover version with each listing and fetch the image when that version changes. This adds version management. Measure both request volume and stale covers during the trial to evaluate the tradeoff.
