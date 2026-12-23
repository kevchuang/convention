---
name: sequence-effects-with-for
subject: Code that runs one `IO`, `Resource`, `ConnectionIO` or `Either` after another.
requirement: >-
  When two or more effects run in order and a later one reads an earlier
  one's result, write the sequence as a `for` comprehension, binding each
  result by name with `<-`, and destructure a tuple directly in the binding
  (`(transactor, probe) <- openDatabase(...)`). Pure intermediate values use `=`
  and never run an effect. In a `for` over `ResourceIO`, lift each `IO` with
  `.toResource`. What wraps the whole sequence, such as a span,
  `handleErrorWith`, `timeout` or `.log(...)`, goes outside the comprehension,
  not inside a step.
applicability: >-
  Steps that only transform one effect's value (`map`, `void`, `as`) need no
  comprehension, nor does `a *> b` when `b` does not read `a`. Independent
  effects run in parallel instead (see `run-independent-effects-in-parallel`).
purpose: >-
  Named bindings read top to bottom in the order the steps run, and the
  plumbing that wraps the sequence stays apart from it.
---
```scala
// Avoid
openDatabase(config.database).flatMap: result =>
  val (transactor, probe) = result
  HttpClient.of(config.http).map(client => WorkerContext(transactor, client, List(probe)))

// Prefer
for
  (transactor, probe) <- openDatabase(config.database)
  client              <- HttpClient.of(config.http)
yield WorkerContext(transactor, client, List(probe))
```
