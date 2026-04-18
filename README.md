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

## Project layout convention

Every published project follows the same shape:

```
aricode-<name>/
├── README.md
├── <name>.ari        # or multiple .ari source files
├── examples/         # short how-to scripts users can run
└── tests/            # regression suite; each test is its own ./main
```

Benchmarks live in a **separate private repo**
(`AriCodeLabs/aricode-sparring`) so the public surface stays lean.
Promote a planned project by (1) building it in-place here,
(2) adding `examples/` + `tests/`, (3) creating the GitHub repo and
moving it into its own nested git repo, (4) adding the folder to the
umbrella `.gitignore`.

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
