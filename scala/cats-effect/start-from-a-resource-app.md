---
name: start-from-a-resource-app
subject: Application entry points and anything that runs an effect.
requirement: >-
  Make each deployable an `IOApp` or `ResourceApp` (`ResourceApp.Forever` for
  a server) whose `run` is one `for` over `ResourceIO`: load config, build the
  context, run migrations, build services, start servers and background
  loops. Lift each `IO` step with `.toResource`. Never call `unsafeRunSync`,
  `unsafeRunAndForget` or `unsafeToFuture` outside that entry point.
applicability: >-
  A callback that a Java library invokes synchronously and that must return a
  value may use a `Dispatcher`, acquired as a resource. Test framework hooks
  use munit's fixtures instead (see `test-effects-with-munit-cats-effect`).
purpose: >-
  The runtime owns every fiber and every finalizer, so shutdown is orderly and
  no effect runs before its dependencies exist.
---
```scala
object Main extends ResourceApp.Forever:
  def run(args: List[String]): ResourceIO[Unit] =
    for
      config  <- AppConfig.load.resource[IO]
      context <- WorkerContext.of(config)
      given AppContext[WorkerContext] = context
      _     <- migrate(config.database).toResource
      stock <- KafkaStockService.of(config.kafka)
      _     <- ApiServer.start(config.api, StockController(stock))
      _     <- stock.cleanUpEvery(config.cleanUpInterval).background
    yield ()
```
