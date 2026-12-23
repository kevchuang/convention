---
name: name-arguments-at-call-sites
subject: Calls to application-owned methods and constructors with several parameters.
requirement: >-
  Past the method's main subject, pass arguments by name
  (`Transfer(from = ..., to = ..., quantity = ...)`)
  whenever two parameters share a type, an argument is a literal (`true`, `1`,
  `None`), or the call would otherwise read as a row of unlabeled values. When
  a group of parameters always travels together, make it a case class.
applicability: >-
  One or two parameters whose roles are obvious from the method's name stay
  positional (`orders.get(shopId, orderId)`). Lambdas whose
  shape a library fixes keep it.
purpose: >-
  A call site says what each argument means, and two `Address`es or two
  `Version`s cannot be swapped silently.
---
```diff
- StaleVersion(order.orderId, command.version, order.version)
+ StaleVersion(
+   orderId = order.orderId,
+   submitted = command.version,
+   stored = order.version
+ )
```
