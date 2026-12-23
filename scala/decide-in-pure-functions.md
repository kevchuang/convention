---
name: decide-in-pure-functions
subject: >-
  Domain rules: lifecycle transitions, validations, projections, stats
  buckets, and any decision a use case takes on loaded state.
requirement: >-
  Write the decision as a pure function in the domain module, `(state,
  command) => Either[DomainError, Event]` or `state => Value`, with no `ZIO`,
  no port and no I/O. The use case loads through a port, calls the decision,
  then acts through a port: load, decide, act. Pass time and ids in as
  arguments.
applicability: >-
  A rule that must be re-checked atomically by an adapter, like
  `OrderTransition.validate` inside the event store's append, is still the
  same pure function, called from both places.
purpose: >-
  The rules are tested exhaustively without fakes, the same function guards
  the service and the store, and the use case reads as its steps.
---
```scala
// order/domain, pure
def validate(current: Order, upcoming: Event): Either[IllegalTransition, Unit]

// order/service, orchestration
for
  order <- orders.get(orderId)                                   // load
  _     <- ZIO.fromEither(OrderTransition.validate(order, event)) // decide
  _     <- store.append(orderId, event)                          // act
yield ()
```
