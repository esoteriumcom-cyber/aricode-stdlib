# aricode-stdlib / db-clickhouse

**Status: Planned**

ClickHouse client for aricode. Will connect to a ClickHouse server via
its HTTP API (default port 8123), built on aricode builtins
(`socket_*`, `str_*`, `arr_*`).

## Planned Functions

| Function | Signature | Description |
|---|---|---|
| `ch_connect` | `(host: i32, port: i32) -> i32` | Open a TCP connection to the ClickHouse HTTP interface. |
| `ch_query` | `(conn: i32, sql: i32) -> i32` | Send a SQL query via HTTP POST and return a result handle. |
| `ch_fetch` | `(result: i32) -> i32` | Read the next row from the tab-separated response. |

## Design Notes

- Queries sent as `POST /?query=... HTTP/1.1` requests.
- Responses parsed from ClickHouse TabSeparated format.
- Authentication via `X-ClickHouse-User` / `X-ClickHouse-Key` headers.

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
