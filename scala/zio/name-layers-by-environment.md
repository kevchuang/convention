---
name: name-layers-by-environment
subject: '`ZLayer` values exposed on a service or adapter companion.'
requirement: >-
  Name the production layer `live`. Name any other layer for what makes it
  different (`fake`, `noop`, `fromConfig`, `inMemory`), never `layer2` or
  `testLayer`. Give each layer its full type (`URLayer[SttpClient &
  PaymentConfig, PaymentGateway]`) and make it produce the port,
  not the implementation class.
purpose: >-
  `App` reads as a list of `X.live`, and a test that provides `X.fake` says so.
  Typing the layer by the port keeps the implementation class out of the
  environment.
---
```scala
object HttpPaymentGateway:
  val live: URLayer[SttpClient & PaymentConfig, PaymentGateway] =
    ZLayer.fromFunction(HttpPaymentGateway(_, _))
```
