---
name: transact-at-the-repository
subject: Doobie queries, table objects and the repositories that run them.
requirement: >-
  Write SQL in table objects (`StockTable`) whose methods return
  `ConnectionIO`, composing several statements in `ConnectionIO` when they
  must commit together. Call `.transact(transactor)` once per repository
  method, in the repository, which returns `IO`. Do not transact inside a
  table object, and do not transact twice for one logical write.
applicability: >-
  A read that is one statement is still one `transact`; nothing is gained by
  sharing a transaction between unrelated reads.
purpose: >-
  The transaction boundary is visible in one place, a multi-statement write is
  atomic, and table objects stay testable with doobie's query checker.
---
```scala
object StockTable:
  def upsertAll(levels: List[StockLevel]): ConnectionIO[Int] = ...

object StockHistoryTable:
  def insertAll(levels: List[StockLevel]): ConnectionIO[Int] = ...

final class StockRepositoryImpl(transactor: Transactor[IO]) extends StockRepository:
  override def save(levels: List[StockLevel]): IO[Unit] =
    (StockTable.upsertAll(levels) *> StockHistoryTable.insertAll(levels)).transact(transactor).void
```
