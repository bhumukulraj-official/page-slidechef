# Product requirements — SlideChef

Status: proposed for client confirmation. Budget envelope: ₹29,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Creators turn text outlines into carousel slides manually in design tools. The buyer is one creator/operator; the buyer pays the studio **₹29,500** and pays hosting directly. Today the operator pastes lines into a design file, duplicates slides, edits text and exports images/PDF manually. The job is to paste up to ten lines, render one slide per line in one fixed carousel template, edit slide text and export PNG slides plus a PDF. The buyer can show a consistent carousel from a text outline without a design suite.

## Users and intended result

- **Operator:** the only human role. Pastes lines, renders, edits slide text, saves and exports PNG/PDF.
- **Worker/service:** renders the fixed template and exports assets; cannot add text, change template/fonts or export without operator action.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Paste up to ten lines; one accepted line becomes one slide in stable order.
2. **F2:** Render those lines in one fixed, versioned carousel template with approved dimensions/fonts.
3. **F3:** Edit slide text before export with approved overflow behavior and version history.
4. **F4:** Export one PNG per slide and a PDF from the same saved version, with complete-batch validation and idempotent retries.

## Main user journey

The operator pastes up to ten lines and renders the fixed template. The operator edits slide text and saves the version. Export produces one PNG per slide and a PDF in the same order. Overflow follows the approved rule, partial exports are marked failed and no text, template or generated image is added.

Domain lifecycle proposal: `pasted → rendered → edited → exported`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the ten-line boundary, blank/long-line behavior, exact line/slide mapping, overflow handling, font/dimension fidelity and complete PNG/PDF batches.
- Prove a partial export is not presented as complete and worker/anonymous cannot edit text or access another operator's carousel.
- No Canva replacement, auto-posting, unlimited templates, video export or image generation claim. Agree numeric targets using representative carousels before acceptance.

## Dependencies and launch constraints

- The client supplies line/length limits, dimensions/fonts, overflow behavior, export fidelity and asset ownership (`PILOT_SPEC.md` §3).
- One operator, up to ten lines/slides per carousel, one fixed template, one font set and one production environment.
- No Canva replacement, auto-posting, unlimited templates, video export or image generation.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable editing/preview screens. Baseline workload is one operator/ten slides, not a design platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SC-01 through SC-05 are unresolved build/acceptance blockers; SC-06 is a commercial gate.
