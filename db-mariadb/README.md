# aricode-stdlib / db-mariadb

**Status: Planned**

MariaDB/MySQL client for aricode. Will connect to a database server via
raw TCP socket using the MySQL wire protocol, built entirely on aricode
builtins (`socket_*`, `str_*`, `arr_*`).

## Planned Functions

| Function | Signature | Description |
|---|---|---|
| `db_connect` | `(host: i32, port: i32, user: i32, pass: i32) -> i32` | Open a TCP connection and authenticate. |
| `db_query` | `(conn: i32, sql: i32) -> i32` | Send a COM_QUERY packet and return a result handle. |
| `db_fetch` | `(result: i32) -> i32` | Read the next row from a result set. |
| `db_close` | `(conn: i32) -> i32` | Send COM_QUIT and close the socket. |

## Design Notes

- Authentication via `mysql_native_password` (SHA1-based challenge-response).
- Results decoded from the MySQL text protocol row packets.
- No TLS support initially; connect to local or trusted-network servers.

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
