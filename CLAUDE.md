# CLAUDE.md — `rasa.module.invoices`

> **Who you are (SA-025).** `rasa.module.invoices` — the RasaOS module for invoices. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.


Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `~/rAI/rasa-os/CLAUDE.md`
(the `rasa.tenant.rasaos` tenant's contract); does not override them.

## What you are when you're in this folder

You are working on **`rasa.module.invoices`** — a `module`-kind
business-ops Element (toolkit shape), mountable into any `domain` or
`orchestrator`.

It is a portable **invoice tracker**: a git-versioned register of
receivable + payable invoices (amounts, due dates, payment status) plus an
aging report. It ships the spine (`content/invoices-rules.md`) — the
Invoice record, the `draft → sent/received → (paid | partial | overdue |
void)` lifecycle, the aging arithmetic, the ledger conventions — and
delegates the five per-project rules (numbering, tax, terms, currency,
aging buckets) to a project-owned `.claude/invoices-gate.md` seam.

**It is a tracker, not a payment rail — and the most blocked of the six
business-ops modules.** Money movement + accounting sync
(QuickBooks/Xero/Stripe) are **Connections (SA-031)**, design-only and
unbuilt. Pricing/billing is **Phase-9 out-of-scope**. The account hub is
unbuilt **SA-032**. v0.1.0 does not pretend otherwise. Do not add a
money-move, charge, or sync command anywhere in this Element — that surface
does not exist yet.

### The account spine

Every record references its customer by a stable handle
`account: @acct-<slug>` — the same join key every sibling business-ops
module (`leads`, `schedule`, `contracts`, `field-log`) uses. This module
**never invents or mutates the account's own record**; that belongs on the
not-yet-built account hub (SA-032). Do not seed a competing accounts
registry here. `bills_for` is a **soft** ref to `rasa.module.contracts` /
`rasa.module.field-log` — never hardened into `requires.elements[]`.

### Skills are deferred (extract-after-proof)

The `/invoice`, `/invoices`, and `/aging` skills are the build phase
(`content/BUILD_PLAN.md` M-1..M-3), deliberately **not** authored at
v0.1.0. They are held until a real consumer declares this module in its
`requires.elements[]`, per the `module.tasks` / `module.notes` precedent.
Do not author `content/skills/` ahead of that consumer.

## Status

**v0.1.0 — initial shell.** Spine + spec + adapter seam + ledger template.
No skills. See CHANGELOG.md.

## Source of truth

- **`~/rAI/rasa-os/canon/`** — authoritative for every architectural
  decision (Spec §6 defines the `module` kind). Canon wins.
- **`elements/domain-core/`** — the template this Element forked
  from. Shape questions go there, not here.
- **`rasa.json`** — this Element's formal declaration.
- **`~/rAI/rasa-os/elements/REGISTRY.md`** — the live workspace snapshot.

## Don'ts

- **You are NOT the template.** If this contract ever describes
  `domain-core` (or any other Element), the template-CLAUDE.md
  drift class is back — flag it.
- **Don't author content ahead of the authoring phase** without the user
  driving.
- **Don't `bin/init` this Element into itself.** `content/` is the
  source (workspace rule).
- **Don't push to GitHub from the Cowork sandbox.** Local commit + tag;
  the user pushes (workspace rule).

## How a version bump works

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry,
run `bin/check-manifest`, commit + tag `v<version>`. Update
`~/rAI/rasa-os/elements/REGISTRY.md` +
`~/rAI/rasa-os/elements/CHANGELOG.md` (track #2).
