---
name: explain-surprises-not-statements
subject: Comments in application code, Scaladoc included.
requirement: >-
  Keep comments rare. Keep a comment only when it points out something the
  code can't show: a library or platform quirk (a driver that returns `null`
  for an empty array), an ordering or timing constraint (the logger must be
  installed before the server starts), a security or concurrency invariant
  that isn't visible where it matters, a workaround and its reason. Remove
  comments that narrate or restate the code, summarize a method its name
  already describes, label sections, or record decision history; prefer a
  precise name or a clearer type. Trim a kept comment to the surprising fact.
applicability: >-
  Scaladoc on a port or public service method stays when it states a contract
  the signature cannot (what a missing order becomes, what is atomic, what a
  retry does). Tool directives (`// scalafix:off`, `@nowarn`), license
  headers and bare references to a spec, ADR or ticket stay, trimmed to the
  reference.
purpose: >-
  Rare comments stand out as real warnings carrying knowledge a careful
  reader couldn't recover from the code. Narration goes stale and buries the
  few comments that matter.
---
```diff
- /** Append an event to an order. */
  def append(orderId: OrderId, event: Event): IO[StoreError, Unit]

  /**
   * The total is recomputed from our own price list, never read from the request. A client could otherwise pay
   * whatever amount it sends.
   */
  private def totalOf(lines: NonEmptyChunk[OrderLine], prices: PriceList): Money
```
