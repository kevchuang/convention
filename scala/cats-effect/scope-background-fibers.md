---
name: scope-background-fibers
subject: Work that runs concurrently with the caller, such as loops, subscriptions and fire-and-forget jobs.
requirement: >-
  Start it with `.background` inside the `ResourceIO` that owns it, or through a
  `Supervisor` acquired as a resource, so it is cancelled when its owner is
  released. Never call a bare `.start` and drop the fiber. Make a loop that
  must survive failures log and restart explicitly (`handleErrorWith(log *>
  IO.sleep(delay)).foreverM`), and repeat with `foreverM` or an fs2 stream
  rather than recursion.
applicability: >-
  A `.start` whose fiber is joined or cancelled in the same scope (a race, a
  timeout) is structured and fine.
purpose: >-
  No fiber outlives the component that started it, shutdown waits for nothing
  it cannot cancel, and a failing loop says so instead of dying silently.
---
```diff
  // a refresh triggered by an HTTP call, answered 202 at once
- catalog.refresh.start.void
+ supervisor.supervise(catalog.refresh).void

  // a long-lived subscription owned by its service
  ingest(messages, state).compile.drain
    .handleErrorWith(error => log.error("Ingestion stopped, restarting", error) *> IO.sleep(restartDelay))
    .foreverM
    .background
    .void
```
