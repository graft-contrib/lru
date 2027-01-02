# lru

[English](README.md) | 简体中文

带条目数上限与 `Int64` 字节预算的有界 LRU 与 SIEVE 缓存，兼容 `native`、`wasm-gc` 和 `js`。核心包可直接用于纯 MoonBit；`lru/row` 额外提供共享字节预算的多 bucket 缓存、编译期容量与分片校验、可插拔驱逐策略以及结构化字节计量。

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
| `graft-contrib/lru` | 有界 `Lru` 与 `Sieve` 缓存、字节预算、`BudgetCoord`/`Bucket`、TTL 工具、weigher 与批量预热器（`mbt_compat = "strict"`）。 |
| `graft-contrib/lru/row` | `RowCache`、编译期校验的 `FixedLru` 与 `ShardedLru`、`Evictor`/`Weigher` trait、复合 struct 键与 memoization。 |

## Usage

### Multi-Bucket Cache

`RowCache` 让多个异构命名 bucket 共享同一个 `Int64` 字节预算，并通过 `Measurable` 自动计算 struct 的字节权重：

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

`evicting_new` 可将缓存静态特化到任意 `Evictor`（`LruEvictor`、`LfuEvictor`、`DecayingLfuEvictor`、`TtlEvictor` 或自定义策略），并通过隐式 `LogicalClock` 驱动时间：

```gmbt
fn run_decaying_lfu() -> Int32? {
  given _clock : @lru.LogicalClock = @lru.LogicalClock::new()
  let evictor = @row.DecayingLfuEvictor::new(max_freq=4UL, half_life=8UL)
  let cache = @row.evicting_new(evictor, 2, 64L)

  let _ = @row.evicting_put(cache, "hot", 100, 8L)
  let _ = @row.evicting_get(cache, "hot")
  let _ = @row.evicting_put(cache, "cold", 200, 8L)
  let _ = @row.evicting_put(cache, "scan", 300, 8L)

  // "cold" 被驱逐，"hot" 在短扫描突发中保留
  @row.evicting_peek(cache, "hot") // Some(100)
}
```

### Ambient TTL

通过 `given` 传递确定性的 `LogicalClock`，配合 `ttl_put` 和 `ttl_get` 实现可控过期：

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

根包 `graft-contrib/lru` 启用了 `mbt_compat = "strict"`，可直接在标准 `.mbt` 中使用，零 Graft 依赖：

```mbt
fn basic_caches() -> (Int32?, String?) {
  let cache : @lru.Lru[String, Int32] = @lru.Lru::new(2)
  let _ = cache.put("a", 1)
  let _ = cache.put("b", 2)
  let _ = cache.get("a") // 将 "a" 提升至 MRU
  let _ = cache.put("c", 3) // 驱逐 "b"

  let sieve : @lru.Sieve[String, String] = @lru.Sieve::new(2, max_bytes=32L)
  let _ = @lru.warm_sieve_string(sieve, [("hot", "v1", 8L), ("cold", "v2", 8L)])
  let _ = sieve.get("hot")
  let _ = sieve.put("scan", "v3", bytes=8L) // 驱逐 "cold"

  // (None, Some("v1"))
  (cache.peek("b"), sieve.peek("hot"))
}
```
