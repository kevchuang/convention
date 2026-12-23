---
name: give-each-step-one-job
subject: >-
  Lambdas passed to collection, `Option` and `ZIO` combinators such as
  `flatMap`, `map`, `fold` and `foldLeft`.
requirement: >-
  A step either decides which items to keep, transforms each item, or collects
  the result, not more than one of these. Don't return `List(x)` or `Nil` (or
  `Some`/`None`) from a `flatMap` to filter and transform at once; write
  `filter` then `map`. When the filter is a type test, use `collect` with a
  pattern so the type narrows. Use `collect` or `flatMap(decode)` with a
  partial result only when the test and the transformation are one
  computation, such as a decode.
applicability: >-
  A `flatMap` whose lambda returns a real collection per item (an order's
  lines, a page's rows) is a `flatMap`. A fold whose branches compute
  different values, such as a default, is a fold.
purpose: >-
  Each step is one word the reader already knows, there is one source of the
  empty result, and a type-test filter narrows the type for the steps after it.
---
```diff
- events.flatMap(e => if e.isInstanceOf[Event.OrderShipped] then List(e.asInstanceOf[Event.OrderShipped].parcel) else Nil)
+ events.collect { case e: Event.OrderShipped => e.parcel }

- orders.flatMap(o => if o.customerId == customerId then List(toApi(o)) else Nil)
+ orders.filter(_.customerId == customerId).map(toApi)
```
