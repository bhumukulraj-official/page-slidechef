# Architecture — SlideChef

Status: proposed minimal design for the ₹29,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a canvas/PDF rendering library.** Modules: operator identity → line intake/slide mapping → fixed template/font assets → render/version → slide text editing → PNG/PDF export batch → audit. Every mutation passes server-side validation and operator-scope authorization. No design editor framework, image generation, video export or auto-posting module exists.

Data flow: up to ten lines → ordered slides → fixed template render → operator edit/version → PNG per slide + PDF from the same version. Rendering/export is synchronous or bounded at this scope and idempotent by version. Partial exports are marked failed and never presented as complete.

## Conceptual data model and access

- `Carousel(id,businessId,title,status,currentVersion,createdBy)` — Operator read/write; Worker read.
- `Slide(id,carouselId,order,sourceLine,text,version)` — Operator read/write; Worker read. Unique carousel + order.
- `TemplateVersion(id,businessId,version,layout,width,height,fontAssets,status,approvedBy)` — Operator read/write/approve; Worker read.
- `Render(id,carouselId,carouselVersion,templateVersion,status,previewKey,createdAt)` — Operator read; Worker create.
- `ExportBatch(id,carouselId,renderVersion,exportNumber,status,pdfKey,createdBy,createdAt)` — Operator read/create; Worker render. Unique export ID/number.
- `ExportAsset(id,exportBatchId,slideId,kind,fileKey,width,height,status)` — Operator read/download; Worker create. Unique export + slide + kind.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append.

All entities carry stable IDs, business scope and created/updated timestamps. Slides retain order/source line and exact text. Export batches are complete only when every PNG and the PDF are validated. Exact constraints/retention are implemented after SC-01 to SC-05 close.

## State flow and invariants

`pasted → rendered → edited → exported`

- Valid line intake creates `pasted` with one slide per accepted line; invalid lines remain unparsed with line errors.
- Successful render: `pasted → rendered`; template/font changes create a new render version and require re-render.
- Operator edit: `rendered → edited`; saving preserves exact text and order. Reverting is a new version, not a silent overwrite.
- Successful export: `edited → exported`; failed export leaves `edited` and a retryable export. Re-export of the same version is idempotent.
- No state transition adds slides, text, templates, generated images or external posts.

Reject invalid transitions and stale versions. A failed render/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-operator scope. Every carousel, slide, render and export query checks operator ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may render/export but cannot edit text/templates or initiate exports.
- Validate line counts/lengths, text, template/font versions and export settings; parameterize database access. Escape rendered text.
- Store exports privately and serve authorized downloads. Record audit for intake, render, edit, export and denied attempts.
- Use synthetic content until production approval. Agree retention/backup, font/asset licenses and offboarding before real campaign content.

## Product-specific safety / design decisions

- One accepted line maps to exactly one slide; no slide or text is added silently.
- One fixed template with approved bundled fonts/dimensions; no unlimited templates or generated imagery.
- Overflow follows the approved wrap/reject/warn rule; no silent truncation.
- PNGs and PDF come from the same saved version; partial batches are failed, not complete.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
