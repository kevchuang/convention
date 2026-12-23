---
name: declare-each-list-once
subject: >-
  Collections of definitions: tapir endpoint lists, controller route lists,
  layer sets, enum value tables, golden-file inventories, metric registrations.
requirement: >-
  Declare each area's collection once, where its contract lives, and build
  larger collections by concatenating the smaller ones. Don't keep a second
  list that must agree with the first, and don't write one flat list across
  areas. Derive a list of an enum's cases from `values`, never by hand.
purpose: >-
  Adding or removing an item is one edit, nothing drifts out of step, and the
  collection shows how the application is organized.
---
```diff
- // Controllers.scala
- val all = List(placeOrder, cancelOrder, getOrder, ..., listProducts, ..., health)
+ // OrderController.scala, ProductController.scala, SystemController.scala each own `endpoints`
+ val endpoints = orderController.endpoints ++ productController.endpoints ++ systemController.endpoints

- val knownTypes = List(EventType.OrderPlaced, EventType.OrderPaid, ...)
+ val knownTypes = EventType.values.toList
```
