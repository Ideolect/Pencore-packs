<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
# Intel packs

Each file is one pack in the core's intel format (`pack:`, `domain:`, `collector:`, `techniques:`, tools and heal
layers). The core refuses a pack that leaves any tool or technique without a heal plan.

| Pack | Covers | Collector it waits for |
|---|---|---|
| `active-directory.yaml` | Kerberos ticket abuse, AD CS and certificate authentication, delegation, replication, domain accounts and Group Policy attack paths | PingCastle / ADRecon / BloodHound export import |
| `ai-applications.yaml` | Prompt and retrieval injection, agent tool execution, model-serving supply chain, AI connectors, exposed credentials and data collection | AI application and model-gateway audit telemetry |
| `cloud-azure.yaml` | Azure VM, disk, snapshot, Run Command, cloud API and regional deployment attack paths | Azure collector (core T21) |
| `cloud-gcp.yaml` | GCP compute configuration, IAM, service-account, serverless, secret and cloud-discovery attack paths | GCP collector (core T20) |
| `email-phishing.yaml` | Phishing delivery, malicious user actions, mailbox collection, forwarding rules, delegate access, BEC and sender-domain abuse | Email and SaaS identity audit telemetry |
| `identity-saas.yaml` | Entra ID, Okta, Google Workspace, Microsoft 365 and GitHub identity, session, federation, group, role and repository attack paths | SaaS and identity collector (core N5) |
| `impact-ransomware.yaml` | Data staging, archiving, exfiltration, command and control, service stops, recovery inhibition, encryption and wiping | Host, backup and network telemetry |

`SOURCES.md` records the pinned ATT&CK release, licence and verification method. A pack's `collector:` line means
that detection still waits for that telemetry; the heal plan is present but the domain is not described as covered.

---
<sub>Ideolect · Securenetes</sub>
