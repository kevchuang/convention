---
name: sequence-effects-with-for
subject: Scala code that runs one `ZIO` (or `Either`, `Option`) after another.
requirement: >-
  When two or more effects run in order and a later one reads an earlier
  one's result, write the sequence as a `for` comprehension, binding each
  result by name with `<-`. Pure intermediate values use `=` and never run an
  effect. What wraps the whole sequence, such as `mapError`, `tapErrorCause`,
  `retry`, `timeout`, `orDie`, `@@` aspects or a span, goes outside the
  parenthesized comprehension, not inside a step. Bind each effect to a name
  before the expression that uses it rather than running it inside an argument
  list or a branch. The same holds for `Either` and `Option`.
applicability: >-
  Steps that only transform one effect's value or error (`map` then
  `mapError`) need no comprehension. Neither does one `flatMap` into one more
  call with nothing after it, or `a *> b` when `b` does not read `a`.
  `chain-steps-from-the-value` decides how the remaining calls are written.
purpose: >-
  Named bindings read top to bottom in the order the steps run. A `flatMap`
  chain hides each intermediate value in a lambda parameter and mixes the
  sequence with the plumbing that wraps it.
---
```scala
// Avoid
orders.get(orderId).flatMap: order =>
  prices.quote(order.lines).flatMap: total =>
    payments.charge(orderId, total).mapError(OrderError.fromPayment).flatMap: receipt =>
      store.append(orderId, Event.OrderPaid(receipt)).as(receipt)

// Prefer
(for
  order <- orders.get(orderId)
  total <- prices.quote(order.lines)
  rounded = total.roundedTo(order.currency)
  receipt <- payments.charge(orderId, rounded)
  _       <- store.append(orderId, Event.OrderPaid(receipt))
yield receipt)
  .mapError(OrderError.from)
  .tapErrorCause(logError)
  @@ ZIOAspect.annotated("orderId", orderId.toString)
```
