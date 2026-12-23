---
name: alias-clashing-imports-by-origin
subject: >-
  Imports whose simple name clashes with another name used in the same file,
  such as `io.circe.Codec` beside `sttp.tapir.Codec`, a wire model beside the
  domain type it maps, or `java.time.Clock` beside `zio.Clock`.
requirement: >-
  Keep the name unaliased unless two imports in the file clash. When they do,
  alias each one by its origin as a prefix of the original name: `CirceCodec`,
  `TapirSchema`, `ApiOrder`, `DomainOrder`, `JavaDuration`. Use the same
  alias for the same import in every file. Prefer leaving ZIO's names
  (`Clock`, `Random`, `Duration`, `Chunk`) unaliased and qualifying the Java
  counterpart (`java.time.Duration`) or aliasing it as `JavaDuration`.
applicability: >-
  A file that uses only one of the clashing names imports it unaliased. Never
  alias to shorten a name (`OS` for `OrderService`).
purpose: >-
  A prefixed alias tells the reader which library or layer the value comes
  from, and one alias per import across the codebase means a reader learns it
  once.
---
```scala
import io.circe.Codec as CirceCodec
import sttp.tapir.Schema as TapirSchema
import com.example.shop.order.domain.Order as DomainOrder
import com.example.shop.adapter.http.model.Order as ApiOrder

def toApi(order: DomainOrder): ApiOrder = ...
```
