# Technical explanation

Use for mechanisms, changes of state, failures, and program behavior. Consider answering the central question first, then showing how the result follows.

- For a sequence of interactions, start with one concrete action. Follow the same actors and objects through changes in state and observable results. When contrasting mechanisms, hold the starting conditions constant.
- Introduce relevant state, IDs, snapshots, and metrics when needed. Explain who produced them, what they represent, and when they change. Before a lookup, copy, retry, or restore, show where its input came from.
- When teaching with runnable code, keep the relevant inputs, code, output, and reasoning together. If scheduling or environment can vary the result, distinguish guaranteed properties from one possible execution. A static configuration may only need a field explanation.
- In extended Q&A, keep each question near its answer and put deeper derivations afterward. Use headings for passages readers need to revisit and short labels for local distinctions.

## Example

**Why does an old cover survive a refresh?** Suppose a reader caches cover images by book ID for ten minutes. An editor replaces the source image while the cached copy is still valid. Refreshing with the same ID returns that copy. The first request after expiry fetches the new image.

Check whether each result follows from the preceding inputs and assumptions.
