# Scala conventions

Reusable coding conventions for Scala 3 projects built on ZIO or cats-effect, one per file. Each file holds one
convention: its `subject` (what code it covers), its `requirement`, its `applicability` (where it bends) and its
`purpose`, followed by examples. A convention added or renamed here gets its line below in the same change. Adopt only
the conventions that fit your project.

The top-level conventions apply to any Scala 3 code. The conventions in `zio/` are for ZIO 2 code and those in `cats-effect/` for
cats-effect 3 code; a project takes the folder of the effect system it uses, never both.

The examples use an invented online shop: orders, payments and shipping in the top-level and `zio/` conventions, a stock
import in the `cats-effect/` ones. They are fragments to read, not code to copy. Conventions about architecture
(`depend-on-ports-not-adapters`, `speak-the-domain-at-ports`, `decide-in-pure-functions`) assume a hexagonal service,
with ports owned by the domain and adapters around it. The libraries they name (Iron, tapir, circe, skunk, sttp and
ciris; fs2, doobie and munit-cats-effect for `cats-effect/`) can be swapped for the project's own.

A project's own instructions (`AGENTS.md`, `CLAUDE.md`) win over these conventions. Where they disagree, the project keeps its
convention and records why.

## The conventions

58 conventions: 35 at the top level, 7 in `zio/`, 16 in `cats-effect/`.

### Imports and modules

- [`qualify-enum-cases`](qualify-enum-cases.md): Name a case through its owner (`OrderError.InvalidAddress`); don't import single cases to call them bare.
- [`alias-clashing-imports-by-origin`](alias-clashing-imports-by-origin.md): Alias only on a clash, by origin prefix (`CirceCodec`, `TapirSchema`, `ApiOrder`, `DomainOrder`).
- [`depend-on-ports-not-adapters`](depend-on-ports-not-adapters.md): Reach the outside through a port owned by the inside; adapters depend inward, never on each other.
- [`give-each-job-its-own-module`](give-each-job-its-own-module.md): Move logic that isn't a module's own job into a module named for that job; wiring files only wire.
- [`declare-each-list-once`](declare-each-list-once.md): Declare each area's collection once and concatenate; derive case lists from `values`.

### Naming

- [`name-settings-by-purpose`](name-settings-by-purpose.md): Name settings for what they're for, paired with counterparts, in ZIO's words; env var mirrors the field.
- [`name-composed-definitions`](name-composed-definitions.md): Compose where declared, name the result (base endpoints, schedules, constraints), use the name.
- [`name-domain-decisions`](name-domain-decisions.md): Give a nontrivial decision a domain name on the object that owns it (`isRefundable`).
- [`name-option-bindings-maybe`](name-option-bindings-maybe.md): Name a local `Option` binding `maybeX`; fields and parameters keep their domain name.
- [`name-arguments-at-call-sites`](name-arguments-at-call-sites.md): Pass arguments by name when types repeat or values are literals.
- [`name-replacements-next`](name-replacements-next.md): Name a computed successor `nextField` (`nextVersion`, `nextSequence`).
- [`name-events-as-facts`](name-events-as-facts.md): Events are past-tense facts (`OrderPlaced`), commands are imperatives (`PlaceOrder`).
- [`name-test-doubles-by-kind`](name-test-doubles-by-kind.md): `Fake`, `Recording` or `Noop` after what the double does; never `Mock`.

### Scala code

- [`chain-steps-from-the-value`](chain-steps-from-the-value.md): Two or more steps are one chain starting from the value; never nest calls.
- [`give-each-step-one-job`](give-each-step-one-job.md): A step filters, transforms or collects, never two at once: `filter` then `map`, or `collect` to narrow.
- [`prefer-collection-combinators`](prefer-collection-combinators.md): Combinators over `var` and loops; `ZIO.foreach` per element; `NonEmptyChunk` to narrow.
- [`fake-at-the-boundary`](fake-at-the-boundary.md): Fake the outermost seam (ports for a use case, the transport for an adapter) and run the rest for real.
- [`tag-each-failure-reason`](tag-each-failure-reason.md): One error case per reason, carrying the data a caller needs; no message strings to tell them apart.
- [`represent-absence-with-option`](represent-absence-with-option.md): `Option`, never `null` or sentinels; convert Java `null`s at the edge.
- [`keep-predicates-pure`](keep-predicates-pure.md): A predicate only computes from its arguments; side effects get their own step.
- [`decide-in-pure-functions`](decide-in-pure-functions.md): Load, decide in a pure domain function, act.

### ZIO (`zio/`)

Conventions that only make sense with ZIO. Conventions about Scala in general that also cite ZIO APIs stay at the top level.

- [`sequence-effects-with-for`](zio/sequence-effects-with-for.md): Dependent effects go in a `for`; wrappers (`mapError`, `@@`, `retry`) go outside it.
- [`use-named-combinators`](zio/use-named-combinators.md): When a match or `flatMap` rebuilds `toRight`, `exists`, `ZIO.fromOption`, `.unit`, `ZIO.foreach`, call it.
- [`type-the-error-channel`](zio/type-the-error-channel.md): Domain errors in `E`, bugs as defects, no `throw`; refine library failures at the adapter.
- [`read-time-and-randomness-through-zio`](zio/read-time-and-randomness-through-zio.md): `Clock` and `Random`, never `Instant.now()` or `UUID.randomUUID()`, generators included.
- [`test-effects-with-zio-test`](zio/test-effects-with-zio-test.md): `ZIOSpecDefault`, a `for` ending in `assertTrue`, `.flip`/`.exit` for failures; never run effects yourself.
- [`provide-layers-at-the-root`](zio/provide-layers-at-the-root.md): Declare dependencies in types and constructors; `.provide` once, in `App`.
- [`name-layers-by-environment`](zio/name-layers-by-environment.md): `live` for production, a descriptive name otherwise; type a layer by its port.

### cats-effect (`cats-effect/`)

Conventions for cats-effect 3 code. Where a ZIO convention has a counterpart here, it keeps the same name when the convention is the same.

- [`use-io-in-applications`](cats-effect/use-io-in-applications.md): Application code uses concrete `IO`; `F[_]` with the weakest type class only in shared infrastructure.
- [`build-services-as-resources`](cats-effect/build-services-as-resources.md): `trait Foo` + `final class FooImpl` + `Foo.of(...): ResourceIO[Foo]`; acquire with `Resource`, never by hand.
- [`pass-the-app-context-as-a-context-function`](cats-effect/pass-the-app-context-as-a-context-function.md): One `AppContext[C]` built at startup, passed as `Run[C, R] = AppContext[C] ?=> R`.
- [`start-from-a-resource-app`](cats-effect/start-from-a-resource-app.md): `IOApp`/`ResourceApp` whose `run` is one `for` over `ResourceIO`; no `unsafeRun*` elsewhere.
- [`sequence-effects-with-for`](cats-effect/sequence-effects-with-for.md): Dependent effects in a `for`, tuples destructured in `<-`, `.toResource` to lift; wrappers outside.
- [`use-named-combinators`](cats-effect/use-named-combinators.md): `.void`, `.as`, `*>`, `whenA`, `IO.raiseWhen`, `IO.fromOption`, `traverse_`, `.toResource` instead of hand-rolled ones.
- [`raise-sealed-throwable-errors`](cats-effect/raise-sealed-throwable-errors.md): A sealed `Throwable` hierarchy, one case per reason, wording in `Show`; recover by case, never swallow.
- [`scope-background-fibers`](cats-effect/scope-background-fibers.md): `.background` or a `Supervisor`, never a dropped `.start`; restart loops log and sleep.
- [`run-independent-effects-in-parallel`](cats-effect/run-independent-effects-in-parallel.md): `parTupled`, `parMapN`, `parFlatMapN`, `parTraverseN` for effects that don't depend on each other.
- [`update-refs-atomically`](cats-effect/update-refs-atomically.md): Shared state in a `Ref` over an immutable case class; one `update`/`modify`, never `get` then `set`.
- [`suspend-side-effects-by-kind`](cats-effect/suspend-side-effects-by-kind.md): `IO.delay`, `IO.blocking`, `IO.interruptible`, `IO.async_` by what the call does; `IO.pure` only for values.
- [`read-time-and-randomness-through-cats-effect`](cats-effect/read-time-and-randomness-through-cats-effect.md): `Clock[IO]`, `IO.sleep`, `UUIDGen`/`Random`; `TestControl` in tests.
- [`take-streams-as-parameters`](cats-effect/take-streams-as-parameters.md): fs2 logic takes a `Stream` so tests feed `Stream.emits`; wire the real source in the constructor.
- [`transact-at-the-repository`](cats-effect/transact-at-the-repository.md): Table objects return `ConnectionIO`; the repository calls `.transact` once per method.
- [`log-and-trace-as-effects`](cats-effect/log-and-trace-as-effects.md): Effectful logger, spans that `surround` the work, one `.log(onSuccess, onError)` per outcome.
- [`test-effects-with-munit-cats-effect`](cats-effect/test-effects-with-munit-cats-effect.md): `CatsEffectSuite` returning `IO`, resource fixtures, `*Test`/`*IT`, plain fakes over mocking libraries.

### Types and ADTs

- [`refine-primitives-with-iron`](refine-primitives-with-iron.md): Every domain id, key and amount is an Iron type; validate at the edge, `assume` only on trusted values.
- [`prefer-direct-types`](prefer-direct-types.md): Named types and ZIO aliases; annotate public members, infer locals.
- [`define-cases-once`](define-cases-once.md): One `enum`, everything derived from it; no parallel factories or string constants.
- [`dispatch-adts-exhaustively`](dispatch-adts-exhaustively.md): Exhaustive `match` without wildcard on owned ADTs; name a deliberate fallback.
- [`narrow-by-pattern-not-cast`](narrow-by-pattern-not-cast.md): Patterns and `collect`, never `isInstanceOf`/`asInstanceOf`.
- [`constrain-match-results-once`](constrain-match-results-once.md): Annotate the result once at the method, not per branch.
- [`model-exclusive-phases-as-variants`](model-exclusive-phases-as-variants.md): Exclusive phases are enum cases carrying their data, not `Option` fields plus a flag.
- [`speak-the-domain-at-ports`](speak-the-domain-at-ports.md): Ports use domain types only; map wire and row types in one place in the adapter.
- [`change-fields-with-copy`](change-fields-with-copy.md): `.copy(field = …)` naming only what changes.

### Control flow, layout and comments

- [`avoid-nested-if-expressions`](avoid-nested-if-expressions.md): Don't nest one `if` expression in another; use a `match`.
- [`guard-with-cond-not-return`](guard-with-cond-not-return.md): Never `return`; a guard is a `ZIO.cond`/`Either.cond` step at the top.
- [`space-control-flow-by-phase`](space-control-flow-by-phase.md): Blank lines between setup, reads, guards, writes and the result.
- [`separate-top-level-definitions`](separate-top-level-definitions.md): A blank line between independent definitions.
- [`explain-surprises-not-statements`](explain-surprises-not-statements.md): Comments only for what the code can't show.

## ZIO and cats-effect counterparts

| `zio/` | `cats-effect/` |
| --- | --- |
| `sequence-effects-with-for` | `sequence-effects-with-for` |
| `use-named-combinators` | `use-named-combinators` |
| `type-the-error-channel` | `raise-sealed-throwable-errors` (IO's error channel is `Throwable`) |
| `read-time-and-randomness-through-zio` | `read-time-and-randomness-through-cats-effect` |
| `test-effects-with-zio-test` | `test-effects-with-munit-cats-effect` |
| `provide-layers-at-the-root` | `pass-the-app-context-as-a-context-function`, `start-from-a-resource-app` |
| `name-layers-by-environment` | `build-services-as-resources` |
| — | `use-io-in-applications`, `scope-background-fibers`, `run-independent-effects-in-parallel`, `update-refs-atomically`, `suspend-side-effects-by-kind`, `take-streams-as-parameters`, `transact-at-the-repository`, `log-and-trace-as-effects` |

The cats-effect-only conventions have ZIO equivalents worth writing if a ZIO project needs them (`forkScoped`, `zipPar`,
`Ref`, `ZIO.attemptBlocking`, `ZStream`).

## Linting the conventions

Some conventions are mechanical enough for the build to decide. The table maps each of them to the tool setting that enforces
it. A convention a tool covers only in part keeps the rest in review; conventions not listed need judgment and stay with review.

| Convention | Tool | Covers | Checks |
| --- | --- | --- | --- |
| `depend-on-ports-not-adapters` | sbt sub-projects and `dependsOn` | all | An inward module importing an adapter does not compile. |
| `zio/sequence-effects-with-for` | scalafix `NoValInForComprehension` | part | `val` inside a `for`. |
| `prefer-collection-combinators` | scalafix `DisableSyntax.noVars`, `noWhileLoops` | part | `var` and `while` loops. |
| `guard-with-cond-not-return` | scalafix `DisableSyntax.noReturns` | part | `return`. |
| `represent-absence-with-option` | scalafix `DisableSyntax.noNulls` | part | `null` literals; Java interop needs a local `// scalafix:ok`. |
| `narrow-by-pattern-not-cast` | scalafix `DisableSyntax.noAsInstanceOf`, `noIsInstanceOf` | part | Casts and type tests. |
| `zio/type-the-error-channel` | scalafix `DisableSyntax.noThrows` | part | `throw`. |
| `zio/read-time-and-randomness-through-zio` | scalafix `DisableSyntax.regex` | part | `Instant.now`, `OffsetDateTime.now`, `System.currentTimeMillis`, `UUID.randomUUID`, `scala.util.Random`. |
| `dispatch-adts-exhaustively` | `scalacOptions` `-Werror`, or `-Wconf` on match warnings | part | Non-exhaustive matches, which Scala 3 only warns about. |
| `separate-top-level-definitions` | scalafmt `newlines.topLevelStatementBlankLines` | part | Missing blank lines between top-level statements. |
| `cats-effect/use-named-combinators` | scalafix `TypelevelAs`, `TypelevelMapSequence` (typelevel-scalafix) | part | `.map(_ => a)` and `.map(f).sequence`. |
| `cats-effect/read-time-and-randomness-through-cats-effect` | scalafix `TypelevelIORandomUUID`, `DisableSyntax.regex` | part | `IO(UUID.randomUUID())`; `Instant.now`, `System.currentTimeMillis`, `Thread.sleep`. |
| `cats-effect/start-from-a-resource-app` | scalafix `DisableSyntax.regex` | part | `unsafeRunSync`, `unsafeRunAndForget`, `unsafeToFuture` outside the entry point and tests. |
| `cats-effect/log-and-trace-as-effects` | scalafix `DisableSyntax.regex` | part | `println`. |

Enabling a setting in an existing codebase means fixing or exempting its current hits first.

## Using the conventions in a project

1. Pick the conventions you want.
2. Copy their files into the project (for example under `.rules/`, keeping `zio/` or `cats-effect/` for the conventions of its effect system), with names and
   contents intact, and record where they came from outside that folder.
3. Point the project's agent instructions (`AGENTS.md`, `CLAUDE.md`) at the folder, so agents and reviewers read the conventions.
   Updating is explicit: copy the newer files and review the diff.
