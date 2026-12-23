---
name: qualify-enum-cases
subject: >-
  Call sites that construct or name a case of an application-owned `enum` or
  sealed hierarchy, or a member of an application-owned `object`.
requirement: >-
  Name the case through its owner: `OrderError.InvalidAddress(e)`,
  `StoreError.StaleVersion(...)`, `OrderTransition.validate(...)`. Do not
  import single cases by name (`import OrderError.InvalidAddress`) to call
  them bare, and do not alias them.
applicability: >-
  A file whose job is one ADT, such as its FSM, its codec or its own companion,
  may import that ADT's cases with a wildcard (`import EventType.*`) so a match
  table reads as a table. Library types keep the library's own idiom
  (`import zio.*`, `ZIO.succeed`).
purpose: >-
  The call site says which error, event or state machine owns the case.
  `InvalidAddress(e)` could be an `OrderError`, a `CustomerError` or an API error;
  `OrderError.InvalidAddress(e)` cannot.
---
```diff
- import com.example.shop.order.domain.OrderError.InvalidAddress
- import com.example.shop.order.domain.StoreError.DuplicateEvent
- case e: AddressError => InvalidAddress(e)
- .catchSome { case DuplicateEvent(_) => retry }
+ import com.example.shop.order.domain.OrderError
+ import com.example.shop.order.domain.StoreError
+ case e: AddressError => OrderError.InvalidAddress(e)
+ .catchSome { case StoreError.DuplicateEvent(_) => retry }
```
