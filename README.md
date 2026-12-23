<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# securenetes-packs

**Securenetes' knowledge as data: attack tools, ATT&CK techniques, heal plans and scanner adapters in YAML, loaded through the core's own safety gates and shipped without a core release.**

[![check](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml/badge.svg)](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4)](LICENSE)
[![Language: YAML](https://img.shields.io/badge/language-YAML-0b7a65)](#built-as)
[![Core](https://img.shields.io/badge/core-Ideolect%2FSecurenetes-07090a)](https://github.com/Ideolect/Securenetes)

</div>

> [!TIP]
> **SOLUTION:** to teach Securenetes a new tool or technique, add one YAML file here. CI builds the core and loads
> your file through the core's own gate; if the core refuses it, it does not merge.

Securenetes is one product built to face every attack: it finds how an attacker gets in, proves it on an isolated
mirror, heals it, defends it live and checks that the defence fires. This repository is where that reach grows
fastest. Every new tool or technique added here becomes something the whole product can attack with, heal against and
detect, on every install, with no new code.

## Why it exists

Securenetes grows its knowledge without new code. The core ships its built-in packs; this repository carries the
rest on its own release rhythm, so a tool published today can reach every install tomorrow, still behind every
safety check the core enforces.

## How it works

```mermaid
flowchart LR
  P["securenetes-packs<br/>adapters/DOMAIN/*.yaml · intel/*.yaml"] -->|"SECURENETES_SCANNERS"| G1["core catalogue gate<br/>digest · licence · outcome · egress"]
  P -->|"SECURENETES_CATALOG"| G2["core intel gate<br/>every tool and technique has a heal plan"]
  G1 --> R["adapter runner<br/>mirror only"]
  G2 --> I["intel layer<br/>ATT&CK → heal layers"]
  R --> H["heal · jail · plan"]
  I --> H
```

**Adapter packs** describe an open-source tool the core runs in a pinned container on the mirror. **Intel packs**
map attack tools to ATT&CK techniques and give each technique its heal layers. The core reads both; nothing here
is executed by itself.

## Rules every pack meets

| Rule | Checked by |
|---|---|
| Every attack tool maps to known ATT&CK techniques | core intel gate |
| Every technique has heal layers, at least one of them **prevent** | core intel gate |
| `respond` steps need `approval`: destructive responses are never automatic | core intel gate |
| Adapter images are pinned by `@sha256` digest | core catalogue gate |
| Adapter licence is on the allow-list, read at the pinned tag | core catalogue gate |
| Adapter outcome is `heal`, `jail` or `plan`: every finding ends in an action | core catalogue gate |
| A parser is proven on a real recorded run with a clean twin | core test suite |
| An empty, misspelt or useless pack is refused | core intel gate |

A pack whose telemetry the core cannot read yet carries a `collector:` line, so it shows as "collector needed" with
its heal plan instead of claiming coverage.

## Quick start (the same checks as CI)

```sh
git clone --depth 1 https://github.com/Ideolect/Securenetes core
(cd core && CGO_ENABLED=0 go build -trimpath -o ../securenetes ./cmd/securenetes)
SECURENETES_SCANNERS=$PWD/adapters ./securenetes catalogue                 # every adapter passes the catalogue gate
SECURENETES_CATALOG=$PWD/intel     ./securenetes intel --tools > /dev/null  # every intel pack passes the intel gate
bash tools/check-mark.sh                                                   # every file carries the Ideolect mark
```

To use the packs in your own install, point the same two variables at your clone of this repository.

## Project layout

| Path | Loaded through | Format |
|---|---|---|
| [`adapters/<domain>/*.yaml`](adapters/README.md) | `SECURENETES_SCANNERS` | the core's catalogue format (`scanners:` list) |
| [`intel/*.yaml`](intel/README.md) | `SECURENETES_CATALOG` | the core's intel format: `pack`, `domain`, `collector`, `techniques`, `attack_tools`, `heal_tools`, `heal` |
| [`intel/SOURCES.md`](intel/SOURCES.md) | | the pinned ATT&CK release, its licence and how each pack was checked |
| `tools/check-mark.sh` | CI | every file carries the Ideolect mark |

The formats are defined by the core, never here. `internal/scanners/catalog/` and `internal/intel/catalog/` in
[Ideolect/Securenetes](https://github.com/Ideolect/Securenetes) hold the reference examples.

## Built as

YAML only: packs are data, not code. The tool an adapter runs can be written in anything, because it runs in its own
pinned container; the code that reads the pack is the core's, in Go. A pack that needs new code (a parser, a target
type) starts with a change in the core.

## Contributing

1. Read the core's [`CLAUDE.md`](https://github.com/Ideolect/Securenetes/blob/main/CLAUDE.md) and
   [ADRs](https://github.com/Ideolect/Securenetes/tree/main/docs/adr), then [`CLAUDE.md`](CLAUDE.md) here.
2. One adapter or one intel pack per pull request, with the licence you read, the digest you pinned and the output
   of the checks above.

## Licence and contact

Apache License 2.0, see [LICENSE](LICENSE). Part of [Securenetes](https://github.com/Ideolect/Securenetes) by
[Ideolect](https://github.com/Ideolect) · [mhdali@storive.in](mailto:mhdali@storive.in)

---
<sub>Ideolect · Securenetes</sub>
