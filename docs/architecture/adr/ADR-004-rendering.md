# ADR-004 — Deterministic line-to-slide rendering and atomic export batches

- **Status:** Accepted
- **Context:** Text can overflow, fonts can differ across environments, and a multi-file export can partially fail.
- **Decision:** Map each accepted input line to exactly one slide in order using the approved fixed template, bundled fonts and dimensions. Apply the approved wrapping/overflow rule and never silently truncate or add text. Render PNGs and PDF from the same saved version. Create an export batch in `rendering`, then mark it `complete` only after every PNG and the PDF are validated; otherwise mark `failed` with retry state.
- **Consequences:** Output is deterministic and incomplete batches are not presented as successful. The client must close line/font/overflow/fidelity rules. Rich text, arbitrary templates or video export require new scope and rendering review.
