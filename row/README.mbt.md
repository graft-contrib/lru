# lru/row

Graft subpackage adding compile-time checked `FixedLru` and `ShardedLru` caches, `Evictor` and `Weigher` traits, composite struct keys, memoization, and shared-budget multi-bucket `RowCache` on top of `graft-contrib/lru`.

## Features

- `FixedLru[K, V, Cap]` and `ShardedLru[K, V, Shards]` with compile-time positive capacity and power-of-two shard checks.
- `Evictor` (`LruEvictor`, `LfuEvictor`, `DecayingLfuEvictor`, `TtlEvictor`) and `Weigher` associated-type traits.
- Composite struct/named-tuple keys (`put_by_struct`, `get_by_struct`), variadic `memoize_fn`, and scoped `using`/`given` `memoize`.
- `RowCache[R]` for heterogeneous named buckets sharing one `Int64` byte budget with cross-bucket eviction and typed per-bucket stats.

## Usage

```gmbt
#derive(Eq, Debug)
pub(all) struct DocUser {
  id : Int32
  name : String
}

#derive(Eq, Debug)
pub(all) struct DocGlyph {
  ch : Char
  bitmap : Bytes
}

fn demo_row_cache() -> (DocUser?, UInt64, Int32) {
  let rc = @row.new_row_cache[#(users : DocUser, glyphs : DocGlyph)](40L, 4)
  let user : DocUser = { id: 1, name: "ada" }
  let glyph : DocGlyph = { ch: 'A', bitmap: b"\x01\x02\x03\x04" }

  let _ = @row.row_put_measured[#(users : DocUser, glyphs : DocGlyph), "users"](
    rc,
    "u1",
    user,
  )
  let _ = @row.row_put_measured[#(users : DocUser, glyphs : DocGlyph), "glyphs"](
    rc,
    "g1",
    glyph,
  )

  let hit = @row.row_get[#(users : DocUser, glyphs : DocGlyph), "users"](rc, "u1")
  let stats = @row.row_stats[#(users : DocUser, glyphs : DocGlyph)](rc)
  (hit, stats.users.hits, stats.glyphs.entries) // (Some(user), 1UL, 1)
}
```
