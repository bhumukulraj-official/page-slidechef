# ADR-002 — PostgreSQL with versioned carousels and exports

- **Status:** Accepted
- **Context:** Slide order/text and exported assets must match the exact saved version, and retries must not create duplicate or partial batches presented as complete.
- **Decision:** Use PostgreSQL for `Carousel`, `Slide`, `TemplateVersion`, `Render`, `ExportBatch`, `ExportAsset` and `AuditEntry`. Store line order, exact text, template/font/render versions and export asset keys. Enforce operator scope, unique carousel + version and unique export IDs; mark a batch complete only when all PNGs and the PDF exist.
- **Consequences:** Exports are reproducible and partial failures are visible. The client must approve retention and asset ownership. Exact constraints/indexes are set after SC-01 to SC-05 close.
