---
name: build-services-as-resources
subject: Services, repositories and clients, and how they are constructed.
requirement: >-
  Give each one a `trait` for its contract, a `final class FooImpl` (or a
  class named for its technology, `KafkaStockService`) that implements it, and
  a companion constructor `def of(...): ResourceIO[Foo]` that returns the
  trait. Acquire anything that must be released with `Resource.make` or a
  library's `resource` constructor inside `of`; lift an effect that needs no
  release with `.toResource`; wrap a value that needs nothing with
  `.pure[ResourceIO]`. Never open and close a resource by hand
  (`try`/`finally`, `allocated` and a stored finalizer).
applicability: >-
  A test fixture that a framework forces into callbacks uses munit's resource
  fixtures (see `test-effects-with-munit-cats-effect`), not `allocated`.
purpose: >-
  Every component composes the same way in one `for` over `ResourceIO`, its
  finalizers run in reverse order on shutdown, error or cancellation, and the
  caller only sees the trait.
---
```scala
trait StockRepository:
  def list: IO[List[StockLevel]]

final class StockRepositoryImpl(transactor: Transactor[IO]) extends StockRepository:
  override def list: IO[List[StockLevel]] = StockTable.selectAll.transact(transactor)

object StockRepository:
  def of(transactor: Transactor[IO]): ResourceIO[StockRepository] =
    StockRepositoryImpl(transactor).pure[ResourceIO]
```
