<!-- Ideolect · Pencore | pencore-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
# Sources

## ATT&CK Enterprise

- Release: ATT&CK version 20.1 (`v20.1`), published 5 November 2026.
- Bundle: <https://github.com/mitre-attack/attack-stix-data/releases/download/v20.1/enterprise-attack.json>
- Release page: <https://github.com/mitre-attack/attack-stix-data/releases/tag/v20.1>
- Tag object: `fe094cfc533102f8eed3acefd89bb38a96fdf2c1`; peeled commit
  `f59b03ecf828579d5f9e93683ce25b7e2e5fd9d7`.
- SHA-256: `539a843a7b53ed9749740b2123dddae3726b1a4831841c32aca740b011b910b5`.
- Date read: 21 December 2026.
- Licence: MITRE's non-exclusive, royalty-free ATT&CK licence, read at
  <https://github.com/mitre-attack/attack-stix-data/blob/v20.1/LICENSE.txt>. It permits research, development and
  commercial use provided the copyright designation and licence are reproduced. The required notice is:
  "© 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation."

The bundle itself is not copied into this repository. Only technique ids, exact names and tactic labels are used;
the approach and detection prose is written for these packs.

## How ids and names were verified

A throwaway Python verification script outside this repository read the release bundle and every pack in this
folder. For every technique it checked that the `attack-pattern` exists in the bundle, has the matching
`mitre-attack` external id, is not revoked, is not deprecated, and that the pack's `name` equals the bundle's `name`
exactly. It also checked that the id is absent from the core's built-in technique list, that no id is repeated in
these packs, that every technique has a tactic, approach and detect source, that every heal list has a prevent layer,
that every respond step has `approval`, and that every attack-tool mapping resolves. The final local result was:

```text
techniques=86 unique=86
PASS: all technique ids, names, tactics, approaches, detects, heal layers, tools and mappings verified
```

The same check deliberately inspected revoked ids during source review. `T1562.007` (Disable or Modify Cloud
Firewall) and `T1672` (Email Spoofing) are revoked in this release and are not used. `T1585.002` (Create Accounts:
Email Accounts) was checked as a candidate but not used.

## Core catalogue baseline

The core's 89 built-in technique ids were extracted from core commit
`1e732a8378169635efd02985adb6c5bf1e134583` (`internal/intel/data/intel.json` and `internal/intel/catalog/*.yaml`).
Only ids absent from that baseline are declared by these packs. The loader skips ids it already knows, so repeating
a core id would add no knowledge and is avoided.

## AI framework choice

The AI pack uses the closest ATT&CK Enterprise techniques, not ATLAS `AML.T…` ids. No ATLAS release is pinned here.
This keeps the core's ATT&CK views unambiguous. The PR records the open owner decision about whether a future AI view
should display ATLAS ids separately.

## Tool and control sources

Attack-tool URLs point to their upstream public repositories, and HTTP 200 was observed for each on 21 December 2026.
Heal-control links also returned HTTP 200 where the vendor permits automated requests; CISA blocks the local HTTP
client with 403, and those pages were read through a browser fetch instead. Every heal control links to the vendor or
project documentation named in its `heal_tools` entry. Detection statements name the telemetry source (for example Azure Activity Log, GCP Cloud Audit
Logs, identity-provider sign-in logs, Windows Security events, mailbox audit logs, EDR, proxy and backup logs), not a
claim that a collector already reads it. The `collector:` line on each pack states what remains needed.

---
<sub>Ideolect · Pencore</sub>
## Signed packs

Every `*.yaml` in this folder has a detached Ed25519 sidecar (`<file>.yaml.sig`, for example
`cloud-gcp.yaml.sig`). The sidecar is itself a small YAML document with the Ideolect mark: it records the
signed file's name, byte count and SHA-256, the key id and the signature. The signed bytes are the YAML
encoding of those fields (the mark comment is not signed). The core checks the sidecar before it loads the
pack; an unsigned, edited, renamed or unknown-key pack is refused before any command runs. The sidecar is a
signature, not a pack: the loader's `*.yaml` glob never matches `*.yaml.sig`.

The private key belongs to the founder's signing ceremony. The sidecars committed here are made with the
public **test** key kept in the core repository's `internal/pack/testdata/`, so the check can be exercised end
to end in a development build; a release build trusts only the founder's compiled-in key and refuses them.
Real signatures are made with the core's `pencore packs sign PACK.yaml --key SEED.b64` once that key exists.
The signer lives in the core (`internal/pack/verify.go`), not here: this repository stays YAML only.
