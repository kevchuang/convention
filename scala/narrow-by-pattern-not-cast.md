---
name: narrow-by-pattern-not-cast
subject: Single-case checks and narrowing on application-owned enums and sealed types.
requirement: >-
  Narrow with a pattern (`case e: Event.OrderShipped =>`, `collect { case ... }`)
  or a method the type provides, never with `isInstanceOf`/`asInstanceOf`.
  Compare enum cases with `==` only for parameterless cases; test a case with
  data by pattern.
applicability: >-
  Type tests on values the application doesn't own (a `Throwable`, a Java API
  result) use a pattern too; a cast is acceptable only to satisfy a Java API
  whose generic type is erased, with a comment saying so.
purpose: >-
  The narrowed value is typed without a cast that the compiler cannot check,
  and the reader sees which case is meant.
---
```diff
- if event.isInstanceOf[Event.OrderShipped] then notifyCustomer(event.asInstanceOf[Event.OrderShipped].parcel)
- else ZIO.unit
+ event match
+   case Event.OrderShipped(parcel) => notifyCustomer(parcel)
+   case other                      => ZIO.unit
```
