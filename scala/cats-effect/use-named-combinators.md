---
name: use-named-combinators
subject: Code that transforms or combines `IO`, `Resource`, `Option`, `Either` or collections.
requirement: >-
  When a `match`, `if`, `map` or `flatMap` rebuilds a combinator cats or cats
  effect already has, call it. `.map(_ => ())` is `.void`; `.map(_ => a)` is
  `.as(a)`; `.flatMap(_ => next)` is `*> next`; `if c then fa else IO.unit`
  is `fa.whenA(c)`; `if c then IO.raiseError(e) else IO.unit` is
  `IO.raiseWhen(c)(e)`; an `Option` matched into `raiseError`/`pure` is
  `IO.fromOption(opt)(e)`, an `Either` is `IO.fromEither`;
  `xs.map(f).sequence` is `xs.traverse(f)`, and `traverse_` when the results
  are discarded; `Resource.eval(fa)` is `fa.toResource`; `IO(UUID.randomUUID)`
  is `UUIDGen.randomUUID[IO]`.
applicability: >-
  A branch that does different work, rather than wrap, default or discard, is
  not a hand-rolled combinator and stays.
purpose: >-
  A named combinator is recognized at a glance; a hand-rolled one has to be
  read branch by branch to find out it is the same thing.
---
```diff
- _ <- if config.warmUp then cache.load else IO.unit
+ _ <- cache.load.whenA(config.warmUp)

- products.map(product => search.index(product)).sequence.map(_ => ())
+ products.traverse_(search.index)
```
