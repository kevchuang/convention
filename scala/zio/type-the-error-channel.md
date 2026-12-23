---
name: type-the-error-channel
subject: >-
  Signatures of ports, services and adapters, and code that turns a failure
  into an error or a defect.
requirement: >-
  Fail with the module's own error type in the `E` channel
  (`IO[StoreError, A]`), not `Throwable`, `Exception` or `String`. Map an
  adapter's library failures into the port's error type at the adapter edge
  (`ZIO.attempt(...).refineOrDie { case e: SQLException => ... }`). Treat a bug
  or a broken invariant as a defect (`orDie`, `ZIO.die`), not a typed error,
  and never `throw`: lift a fallible Java call with `ZIO.attempt` or
  `Try(...).toEither` and map its failure to a case right there. Use `Task` only at an edge that really
  can fail with anything, before it is refined.
applicability: >-
  A codec or library callback that fixes `Throwable` as its failure type
  (`Codec.mapEither`, a Java SAM) adapts with `Either` and keeps the throw
  out.
purpose: >-
  The type tells a caller exactly what it must handle, and an unexpected
  failure surfaces as a defect with its stack trace instead of being caught as
  business logic.
---
```diff
- def load(orderId: OrderId): Task[Chunk[Event]]
+ def load(orderId: OrderId): IO[StoreError, Chunk[Event]]

  // a throwing Java API, lifted and mapped where it is called
  Try(LocalDate.parse(raw))
    .toEither
    .left
    .map(error => OrderError.InvalidDeliveryDate(raw, error.getMessage))
```
