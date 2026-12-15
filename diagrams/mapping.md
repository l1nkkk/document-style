# Relationships and boundaries

Choose the layout from the meaning of each connection.

- **Containment.** Nest members within their owner or boundary. Make cross-boundary dependencies visible separately from membership.
- **References.** Show a shared object once for each observation point. Connect every relevant owner to that object. Distinguish a copy from a second reference.
- **Waiting.** Distinguish ownership and waiting edges. Define the direction consistently. A reader should be able to follow the edges and determine whether a cycle exists.

For example, when two playlists contain the same recording, two links to a single recording show what a change to the shared item would affect.
