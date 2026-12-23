---
name: separate-top-level-definitions
subject: Layout of Scala files and of `object`/`class`/`trait` bodies.
requirement: >-
  Put a blank line between independent definitions, including adjacent
  private helpers and abstract methods of a port. Keep a type alias and its
  companion `object` together (`type OrderId = OrderId.T` / `object
  OrderId`). Treat a compact group of related one-line `given`s or constants
  as one unit, not a paragraph each.
purpose: >-
  A reader scanning the file can see where one definition ends and the next
  begins.
---
