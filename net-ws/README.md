# aricode-stdlib / net-ws

**Status: Planned**

WebSocket server for aricode. Will handle the HTTP upgrade handshake and
framed message I/O over raw TCP sockets, built on aricode builtins
(`socket_*`, `str_*`, `arr_*`).

## Planned Functions

| Function | Signature | Description |
|---|---|---|
| `ws_listen` | `(port: i32) -> i32` | Create a TCP server socket for WebSocket connections. |
| `ws_accept` | `(server: i32) -> i32` | Accept a client and perform the HTTP upgrade handshake. |
| `ws_send` | `(client: i32, data: i32, len: i32) -> i32` | Send a WebSocket text frame. |
| `ws_recv` | `(client: i32, buf: i32, max: i32) -> i32` | Receive and unmask a WebSocket frame. |

## Design Notes

- Handshake: parse `Sec-WebSocket-Key`, compute SHA-1 + Base64 accept value.
- Frames: support opcode 0x1 (text) and 0x8 (close).
- No TLS; intended for local or reverse-proxied deployments.

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
