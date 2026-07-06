# `rasa.module.invoices` — Specification & Build Plan

**Status:** v0.1.0 = spine + spec + seam + ledger template. The skills are
the build phase (M-1..M-3 below), deliberately gated per extract-after-proof.

This is the author-time specification. The installed spine is
`content/invoices-rules.md`; this file is the design record behind it.

---

## Why this module exists

Every business-ops vertical eventually needs to answer two questions: **who
owes us and how overdue are they** (accounts receivable), and **what do we
owe and how overdue is that** (accounts payable). Today that lives in a
spreadsheet or a full accounting package. This module distills the *tracking*
half — a git-versioned register + an aging report — into a portable,
mountable Element, deliberately stopping short of the *money-movement* half,
which does not yet have a home in the substrate.

It is one of six sibling business-ops modules (`leads`, `schedule`,
`contracts`, `invoices`, `field-log`) built to a shared spec and joined by a
shared account handle. It is, by a wide margin, **the most blocked of the
six** — see the honest-scope section.

## Non-goals (hard boundaries)

- **Not a payment rail.** No charging, capturing, ACH, card processing, or
  bank reconciliation. Recording that an invoice was *marked paid* is a
  human ledger edit, not a payment. Money movement is **Connections
  (SA-031)**, which is **design-only — nothing is built.**
- **Not an accounting-system sync.** No outbound calls to QuickBooks, Xero,
  Stripe, or a bank. Also SA-031. When SA-031 lands, this module's ledger is
  the *source* a connection syncs; the connection is not this module's job.
- **Not a pricing or billing engine.** How an amount is *computed* (rate
  cards, metering, proration, plans) is a pricing/billing concern canon
  scopes explicitly to **Phase 9, out of current scope.** This module
  records the amount; it never derives it.
- **Not the account hub.** It references accounts by `@acct-<slug>` and never
  invents or mutates the account's own record. The hub is **SA-032**, also
  not yet built.

## Where it sits in the blocked stack (honest)

Three things this module would want, in ascending order of "does it exist":

| Wanted | Canon reference | State |
|---|---|---|
| An account hub to resolve `@acct-<slug>` | SA-032 — engagement-hub primitive | Not built (design task) |
| A money rail (charge/capture/reconcile) | SA-031 — Connections (southbound) | **Design-only, nothing built** |
| Pricing/billing to compute amounts | Phase 9 | Explicitly out of current scope |

None of the three exists. v0.1.0 therefore ships what *can* stand alone
today: a register you edit by hand and an aging report the module computes.
That is real, useful, and honest — but it is a tracker, and the prompt-level
framing is exactly right: **the rail comes later via SA-031.**

---

## Entity model

One project-owned ledger + one project-owned seam.

### `invoices/INVOICES.md` (the register) — the load-bearing ledger

Append-as-you-go, human-readable. One entry per invoice. Receivable and
payable both live here, distinguished by `direction`. Canonical fields:

| Field | Type | Notes |
|---|---|---|
| `id` | `INV-NNN` | Monotonic, never reused. |
| `account` | `@acct-<slug>` | The join key (shared spine). |
| `direction` | `receivable` \| `payable` | Who owes whom. |
| `number` | string | Printed invoice number, from the seam's numbering scheme. |
| `counterparty` | string | Display label for the other party. |
| `issued_date` | date | Absolute. |
| `due_date` | date | Absolute. Drives aging. |
| `amount` | number | Recorded, never computed. |
| `currency` | ISO code | Seam default; per-invoice override allowed. |
| `tax` | number | Recorded; tax *rules* live in the seam. |
| `status` | enum | `draft`\|`sent`\|`received`\|`partial`\|`overdue`\|`paid`\|`void`. |
| `bills_for` | soft ref | contract id / visit ids / freeform. |
| `paid_date` | date | Absolute. Empty until paid. |
| `paid_amount` | number | Enables `partial`. |
| `notes` | string | Freeform. |

Derived, not stored: **outstanding balance = `amount − paid_amount`**. That
is the single number every aging report sums.

### `.claude/invoices-gate.md` (the seam) — the one per-project thing

See "The adapter seam" below.

---

## Lifecycle

```
draft ──▶ sent / received ──▶ paid
                    │  ├──▶ partial ──▶ paid
                    │  └──▶ overdue ──▶ paid
                    └──▶ void
```

- `sent` (receivable) and `received` (payable) are the same lifecycle stage
  seen from the two `direction`s: issued, awaiting settlement.
- `overdue` is **primarily derived** — past `due_date` with a non-zero
  balance — computed by the aging report regardless of stored `status`, and
  also settable explicitly (e.g. post-dunning).
- `paid` when `paid_amount >= amount`. `void` for cancelled/written-off;
  never delete.

Full state table + rules in `content/invoices-rules.md`.

---

## The adapter seam — `.claude/invoices-gate.md`

The crux of per-project variation, mirroring `module.releases`'
release-gate and `module.notes`' notes-canon. It holds the five things that
genuinely vary per business:

1. **Numbering scheme** — how `number` is formatted (prefix, sequence,
   per-year reset).
2. **Tax rules** — the tax rate(s) and how `tax` is derived, if at all.
3. **Payment terms** — default net terms (net-15/30, due-on-receipt) that
   set `due_date` from `issued_date`.
4. **Currency** — the project's default.
5. **Aging buckets** — the day ranges the report groups by (a plumber's
   "30/60/90" is not a SaaS's "current/net-terms").

Why a seam and not fixed logic: numbering, tax, terms, and aging windows are
exactly the parts that differ per jurisdiction and per business model — the
vertical moat. The horizontal core is *the register + the aging arithmetic*;
the vertical part is *the rules that shape the numbers*. This is the same
seam pattern as every other business-ops module.

The seam deliberately does **not** hold a deploy or money-move command —
because there is nothing to move money *to* yet. That is SA-031, and when it
exists it will be its own connection surface, not a line in this seam.

---

## Skills (the build phase — M-1..M-3) — DEFERRED

Three skills, MVP-scoped. **None are authored at v0.1.0.** They are thin
drivers over the ledger + seam; the discipline lives in `invoices-rules.md`,
not duplicated per skill. Listed here as milestones only.

### M-1 — `/invoice` (add / update)
- **`/invoice <...>`** — record a new invoice (assign next `INV-NNN`, read
  the seam for numbering/terms/currency/tax defaults, set `due_date` from
  terms) or update an existing one (mark `sent`/`received`, record a payment
  → set `paid_amount`/`paid_date`, transition to `partial`/`paid`, or
  `void`). Never moves money — recording a payment is a ledger edit.

### M-2 — `/invoices` (register view)
- **`/invoices [receivable|payable|open|paid|overdue|account @acct-<slug>]`**
  — read/filter the register. Default: open invoices both directions with
  outstanding balances. Read-only.

### M-3 — `/aging` (overdue report)
- **`/aging [receivable|payable]`** — the one real computation: bucket every
  invoice with a non-zero outstanding balance by days past `due_date`, using
  the seam's buckets. Reports each direction separately. Read-only.

**Style/quality bar (when built):** match `module.ingest` / `module.releases`
SKILL.md files — a crisp operation list, honest hard-stops (e.g. `/invoice`
warns, does not charge), no invented plumbing. Fan-out plan: author
`/invoice` as the reference skill, then `/invoices` + `/aging` in parallel.

---

## Soft cross-references

- **`rasa.module.contracts`** — `bills_for` → a contract id. Present-if-mounted.
- **`rasa.module.field-log`** — `bills_for` → visit ids. Present-if-mounted.
- **`leads` / `schedule`** — join by `@acct-<slug>`. Present-if-mounted.
- **Connections (SA-031)** — the *future* money rail + accounting sync. A
  future dependency, deliberately absent. Never `requires.elements[]`.

None hardened into a dependency.

---

## HONEST SCOPE / deferred

- **v0.1.0 is a tracker + aging report — nothing else.** Register you edit
  by hand + the aging arithmetic. No skills, no money movement, no sync.
- **The skills (M-1..M-3) are gated** per the `module.tasks` /
  `module.notes` extract-after-proof precedent: held until **one real
  consumer** adds `rasa.module.invoices` to its `requires.elements[]`.
  Building them before a consumer exists would repeat the
  premature-abstraction trap the substrate has learned to avoid.
- **This is the most blocked of the six business-ops modules.** Its natural
  next step (actually collecting/paying, syncing to an accounting system) is
  **entirely** on the unbuilt SA-031 Connections track. Pricing is Phase-9
  out-of-scope. The account hub is unbuilt SA-032. v0.1.0 does not pretend
  otherwise — it ships the honest, standalone-today slice and stops.

---

## Version plan

- **v0.1.0 (this)** — spine (`invoices-rules.md`) + spec (this file) + seam
  template + ledger template. No skills.
- **v0.2.0** — M-1..M-3 skills authored, once a real consumer declares the
  module. `bin/init` smoke-tested into that consumer.
- **Later, blocked on SA-031** — any money-movement or accounting-sync
  capability. Not a version we can plan until Connections exists.
- **v1.0.0** — the seam format + register shape locked after the tracker has
  run through at least one real vertical unchanged.
