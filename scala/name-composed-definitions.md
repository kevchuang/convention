---
name: name-composed-definitions
subject: >-
  Definitions built by composing others: tapir base endpoints, Iron constraint
  aliases, retry `Schedule`s, composed `ZLayer`s, circe codec configurations,
  skunk row codecs.
requirement: >-
  Compose where the definition is declared and give the result a name; call
  sites refer to that name rather than writing the composition inline.
applicability: >-
  A one-off composition used at a single call site, whose meaning is obvious
  there, may stay inline.
purpose: >-
  Each rule a reader or reviewer reasons about has one name and one place, and
  call sites say what they use rather than how it was built.
---
```diff
- endpoint.securityIn(auth.bearer[String]()).errorOut(apiError).in("v1" / "orders") // in each endpoint
+ val orders      = endpoint.securityIn(auth.bearer[String]()).errorOut(apiError).in("v1" / "orders")
+ val cancelOrder = orders.post.in(path[OrderId]("orderId") / "cancel")

- .retry(Schedule.recurs(3) && Schedule.exponential(100.millis) && Schedule.recurWhile[PaymentError](_.isTransient))
+ private val transientFailures =
+   Schedule.recurs(3) && Schedule.exponential(100.millis) && Schedule.recurWhile[PaymentError](_.isTransient)
+ .retry(transientFailures)
```
