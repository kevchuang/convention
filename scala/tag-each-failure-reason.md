---
name: tag-each-failure-reason
subject: Typed errors that application-owned code fails with.
requirement: >-
  Give each distinct reason for failure its own case in the module's error
  `enum`, carrying the data a caller needs to act on it, such as
  `StaleVersion(orderId, submitted, stored)`. Do not
  distinguish reasons with a message string on one shared case
  (`InvalidOrder(message: String)`). Write the wording a person reads where
  the error is shown: the HTTP adapter's `ApiError` mapping, a log line.
applicability: >-
  A union type (`IllegalTransition | StaleVersion`) may name the subset a
  function can fail with. Wrapping an external library's error is fine when
  callers handle it as one reason. A free-form reason that comes from outside,
  such as a bank's refusal of a payment, stays a field of its case.
purpose: >-
  Callers and tests match failures by case, exhaustively, instead of parsing
  text, and the signature says which failures are possible.
---
```diff
- case InvalidOrder(message: String) extends OrderError(message)
- OrderError.InvalidOrder("order was never paid")
+ case NeverPaid(orderId: OrderId) extends OrderError("Order was never paid")
+ OrderError.NeverPaid(orderId)
```
