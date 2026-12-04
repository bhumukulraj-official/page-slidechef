# Progress ledger · SlideChef

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status: `NOT RUN`, `PASS`, `FAIL`. A `PASS` needs a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Title | Status | Last commit | Notes |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Discovery and spec lock | NOT STARTED |  |  |
| `11-plan.md` | Slice plan | NOT STARTED |  |  |
| `12-scaffold.md` | Project scaffold and tooling | NOT STARTED |  |  |
| `13-ci-guardrails.md` | CI pipeline and repo guardrails | NOT STARTED |  |  |
| `14-data-model.md` | Data model and migrations | NOT STARTED |  |  |
| `15-auth-permissions.md` | Operator auth, sessions and permissions | NOT STARTED |  |  |
| `16-cross-cutting-foundations.md` | Cross-cutting foundations | NOT STARTED |  |  |
| `20-feature-F1.md` | F1 — Paste up to ten lines | NOT STARTED |  |  |
| `21-feature-F2.md` | F2 — Render the fixed carousel template | NOT STARTED |  |  |
| `22-feature-F3.md` | F3 — Edit slide text before export | NOT STARTED |  |  |
| `23-feature-F4.md` | F4 — Export PNG slides and PDF | NOT STARTED |  |  |
| `33-files-and-storage.md` | Generated files, storage and download hardening | NOT STARTED |  |  |
| `35-background-work.md` | Worker execution, recovery and retention jobs | NOT STARTED |  |  |
| `38-ui-states-and-a11y.md` | UI states, forms and accessibility | NOT STARTED |  |  |
| `39-privacy-consent-retention.md` | Privacy, notice, retention and erasure | NOT STARTED |  |  |
| `50-unit-test-gap-pass.md` | Unit test gap pass | NOT STARTED |  |  |
| `51-integration-tests.md` | Integration tests | NOT STARTED |  |  |
| `52-e2e-acceptance.md` | End-to-end acceptance journeys | NOT STARTED |  |  |
| `53-negative-security-privacy-tests.md` | Negative, security and privacy tests | NOT STARTED |  |  |
| `54-concurrency-idempotency-resilience.md` | Concurrency, idempotency and resilience | NOT STARTED |  |  |
| `55-test-evidence-register.md` | Run the suite and fill the evidence register | NOT STARTED |  |  |
| `56-accessibility-and-responsive-checks.md` | Accessibility and responsive checks | NOT STARTED |  |  |
| `57-performance-smoke.md` | Performance smoke | NOT STARTED |  |  |
| `60-self-review-and-human-pass.md` | Self-review of the diff | NOT STARTED |  |  |
| `61-security-review.md` | Security review | NOT STARTED |  |  |
| `62-independent-review.md` | Independent fresh-context review | NOT STARTED |  |  |
| `63-supply-chain-and-license-audit.md` | Supply chain and licence audit | NOT STARTED |  |  |
| `70-deployment-staging.md` | Deploy to staging | NOT STARTED |  |  |
| `71-backup-restore-runbook.md` | Backup, restore drill and incident runbook | NOT STARTED |  |  |
| `72-handover-docs.md` | Handover documentation | NOT STARTED |  |  |
| `73-release-gate-audit.md` | Release gate audit (M1 to M3) | NOT STARTED |  |  |
| `90-bugfix.md` | Bug fix | NOT STARTED |  |  |
| `91-change-request.md` | Change request check | NOT STARTED |  |  |
| `92-resume-context.md` | Resume context in a new chat | NOT STARTED |  |  |
| `93-dependency-update.md` | Update one dependency | NOT STARTED |  |  |

## Acceptance cases

Docs IDs: SC-F1-P/F to SC-F4-P/F (`docs/engineering/TESTING_STRATEGY.md`). Derived IDs SC-MAP-1 to SC-MAP-4 and SC-SEC-1 to SC-SEC-3 name its 'Mapping, overflow and fidelity checks' and 'Security and operational checks' bullets in order.

| Case ID | Owning prompt | Levels and supporting prompts | Status |
|---|---|---|---|
| SC-F1-P | `20` | unit + integration; e2e J1 (`52`) | NOT RUN |
| SC-F1-F | `20` | unit + integration; e2e J2 (`52`); `15`, `53` (denial) | NOT RUN |
| SC-F2-P | `21` | unit + integration; e2e J1 (`52`) | NOT RUN |
| SC-F2-F | `21` | integration; `53` (denial) | NOT RUN |
| SC-F3-P | `22` | unit + integration; e2e J1 (`52`) | NOT RUN |
| SC-F3-F | `22` | unit + integration; `54` (race); `53` (denial) | NOT RUN |
| SC-F4-P | `23` | integration; `33` (bytes); e2e J1 (`52`) | NOT RUN |
| SC-F4-F | `23` | integration; `54` (replay, race); e2e J3 (`52`); `53` (denial) | NOT RUN |
| SC-MAP-1 | `50` | unit (transition table, property); `21`, `22`, `23` | NOT RUN |
| SC-MAP-2 | `50` | unit; `20`, `21`, `22` | NOT RUN |
| SC-MAP-3 | `33` | unit (validators) + integration (real renderer); `63` (licence) | NOT RUN |
| SC-MAP-4 | `23` | integration; `35`, `54`; e2e J3 (`52`) | NOT RUN |
| SC-SEC-1 | `53` | integration; `15` (helper and policy tests) | NOT RUN |
| SC-SEC-2 | `53` | unit (redaction, `16`) + integration; `35`, `39` (retention); human check for ownership (`72`) | NOT RUN |
| SC-SEC-3 | `70` | staging evidence (human-observed); `71`, `55` | NOT RUN |

## Golden example

Paths recorded by `20-feature-F1.md`: _not yet built_

## Decisions and deviations

_Empty. Record each approved deviation with its ADR link, date and approver._
