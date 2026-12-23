---
name: prefer-direct-types
subject: Type annotations and aliases for application values and effects.
requirement: >-
  Use the named type directly (`OrderId`, not `UUID :| Pure`), and ZIO's
  aliases for the shape an effect has (`UIO[A]`, `IO[E, A]`, `URIO[R, A]`,
  `URLayer[R, A]`, `ULayer[A]`) rather than spelling out `ZIO[Any, Nothing, A]`.
  Annotate the result type of every public and protected member; let local
  `val`s infer. Only compute a type with a match type, type projection or
  `Tuple.Map` when a direct type or inference cannot express the relationship.
applicability: >-
  A union of error cases (`IllegalTransition | StaleVersion`) is a direct
  type. Library-fixed shapes (`PartialServerEndpoint[...]`) may be named once
  with a `type` alias where they are declared.
purpose: >-
  Readers see which concept a member takes and returns, not how to derive it,
  and a public signature does not change because an implementation did.
---
```diff
- def get(s: ShopId, id: UUID :| Pure): ZIO[Any, StoreError, Order]
+ def get(shopId: ShopId, orderId: OrderId): IO[StoreError, Order]
```
