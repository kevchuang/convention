---
name: avoid-nested-if-expressions
subject: Conditional expressions in application code.
requirement: >-
  Do not nest one `if`/`else` expression inside another's branch or condition.
  Use a `match` for several named cases, guards in a `match` for predicates,
  or name the inner decision. A single short two-way `if` expression is fine.
purpose: >-
  A reader should not have to pair distant `if`s and `else`s to find which
  value is selected.
---
```diff
- val label = if order.cancelled then "Cancelled" else if order.shipped then "On its way" else "In preparation"
+ val label = order.lastEventType match
+   case EventType.OrderCancelled => "Cancelled"
+   case EventType.OrderShipped   => "On its way"
+   case _                        => "In preparation"
```
