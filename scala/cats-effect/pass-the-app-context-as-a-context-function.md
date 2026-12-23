---
name: pass-the-app-context-as-a-context-function
subject: >-
  Access to application-wide dependencies (transactor, logger, tracer,
  observability, HTTP client, deployable-specific context).
requirement: >-
  Bundle them in one `AppContext[C]`, built once as a `ResourceIO` at startup,
  and pass it implicitly with a context function type, `type Run[C, R] =
  AppContext[C] ?=> R`. A method that needs the context returns
  `Run[WorkerContext, IO[A]]` or `Run[WorkerContext, ResourceIO[A]]` and reads
  it through named accessors (`transactor`, `log`, `tracer`). Declare `given
  AppContext[...] = ctx` once, in the application's `run`. Pass a dependency
  that only one service uses as a constructor argument instead.
applicability: >-
  Pure domain functions and repositories take no context; they receive the
  values they need as arguments.
purpose: >-
  The dependency graph is built in one place, a method's signature says which
  deployable's context it needs, and call sites do not thread the same five
  values through every call.
---
```scala
type Run[C, R] = AppContext[C] ?=> R
inline def transactor(using ev: AppContext[?]): Transactor[IO] = ev.transactor

object KafkaStockService:
  def of(config: KafkaConfig): Run[WorkerContext, ResourceIO[StockService]] =
    for
      repository <- StockRepository.of(transactor)
      state      <- Ref.of[IO, StockState](StockState.empty).toResource
    yield KafkaStockService(state, repository, config)
```
