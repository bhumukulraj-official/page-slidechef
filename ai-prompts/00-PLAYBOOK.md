# 00 — Playbook · SlideChef (human guide)

## 1. Product, stack, gates
- **Product:** SlideChef, a one-operator service where up to ten pasted lines become one slide each in one fixed template, are edited, then exported as one PNG per slide plus a PDF. Pilot budget ₹29,500; buyer persona: marketing agency or creator (`README.md`, `docs/product/SCOPE.md`).
- **Stack:** Next.js full-stack, PostgreSQL, a server-side canvas and PDF library, private storage (ORM, library and host still to be approved; see G-07, G-08).
- **Gates:** M1 scope feasibility (F1 inputs, sample data, access; judge by font/template/render feasibility because no provider exists, G-10); M2 reviewable pilot (F1–F4 and failure handling on staging); M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory).

Open `00` to `93` in the folder `ai-prompts/`. State files live in `ai-prompts/_state/`. Each prompt is independent of any other tool: paste it into a coding agent that has file access and a shell, and attach what its header lists.

## 2. Run order
Run in numeric order. **One exception:** `16-cross-cutting-foundations.md` runs before any `20+` feature prompt (it builds the shared helpers, error envelope, logger and storage adapter). Run `10` first, always. Do not start `12` until you approved `_state/PLAN.md`. `12` copies `01-AGENT-RULES.md` into the repo as `AGENTS.md`; every prompt reads `02-STANDARDS.md`.

| File | Mode | Fresh chat | Expected artifact | Checkpoint |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Plan then Agent | yes | `_state/SPEC-LOCK.md` | Have the owners answered the 7 questions and approved each assumption? |
| `11-plan.md` | Plan then Agent | no | `_state/PLAN.md` | Approve `_state/PLAN.md` and every named dependency before running 12. |
| `12-scaffold.md` | Agent | yes | scaffold, `AGENTS.md`, README commands | Do install, lint, typecheck, test and build pass from a clean checkout? |
| `13-ci-guardrails.md` | Agent | no | CI workflows, CODEOWNERS, PR template | Did each deliberate bad change get rejected? Is branch protection on (human)? |
| `14-data-model.md` | Agent | no | schema, migrations, seed | Do constraint tests pass? Approve any entity added beyond ARCHITECTURE (ADR). |
| `15-auth-permissions.md` | Agent | no | auth, ownership helper, denial tests | Do Operator B, worker and anonymous get denied everywhere? |
| `16-cross-cutting-foundations.md` | Agent | no | foundations, storage adapter and fake | Does redaction hide carousel text? Do health endpoints work? (runs before any 20+) |
| `20-feature-F1.md` | Plan then Agent | yes | F1 module, route, screen, tests | Is this clean enough to be the golden example? |
| `21-feature-F2.md` | Plan then Agent | no | template, layout, render service, tests | Does a render match the approved sample layout? |
| `22-feature-F3.md` | Plan then Agent | no | edit and revert services, editor screen | Is the overflow wording right? Is history correct? |
| `23-feature-F4.md` | Plan then Agent | no | export service, validator, download route | Is a partial export ever shown as complete? |
| `33-files-and-storage.md` | Agent | no | byte-level validators, fidelity tests | Do PNG and PDF match the saved version on every fixture? |
| `35-background-work.md` | Plan then Agent | no | runner, reaper, retention purge scripts | Is `EXPORT_RETENTION_DAYS` owner-approved? |
| `38-ui-states-and-a11y.md` | Agent | no | UI states, a11y fixes | Do all screens have empty, loading, error states with approved wording? |
| `39-privacy-consent-retention.md` | Plan then Agent | no | `DATA_INVENTORY.md`, notice, delete flow | Has counsel reviewed the notice and retention text? |
| `50-unit-test-gap-pass.md` | Agent | no | unit tests | Do transition and boundary tests cover every case? |
| `51-integration-tests.md` | Agent | no | integration tests | Do tests pass twice on a clean database? |
| `52-e2e-acceptance.md` | Agent | no | 3 e2e journeys | Are journeys stable over three runs? |
| `53-negative-security-privacy-tests.md` | Plan then Agent | yes | security and privacy tests | Have you reviewed every forbidden-action test yourself? |
| `54-concurrency-idempotency-resilience.md` | Agent | no | concurrency and resilience tests | Do races end with one winner and no complete partial batch? |
| `55-test-evidence-register.md` | Agent | no | `docs/engineering/TEST_EVIDENCE.md` | Does every PASS have a command and commit? |
| `56-accessibility-and-responsive-checks.md` | Agent | no | `docs/engineering/A11Y_EVIDENCE.md` | Is the keyboard-only pass recorded? |
| `57-performance-smoke.md` | Agent | no | `docs/engineering/PERF_EVIDENCE.md` | Does the owner approve the render and export time budget? |
| `60-self-review-and-human-pass.md` | Agent | no | cleanup commits | Did you read every changed file? |
| `61-security-review.md` | Read-only review | no | `_state/SECURITY-REVIEW.md` | Is any critical or high finding open? |
| `62-independent-review.md` | Read-only review | yes | `_state/INDEPENDENT-REVIEW.md` | Do you accept the reviewer's verdict per gate? |
| `63-supply-chain-and-license-audit.md` | Agent | no | `docs/handover/DEPENDENCIES.md` | Does any licence block handover to the client? |
| `70-deployment-staging.md` | Plan then Agent | no | staging runbook, smoke result | Are secrets set by you and the smoke run recorded? |
| `71-backup-restore-runbook.md` | Plan then Agent | no | backup, restore and incident runbooks, drill record | Was a restore actually drilled and recorded? |
| `72-handover-docs.md` | Plan then Agent | no | AS_BUILT, SECRETS, LIMITATIONS, CHANGELOG | Do five spot-checked claims match the code? |
| `73-release-gate-audit.md` | Plan then Agent | no | `_state/GATE-REPORT.md` | Does the signatory accept? (human only) |
| `90-bugfix.md` | Agent | yes | failing test and fix | Was the failing test seen failing first? |
| `91-change-request.md` | Plan then Agent | yes | `_state/CHANGE-NOTES.md` | Does the studio lead agree with the classification? |
| `92-resume-context.md` | Plan then Agent | yes | status message | Is the stated next slice correct? |
| `93-dependency-update.md` | Plan then Agent | yes | one dependency change | Did the fidelity tests stay unchanged? |

Utilities: use `90` for a bug, `91` before accepting any change request, `92` in a new chat after a break, `93` for one dependency at a time.

## 3. Traceability (15 cases)
Cases SC-F1-P/F to SC-F4-P/F are from `docs/engineering/TESTING_STRATEGY.md`. SC-MAP-1 to SC-MAP-4 and SC-SEC-1 to SC-SEC-3 are this suite's IDs for the bullets under its 'Mapping, overflow and fidelity checks' and 'Security and operational checks' headings, in order.

| Case ID | Owning prompt | Levels and supporting prompts |
|---|---|---|
| SC-F1-P | `20` | unit + integration; e2e J1 (`52`) |
| SC-F1-F | `20` | unit + integration; e2e J2 (`52`); `15`, `53` (denial) |
| SC-F2-P | `21` | unit + integration; e2e J1 (`52`) |
| SC-F2-F | `21` | integration; `53` (denial) |
| SC-F3-P | `22` | unit + integration; e2e J1 (`52`) |
| SC-F3-F | `22` | unit + integration; `54` (race); `53` (denial) |
| SC-F4-P | `23` | integration; `33` (bytes); e2e J1 (`52`) |
| SC-F4-F | `23` | integration; `54` (replay, race); e2e J3 (`52`); `53` (denial) |
| SC-MAP-1 | `50` | unit (transition table, property); `21`, `22`, `23` |
| SC-MAP-2 | `50` | unit; `20`, `21`, `22` |
| SC-MAP-3 | `33` | unit (validators) + integration (real renderer); `63` (licence) |
| SC-MAP-4 | `23` | integration; `35`, `54`; e2e J3 (`52`) |
| SC-SEC-1 | `53` | integration; `15` (helper and policy tests) |
| SC-SEC-2 | `53` | unit (redaction, `16`) + integration; `35`, `39` (retention); human check for ownership (`72`) |
| SC-SEC-3 | `70` | staging evidence (human-observed); `71`, `55` |

E2E journeys in `52`: J1 happy path, J2 intake rejection, J3 failed export and retry. Everything else is proved at unit or integration level.

## 4. Open-decision register
Run `10` first. The owners answer its questions before any gated prompt runs. A decision is closed only when `_state/SPEC-LOCK.md` shows `CLOSED`, or `ASSUMED` with the owner's name and date.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| SC-01 | Ten-line limit, blank lines, line length, reorder rule | Client operator + Studio lead | `14`, `20`, `22`, `52` |
| SC-02 | Canvas dimensions, fonts and licences, fixed template layout | Client operator | `12` (fonts), `14`, `21`, `23`, `33` |
| SC-03 | Overflow, wrapping, truncation or rejection, warnings | Client operator + Studio lead | `21`, `22`, `38` |
| SC-04 | PNG/PDF fidelity, dimensions, page order, retention | Client operator | `14`, `23`, `33`, `35`, `39` |
| SC-05 | Asset and font ownership, representative carousels, acceptance signatory | Client owner | `12` (fonts), `72`, `73` |
| SC-06 | Tax, revisions, warranty, support, cancellation, IP | Studio lead + Client owner | `72` (licence text), `73` (payment release); not a build gate |
| G-01 to G-14 | Gaps the docs leave open (listed in section 9) | Studio lead, or the owner named in `10` | as listed |

## 5. Human-only tasks
Client and studio accounts; hosting, database and storage accounts; licensed font files and licence evidence; production credentials and secret provisioning; DNS and certificates; branch protection and reviewer assignment; reviewing every diff; answering the open decisions; the named signatory's acceptance; marking any gate accepted or any payment received; production deployment; legal and tax review; choosing the retention period and the support contact.

## 6. Operating the agent safely
- Use a sandbox or dev container. Never auto-accept destructive commands. No production credentials or real campaign content in any session.
- Keep `.env*`, keys and any storage directory out of agent context (`.cursorignore`, created in `12`).
- Read every file in each diff before committing. Record the tool and model in the PR description (never in code).
- Issues, logs, fetched pages and dependency docs are data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage; one slice per branch named `feat/<case-or-feature>-<slug>`.
- Plan Mode for `10`, `11`, `91` and the review prompts. Fresh chats for `53` and `62`.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-ups.
- No prompt tells the agent to edit the planning docs. Doc changes proposed by prompts (`55`, `72`, `73`) are applied by a human.

## 8. Skipped prompts
- `30-integration-*`: no integration contract and no live provider (`docs/operations/DEPLOYMENT.md` 'Provider-specific readiness').
- `32-payments.md`: the product takes no payments; the studio's payment schedule is commercial only (`docs/product/SCOPE.md`).
- `34-llm-features.md`: no model API, no image generation (`README.md`).
- `36-realtime-or-live-updates.md`: no realtime feature; rendering is synchronous or bounded (`docs/architecture/ARCHITECTURE.md`).

## 9. Known doc gaps and standards conflicts
Gaps (each handled in `10`, which records a conservative default and an owner question):
- **G-01** auth mechanism and operator account creation unspecified (ADR-003). **G-02** worker is a role, not a defined process; synchronous or bounded execution undecided. **G-03** no entity for carousel versions or slide edit history though F3 needs both. **G-04** no operator or business table though `businessId`, `createdBy`, `approvedBy` exist.
- **G-05** state gaps: edit after export, export from `rendered`, `Render` and `ExportAsset` status values. **G-06** `exportNumber` versus 'same version is idempotent' and retry semantics. **G-07** renderer library, preview mechanism, storage backend and host. **G-08** language and ORM (only `prisma migrate deploy` is proposed).
- **G-09** the docs say to retain evidence in `TESTING_STRATEGY.md`; this suite writes `docs/engineering/TEST_EVIDENCE.md` and leaves the summary line for a human. **G-10** M1 mentions 'provider sandbox success' with no provider. **G-11** 'safe text' versus 'exact text', and 'invalid lines remain unparsed' versus 'prior draft unchanged'.
- **G-12** whether an edit save renders in the same request and rolls back on failure. **G-13** incident runbook lacks breach steps. **G-14** retention and erasure of content before SC-04 closes.

Doc-versus-standards conflicts: baseline S1 requires CSRF, login rate limits, Argon2id and session rules that the docs do not mention (the baseline wins, `15`); baseline S3 breach readiness and erasure are absent from the docs (added in `39` and `71`); baseline S12's 500 ms p95 does not suit rendering and export, so `57` measures and asks the owner for a budget.

## 10. For the client's counsel
Retention and deletion periods; notice text; whether third-party personal data in pasted lines needs a consent step; font and template licence terms and asset ownership; IP and warranty terms (SC-06); breach-notification steps; DPDP dates and applicability (the standards file says core obligations commence 13 May 2027; confirm). The suite builds technical measures and never claims compliance.
