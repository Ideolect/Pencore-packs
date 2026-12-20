<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# securenetes-packs

**Securenetes' knowledge as data: attack tools, ATT&CK techniques, heal plans and scanner adapters in YAML, loaded by the core's own gates, shipped without a core release.**

[![check](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml/badge.svg)](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4)](LICENSE)
[![Language: YAML only](https://img.shields.io/badge/language-YAML_only-0b7a65)](#-built-as)
[![Core](https://img.shields.io/badge/core-Ideolect%2FSecurenetes-07090a)](https://github.com/Ideolect/Securenetes)

**[Why](#-why-this-repository-exists)** · **[Rules](#-what-makes-a-pack-elite)** · **[Master map](#-the-master-map)** · **[Status](#-status)** · **[Layout](#-layout)** · **[Built as](#-built-as)** · **[Build and check](#-build-and-check-the-same-as-ci)** · **[Contributing](#-contributing-people-and-ai-agents)**

</div>

> [!TIP]
> **SOLUTION:** to teach Securenetes a new tool or technique, add one YAML file here. CI builds the core from `main`
> and loads your file through the core's own gate. If the core refuses it, it does not merge.

## 💡 Why this repository exists

Securenetes' rule is that **knowledge grows every day without code** (core `CLAUDE.md`, "The core", point 4). The core
ships its built-in packs (on `main` today: 31 adapters in `securenetes catalogue`, 133 red-team tools mapped to
ATT&CK in `securenetes intel --tools`); this repository carries the rest on its own release rhythm, so a tool
published today can reach every install tomorrow, still behind every safety check the core enforces.

```mermaid
flowchart LR
  P["securenetes-packs<br/>adapters/DOMAIN/*.yaml · intel/*.yaml"] -->|"SECURENETES_SCANNERS"| G1["core catalogue gate<br/>digest · licence · outcome · egress"]
  P -->|"SECURENETES_CATALOG"| G2["core intel gate<br/>every tool and technique has a heal plan"]
  G1 --> R["adapter runner<br/>(mirror only)"]
  G2 --> I["intel layer<br/>ATT&CK → heal layers"]
  R --> H["heal · jail · plan"]
  I --> H
```

## 🏅 What makes a pack elite

| Rule | Why | Who checks |
|---|---|---|
| Every attack tool maps to known ATT&CK techniques | so a heal plan exists for what it does | core intel gate (refuses) |
| Every technique has heal layers, at least one **prevent** | a finding without a heal is not Securenetes | core intel gate (refuses) |
| `respond` steps need `approval` | destructive responses are never automatic | core intel gate (refuses) |
| Adapter images pinned by `@sha256` digest | the tool that ran is the tool that was reviewed | core catalogue gate (refuses) |
| Adapter licence on the allow-list, read at the pinned tag | the open core stays clean to ship | core catalogue gate (refuses) |
| Adapter outcome `heal`, `jail` or `plan` | every finding ends in an action | core catalogue gate (refuses) |
| A real recorded run, with a clean twin | the parser is proven on real output, not a guess | core test suite (`testdata/adapters/`) |
| An empty, misspelt or useless pack is refused | fail closed, never "loaded with 0" | core intel gate (since core PR 83) |

## 📍 The master map

When the plan is done, **every piece of Securenetes knowledge ships here as a signed pack**: the core loads only
packs Ideolect signed with Ed25519 (PACKS.2), domain adapter packs move here once the core catalogue passes about 50
adapters (PACKS.1), and new ATT&CK technique packs land without a core release (PACKS.3). The adapters that A1 adds to
the core (Prowler, kube-bench, Falco, MobSF, garak, osquery and more, each with a pinned digest, an allow-listed
licence, a recorded run and a heal, jail or plan outcome) are the first to move. Language stays **YAML only**.

### Every task for this repository

**2 task groups · 14 steps:** ✅ 2 done · 🟡 0 partly built · ⬜ 12 to do.
These are the master roadmap's tasks for this repository and the core tasks it depends on, each step with its real
state on `main`; only ✅ is shipped. Open a horizon, then a task group, to see its steps.

<!-- master:begin (generated from the master roadmap v1.0, 2026-12-20; regenerate, do not hand-edit) -->
<details><summary><b>Horizon 1 — MVP</b> · 1 task group · ✅ 2 · 🟡 0 · ⬜ 9</summary>

> A stranger installs Securenetes, points it at their own infrastructure, and watches it prove a real multi-step attack, heal it with signed evidence, and catch and contain a live attack on a real cluster; a 14-day Shadow Mode pilot shows a CISO what it caught and proved.

<details><summary><code>A1</code> The adapter pipeline for every domain: new target types, formats and domains in the scanner catalogue — 🟡 partly built (✅ 2 · 🟡 0 · ⬜ 9)</summary>

- ✅ `A1.1` New target types in the catalogue, each with its own mount and network rule, all read-only …
- ✅ `A1.2` New domains: cloud, identity, saas, runtime, network, data, mobile, ai, attack-agent …
- ⬜ `A1.3` Output formats: OCSF and JSON field-maps (from the branch) as the default for new tools, plus …
- ⬜ `A1.4` Catalogue gate (extends Scanner.check)
- ⬜ `A1.5` Capability page from the catalogue
- ⬜ `A1.AD1` Prowler adapter
- ⬜ `A1.AD2` kube-bench adapter
- ⬜ `A1.AD3` Falco adapter
- ⬜ `A1.AD4` MobSF adapter
- ⬜ `A1.AD5` garak adapter
- ⬜ `A1.AD6` osquery adapter

</details>

</details>

<details><summary><b>Horizon 2 — Product for paying companies</b> · 1 task group · ✅ 0 · 🟡 0 · ⬜ 3</summary>

> Every common infrastructure a startup to a large company runs is covered with proof; the hosted plane is production-grade; data security reaches the depth of the leading data-security platforms, with exposures proven on the mirror instead of only listed.

<details><summary><code>PACKS</code> securenetes-packs — ⬜ to do (✅ 0 · 🟡 0 · ⬜ 3) · <i>YAML only</i></summary>

- ⬜ `PACKS.1` Move first adapters out of core at ~50
- ⬜ `PACKS.2` Signed packs
- ⬜ `PACKS.3` First intel pack

</details>

</details>

<!-- master:end -->

### Where it sits in the nine repositories

```mermaid
flowchart LR
  subgraph pub["Public"]
    CORE["<b>Securenetes</b> (core)<br/>one static Go binary · Apache-2.0"]
    PACKS["securenetes-packs<br/>YAML adapters + intel"]
    BENCH["securenetes-bench<br/>targets + answer keys"]
    SIEM["securenetes-siem<br/>KQL · SPL · EQL content"]
    GUARD["securenetes-guard<br/>browser data guard"]
    GH[".github<br/>org profile + policies"]
  end
  subgraph int["Internal"]
    ENT["securenetes-enterprise<br/>hosted server · Go"]
    OPS["securenetes-ops<br/>deploy config + runbooks"]
    STRAT["Ideolect-Starategy<br/>roadmap + handoff"]
  end
  PACKS -->|"loaded through the core's gates in CI"| CORE
  CORE -->|"CI pins a bench commit · N3 scores it"| BENCH
  CORE -->|"OCSF events · T46"| SIEM
  CORE -->|"recognisers as Wasm · policy over /v1"| GUARD
  ENT -->|"imports pkg/ at a pinned commit"| CORE
  OPS -->|"installs released binaries by checksum"| ENT
  STRAT -.->|"tasks · ADR proposals"| CORE
  GH -.->|"defaults for every repository"| CORE
  style PACKS stroke-width:4px
```

| Repository | Holds | Contract with the core |
|---|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | the binary, the loop, built-in packs, intel, `pkg/` | — |
| **securenetes-packs** (this) | YAML tools, techniques, heals, adapters | CI builds the core and loads every pack through its gate |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | targets and proven answer keys | the core's CI pins a bench commit (N3) |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | Sentinel, Splunk, Elastic content | reads only the OCSF fields the core emits (T46) |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | browser data guard, local only | recognisers from the core (T72); policy over `/v1` (T05) |
| [.github](https://github.com/Ideolect/.github) | org profile, security policy, templates | all repositories |
| securenetes-enterprise · securenetes-ops · Ideolect-Starategy | internal: hosted server, deploy config, strategy | see the core's [`docs/REPOS.md`](https://github.com/Ideolect/Securenetes/blob/main/docs/REPOS.md) |

## 📊 Status

| Part | State |
|---|---|
| Repository, CI (mark + every pack validated against core `main`) | Built |
| First packs | NOT BUILT: they move here when the core catalogue passes about 50 adapters (core `docs/REPOS.md`) |
| Signed packs (the core loads only packs Ideolect signed) | NOT BUILT, planned |

## 📁 Layout

| Path | Loaded by the core through | Format |
|---|---|---|
| `adapters/<domain>/*.yaml` | `SECURENETES_SCANNERS` | the core's catalogue format (`scanners:` list) |
| `intel/*.yaml` | `SECURENETES_CATALOG` | the core's intel pack format: `pack`, `domain`, `collector`, `techniques`, `attack_tools`, `heal_tools`, `heal` |
| `tools/check-mark.sh` | CI | every file carries the Ideolect mark |

The formats are defined by the core, never here: `internal/scanners/catalog/scanners.yaml` and
`internal/intel/catalog/*.yaml` in [Ideolect/Securenetes](https://github.com/Ideolect/Securenetes) are the
reference examples.

## 🧱 Built as

**YAML only** (core [ADR 0005](https://github.com/Ideolect/Securenetes/blob/main/docs/adr/0005-language-per-job.md):
packs are data, not code). The tool an adapter runs can be written in anything, because it runs in its own pinned
container; the code that reads it is the core's, in Go. If a pack needs code (a new parser, a new target type), that
change goes to the core first.

## 🧪 Build and check (the same as CI)

```sh
git clone --depth 1 https://github.com/Ideolect/Securenetes core
(cd core && CGO_ENABLED=0 go build -trimpath -o ../securenetes ./cmd/securenetes)   # Go 1.27.5
SECURENETES_SCANNERS=$PWD/adapters ./securenetes catalogue                          # every adapter passes the catalogue gate
SECURENETES_CATALOG=$PWD/intel     ./securenetes intel --tools > /dev/null           # every intel pack passes the intel gate
bash tools/check-mark.sh                                                            # every file carries the mark
```

All four exit 0 against core `main` f9981a4 (2026-12-20); with no packs here yet, the catalogue lists only the core's
31 built-in adapters.

## 🤝 Contributing (people and AI agents)

1. Read the core's [`CLAUDE.md`](https://github.com/Ideolect/Securenetes/blob/main/CLAUDE.md) and
   [`docs/adr/`](https://github.com/Ideolect/Securenetes/tree/main/docs/adr), then [`CLAUDE.md`](CLAUDE.md) here.
   They win over this README if they disagree; `main` wins over both.
2. **One adapter or one intel pack per pull request**, with the licence you read and the digest you pinned in the
   PR description, and the output of the four checks above.
3. Never mark something as covered that the core cannot read yet: use `collector:` so it shows as
   "collector needed" with its heal plan (core honesty rule).

---
<sub>Ideolect · Securenetes</sub>
