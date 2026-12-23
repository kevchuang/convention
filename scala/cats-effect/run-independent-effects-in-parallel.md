---
name: run-independent-effects-in-parallel
subject: Several effects whose inputs do not depend on each other's results.
requirement: >-
  Run them together with `parTupled`, `parMapN` or `parFlatMapN` for a fixed
  set, and `parTraverse` (or `parTraverseN(n)` when each one calls a remote
  service or holds a connection) for a collection. Keep a `for` comprehension
  for steps that read an earlier result. Do not run independent remote calls
  one after another.
applicability: >-
  Effects that must run in order for a reason the types don't show (a rate
  limit, a write before a read) stay sequential; name that reason.
purpose: >-
  Latency is the slowest call instead of the sum, and the shape of the code
  says which steps depend on which.
---
```scala
(
  catalog.products,
  stock.levels,
  prices.current
).parFlatMapN: (products, levels, prices) =>
  val listings = Listing.from(products, levels, prices)

  (search.index(listings), cache.replace(listings)).parTupled.void
```
