---
name: name-test-doubles-by-kind
subject: Test implementations of ports and services, and the bindings that hold them.
requirement: >-
  Name a test double after what it does: `Fake<Port>` answers with scripted or
  in-memory results (and may record calls), `Recording<Thing>` runs real or
  no-op behaviour and captures what passed through for assertions,
  `Noop<Thing>` does nothing. Do not call one a `Mock` or a `Stub`, and do not
  abbreviate the binding (`store`, not `s`).
applicability: >-
  Library-provided doubles keep their library's name (`TestClock`,
  `BackendStub`). When a test needs two doubles of one kind, keep the kind as
  the suffix (`acceptingGateway`, `decliningGateway`).
purpose: >-
  A reader knows from the name whether an assertion reads recorded calls or
  scripted answers, without opening the double.
---
```scala
private final class FakeOrderEventStore(appendedRef: Ref[Chunk[Event]], result: IO[StoreError, Unit])
    extends OrderEventStore

private final class RecordingMailer(sentRef: Ref[Chunk[Email]], underlying: Mailer) extends Mailer
```
