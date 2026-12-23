---
name: take-streams-as-parameters
subject: fs2 pipelines that consume messages, poll a source or run periodically.
requirement: >-
  Write the processing as a function from a `Stream` (and the state it
  updates) to a `Stream` or an `IO`, and connect it to its real source in the
  resource constructor. Tests then feed it `Stream.emits(...)`. Use fs2 for
  unbounded or periodic work (`Stream.awakeEvery`, `groupWithin` to batch,
  `evalMap` for each effect) and end it with `.compile.drain` where it is
  started. Make it `private[pkg]` rather than public when only its tests need
  it.
purpose: >-
  The pipeline's logic is tested without a broker, a network or a clock, and
  the wiring to the real source is one line.
---
```scala
private[stock] def ingest(messages: Stream[IO, StockMessage], state: Ref[IO, StockState]): Stream[IO, Nothing] =
  messages
    .groupWithin(500, 1.second)
    .evalMap(batch => state.update(_.add(batch.toList.map(_.toLevel))))
    .drain

// production
ingest(StockConsumer.messages(config.consumer), state).compile.drain
// test
KafkaStockService.ingest(Stream.emits(messages), state).compile.drain
```
