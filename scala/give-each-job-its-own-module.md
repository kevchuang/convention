---
name: give-each-job-its-own-module
subject: Logic in any module or file that does a job other than its own.
requirement: >-
  Keep each module, object and file to its own job. When one holds logic for a
  different job (reading and defaulting config, building a resource, encoding
  or decoding a format, a domain rule other code could reuse), move it to a
  module or object named for that job, or to the one that already owns it,
  expose it as a function, a service or a `ZLayer`, and import it. A file that
  wires others together (`App`, `Services`, `Controllers`) keeps only the
  wiring; a controller only binds an endpoint to a service.
applicability: >-
  A short expression used once that reads more clearly inline stays where it is
  (see `name-domain-decisions`); don't extract a pass-through helper.
purpose: >-
  Each piece of logic has one home a reader finds by its name, tests on its own
  and can reuse or swap, and each file reads as what it is.
---
```diff
  // adapters/http/controller/OrderController.scala
- private def isVisibleTo(order: Order, caller: Caller): Boolean =
-   caller match
-     case Caller.Customer(id) => order.customerId == id
-     case Caller.Staff        => true

  // the visibility rule belongs to the domain that defines who may see an order
+ OrderVisibility.isVisibleTo(order, caller)
```
