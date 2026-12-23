---
name: suspend-side-effects-by-kind
subject: Calls into impure or Java code (I/O, mutable APIs, callbacks, the environment).
requirement: >-
  Never call impure code where a value is defined; suspend it in the
  constructor that matches what it does: `IO.delay` (or `IO(...)`) for a
  quick synchronous side effect, `IO.blocking` for a call that blocks a thread
  (file I/O, a DNS lookup, JDBC outside doobie), `IO.interruptible` for a
  blocking call that honours thread interruption and may be cancelled,
  `IO.async_`/`IO.fromCompletableFuture` for a callback or future API. Use
  `IO.pure` only for a value already computed.
purpose: >-
  The compute pool never stalls on a blocking call, side effects run each
  time the effect runs and not once at load, and cancellation reaches the
  calls that support it.
---
```diff
- val hostname = InetAddress.getLocalHost.getHostName
+ val hostname: IO[String] = IO.blocking(InetAddress.getLocalHost.getHostName)

- _ <- IO.delay(Files.writeString(path, report))
+ _ <- IO.blocking(Files.writeString(path, report))

- IO.pure(Instant.now())
+ Clock[IO].realTimeInstant
```
