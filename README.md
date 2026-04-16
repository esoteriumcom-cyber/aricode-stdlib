# aricode-stdlib

Standard libraries for the [Aricode](https://github.com/Lynx-Boss/aricode) compiler. Each project is independent — install only what you need.

## Projects

| Project | Description | Status |
|---------|-------------|--------|
| [math](math/) | Trigonometry, power, activation functions | Ready |
| [ml](ml/) | Dense layers, SGD optimizer, loss functions | Ready |
| [net-http](net-http/) | HTTP server helpers | Ready |
| [net-ws](net-ws/) | WebSocket server | Planned |
| [collections-vec](collections-vec/) | Dynamic integer vector | Ready |
| [collections-map](collections-map/) | Hash map | Planned |
| [db-mariadb](db-mariadb/) | MariaDB/MySQL connector | Planned |
| [db-clickhouse](db-clickhouse/) | ClickHouse connector | Planned |

## Usage

```aricode
import "../aricode-stdlib/math/trig.ari" as trig;
import "../aricode-stdlib/net-http/http.ari" as http;

fn main() -> i32 {
    print_float(trig.math_sin(1.5708));

    let srv: i32 = http.http_listen(8080);
    // ...
    return 0;
}
```

## Requirements

- Aricode compiler (`aric`) v0.1.0+
- Linux x86_64

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
