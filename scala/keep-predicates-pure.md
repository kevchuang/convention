---
name: keep-predicates-pure
subject: >-
  Lambdas passed to predicate and search methods such as `filter`, `exists`,
  `forall`, `find`, `takeWhile`, `ZIO.filter` and `Schedule.recurWhile`.
requirement: >-
  A predicate only computes its answer from its arguments and values it closes
  over. It does not update a `Ref`, log, emit a metric or otherwise change
  state. Compute sets, counts or folds first, then test them; record a
  side effect in its own step (`tap`).
purpose: >-
  A predicate's result must not depend on evaluation order or
  short-circuiting, and a reader can skip it without missing a state change.
---
```diff
- ZIO.filter(orders)(o => seenRef.update(_ + o.orderId).as(o.isPending))
+ ZIO.foreachDiscard(orders)(o => seenRef.update(_ + o.orderId)).as(orders.filter(_.isPending))
```
