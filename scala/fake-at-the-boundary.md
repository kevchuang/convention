---
name: fake-at-the-boundary
subject: >-
  Tests that replace a dependency so the code under test runs without the
  outside world.
requirement: >-
  Fake the outermost seam the code under test does not own, and run
  everything inside it for real. To test a use case, fake its ports
  (`OrderEventStore`, `PaymentGateway`) and run the real service. To test
  an outbound adapter, fake the transport (an sttp `BackendStub`, a
  Testcontainers Postgres) and run the adapter's own codecs, mapping and error
  handling for real. To test a controller, run it through tapir's
  `TapirStubInterpreter`. Script what the far side answers and assert on what
  was sent; do not reimplement the far side's logic in the fake.
applicability: >-
  If an adapter builds its transport itself, give it a constructor or layer
  that takes the transport instead, so a test can supply the fake. Specs that
  call a real remote service stay opt-in.
purpose: >-
  Codecs, mappings and error translation are where integration bugs live, and
  a fake of the project's own adapter skips them. A transport fake stays dumb;
  a rebuilt far side is a second implementation that still bypasses the wire.
---
```scala
// Instead of: a FakePaymentGateway to test HttpPaymentGateway itself
// Write: the real adapter over a stubbed backend
val backend = HttpClientZioBackend.stub
  .whenRequestMatches(_.uri.path.endsWith(List("payments")))
  .thenRespondAdjust(acceptedJson)

HttpPaymentGateway(backend, config).charge(orderId, total)
```
