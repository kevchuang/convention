---
name: name-option-bindings-maybe
subject: >-
  Local `val`s and for-comprehension bindings of type `Option[A]` in
  application code.
requirement: >-
  Prefix a local binding that holds an `Option` with `maybe` and its domain
  name, such as `maybeCoupon`. Once it is matched or unwrapped, name the present
  value `coupon`.
applicability: >-
  Case class fields, method parameters and wire fields keep their domain name
  (`giftNote: Option[GiftNote]`): their declared type is on the line a
  reader sees. Do not rename externally defined fields.
purpose: >-
  In a body, a reader can tell which value still needs its absence handled
  without hovering over it.
---
```scala
val maybeCoupon = coupons.find(_.code == code)
maybeCoupon match
  case Some(coupon) => coupon.discount
  case None         => Percentage.zero
```
