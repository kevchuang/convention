---
name: prefer-collection-combinators
subject: >-
  Code that tests whether a collection is empty or derives one collection or
  value from another.
requirement: >-
  Test emptiness with `isEmpty`/`nonEmpty`, not `size == 0`. Derive, filter,
  search or fold with the collection's combinators (`map`, `collect`, `find`,
  `exists`, `foldLeft`, `groupMapReduce`, `partition`) rather than a `var`
  accumulator or a `while` loop. Run an effect per element with `ZIO.foreach`
  or `ZIO.foreachDiscard`, never a loop around `Unsafe.run`. When a value must
  hold at least one element, type it `NonEmptyChunk` and build it with
  `NonEmptyChunk.fromChunk`. Use `Chunk` for collections that cross a ZIO
  boundary.
applicability: >-
  A loop or local mutation is fine when the work is inherently imperative and
  reads worse as a fold, such as a byte-level codec over a buffer or a measured
  hot path; keep the mutation private to one method. A size used as a count is
  not an emptiness test.
purpose: >-
  One vocabulary for collections; `NonEmptyChunk` narrows the type, and a fold
  names its result instead of hiding it in a mutated variable.
---
```diff
- var shipped = 0
- for o <- orders do if o.isShipped then shipped += 1
+ val shipped = orders.count(_.isShipped)
```
