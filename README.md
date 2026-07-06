# Rasa · Module · Invoices

**Canonical name:** `rasa.module.invoices`
**Repo / folder:** `module-invoices`
**Kind:** `module` (canon Spec §6)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (initial shell)
**Status:** v0.1.0 shell — spine + spec + adapter seam + ledger template.
Skills deferred to a build phase (extract-after-proof).

## What this is

A portable **invoice tracker** — a git-versioned register of the invoices
you have issued (**receivable**) and received (**payable**), with amounts,
due dates, payment status, and an **aging report** that buckets outstanding
balances by how overdue they are. Mountable into any `domain` or
`orchestrator`.

It is, deliberately, **a tracker — not a payment rail.** It records what is
owed and what has been paid; it never moves money.

## The record it owns

One **Invoice** per entry in `invoices/INVOICES.md`:

`id` · `account` (`@acct-<slug>`) · `direction` (receivable | payable) ·
`number` · `counterparty` · `issued_date` · `due_date` · `amount` ·
`currency` · `tax` · `status` · `bills_for` (soft ref) · `paid_date` ·
`paid_amount` · `notes`.

Lifecycle: `draft → sent/received → (paid | partial | overdue | void)`.
Outstanding balance = `amount − paid_amount` — the number the aging report
sums.

## The honest boundary (read this)

This is the **most blocked of the six business-ops modules.** Everything
past "track it" waits on things that do not yet exist:

- **Money movement** (charge / capture / reconcile) and **accounting sync**
  (QuickBooks / Xero / Stripe / a bank) → **Connections (SA-031)**,
  design-only, **nothing built.**
- **Pricing / billing** that would *compute* an amount → **Phase 9**,
  explicitly out of current scope.
- **The account hub** that `@acct-<slug>` resolves to → **SA-032**, unbuilt.

v0.1.0 ships the honest, standalone-today slice — a register you edit and an
aging report the module computes — and stops. The rail comes later via
SA-031.

## Element-owned vs project-owned

| File | Owner | Installs to | Policy |
|---|---|---|---|
| `content/invoices-rules.md` | Element | `.claude/invoices-rules.md` | file-replace (refreshes on upgrade) |
| `content/README.md`, `content/BUILD_PLAN.md` | Element | author-time docs | opt-in (not installed) |
| `seed/invoices-gate.md.template` | Project | `.claude/invoices-gate.md` | skip-if-exists |
| `seed/invoices/INVOICES.md.template` | Project | `invoices/INVOICES.md` | skip-if-exists |
| `seed/rasa.lock.json.template` | Project | `.claude/rasa.lock.json` | init-only-with-sha |

The **spine** (rules) is Element-owned and refreshes on upgrade. The **seam**
(`invoices-gate.md`: numbering, tax, terms, currency, aging buckets) and the
**register** are project-owned and never overwritten.

## The account spine

Every record references its customer by a stable account handle
`account: @acct-<slug>`, the same join key every sibling business-ops module
(`leads`, `schedule`, `contracts`, `field-log`) uses. This module never
invents or mutates the account's own record — that belongs on the not-yet-
built account hub (**SA-032**). Records join across modules today by shared
key; they refactor to the canonical hub FK unchanged when SA-032 resolves.

## Skills deferred to build phase

The `/invoice` (add/update), `/invoices` (register view), and `/aging`
(overdue report) skills are **not** in v0.1.0. They are the build phase
(`content/BUILD_PLAN.md` M-1..M-3), held per the RasaOS extract-after-proof
precedent until a real consumer declares this module in
`requires.elements[]`.

## See also

- `~/rAI/rasa-os/elements/module-notes/` — the shell precedent this module
  follows (v0.1.0 = spine + spec + seam + ledger, skills deferred).
- Canon Spec §6 — the `module` kind. `ELEMENT_CONTRACT.md` §7 — install
  policies.
- `~/rAI/rasa-os/elements/REGISTRY.md` — register this Element here on first
  ship.
