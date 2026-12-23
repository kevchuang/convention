---
name: raise-sealed-throwable-errors
subject: Failures application code raises in `IO`, and the code that recovers from them.
requirement: >-
  `IO`'s error channel is `Throwable`, so give each module a sealed error
  hierarchy that extends it (`sealed trait AppError extends Throwable with
  NoStackTrace` for expected failures), with one case per reason carrying the
  data a caller needs (`StockTooOld(warehouse, age)`), and
  write its wording once, in a `Show` instance that `getMessage` delegates to.
  Raise with `IO.raiseError`, `IO.raiseWhen` or `IO.raiseUnless`. Recover by
  case with `recoverWith` or `handleErrorWith` and let other errors through;
  never `handleError(_ => default)` or `attempt` followed by ignoring `Left`,
  which swallow bugs along with expected failures. Classify cases with marker
  traits when callers act on a class of errors (`RecoverableError`).
applicability: >-
  A deliberate catch-all at a supervision boundary, such as a restart loop or
  the HTTP error handler, is fine when it logs the error before carrying on.
purpose: >-
  Callers and tests match failures by case, the wording stays in one place,
  and an unexpected failure is never mistaken for a handled one.
---
```scala
sealed trait AppError extends Throwable with NoStackTrace:
  override def getMessage: String = this.show

object AppError:
  sealed trait RecoverableError extends AppError
  final case class StockTooOld(warehouse: WarehouseId, age: FiniteDuration) extends RecoverableError
  final case class UnknownProduct(sku: Sku)                                 extends AppError

  given Show[AppError] = Show.show:
    case StockTooOld(warehouse, age) => s"Stock of warehouse $warehouse is $age old"
    case UnknownProduct(sku)         => s"No product has the SKU $sku"

IO.raiseUnless(age <= config.maxStockAge)(AppError.StockTooOld(warehouse, age))

stock.reserve(sku, quantity).recoverWith:
  case e: AppError.RecoverableError => log.warn(s"Not reserved: ${e.getMessage}").as(Reservation.Deferred)
```
