---
name: test-effects-with-munit-cats-effect
subject: Tests whose code under test returns an `IO`, `Resource` or `Stream`.
requirement: >-
  Extend `CatsEffectSuite` and return the `IO` from the test body; assert in
  its `map` (`ingested(message).map(state => assertEquals(...))`) or with `assertIO`
  and `interceptIO`. Share an expensive resource (a container, a transactor)
  through `ResourceSuiteLocalFixture` or `ResourceFunFixture`, not
  `allocated` plus `unsafeRunSync` in `beforeAll`/`afterAll`. Name unit specs
  `*Test` and container-backed ones `*IT`. Fake a port with a plain
  implementation of its trait; do not use a mocking library.
applicability: >-
  A pure function is tested with a plain `test` and `assert`, no `IO`. A
  framework hook with no effectful alternative may run an effect once,
  documented where it does.
purpose: >-
  munit-cats-effect runs, times out and reports each effect itself, a resource
  is released even when a test fails, and a test reads as one effect from
  setup to assertion.
---
```scala
class StockIngestionTest extends CatsEffectSuite:
  private def ingested(messages: StockMessage*): IO[StockState] =
    for
      ref   <- Ref.of[IO, StockState](StockState.empty)
      _     <- KafkaStockService.ingest(Stream.emits(messages), ref).compile.drain
      state <- ref.get
    yield state

  test("keeps the latest quantity of a product"):
    ingested(message("mug", quantity = 3), message("mug", quantity = 7))
      .map(state => assertEquals(state.quantityOf("mug"), Some(7)))
```
