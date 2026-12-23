---
name: refine-primitives-with-iron
subject: >-
  Domain values that would otherwise be a bare `String`, `UUID`, `Long`,
  `BigInt` or `Array[Byte]`: ids, codes, amounts, sizes, versions.
requirement: >-
  Give each one its own Iron refined type in the module that owns it (`type
  OrderId = OrderId.T; object OrderId extends RefinedSubtype[UUID, Pure]`),
  with the constraint that makes an invalid value unrepresentable (`Not[Empty]`,
  `Positive`, `LessEqual[100]`). Validate once, at the inbound edge, with
  `either`/`option` or the codec's refinement; use `assume` only on a value
  already validated or produced by trusted code (a database row, a constant).
  Name a reused constraint (`type Percent = GreaterEqual[0] & LessEqual[100]`).
applicability: >-
  Wire and row models in adapters may hold the raw type when the codec
  refines it into the domain type. A value with no domain meaning (a loop
  index, a `limit` bound in SQL) stays primitive.
purpose: >-
  Two ids or two amounts cannot be swapped, an invalid value never reaches the
  domain, and a function's signature states the invariant it relies on.
---
```diff
- def cancel(shopId: String, customerId: String, orderId: UUID): IO[OrderError, Unit]
+ def cancel(shopId: ShopId, customerId: CustomerId, orderId: OrderId): IO[OrderError, Unit]

- CouponCode.assume(request.coupon)      // in a controller, on client input
+ CouponCode.either(request.coupon)      // at the edge; `assume` only for trusted values
```
