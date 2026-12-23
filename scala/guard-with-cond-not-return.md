---
name: guard-with-cond-not-return
subject: Methods that stop early on a precondition, stale input or other stop case.
requirement: >-
  Never use `return`. Write a guard as its own step at the top of the
  sequence: `ZIO.cond`, `ZIO.fail(e).when(c)`, `ZIO.unless`, `Either.cond`, or
  `Option.toRight` in a `for`. When both outcomes are ordinary alternatives,
  write an `if`/`else` or `match` expression with both branches, rather than
  making the first alternative look like a guard.
purpose: >-
  The shape of the code distinguishes an exceptional exit from a normal
  choice, and `return` inside a lambda, which throws a control exception
  through ZIO, is never written.
---
```scala
def discount(basket: Basket, now: Instant): Either[CouponError, Percentage] =
  for
    coupon <- basket.coupon.toRight(CouponError.Missing)
    _      <- Either.cond(now.isBefore(coupon.expiresAt), (), CouponError.Expired(coupon.code))
  yield coupon.discount
```
