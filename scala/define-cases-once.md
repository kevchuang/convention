---
name: define-cases-once
subject: Application-owned closed sets of cases and the values derived from them.
requirement: >-
  Define the cases once, as an `enum` (or a sealed trait when cases need
  separate files), and derive everything else from it: construct with the
  case's own `apply`, list with `values`, look up with `valueOf` or a map built
  from `values`, derive type-class instances with `derives` where the derived
  format is the wanted one. Do not write a parallel set of factories, a
  hand-written list of the cases, or string constants that mirror them.
applicability: >-
  A format frozen by storage or a published API (an `event_type` string, a
  snake_case wire id) is a field of the case or one exhaustive `match` in the
  codec, written once; a golden test pins it.
purpose: >-
  Adding or renaming a case is one edit, and the compiler points to every
  place that must decide about it.
---
```diff
- object ShippingMethodIds:
-   val Standard = "standard"
-   val Express  = "express"
-   val all      = List(Standard, Express)
+ enum ShippingMethod(val id: String, val maxDays: Int):
+   case Standard extends ShippingMethod("standard", maxDays = 5)
+   case Express extends ShippingMethod("express", maxDays = 1)
+
+ ShippingMethod.values.find(_.id == id)
```
