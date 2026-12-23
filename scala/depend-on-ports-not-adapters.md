---
name: depend-on-ports-not-adapters
subject: >-
  Code in a domain or use-case module (`order`, `pricing`, `catalog`, ...) that
  needs something from outside the process.
requirement: >-
  Reach it through a port: a `trait` owned by the inside module, in its `ports`
  package, typed in the domain's language. Implement the port in an adapter
  under `adapters/<system>`, grouped by external system, and add the
  `sbt` edge from the adapter to the domain module, never the reverse. Shared
  adapter plumbing goes to a support module of its own; one adapter never
  depends on another.
applicability: >-
  A domain type that must carry an opaque external value (a passthrough JSON
  document) may depend on that value's library; record it as an exception in
  the project, not as a precedent for other modules.
purpose: >-
  The build refuses an inward import of an adapter at compile time, so the
  domain stays testable with in-memory fakes and an external system can be
  swapped without touching it.
---
```scala
// order/ports/OrderEventStore.scala, owned by the domain
trait OrderEventStore:
  def append(orderId: OrderId, event: Event): IO[StoreError, Unit]

// adapters/postgres/PostgresOrderEventStore.scala, owned by the adapter
final class PostgresOrderEventStore(db: Database) extends OrderEventStore:
  def append(orderId: OrderId, event: Event): IO[StoreError, Unit] = ...
```
