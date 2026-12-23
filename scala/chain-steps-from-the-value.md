---
name: chain-steps-from-the-value
subject: >-
  Code that applies two or more transformations to one value: an `Option`, an
  `Either`, a collection or a `ZIO`.
requirement: >-
  Write the steps as one method chain that starts from the value and reads in
  the order the steps run, one step per line once the chain no longer fits on
  one. Never nest one step's call inside another's (`f(g(h(x)))`). For an
  application-owned function used as a step, give it an extension method or use
  `scala.util.chaining.pipe`. Bind an intermediate value to a name only when
  that name tells the reader something.
applicability: >-
  Constructors, factories and lifts (`ZIO.succeed(...)`, `ZIO.fromEither(...)`,
  `Some(...)`, a case class `apply`) build the value the chain starts from;
  they are not steps. `sequence-effects-with-for`
  decides when effects become a for-comprehension; this convention decides how the
  remaining calls are written.
purpose: >-
  Nested calls read inside out; a chain starts from the value, keeps each
  step's arguments next to its name, and infers the types a nested call has to
  annotate.
---
```diff
- toApi(filterVisible(page.orders, caller))
+ page.orders.filter(_.isVisibleTo(caller)).map(toApi)

- OrderError.fromStore(StoreError.fromSql(raw))
+ raw.pipe(StoreError.fromSql).pipe(OrderError.fromStore)

  // a lift starts the chain
  ZIO.fromEither(OrderTransition.validate(order, event)).mapError(OrderError.fromStore)
```
