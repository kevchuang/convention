---
name: use-named-combinators
subject: >-
  Code that transforms an `Option`, `Either`, collection or `ZIO`, or converts
  one into another.
requirement: >-
  When a `match`, `fold`, `flatMap` or `if` rebuilds a combinator the library
  already has, call the combinator. `opt match { case Some(a) => Some(f(a));
  case None => None }` is `opt.map(f)`; `opt.map(p).getOrElse(false)` is
  `opt.exists(p)`; `opt.fold(Left(e))(Right(_))` is `opt.toRight(e)`; an
  `Option` matched into `ZIO.fail`/`ZIO.succeed` is
  `ZIO.fromOption(opt).orElseFail(e)`; an `Either` matched into them is
  `ZIO.fromEither`; `.map(_ => ())` on a `ZIO` is `.unit`; `.map(_ => a)` is
  `.as(a)`; `.flatMap(_ => next)` is `*> next`; `if c then effect else
  ZIO.unit` is `effect.when(c)`; `ZIO.collectAll(xs.map(f))` is
  `ZIO.foreach(xs)(f)`; `if c then ZIO.succeed(a) else ZIO.fail(e)` is
  `ZIO.cond(c, a, e)`. A lambda that only forwards its argument,
  `x => f(x)`, is `f`.
applicability: >-
  A match whose branches do different work, rather than wrap, default or
  unwrap, is not a hand-rolled combinator and stays. Keep a lambda where
  eta-expansion would widen inference or lose an overload.
purpose: >-
  A named combinator is recognized at a glance; a hand-rolled one has to be
  read branch by branch to find out it is the same thing.
---
```diff
- order.payment match
-   case Some(payment) => ZIO.succeed(payment)
-   case None          => ZIO.fail(OrderError.NeverPaid(order.orderId))
+ ZIO
+   .fromOption(order.payment)
+   .orElseFail(OrderError.NeverPaid(order.orderId))

- store.append(orderId, event).map(_ => ())
+ store.append(orderId, event).unit

- ZIO.collectAll(emails.map(mailer.send)).unit
+ ZIO.foreachDiscard(emails)(mailer.send)
```
