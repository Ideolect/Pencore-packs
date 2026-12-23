<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Pencore Packs

**A new attack appears in the morning. By evening Pencore can use it, stop it and explain it, without a line of new code.**

[![check](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml/badge.svg)](https://github.com/Ideolect/securenetes-packs/actions/workflows/check.yml)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4)](LICENSE)
[![Built in: YAML](https://img.shields.io/badge/built_in-YAML-0b7a65)](#built-as)
[![Platform: Pencore](https://img.shields.io/badge/platform-Pencore-07090a)](https://github.com/Ideolect/Securenetes)

</div>

> [!TIP]
> **SOLUTION:** to teach Pencore a new tool or technique, add one YAML file here. CI builds the platform and loads
> your file through its own gate. If the gate refuses it, it does not merge.

[Pencore](https://github.com/Ideolect/Securenetes) is one cyber security platform against every attack: it breaks in the way an attacker would, inside
an isolated sandbox, proves it, and says how far an attacker gets. This repository is how it keeps growing faster than
any one team could build it.

> [!NOTE]
> Pencore is the new name of Securenetes. Repositories, commands and environment variables are still called
> `securenetes`, so everything below works exactly as written.

## What is in here

| Pack | The attacker it answers |
|---|---|
| [`active-directory`](intel/active-directory.yaml) | takes one Windows account and ends as domain admin |
| [`cloud-azure`](intel/cloud-azure.yaml) · [`cloud-gcp`](intel/cloud-gcp.yaml) | turns one cloud identity into the whole tenant or organisation |
| [`identity-saas`](intel/identity-saas.yaml) | logs in instead of breaking in |
| [`email-phishing`](intel/email-phishing.yaml) | starts with a person, not a port |
| [`ai-applications`](intel/ai-applications.yaml) | attacks the model, its tools and its data |
| [`impact-ransomware`](intel/impact-ransomware.yaml) | encrypts, deletes and asks for money |

Each pack maps the attacker's real tools to MITRE ATT&CK, and says what prevents and what detects each technique.
Pencore itself never carries out a defence. Where it cannot read an area yet, the pack names the collector it needs,
and the report says `collector needed` instead of calling the area safe.

## Two kinds of pack

```mermaid
flowchart LR
  A["adapters/DOMAIN/*.yaml<br/>a strong open-source tool"] --> G1["catalogue gate<br/>digest · licence · reach · outcome"]
  I["intel/*.yaml<br/>tools → ATT&CK"] --> G2["intel gate<br/>every tool names its techniques"]
  G1 --> E["adapter engine<br/>runs it in the sandbox, merges, proves"]
  G2 --> K["what is open here,<br/>and to which attacker tools"]
  E --> H["proven bug + the attacker's reason"]
  K --> H
```

## What the gate refuses

| Refused | Because |
|---|---|
| an attack tool with no ATT&CK technique | nobody could say what it does |
| a technique with no **prevent** layer | a bug nobody knows how to close is only bad news |
| a `respond` step without `approval` | it would describe something destructive as automatic |
| an image without a `@sha256` digest | the tool that runs must be the tool that was reviewed |
| a licence off the allow-list | the open core stays clean to ship |
| an adapter with no `outcome` field | the catalogue schema still requires it; Pencore never acts on it |
| an empty or misspelt pack | it fails closed, never "loaded with 0" |

## Check it (the same as CI)

```sh
git clone --depth 1 https://github.com/Ideolect/Securenetes core
(cd core && CGO_ENABLED=0 go build -trimpath -o ../securenetes ./cmd/securenetes)
SECURENETES_SCANNERS=$PWD/adapters ./securenetes catalogue                  # every adapter passes the gate
SECURENETES_CATALOG=$PWD/intel     ./securenetes intel --tools > /dev/null  # every intel pack passes the gate
bash tools/check-mark.sh                                                    # every file carries the Ideolect mark
```

To use these packs on your own install, point the same two variables at your clone.

## Built as

YAML only: packs are data, not code. The format is defined by the platform, in `internal/scanners/catalog/` and
`internal/intel/catalog/` of the [core repository](https://github.com/Ideolect/Securenetes). Sources and the pinned ATT&CK release are in
[`intel/SOURCES.md`](intel/SOURCES.md).

## For build agents

- Look for the strongest tool the community already has. Your job is to connect it, not to copy it.
- Bring the attack **and** what prevents and detects it. A pack with only one of them is half a pack.
- One adapter or one intel pack per pull request, with the licence you read, the digest you pinned, a real recorded
  run and the output of the checks above.
- Read the core's [`CLAUDE.md`](https://github.com/Ideolect/Securenetes/blob/main/CLAUDE.md), then [`CLAUDE.md`](CLAUDE.md) here.

## Licence and contact

Apache License 2.0: [LICENSE](LICENSE). Part of [Pencore](https://github.com/Ideolect/Securenetes) by
[Ideolect](https://github.com/Ideolect) · [mhdali@storive.in](mailto:mhdali@storive.in)

---
<sub>Ideolect · Securenetes</sub>
