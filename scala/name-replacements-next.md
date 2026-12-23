---
name: name-replacements-next
subject: >-
  Local bindings and domain members that hold a computed replacement for an
  existing field or state: the next version, sequence, cursor or state.
requirement: >-
  Name the replacement `next<Field>`, such as `nextVersion`, `nextSequence`,
  `nextCursor`. A value already ready to assign needs no intermediate binding.
purpose: >-
  Readers distinguish the stored value from its successor, especially where
  both are in scope, as in an optimistic-concurrency check.
---
```scala
val nextVersion = order.version.next
store.update(order.copy(version = nextVersion), expected = order.version)
```
