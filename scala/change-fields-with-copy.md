---
name: change-fields-with-copy
subject: Code that produces a case class value differing from another in some fields.
requirement: >-
  Use `.copy(field = newValue)` naming only the fields that change. Do not
  rebuild the value through its constructor, restating every field that stays
  the same.
applicability: >-
  A smart constructor that enforces an invariant across fields is called
  instead of `copy` when a change could break it; make the case class's
  `copy` private in that case.
purpose: >-
  The reader sees only what changes, and a field added later is carried over
  instead of being forgotten in a hand-written rebuild.
---
```diff
- Order(order.orderId, order.shopId, order.customerId, order.lines, newAddress, order.lastEventType)
+ order.copy(shippingAddress = newAddress)
```
