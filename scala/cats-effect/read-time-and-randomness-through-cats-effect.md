---
name: read-time-and-randomness-through-cats-effect
subject: Code that reads the current time, waits, or produces random values and ids.
requirement: >-
  Read the time through `Clock[IO]` (`realTimeInstant`, `monotonic`), wait with
  `IO.sleep` or `Temporal[IO].sleep`, and draw randomness from `UUIDGen[IO]`,
  `Random[IO]` or `SecureRandom[IO]`, inside the effect that needs them; pass
  the value into pure functions as an argument (`isExpired(now)`).
  Do not call `Instant.now()`, `System.currentTimeMillis()`,
  `UUID.randomUUID()`, `scala.util.Random` or `Thread.sleep`. Test
  time-dependent effects with `TestControl` rather than real sleeps.
applicability: >-
  Test fixtures that build a fixed instant (`Instant.parse(...)`) are values,
  not reads of the clock.
purpose: >-
  Pure functions stay deterministic, and a test controls time instead of
  waiting for it.
---
```scala
for
  now <- Clock[IO].realTimeInstant
  id  <- UUIDGen[IO].randomUUID
  reservation = Reservation(ReservationId(id), sku, expiresAt = now.plusSeconds(900))
  _ <- reservations.add(reservation)
yield reservation
```
