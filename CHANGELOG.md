# CHANGELOG — `rasa.module.invoices`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.3 — 2026-07-09

### Element identity layer (canon SA-025)

- Added `rasa.identity` ("the RasaOS module for invoices"); `bin/init` generates `.claude/rasa-identity.md` from it every install + stamps project-owned `.claude/rasa-deployment.md`; ships `/whoami`; CLAUDE.md "Who you are" header.

## 0.1.2 — 2026-07-09

### Added generic `/sync` + `/promote` + `/kit`-aware `bin/init` (canon SA-024)

- `bin/init` now clones the Element source into `<project>/kit/<element>/`; `/sync` smart-pulls upstream, `/promote` smart-pushes local edits back upstream (both directory-mirror → installed into consumers).

## 0.1.1 — 2026-07-09

### `parent_kind` → `[domain, tenant]` (canon SA-023)

- The `orchestrator` kind was folded into `tenant`; this module now mounts into a tenant or a domain (`requires.parent_kind: ["domain", "tenant"]`, was `["domain", "orchestrator"]`).

## 0.1.0 — initial shell (2026-07-05)

The first cut: a clean, honest **shell** — spine + specification + adapter
seam + live-ledger template. No skills (they are the build phase, deferred
per the RasaOS extract-after-proof precedent).

### Ships

- **`content/invoices-rules.md`** — the portable spine: the Invoice record
  and its canonical field set, the `draft → sent/received → (paid | partial
  | overdue | void)` lifecycle, the outstanding-balance + aging model, the
  shared `@acct-<slug>` account convention, the money-rail (SA-031)
  boundary, and the ledger conventions. Element-owned (file-replace).
- **`content/BUILD_PLAN.md`** — the v0.1.0 specification: entity model,
  lifecycle, the `invoices-gate` seam, the deferred `/invoice` + `/invoices`
  + `/aging` skills as milestones M-1..M-3, the soft cross-references, and an
  explicit honest-scope section naming what is blocked.
- **`content/README.md`** — what the module ships and where it installs.
- **`seed/invoices-gate.md.template`** — the project-owned adapter seam: the
  five things that vary per business (numbering scheme, tax rules, payment
  terms, currency, aging buckets). Honest defaults + commented examples;
  placeholder-free (skip-if-exists).
- **`seed/invoices/INVOICES.md.template`** — the live invoice register
  (receivable + payable), with two example rows and a format legend.
  Project-owned (skip-if-exists).

### Threaded

- **Account-handle spine** — records join to a customer by
  `account: @acct-<slug>`, the shared join key across all six business-ops
  modules; no competing accounts registry seeded here (hub = SA-032).
- **Honest boundary** — v0.1.0 is a tracker/register + aging report, **not a
  payment rail.** Money movement + accounting sync (QuickBooks/Xero/Stripe)
  block on Connections (SA-031, design-only, nothing built); pricing/billing
  is Phase-9 out-of-scope. This is the most blocked of the six modules and
  says so plainly. `bills_for` is a soft ref to `module.contracts` /
  `module.field-log`.
- **Skills deferred** per extract-after-proof — `/invoice`, `/invoices`,
  `/aging` are gated (BUILD_PLAN M-1..M-3) until a real consumer declares the
  module in `requires.elements[]`.

### Config

- `rasa.json`: `capabilities` = `invoices.registry`, `invoices.aging`,
  `invoices.payment-tracking`, `invoices.account-linkage`;
  `permissions` = `fs:read`, `fs:write`; `rasa.role` =
  `L1-mountable-capability`; `rasa.shape_pattern` = `toolkit`.
- `bin/check-manifest` GREEN — `rasa.json` is a complete inventory.

### Forked from

`rasa.module.core` baseline via `bin/new-element module invoices`; the
domain-core scaffold (`content/SHAPE.md`, `content/{skills,rules,agents}/`,
output-style-enforcement, the CLAUDE/output-style seed templates) was
stripped in this shell cut.

### Pending

- Not committed / tagged / pushed (local files only).
- Register in `elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2) on
  first ship.
- Create `RasaOS/module-invoices` on GitHub; first commit + tag `v0.1.0`.
