# lru

English | [简体中文](README.zh-CN.md)

Bounded LRU and SIEVE caches with entry-count and `Int64` byte budgets across `native`, `wasm-gc`, and `js`. Core APIs work with pure MoonBit; `lru/row` adds shared-budget multi-bucket caches, compile-time checked capacities and sharding, pluggable evictors, and structural weighing.

## Contents

- [Install](#install)
- [Packages](#packages)
- [Usage](#usage)
  - [Multi-Bucket Cache](#multi-bucket-cache)
  - [Eviction Policies](#eviction-policies)
  - [Ambient TTL](#ambient-ttl)
- [Pure MoonBit](#pure-moonbit)

## Install

```bash
moon add graft-contrib/lru
```

## Packages

| Package | Role |
|---|---|
| `graft-contrib/lru` | Bounded `Lru` and `Sieve` caches, byte budgets, `BudgetCoord`/`Bucket`, TTL helpers, weighers, and bulk warmers (`mbt_compat = "strict"`). |
| `graft-contrib/lru/row` | `RowCache`, compile-time `FixedLru` and `ShardedLru`, `Evictor`/`Weigher` traits, composite struct keys, and memoization. |

## Usage

### Multi-Bucket Cache

`RowCache` coordinates heterogeneous named buckets under a single `Int64` byte budget with automatic structural sizing via `Measurable`:

```gmbt
#derive(Eq, Debug)
pub(all) struct User {
  id : Int32
  name : String
}

#derive(Eq, Debug)
pub(all) struct Glyph {
  ch : Char
  bitmap : Bytes
}

fn cache_assets() -> (User?, @lru.RowSummary) {
  let rc = @row.new_row_cache[#(users : User, glyphs : Glyph)](40L, 4)
  let user : User = { id: 1, name: "ada" }
  let glyph : Glyph = { ch: 'A', bitmap: b"\x01\x02\x03\x04" }

  let _ = @row.row_put_measured[#(users : User, glyphs : Glyph), "users"](
    rc,
    "u1",
    user,
  )
  let _ = @row.row_put_measured[#(users : User, glyphs : Glyph), "glyphs"](
    rc,
    "g1",
    glyph,
  )

  let hit = @row.row_get[#(users : User, glyphs : Glyph), "users"](rc, "u1")
  let summary = @row.row_summary[#(users : User, glyphs : Glyph)](rc)
  (hit, summary) // (Some({ id: 1, name: "ada" }), RowSummary { ... })
}
```

### Eviction Policies

`evicting_new` specializes a cache to any `Evictor` (`LruEvictor`, `LfuEvictor`, `DecayingLfuEvictor`, `TtlEvictor`, or custom) with an ambient `LogicalClock`:

```gmbt
fn run_decaying_lfu() -> Int32? {
  given _clock : @lru.LogicalClock = @lru.LogicalClock::new()
  let evictor = @row.DecayingLfuEvictor::new(max_freq=4UL, half_life=8UL)
  let cache = @row.evicting_new(evictor, 2, 64L)

  let _ = @row.evicting_put(cache, "hot", 100, 8L)
  let _ = @row.evicting_get(cache, "hot")
  let _ = @row.evicting_put(cache, "cold", 200, 8L)
  let _ = @row.evicting_put(cache, "scan", 300, 8L)

  // "cold" is evicted; "hot" survives short scan bursts
  @row.evicting_peek(cache, "hot") // Some(100)
}
```

### Ambient TTL

Thread a deterministic `LogicalClock` through `given` for testable expiration with `ttl_put` and `ttl_get`:

```gmbt
fn ttl_lookup() -> (Int32?, Int32?) {
  given clock : @lru.LogicalClock = @lru.LogicalClock::new(start=10UL)
  let cache : @lru.Lru[String, @lru.TtlEntry[Int32]] = @lru.Lru::new(
    4,
    max_bytes=64L,
  )
  let _ = @lru.ttl_put(cache, "token", 7, 5UL, 8L)
  let before = @lru.ttl_get(cache, "token") // Some(7)
  let _ = clock.advance(5UL)
  let after = @lru.ttl_get(cache, "token") // None
  (before, after)
}
```

## Pure MoonBit

The root `graft-contrib/lru` package enforces `mbt_compat = "strict"` and works directly in standard `.mbt` with zero Graft dependency:

```mbt nocheck
///|
fn basic_caches() -> (Int32?, String?) {
  let cache : @lru.Lru[String, Int32] = @lru.Lru::new(2)
  let _ = cache.put("a", 1)
  let _ = cache.put("b", 2)
  let _ = cache.get("a") // promotes "a" to MRU
  let _ = cache.put("c", 3) // evicts "b"

  let sieve : @lru.Sieve[String, String] = @lru.Sieve::new(2, max_bytes=32L)
  let _ = @lru.warm_sieve_string(sieve, [("hot", "v1", 8L), ("cold", "v2", 8L)])
  let _ = sieve.get("hot")
  let _ = sieve.put("scan", "v3", bytes=8L) // evicts "cold"

  // (None, Some("v1"))
  (cache.peek("b"), sieve.peek("hot"))
}
```
