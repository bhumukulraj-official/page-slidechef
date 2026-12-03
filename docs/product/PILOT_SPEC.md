# Pilot specification — SlideChef

Status: **Proposed for client confirmation**. Price: **₹29,500**. Buyer: creator / small marketing team. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Creators turn text outlines into carousel slides manually in design tools. The buyer is one creator/operator; the buyer pays the studio **₹29,500** and pays hosting directly. Today the operator pastes lines into a design file, duplicates slides, edits text and exports images/PDF manually. The job is to paste up to ten lines, render one slide per line in one fixed carousel template, edit slide text and export PNG slides plus a PDF. The buyer can show a consistent carousel from a text outline without a design suite. Success means F1–F4 pass, line/slide mapping is exact, overflow is handled honestly and exported dimensions/fonts match the approved template.

Current cost baseline to confirm before M1: carousels per month, design/export minutes, revision frequency and current design-tool spend. No numeric creative-time saving or engagement claim is made.

### Constraints and assumptions

One operator, up to ten lines/slides per carousel, one fixed template, one font set and one production environment. No Canva replacement, auto-posting, unlimited templates, video export or image generation. The client supplies line/length limits, dimensions/fonts, overflow behavior, export fidelity and asset ownership.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** the only human role. Pastes lines, renders, edits slide text, saves and exports PNG/PDF.
- **Worker/service:** renders the fixed template and exports assets; cannot add text, change template/fonts or export without operator action.
- **Anonymous/public:** no access to carousels, slides, assets or exports.

### F1 — Paste up to ten lines

- **Actor:** Operator.
- **Input:** multiline text with one line per slide.
- **Output:** `Carousel` draft with ordered `Slide` records preserving line order and text.
- **Validation:** maximum ten non-empty lines under SC-01, line length limits and safe text; blank-line behavior is explicit.
- **Empty state:** no input shows an empty editor and no render/export action.
- **Error state:** too many/overlong lines leaves the prior draft unchanged and shows line-level errors without silent truncation.
- **Permission failure:** worker/anonymous cannot create/edit or read another operator's carousel.

### F2 — Render one fixed carousel template

- **Actor:** Operator requests; worker renders.
- **Input:** slide text, template version, dimensions and font set.
- **Output:** `Render` with one slide per line in the fixed layout and template/version metadata.
- **Validation:** exactly one slide per accepted line, approved dimensions/fonts and asset ownership; no extra template or generated imagery.
- **Empty state:** no slides shows no render and the paste action.
- **Error state:** font/asset/render failure leaves the prior saved render unchanged and shows a retryable error.
- **Permission failure:** worker cannot change template/fonts; anonymous/cross-operator render access is denied.

### F3 — Edit slide text before export

- **Actor:** Operator.
- **Input:** slide ID, edited text and version.
- **Output:** updated slide/render with the operator's exact text and edit history.
- **Validation:** length/overflow rule under SC-03, safe text and version guard; line/slide order remains stable unless explicitly reordered under SC-01.
- **Empty state:** no rendered slides shows no editor and the render action.
- **Error state:** overflow beyond the approved rule or stale version leaves the prior text/render unchanged and shows a retryable error.
- **Permission failure:** worker/anonymous cannot edit or read another operator's slides.

### F4 — Export PNG slides and PDF

- **Actor:** Operator; worker renders export.
- **Input:** saved carousel/render version, PNG dimensions and PDF page settings.
- **Output:** `ExportBatch` with one PNG per slide and one PDF in slide order, plus export metadata.
- **Validation:** only the operator's saved version, approved dimensions/fonts, complete slide set and idempotent export ID; no missing/extra slides.
- **Empty state:** no saved render produces a true empty export state.
- **Error state:** export failure is visible/retryable and does not alter the saved carousel; partial files are not presented as a complete batch.
- **Permission failure:** anonymous/cross-operator export is denied.

### State and action rules

`pasted → rendered → edited → exported`

- Valid line intake: creates `pasted` with one slide per accepted line; invalid lines remain unparsed with line errors.
- Successful render: `pasted → rendered`; template/font changes create a new render version and require re-render.
- Operator edit: `rendered → edited`; saving preserves exact text and order. Reverting is a new version, not a silent overwrite.
- Successful export: `edited → exported`; failed export leaves `edited` and a retryable export. Re-export of the same version is idempotent.
- No state transition adds slides, text, templates, generated images or external posts.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SC-01 | Ten-line limit, blank-line behavior, line length and reorder rule | Client operator + Studio lead | **Open — blocker** | M1; blocks F1/F3 |
| SC-02 | Canvas dimensions, fonts/licenses and fixed template layout | Client operator | **Open — blocker** | M1; blocks F2/F4 |
| SC-03 | Text overflow, wrapping, truncation/rejection and warning behavior | Client operator + Studio lead | **Open — blocker** | M1; blocks F3 |
| SC-04 | PNG/PDF export fidelity, dimensions, page order and retention | Client operator | **Open — blocker** | M2; blocks F4 |
| SC-05 | Asset/font ownership, representative carousels and acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SC-06 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved line, template, overflow, export and asset-ownership items must be closed before a development prompt is treated as build-ready.
