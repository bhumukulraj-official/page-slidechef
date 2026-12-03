# Handover — SlideChef

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for line intake, fixed template, slide editing and PNG/PDF export |
| Live/staging application | Not deployed | HTTPS URL, operator access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private render/export storage | Not configured | PNG/PDF samples, dimensions/page order, access policy and retention |
| Fonts/template assets | Not supplied | License/ownership evidence and approved fixed layout |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named operator/owner signatory and approval date |

## Product-specific artifacts to verify

- Up to ten pasted lines with blank-line behavior, line length and reorder rule.
- One fixed carousel template with approved canvas dimensions, licensed fonts and layout.
- Text overflow/wrapping/truncation/rejection and warning behavior.
- Slide editing and PNG/PDF export with approved fidelity, dimensions, page order and retention.
- Permission evidence: anonymous/cross-operator access is denied; no image generation, video export or auto-posting occurs.

## Open integration/compliance gates

- SC-01: ten-line limit, blank-line behavior, line length and reorder rule — Client operator + Studio lead — **Open — blocker**.
- SC-02: canvas dimensions, fonts/licenses and fixed template layout — Client operator — **Open — blocker**.
- SC-03: text overflow, wrapping, truncation/rejection and warning behavior — Client operator + Studio lead — **Open — blocker**.
- SC-04: PNG/PDF export fidelity, dimensions, page order and retention — Client operator — **Open — blocker**.
- SC-05: asset/font ownership, representative carousels and acceptance signatory — Client owner — **Open — blocker**.
- SC-06: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, template/font/export versions, licensed assets, synthetic fixtures, PNG/PDF samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies intake, template, editing, export and restore. Confirm brief/template/font/render/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, template/font/export versions, fidelity results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SlideChef fixed-template carousel export pilot for one operator**. Do not call it built, AI-generated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed carousel content, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm line/template/font/overflow/export/asset ownership, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
