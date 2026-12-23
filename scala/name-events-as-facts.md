---
name: name-events-as-facts
subject: >-
  Names of domain events, of the commands that request them, and of the
  messages exchanged between services.
requirement: >-
  Name an event as a past-tense fact (`OrderPlaced`, `OrderCancelled`) and a
  command as an imperative (`PlaceOrder`, `CancelOrder`). A type that is
  appended to the event stream and read back as history is an event. Do not
  name an event like a command or a command like an event.
applicability: >-
  Names frozen by a persisted or external format, such as the `event_type`
  column values or a client's wire contract, keep their spelling; rename the
  Scala type and map at the edge.
purpose: >-
  A stream reads as what happened, and a reader can tell a request that may be
  refused from a fact that was already recorded.
---
```diff
  // what the store appends and replays is history
- Event.ShipOrder(parcel)
+ Event.OrderShipped(parcel)
  // what a caller asks for may still be refused
  Command.ShipOrder(orderId, parcel)
```
