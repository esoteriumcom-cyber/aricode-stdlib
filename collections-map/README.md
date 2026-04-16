# aricode-stdlib / collections-map

**Status: Planned**

Hash map (integer keys to integer values) for aricode, built on
`arr_*` builtins with open addressing and linear probing.

## Planned Functions

| Function | Signature | Description |
|---|---|---|
| `map_new` | `() -> i32` | Create a new empty hash map. |
| `map_set` | `(m: i32, key: i32, value: i32) -> i32` | Insert or update a key-value pair. |
| `map_get` | `(m: i32, key: i32) -> i32` | Look up a value by key. |
| `map_has` | `(m: i32, key: i32) -> i32` | Return 1 if the key exists, 0 otherwise. |
| `map_del` | `(m: i32, key: i32) -> i32` | Remove a key-value pair. |

## Design Notes

- Backing store: a flat array with 3 slots per bucket (key, value, occupied flag).
- Hash function: multiplicative hash (`key * 2654435761`) shifted to table size.
- Load factor threshold triggers rehash (planned once `arr_copy` is available).

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
