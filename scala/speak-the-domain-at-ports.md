---
name: speak-the-domain-at-ports
subject: Port traits and the adapters that implement or call them.
requirement: >-
  Type every port method in the domain's language (`OrderId`,
  `Money`, `PaymentReceipt`, the module's error enum), never
  the technology's (`skunk.Command`, an sttp `Response`, a DTO, `Json`, a JWT
  string). Map between domain and wire or row types in the adapter, in one
  place (`ModelAdapter`, `model/adapter.scala`), and keep wire models out of
  the domain.
purpose: >-
  An adapter can be replaced without touching its callers, and the domain
  never learns a format it does not own.
---
```diff
- def charge(dto: PaymentRequestDto): IO[Throwable, PaymentResponseDto]
+ def charge(orderId: OrderId, total: Money): IO[PaymentError, PaymentReceipt]
```
