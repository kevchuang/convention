---
name: space-control-flow-by-phase
subject: The bodies of nontrivial methods, for-comprehensions and test cases.
requirement: >-
  Use a blank line between logical phases: setup, a read and the guard
  consuming it, independent validations, writes, and the result. Keep the
  statements of one operation together. Do not pad a trivial method or split
  an `if`/`else` pair. In a test, separate arrange, act and assert.
applicability: >-
  A `for` comprehension's `<-` column alignment is scalafmt's; a blank line
  between its steps is still allowed and keeps alignment per block.
purpose: >-
  The important steps are visible before a reader has parsed every statement.
---
```scala
private def validate(basket: Basket, limits: BasketLimits, now: Instant): Either[BasketError, Money] =
  val quantity = basket.lines.map(_.quantity).sum

  for
    coupon <- basket.coupon.toRight(BasketError.MissingCoupon)
    _      <- Either.cond(now.isBefore(coupon.expiresAt), (), BasketError.CouponExpired(coupon.code))

    _ <- Either.cond(quantity <= limits.maxItems, (), BasketError.TooManyItems(quantity, limits.maxItems))
  yield basket.total.minus(coupon.discount)
```
