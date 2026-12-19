<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# securenetes-packs

**Securenetes' knowledge, shipped as YAML: new attack tools, techniques, heals and scanner adapters, without a core release.**

[![check](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml/badge.svg)](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4)](LICENSE)
[![Core](https://img.shields.io/badge/core-Ideolect%2FSecurenetes-0b7a65)](https://github.com/Ideolect/Securenetes)

</div>

> **SOLUTION:** to teach Securenetes a new tool or technique, add one YAML file here. CI builds the core from `main`
> and loads it with the core's own gate; if the core refuses it, it does not merge.

## Why this repository exists

Securenetes' rule is that **knowledge grows every day without code** (core `CLAUDE.md`, "The core", point 4). The core
ships built-in packs; this repository carries the rest on its own release rhythm, so a tool published today can
be in every Securenetes install tomorrow, still behind every safety check the core enforces.

```mermaid
flowchart LR
  P["securenetes-packs<br/>adapters/*.yaml · intel/*.yaml"] -->|SECURENETES_SCANNERS| G1["core catalogue gate<br/>digest · licence · outcome · egress"]
  P -->|SECURENETES_CATALOG| G2["core intel gate<br/>every tool and technique has a heal plan"]
  G1 --> R["adapter runner<br/>(mirror only)"]
  G2 --> I["intel layer<br/>ATT&CK → heal layers"]
  R --> H["heal | jail | plan"]
  I --> H
```

## What makes a pack elite

| Rule | Why | Who checks |
|---|---|---|
| Every attack tool maps to known ATT&CK techniques | so a heal plan exists for what it does | core intel gate (refuses) |
| Every technique has heal layers, at least one **prevent** | finding without healing is not Securenetes | core intel gate (refuses) |
| `respond` steps need `approval` | destructive responses are never automatic | core intel gate (refuses) |
| Adapter images pinned by `@sha256` digest | the tool that ran is the tool that was reviewed | core catalogue gate (refuses) |
| Adapter licence on the allow-list, read at the pinned tag | the open core stays clean to ship | core catalogue gate (refuses) |
| Adapter outcome `heal`, `jail` or `plan` | every finding ends in an action | core catalogue gate (refuses) |
| A real recorded run, with a clean twin | the parser is proven on real output, not on a guess | core test suite (`testdata/adapters/`) |
| Since 2026-12-19 (core PR 83): a pack that is empty, misspelt or adds nothing is refused | fail closed, never "loaded with 0" | core intel gate |

## Layout

| Folder | Loaded by the core through | Format |
|---|---|---|
| `adapters/<domain>/*.yaml` | `SECURENETES_SCANNERS` | the core's catalogue format (`scanners:` list) |
| `intel/*.yaml` | `SECURENETES_CATALOG` | the core's intel pack format: `pack`, `domain`, `collector`, `techniques`, `attack_tools`, `heal_tools`, `heal` |

The formats are defined by the core, never here: `internal/scanners/catalog/scanners.yaml` and
`internal/intel/catalog/*.yaml` in [Ideolect/Securenetes](https://github.com/Ideolect/Securenetes) are the
reference examples.

## Build and check (the same as CI)

```sh
git clone https://github.com/Ideolect/Securenetes core && (cd core && CGO_ENABLED=0 go build -o ../securenetes ./cmd/securenetes)
SECURENETES_SCANNERS=$PWD/adapters ./securenetes catalogue      # every adapter passes the catalogue gate
SECURENETES_CATALOG=$PWD/intel     ./securenetes intel --tools  # every intel pack passes the intel gate
bash tools/check-mark.sh                                         # every file carries the Ideolect mark
```

## For AI agents and contributors

1. Read the core's `CLAUDE.md` and `docs/adr/` first; this repository adds no rules of its own beyond `CLAUDE.md` here.
2. **One adapter or one intel pack per pull request**, with the licence you read and the digest you pinned in the
   PR description.
3. **YAML only.** If a pack needs code (a new parser, a new target type), that change goes to the core first.
4. Never mark something as covered that the core cannot read yet: use `collector:` so it shows as
   "collector needed" with its heal plan (core honesty rule).

## Status

| Part | State |
|---|---|
| Repository, CI (mark + validate against core `main`) | Built |
| First packs | NOT BUILT: they move here when the core catalogue passes about 50 adapters (`docs/REPOS.md` in the core) |
| Signed packs (the core loads only packs Ideolect signed) | NOT BUILT, planned |

---
<sub>Ideolect · Securenetes</sub>
