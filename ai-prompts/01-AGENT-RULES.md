# 01 — Agent rules · SlideChef

Always-on rules for every coding agent working in this repo. `12-scaffold.md` copies this file to `AGENTS.md` (and `.cursor/rules/` if used) and fills the command markers. Long-form standards are in `02-STANDARDS.md`. Never edit this file or `AGENTS.md` unless a prompt's *Produces* line says so.

## Product and stack
- **SlideChef** is a one-operator service. The operator pastes up to ten lines; each accepted line becomes one slide in one fixed template; the operator edits slide text; the service exports one PNG per slide and a PDF from the same saved version. Pilot price ₹29,500. Everything is proposed and unbuilt until evidence exists.
- **Stack (docs):** one Next.js full-stack app with server-side domain modules, PostgreSQL, a maintained canvas/PDF rendering library, private render/export storage. Language, ORM, renderer, auth library and host are decided in `_state/PLAN.md`; look up current stable or LTS versions at scaffold time and pin them.
- **State machine:** `pasted → rendered → edited → exported`. Reject invalid transitions and stale versions. Failed render or export leaves the prior state visible and retryable.
- **Roles:** Operator (only human), Worker/service (renders and exports; cannot edit text, change template or fonts, or start an export), Anonymous (no access).

## Doc map
| Need | Read |
|---|---|
| Features, states, open decisions | `docs/product/PILOT_SPEC.md` |
| Scope, exclusions, gates M1 to M3 | `docs/product/SCOPE.md`, `docs/product/PRD.md` |
| Modules, data, invariants, security model | `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/` |
| Acceptance cases and evidence | `docs/engineering/TESTING_STRATEGY.md` |
| Environment, deploy, backup, incidents | `docs/operations/DEPLOYMENT.md` |
| Handover deliverables | `docs/handover/HANDOVER.md` |
| Decisions, plan, progress | `ai-prompts/_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md` |

## Commands
Never invent a command. Read them from the config, then use them.
- Install: `[FILL AFTER 12-scaffold]`  ·  Lint: `[FILL AFTER 12-scaffold]`  ·  Typecheck: `[FILL AFTER 12-scaffold]`
- Unit and integration tests: `[FILL AFTER 12-scaffold]`  ·  E2E: `[FILL AFTER 12-scaffold]`
- Build: `[FILL AFTER 12-scaffold]`  ·  Audit: `[FILL AFTER 12-scaffold]`  ·  Migrate: `[FILL AFTER 12-scaffold]`

## Do not build (scope fence, `docs/product/SCOPE.md`)
Full Canva replacement, design editor or rich text, auto-posting, unlimited or extra templates, video export, image generation, URL fetching, uploads, multi-user roles, public sharing links, collaboration, native mobile apps, multi-tenancy, data migration, a queue or separate worker service, payments, any AI model call. A request in this list goes to `91-change-request.md`, not to code.

## Style and voice
- Mirror the nearest code: same file, same module, the F1 golden example, then the language conventions. Local examples beat generic habits.
- Use the domain vocabulary: `carousel`, `slide`, `sourceLine`, `render`, `template version`, `export batch`, `export asset`, `operator`, `worker`. Avoid `data`, `item`, `manager`, `helper`, `utils`.
- Small functions that do one thing. Plain functions and plain data over class hierarchies. Rules (line parser, layout and overflow, state machine, batch validator) are pure modules; route handlers stay thin.
- No abstraction for one use. Tolerate duplication until the third copy. No interface with one implementation. No option nobody asked for.
- Handle errors where something can fail and you can act. No blanket try/catch, no catch-and-ignore, no defensive checks the types rule out. Messages are short and match existing wording.
- Avoid `any`, casts and non-null assertions unless commented with the reason.

## Comments
- Comment only the non-obvious why: a business rule, a workaround, a doc reference such as `// SC-03: overflow rejects, never truncates`.
- No docstring on every function, no banners, no commented-out code, no TODO without an issue ID or owner, no emojis, no narration of obvious code, no mention of AI in code or comments. Match the neighbour file's comment density.

## Change discipline
- Small, focused diffs. One concern per commit. No drive-by refactors, renames or reformatting.
- No new dependency unless `_state/PLAN.md` names it; verify it first (`02-STANDARDS.md §S2`). Every import must be in the lockfile. Read the installed version's types or docs; never invent an API.
- Conventional Commits 1.0.0 (`02-STANDARDS.md §S8`): short imperative subject, optional body explaining why.
- Use synthetic data only. Never put real carousel content, secrets or provider payloads in code, fixtures, logs or prompts.
- **Protected files** change only when the current prompt's *Produces* line says so: this file, `AGENTS.md`, `.cursor/rules/`, CI workflows, `Dockerfile` or compose, package scripts (`postinstall`, `prepare`, `prebuild`), lockfiles outside an approved dependency change, lint/format/TS config, `.env*`, applied migrations, existing tests (add only), and the planning docs under `docs/` and `internal-files/`.

## Tests
- Names state behaviour and embed the case ID, for example `SC-F3-F rejects a stale version without changing slide text`.
- Arrange–act–assert, one idea per test, small fixture builders. Real database for integration. Mock only at boundaries: storage adapter fake, clock, randomness, ID generation.
- Never change a test to make it pass. Never add `skip`, `only` or `xfail`. If a test is wrong, stop and explain.

## Privacy and security non-negotiables
- Authorise on the server for every request: operator owns the carousel, worker uses an allow-list, anonymous is denied. Deny by default. Never rely on hidden UI.
- Carousel content (lines, slide text, title) never appears in logs, URLs, file names, error bodies or audit entries. Audit entries hold actor, action, resource ID, timestamp, outcome.
- Exports are private. Serve them only through an authorised download. No public links.
- No silent truncation, no added slides or text, no extra template. One accepted line gives exactly one slide. A partial export is `failed`, never `complete`.
- Secrets only from the environment, validated at startup; none in the repo, logs, fixtures or client bundle.
- Never claim the product "is compliant" or "is secure". List items for human or legal review instead.

## Open decisions
SC-01 to SC-05 block build; SC-06 blocks the contract. Read `_state/SPEC-LOCK.md` before any build prompt. An open decision is a gate: stop and ask, or use only an owner-approved assumption recorded there.

## Verification report (end of every stage)
1. Files changed. 2. Exact commands run and results. 3. Case IDs covered. 4. New dependencies (should be none). 5. Assumptions. 6. Open questions. 7. Human review focus: security-critical files, tests added or changed, protected files touched. Then one Conventional Commit message and a PR description: summary, case IDs, test plan, security and privacy impact, AI-assistance record (tool and model), "protected files changed: yes/no".

## Stop and ask
Ambiguity, an unclosed open decision, a doc contradiction, a missing credential or sandbox, any need to leave scope, any step touching production or real personal data, the same check failing three times. Do not guess silently.
