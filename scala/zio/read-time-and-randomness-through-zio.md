---
name: read-time-and-randomness-through-zio
subject: >-
  Code that reads the current time or produces random values, tokens
  or ids, test generators included.
requirement: >-
  Read the time through ZIO's `Clock` (`Clock.instant`,
  `Clock.currentDateTime`, `Clock.nanoTime`) and random values through ZIO's
  `Random` (`Random.nextUUID`, `Random.nextBytes`), inside the effect that
  needs them, and pass the value into pure domain functions as an argument.
  Do not call `Instant.now()`, `OffsetDateTime.now()`,
  `System.currentTimeMillis()`, `UUID.randomUUID()` or `scala.util.Random`
  directly. In tests, control them with `TestClock.adjust` and
  `TestRandom.feedUUIDs`; in generators, draw from `Gen.uuid` and friends.
applicability: >-
  Secret material (keys, session tokens) comes from a `SecureRandom` the
  adapter owns, wrapped in `ZIO.attempt`. A UUIDv7 generator reads its
  timestamp from `Clock`.
purpose: >-
  Domain decisions stay pure and replayable, and tests control time and
  randomness instead of sleeping or guessing.
---
```diff
- Gen.fromZIO(ZIO.succeed(OrderId(UUID.randomUUID())))
+ Gen.uuid.map(OrderId(_))

- val placedAt = OffsetDateTime.now()
+ placedAt <- Clock.currentDateTime
```
