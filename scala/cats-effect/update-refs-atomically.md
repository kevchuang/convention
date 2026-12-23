---
name: update-refs-atomically
subject: Mutable state shared between fibers.
requirement: >-
  Hold it in a `Ref` (or `SignallingRef` when a stream must react to it),
  created in the owner's resource constructor, over an immutable case class
  whose pure methods compute the next state (`StockState.add`,
  `reserve`). Change it with one `update` or `modify` whose function
  reads the current value; never `get` then `set`, which loses concurrent
  writes. Batch high-frequency updates before they reach the `Ref`
  (`groupWithin`) instead of one compare-and-swap per message. No `var`,
  `AtomicReference` or mutable collection for shared state.
purpose: >-
  Every change is atomic, the state's rules are tested as plain functions, and
  contention stays proportional to batches rather than messages.
---
```diff
- for
-   current <- state.get
-   _       <- state.set(current.add(levels))
- yield ()
+ state.update(_.add(levels))

  // a value computed from the same read
+ state.modify(current => (current.reserve(sku, quantity), current.quantityOf(sku)))
```
