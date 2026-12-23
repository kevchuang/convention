---
name: dispatch-adts-exhaustively
subject: Code that selects behaviour by the case of an application-owned enum or sealed type.
requirement: >-
  Dispatch with a `match` that lists every case and has no wildcard, so the
  compiler's exhaustivity check reports a new case
  (`OrderStats.bucket` over `EventType`). For an intentionally partial match,
  handle the selected cases and name the fallback (`case other => ...`)
  rather than hiding it behind `case _`. Do not dispatch with an
  `if`/`else if` chain on `==` or `isInstanceOf`. Treat a non-exhaustive match
  warning as an error.
applicability: >-
  A match on a pair or on an open set the application doesn't own (an HTTP
  status, a library exception) has no exhaustive form; its fallback stays,
  named for what it means (`case _ => Left(IllegalTransition(...))` in a
  transition table is the rule, not a gap).
purpose: >-
  Case analysis shows whether a new case needs a decision, and the compiler
  finds every such place.
---
```diff
  def bucket(lastEvent: EventType): Option[Bucket] =
    lastEvent match
      case EventType.OrderShipped | EventType.OrderDelivered => Some(Bucket.Fulfilled)
      case EventType.OrderCancelled                          => Some(Bucket.Lost)
-     case _                                                 => None
+     case EventType.OrderPlaced | EventType.OrderPaid       => None
```
