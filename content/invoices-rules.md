# Invoices Rules

The portable invoice-tracking spine that `rasa.module.invoices` installs at
`.claude/invoices-rules.md`. It covers what this module owns, the canonical
Invoice record, the lifecycle states, the aging model, the shared
customer/account reference convention, the boundary against the money rail
and adjacent modules, and the ledger conventions. **Read this file when
recording an invoice, updating its status, running an aging report, or
asking "who owes us / who do we owe, and how overdue is it?"**

This file is **Element-owned** — it refreshes on upgrade. It deliberately
does **not** decide the things that vary per project:

- **Your numbering scheme, tax rules, payment terms, currency, and aging
  buckets.**

Those live in the project-owned **`.claude/invoices-gate.md`** (the invoices
analogue of the task module's done-gate and the releases module's
release-gate). This file references the seam; it hardcodes none of it.

## What this module owns — and what it emphatically does not

This is a **register and an aging report — a tracker, not a payment rail.**
It owns a git-versioned markdown ledger of invoices you have issued
(receivable) or received (payable), their amounts, their due dates, and
their payment status, plus the arithmetic to bucket them by how overdue
they are. That is the whole job at v0.1.0.

It **does not**:

- **Move money.** No charging a card, no ACH, no capturing a payment, no
  reconciling a bank feed. Recording that an invoice was *marked paid* is a
  ledger edit a human makes; it is not a payment.
- **Sync to an accounting or billing system.** QuickBooks, Xero, Stripe,
  a bank — any outbound call to a real financial system — is **Connections**
  (canon task **SA-031**, design-only; nothing is built). Until that lands,
  this module is a local ledger and nothing leaves the repo.
- **Price anything or run billing.** How a line item's amount is *computed*
  (rate cards, usage metering, proration, plans) is a pricing/billing
  concern that canon scopes explicitly to **Phase 9, out of current
  scope.** This module records the amount someone else decided; it does not
  derive it.

Say it plainly: of the six business-ops modules, this is the **most blocked
on things that do not yet exist.** v0.1.0 is honest about being a
receivable + payable *register* whose money rail comes later via SA-031.

## The Invoice record — canonical field set

Every invoice is one entry in the ledger. Fields (frontmatter or table
columns — the project's `invoices-gate.md` picks the exact rendering):

| Field | Meaning |
|---|---|
| `id` | Stable invoice handle, `INV-NNN` monotonic. Never reused. |
| `account` | The customer/account handle — `@acct-<slug>`. The join key (see the shared spine below). |
| `direction` | `receivable` (you issued it; they owe you) or `payable` (you received it; you owe them). |
| `number` | The invoice's own printed number, from your numbering scheme (seam-defined). Distinct from `id`. |
| `counterparty` | The other party's display name (the vendor for payable, the client for receivable). A human label, not a join key. |
| `issued_date` | When the invoice was issued. Absolute (`2026-07-05`). |
| `due_date` | When payment is due. Drives aging. Absolute. |
| `amount` | The invoice total. A number the module records, never computes (pricing is out of scope). |
| `currency` | ISO code (`USD`, `EUR`). Default in the seam; per-invoice override allowed. |
| `tax` | Tax portion of the total, if tracked. Tax *rules* live in the seam; the recorded number lives here. |
| `status` | Lifecycle state (see below). |
| `bills_for` | **Soft ref** — what this invoice is for: a contract id (`rasa.module.contracts`), one or more visit ids (`rasa.module.field-log`), or freeform text. Degrades to a plain string when neither sibling is mounted. |
| `paid_date` | When it was marked paid (or last partial payment). Absolute. Empty until paid. |
| `paid_amount` | How much has been recorded paid. Enables `partial`. Empty/0 until a payment is recorded. |
| `notes` | Freeform. Context, dispute notes, terms, links. |

`amount − paid_amount` is the **outstanding balance** — the number every
aging report sums. The module computes that difference; it does not compute
`amount` itself.

## Lifecycle — the states

An invoice moves through a small, honest state machine:

```
draft ──▶ sent / received ──▶ paid
                    │  ├──▶ partial ──▶ paid
                    │  └──▶ overdue ──▶ paid
                    └──▶ void
```

| Status | Meaning |
|---|---|
| `draft` | Recorded but not yet issued/sent. Not counted in aging. |
| `sent` | Issued to the counterparty (receivable direction). Awaiting payment. |
| `received` | Logged as owed by us (payable direction). Awaiting our payment. |
| `partial` | Some payment recorded (`paid_amount` > 0 and < `amount`). Still has an outstanding balance. |
| `overdue` | Past `due_date` with a non-zero outstanding balance. A **derived** view (see below), also settable explicitly. |
| `paid` | `paid_amount` >= `amount`. Fully settled. `paid_date` set. |
| `void` | Cancelled / superseded / written off. Recorded, not deleted. Excluded from aging. |

Rules:

- **`sent` vs `received` is `direction`, not two lifecycles.** A receivable
  becomes `sent`; a payable becomes `received`. Both mean the same thing:
  issued and awaiting settlement.
- **`overdue` is primarily derived.** An invoice in `sent`/`received`/`partial`
  whose `due_date` has passed and whose outstanding balance is non-zero is
  *overdue* for reporting purposes, whether or not its stored `status` says
  so. The aging report computes this; a project may also set the status
  explicitly (e.g. after a dunning notice). Do not let a stale stored
  `status` hide a genuinely overdue balance.
- **Never delete — void.** A cancelled or written-off invoice becomes
  `void`, it is not removed. The ledger is a record; the record survives.
- **`paid` is a ledger fact, not a payment.** Marking `paid` records that
  money moved *somewhere else* (a bank, a check, Stripe). This module does
  not move it. See the boundary below.

## Aging — the one real computation

The aging report groups every invoice with a non-zero outstanding balance
by how far past `due_date` it is, into buckets. Default buckets (the seam
overrides):

```
current  ·  1–30  ·  31–60  ·  61–90  ·  90+   (days past due)
```

- `receivable` aging answers **"who owes us, and how late?"** (accounts
  receivable). `payable` aging answers **"what do we owe, and how late?"**
  (accounts payable). Report each direction separately — netting them is a
  project choice, not a default.
- Buckets are **seam-defined** (`invoices-gate.md`) because "current",
  "30/60/90", and net-terms differ per business. The default above is a
  starting point, not a mandate.
- `draft` and `void` invoices are excluded. `paid` invoices drop out
  (zero balance). `partial` invoices age on their *remaining* balance.

## Customer / Account reference (shared spine)

> **Customer / Account reference (shared spine).** Every record this module
> owns references its customer by a stable **account handle**:
> `account: @acct-<slug>` in the record's frontmatter (for example
> `@acct-acme`). The handle is an opaque, stable join key. This module **never
> invents or mutates the account's own record** — the account's name,
> contacts, address, and billing details live on the **account hub**, which
> RasaOS does not yet have as a first-class primitive (tracked as canon task
> **SA-032 — engagement-hub primitive**). Until the hub lands, treat the
> handle as the join key and, if a project-owned account ledger is mounted,
> resolve display names from it; **do not seed a competing accounts registry
> here.** Every sibling business-ops module (`leads`, `schedule`, `contracts`,
> `invoices`, `field-log`) uses this same `@acct-<slug>` handle, so records
> join across modules today by shared key and refactor to the canonical hub
> FK — with no change to the records themselves — when SA-032 resolves.

For invoices specifically: `counterparty` is a human display label, and
`account` is the join key. When SA-032's hub exists, `counterparty` becomes
a resolved lookup off `account`; today it is recorded alongside so the
ledger reads cleanly on its own.

## The boundary — money movement and accounting sync (read before you reach for the wrong tool)

This module and a real financial system are **different things**, and
conflating them is the failure mode:

- **This module (`invoices`)** = a local, git-versioned *record* of what is
  owed and what has been paid. Its unit is an *invoice with a status*. It
  answers "what is outstanding, and how overdue?" It never talks to a bank
  or a card processor.
- **The money rail** = actually charging, capturing, or reconciling a
  payment, and syncing state to QuickBooks / Xero / Stripe. That is
  **Connections (SA-031)** — southbound kernel → external systems, **design
  only, nothing built.** When it lands, this module's ledger becomes the
  *source of truth* a connection *syncs*; the connection is not this
  module's job.

Rule of thumb:

- Recording that an invoice exists, is due, or was marked paid → **here.**
- Making a card actually charge, or pushing the paid status into
  QuickBooks → **SA-031 (does not exist yet).**
- Computing what the amount *should be* from a rate card → **Phase 9
  pricing/billing (out of scope).**

This module never writes to any external system. The cross-references are
soft; the money rail is a future dependency, not a present one.

## Soft cross-references (degrade gracefully)

This module stands alone, but plays well with siblings when mounted:

- **`rasa.module.contracts`** — an invoice's `bills_for` may point at a
  contract id (a retainer, an SOW). Present-if-mounted; degrades to
  freeform text.
- **`rasa.module.field-log`** — an invoice may bill for one or more logged
  visits (`bills_for: [visit-ids]`). Present-if-mounted; degrades to text.
- **The other business-ops modules** (`leads`, `schedule`) join by the
  shared `@acct-<slug>` handle. Present-if-mounted.
- **Connections (SA-031)** — the future money rail + accounting sync. A
  *future* dependency, deliberately not present. Never hardened into
  `requires.elements[]`.

Do **not** harden any of these into a `requires.elements[]` dependency.

## Ledger conventions

- One `invoices/INVOICES.md`, git-versioned, project-owned (seeded
  skip-if-exists). Receivable and payable both live in it, distinguished by
  `direction` — one register, two directions.
- Markdown, human-first. A table or per-invoice frontmatter is fine, but the
  ledger must read cleanly top-to-bottom to a person: the recall path is a
  human reading the register, not a query.
- `INV-NNN` monotonic; never reuse a number. Dates absolute (`2026-07-05`),
  never relative.
- Never delete — `void` instead. Supersede, don't rewrite history: a
  reissued invoice is a new `INV-NNN` that references the voided one in
  `notes`.
- Amounts are recorded, never computed. Outstanding balance
  (`amount − paid_amount`) is the one number the module derives.

## The seam — `.claude/invoices-gate.md`

The one thing that varies per project. It holds:

1. **Numbering scheme** — how `number` is formatted (prefix, sequence,
   per-year reset).
2. **Tax rules** — the tax rate(s) and how `tax` is derived, if at all.
3. **Payment terms** — default net terms (net-15, net-30, due-on-receipt)
   that set `due_date` from `issued_date`.
4. **Currency** — the project's default currency.
5. **Aging buckets** — the day ranges the aging report groups by.

`/aging` and `/invoice` read the seam. Ships with honest defaults +
commented examples; the project fills it. It is deliberately **not** where
money moves — that is SA-031, and it does not exist.
