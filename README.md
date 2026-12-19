<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
# securenetes-packs

Adapter and intel packs for [Securenetes](https://github.com/Ideolect/Securenetes), released on their own
schedule so a new tool or technique does not wait for a core release. YAML only, Apache-2.0.

## Layout

| Folder | Loaded by the core through | Format |
|---|---|---|
| `adapters/<domain>/*.yaml` | `SECURENETES_SCANNERS` | the core's catalogue format (`scanners:` list), checked by the same gate: pinned digest, licence allow-list, outcome, target and egress rules |
| `intel/*.yaml` | `SECURENETES_CATALOG` | the core's intel pack format: techniques, attack tools and heal layers |

## Use

```sh
git clone https://github.com/Ideolect/securenetes-packs
SECURENETES_SCANNERS=$PWD/securenetes-packs/adapters securenetes catalogue
SECURENETES_CATALOG=$PWD/securenetes-packs/intel securenetes intel --tools
```

## Rules for a new pack

1. One adapter or one intel pack per pull request.
2. The adapter follows the contract in the core's `08-ADAPTERS-EVERYWHERE` rules: image pinned by digest, licence
   read at pin time, recorded output with a clean twin in the core's tests, network rule, outcome.
3. CI builds the core from `main` and loads every pack. A pack the core refuses does not merge.

## Status

Empty: the first packs move here when the core catalogue passes about 50 adapters (`docs/REPOS.md` in the core).
Signed packs (so the core loads only packs Ideolect signed) are planned and NOT built yet.

Known gap in the core: an intel pack file with no techniques or tools loads as an empty pack instead of being
refused. Until the core refuses it, review intel packs by hand.

---
<sub>Ideolect · Securenetes</sub>
