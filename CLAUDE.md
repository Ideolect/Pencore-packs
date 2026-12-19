<!-- Ideolect · Securenetes | securenetes-packs | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
# securenetes-packs: read this first

Part of Securenetes by Ideolect. The map of every repository and how they connect is `docs/REPOS.md` in
[`Ideolect/Securenetes`](https://github.com/Ideolect/Securenetes); decisions are ADRs in its `docs/adr/`.

- Every message to the founder starts with **SOLUTION:**; reply in Hinglish, short in chat, never short in the work.
- Every file carries the Ideolect · Securenetes header; `tools/check-mark.sh` (CI) enforces it.
- No secrets, keys, tokens or customer data in this repository, ever.
- Honesty: anything not run says NOT RUN; never claim something works without the command that proved it.
- Destructive actions (force-push, history rewrite, deleting data) need the founder's yes.
- A pack is YAML only. It must pass the core's own gate (CI builds the core and loads every pack); never add code here.

---
<sub>Ideolect · Securenetes</sub>
