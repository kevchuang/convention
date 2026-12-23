---
name: name-settings-by-purpose
subject: >-
  Parameter, field and config names in a module's public API, including
  environment variables and the case classes ciris decodes them into.
requirement: >-
  Name a setting for what it is for from the caller's side, not for how it
  works (`priceCacheTtl`, not `cacheExpireAfterWrite`). Pair a name with
  its counterpart (`minPoolSize`/`maxPoolSize`, `connectTimeout`/`readTimeout`).
  Use the library's name for the same concept (ZIO's `timeout`, `Schedule`,
  `Duration`; sttp's `readTimeout`), plain English rather than abbreviations,
  and one name for one concept across modules (`customerId` everywhere, not
  `clientId` here and `buyerId` there). Make the env var the upper-snake form
  of the field, prefixed by its area (`CATALOG_PRICE_CACHE_TTL` ↔
  `priceCacheTtl`).
purpose: >-
  A call site reads as a sentence about the caller's intent, and a reader who
  knows ZIO already knows what each option means.
---
```diff
- final case class CatalogConfig(priceCacheMs: Long, checkEvery: Duration)
+ final case class CatalogConfig(priceCacheTtl: Duration, priceRefreshInterval: Duration)
```
