---
name: use-io-in-applications
subject: >-
  Effect types in the signatures of application services, repositories,
  controllers and their helpers.
requirement: >-
  Write application code against the concrete `IO` (`IO[A]`, `ResourceIO[A]`,
  `Stream[IO, A]`, `Transactor[IO]`). Abstract over `F[_]` only in reusable
  infrastructure that several applications or effect types share (a logger,
  an observability bundle, a notification channel), and there ask for the
  weakest type class that compiles (`Functor`, `Monad`, `Sync`, `Async`), as
  context bounds.
applicability: >-
  A container type parameter that is not an effect (`upsertAll[F[_]:
  Foldable]`) is ordinary polymorphism, not tagless final.
purpose: >-
  One effect type keeps signatures short, errors readable and every IO
  combinator available, while the few polymorphic pieces state exactly what
  they need.
---
```scala
// application code
trait StockRepository:
  def list: IO[List[StockLevel]]
  def save(levels: List[StockLevel]): IO[Unit]

// shared infrastructure
final class PrefixedLogger[F[_]](prefix: String, underlying: Logger[F]):
  def info(message: String): F[Unit] = underlying.info(s"[$prefix] $message")
```
