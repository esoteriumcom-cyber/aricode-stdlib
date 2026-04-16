# aricode-stdlib / net-http

Minimal HTTP server helpers for aricode. Provides functions to create a
listening TCP socket and send HTTP responses, built entirely on aricode
builtins (`socket_*`, `str_*`, `mem_free`).

## Functions

| Function | Signature | Description |
|---|---|---|
| `http_listen` | `(port: i32) -> i32` | Create socket, set SO_REUSEADDR, bind, listen. Returns server fd. |
| `http_respond` | `(client: i32, body: i32, body_len: i32) -> i32` | Send HTTP 200 OK with body. |
| `http_respond_404` | `(client: i32) -> i32` | Send HTTP 404 Not Found. |

## Usage

```ari
import "http.ari";

fn main() -> i32 {
    let server: i32 = http_listen(8080);
    let client: i32 = socket_accept(server);
    let msg: i32 = str_new("Hello from aricode!");
    http_respond(client, msg, str_len(msg));
    socket_close(client);
    socket_close(server);
    return 0;
}
```

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
