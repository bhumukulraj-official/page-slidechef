# Deployment, integrations and operations — SlideChef

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, render/export storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, a canvas/PDF rendering library and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database, private render/export storage and the approved licensed fonts/template assets.
- Client operator supplies ten-line limit/blank-line behavior/line length/reorder rule (SC-01), canvas dimensions/fonts/licenses/fixed template layout (SC-02), text overflow/wrapping/truncation/rejection/warning behavior (SC-03), PNG/PDF export fidelity/dimensions/page order/retention (SC-04), asset/font ownership, representative carousels and acceptance signatory.
- No design-editor framework, image generation, video export or auto-posting account is required. The client pays hosting/storage/font licensing directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify the ten-line intake, fixed template/canvas/fonts, overflow/wrapping/warnings, slide editing and PNG/PDF export fidelity with synthetic carousels. Confirm no image generation, video export or auto-posting occurs. Any future design/AI/media/publishing integration needs a new ADR, integration contract, asset-license review and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production operators, databases and render/export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `SLIDE_LINE_LIMIT=10`, `BLANK_LINE_POLICY`, `LINE_MAX_CHARS`, `SLIDE_REORDER_RULE` — intake/slide mapping.
- `CANVAS_WIDTH`, `CANVAS_HEIGHT`, `TEMPLATE_LAYOUT_VERSION`, `FONT_FAMILY`, `FONT_LICENSE_REF` — fixed template/assets.
- `TEXT_OVERFLOW_POLICY`, `TEXT_WRAP_RULE`, `TEXT_WARNING_RULE` — overflow behavior.
- `EXPORT_FORMATS=png,pdf`, `EXPORT_DIMENSIONS`, `PDF_PAGE_ORDER_RULE`, `RENDER_STORAGE_DIR` or `RENDER_BUCKET`, `EXPORT_RETENTION_DAYS` — private export/retention.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit real carousel content, unlicensed fonts/assets, rendered exports, credentials or session secrets. Use synthetic content until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, canvas/PDF libraries and approved fonts in the lockfile/image. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private render/export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: over-limit/blank lines, reorder, text overflow/truncation, font/render failure and failed PNG/PDF export.
4. Verify ten-line mapping, fixed template dimensions/fonts/layout, overflow/wrapping/warnings, slide editing and PNG/PDF dimensions/page order/fidelity. Replay the same export and confirm no duplicate/corrupt batch; confirm no image generation/video/auto-posting call.
5. Deploy production only after client approval. Record version, migration, template/font/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client operator/technical contact owns database/render/export backups and carousel/asset retention. Proposed baseline until SC-04/SC-05 close: daily encrypted PostgreSQL and private-render/export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Brief/template/font/render/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe render/font failures, overflow warnings, export failures, storage growth, database health and backup age. Alert through one client-approved channel without carousel content or secrets. No external per-render provider cost exists; hosting/storage/font licensing spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect template/render/export:** stop export, preserve template/font/render versions, obtain operator correction and identify affected carousels; never silently change approved dimensions/fonts.
- **Asset/font license or content exposure:** remove affected public assets/access, preserve sanitized evidence and notify the operator/owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Storage/database outage:** keep carousels unexported, preserve retryable state and reconcile export IDs after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
