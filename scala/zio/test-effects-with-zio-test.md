---
name: test-effects-with-zio-test
subject: Tests whose code under test returns a `ZIO`, `ZLayer` or `ZStream`.
requirement: >-
  Write them as a `ZIOSpecDefault` (or `ZIOSpec`) with `test(...)` around a
  `for` comprehension that ends in `assertTrue(...)`. Assert on a failure with
  `.flip` or `.exit` and a pattern (`assertTrue(error ==
  OrderError.EmptyBasket)`, `assert(exit)(fails(isSubtype[...]))`),
  never with `try`/`catch`. Provide layers with `.provide` on the test or
  suite, and generators with `check(gen)`. Do not run an effect yourself with
  `Unsafe.unsafe(... runtime.unsafe.run ...)`, and do not mix ScalaTest or
  MUnit matchers into a ZIO test.
applicability: >-
  Plain functions that return no effect may still be tested in a
  `ZIOSpecDefault` with `assertTrue`, for one style across the build.
purpose: >-
  ZIO Test provides `TestClock`, `TestRandom` and the test services, interrupts
  the test's fibers, and reports the full `Cause` of a failure, so a test reads
  as one effect from setup to assertion.
---
```scala
test("a shipped order cannot be cancelled"):
  for
    service <- ZIO.service[OrderService]
    error   <- service.cancel(shippedOrderId).flip
  yield assertTrue(error == OrderError.AlreadyShipped(shippedOrderId))
```
