---
name: model-exclusive-phases-as-variants
subject: Domain fields that together describe one workflow's state.
requirement: >-
  Represent mutually exclusive phases as an `enum` with the phase-specific
  data on its case, rather than several `Option` fields and a status flag that
  must agree. Keep independent facts independent; a genuinely binary flag is
  fine.
applicability: >-
  A record whose shape a persisted or external format fixes, such as a
  jsonb document, a projection row or an API response, keeps that shape;
  model the phases where it is decoded into domain state.
purpose: >-
  An impossible state (a delivered order with no parcel) cannot
  be built, so readers do not need defensive checks.
---
```diff
- final case class Progress(status: EventType, payment: Option[Payment], parcel: Option[Parcel], deliveredAt: Option[Instant])
+ enum Progress:
+   case Placed
+   case Paid(payment: Payment)
+   case Shipped(payment: Payment, parcel: Parcel)
+   case Delivered(payment: Payment, parcel: Parcel, deliveredAt: Instant)
```
