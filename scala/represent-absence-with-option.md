---
name: represent-absence-with-option
subject: Values that may be absent in application-owned types, signatures and lookups.
requirement: >-
  Use `Option[A]` for a value that may be absent. Do not use `null`, an empty
  string, `-1` or another sentinel. Return `Option` from a lookup that may
  miss, or fail with a tagged not-found error when absence is an error for the
  caller; never call `.get` on an `Option` or `Map#apply` on a key that may be
  missing.
applicability: >-
  Wire and storage formats keep their representation (a `null` JSON field, a
  nullable column); convert to `Option` where they are decoded, with
  `Option(javaValue)` for Java APIs that return `null`. A Java API that
  requires a `null` argument gets it at the call, and nowhere else.
purpose: >-
  Absence is visible in the type and handled where it matters, while external
  formats keep the shape other systems rely on.
---
```diff
- if System.getenv("SHOP_REGION") == null then Region.default else Region(System.getenv("SHOP_REGION"))
+ Option(System.getenv("SHOP_REGION")).map(Region(_)).getOrElse(Region.default)
```
