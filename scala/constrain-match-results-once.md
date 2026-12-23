---
name: constrain-match-results-once
subject: '`match` and `if` expressions whose branches need a common result type.'
requirement: >-
  Constrain the result once, at the enclosing method's result type or the
  `val`'s annotation, and let each branch infer against it. Do not annotate
  or widen individual branches (`Right(()): Either[...]`,
  `.asInstanceOf[...]`) to force agreement. Leave a fully inferred local match
  unannotated.
purpose: >-
  Scala 3 infers a union of branch types; one annotation at the top states the
  intent, and a wrong branch becomes a type error instead of a widened union.
---
```diff
- def validate(last: EventType, next: EventType) =
-   (last, next) match
-     case (OrderPlaced, OrderPaid)  => Right(()): Either[IllegalTransition, Unit]
-     case (OrderPaid, OrderShipped) => Right(()): Either[IllegalTransition, Unit]
-     case _                         => Left(IllegalTransition(last, next)): Either[IllegalTransition, Unit]
+ def validate(last: EventType, next: EventType): Either[IllegalTransition, Unit] =
+   (last, next) match
+     case (OrderPlaced, OrderPaid)  => Right(())
+     case (OrderPaid, OrderShipped) => Right(())
+     case _                         => Left(IllegalTransition(last, next))
```
