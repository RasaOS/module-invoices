# `rasa.module.invoices` — content

What this module ships and where it installs. This file is author-time
documentation (not installed into consumer projects).

## The one-liner

The **invoice tracker**: a git-versioned register of receivable + payable
invoices — amounts, due dates, payment status — plus an aging report. A
tracker, **not** a payment rail. The money rail (charging, accounting sync)
is Connections (SA-031), design-only and unbuilt.

## What installs where

| Source | Installs to | Policy | What it is |
|---|---|---|---|
| `content/invoices-rules.md` | `.claude/invoices-rules.md` | file-replace | The spine — the Invoice record, lifecycle, aging model, the account spine, the money-rail boundary. Element-owned; refreshed on upgrade. |
| `seed/invoices-gate.md.template` | `.claude/invoices-gate.md` | skip-if-exists | **The seam** — numbering scheme, tax rules, payment terms, currency, aging buckets. Project-owned; the project fills it. |
| `seed/invoices/INVOICES.md.template` | `invoices/INVOICES.md` | skip-if-exists | The live invoice register. Project-owned; grows over the project's life. |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Connection-Contract lockfile, SHA-stamped at init. |

## What is NOT here yet

The `/invoice`, `/invoices`, `/aging` **skills** — they are the build phase.
See [`BUILD_PLAN.md`](BUILD_PLAN.md) for their contracts and the
extract-after-proof gate that holds them until a real consumer declares the
module in `requires.elements[]`.

## The shape

Toolkit module, `requires.parent_kind: [domain, orchestrator]`. Pure
Element-layer convention — no kernel engine. The money rail it *would* need
to be more than a tracker (SA-031 Connections) does not exist yet, which is
why v0.1.0 is scoped honestly as a register + aging report. Cross-refs to
`module.contracts` / `module.field-log` (via `bills_for`) and the sibling
business-ops modules (via `@acct-<slug>`) are all soft (present-if-mounted).

## See also

- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the full spec + build plan.
- `content/invoices-rules.md` — the installed spine.
- `elements/module-notes/` — the shell precedent (v0.1.0 shipped spine +
  spec + seam + ledger, skills deferred). This module follows it exactly.
- Canon `ELEMENT_CONTRACT.md` §7 — install policies. Canon Spec §6 — the
  `module` kind.
