# ADR-003 — Single-operator authorization

- **Status:** Accepted
- **Context:** The pilot has one operator and no public carousel sharing, collaboration or client portal.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and operator-scoped authorization. Worker may render/export but cannot edit text/templates or initiate exports. Every carousel, slide, render and export query checks operator ownership; anonymous access is denied.
- **Consequences:** No public links or multi-user roles are built. The client must own offboarding. Collaboration or public sharing needs a new ADR and price.
