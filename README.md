# aricode-stdlib (private umbrella)

Local workspace for AriCodeLabs stdlib development. Each project is its
own public repository under the `AriCodeLabs` GitHub organization.

## Projects

| Project | Public repo | Status |
|---------|-------------|--------|
| math              | [AriCodeLabs/aricode-math](https://github.com/AriCodeLabs/aricode-math) | Published |
| ml                | [AriCodeLabs/aricode-ml](https://github.com/AriCodeLabs/aricode-ml) | Published |
| net-http          | [AriCodeLabs/aricode-net-http](https://github.com/AriCodeLabs/aricode-net-http) | Published |
| collections-vec   | [AriCodeLabs/aricode-collections-vec](https://github.com/AriCodeLabs/aricode-collections-vec) | Published |
| net-ws            | — | Planned |
| collections-map   | — | Planned |
| db-mariadb        | — | Planned |
| db-clickhouse     | — | Planned |

## Layout

Published projects live in nested folders (`aricode-math/`, `aricode-ml/`,
…) — each is an independent git repo with its own remote. The outer
umbrella ignores them via `.gitignore`.

Planned projects (`db-mariadb/`, `db-clickhouse/`, `net-ws/`,
`collections-map/`) remain tracked by this umbrella until they are
stable enough to be extracted into their own public repo.

## Usage

Each consumer project clones only the stdlib modules it needs, e.g.:

```
git clone git@github.com:AriCodeLabs/aricode-math.git
git clone git@github.com:AriCodeLabs/aricode-net-http.git
```

```aricode
import "aricode-math/trig.ari" as trig;
import "aricode-net-http/http.ari" as http;
```

## License

Copyright (c) 2026 Edwin F. Veliz Jaramillo. All rights reserved.
