# ADR-001 — Next.js full-stack application with server-side rendering

- **Status:** Accepted
- **Context:** SlideChef needs one operator UI and deterministic PNG/PDF rendering for up to ten slides in one fixed template.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained canvas/PDF rendering library. Bundle/approve the fixed fonts and template assets. Do not add a design editor framework, image generation, video export or auto-posting.
- **Consequences:** One deployment fits ₹29,500 and rendering is reproducible. The client must approve dimensions/fonts/assets and export fidelity. Additional templates, collaborative editing or video require new scope and price.
