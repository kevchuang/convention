---
name: name-domain-decisions
subject: >-
  Nontrivial domain decisions or transformations embedded in services,
  controllers and adapters.
requirement: >-
  Give a decision or transformation a domain name when that name explains the
  enclosing method better than the mechanics do, and put it in the domain
  object that owns the concept (`Order.isRefundable`,
  `Basket.shippingCost`, `OrderStats.bucket`). Leave a short,
  obvious local expression inline; do not extract a pass-through helper.
purpose: >-
  The use case reads as a story in the domain's words, and the rule it
  depends on is found, tested and reused under its name.
---
```diff
- if order.lastEventType == EventType.OrderDelivered && order.deliveredAt.exists(_.plus(30.days).isAfter(now)) then ...
+ if order.isRefundable(now) then ...
```
