---
name: log-and-trace-as-effects
subject: Logging, tracing and metrics in effectful code.
requirement: >-
  Log through the effectful logger the context provides (`log.info(...)`, a
  `Logger[IO]`), never `println` or a logger called outside `IO`. Trace a unit
  of work by surrounding its effect with a named span
  (`span("Import stock")(io)`, `tracer.span(name).surround(io)`),
  using a root span for a background job that no request started. Log an
  effect's outcome with one combinator on it (`.log(onSuccess = ...,
  onError = ...)`, `attemptTap`) rather than separate statements around it.
  Never log secrets or full URLs carrying credentials.
purpose: >-
  Log lines and spans share the effect's trace context, run when the effect
  runs, and an outcome is logged once whichever way it ends.
---
```scala
traceRootSpan("Nightly stock cleanup"):
  for
    _ <- stock.purge.log(onSuccess = _ => "Purged old stock", onError = e => s"Purge failed: ${e.getMessage}")
    _ <- report.send.log(onSuccess = _ => "Sent the report", onError = e => s"Report failed: ${e.getMessage}")
  yield ()
```
