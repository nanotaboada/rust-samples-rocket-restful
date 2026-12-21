---
name: create-adr
description: Write a new Architecture Decision Record in docs/adr/ using the project template and numbering, or supersede an existing one. Use when a change introduces or reverses an architectural, technology, API contract, or workflow decision.
---

# Create an ADR

1. Check the Index in `docs/adr/README.md` for the next number.
2. Copy `docs/adr/template.md` to `docs/adr/NNNN-short-title-kebab-case.md`
   (zero-padded four-digit number) and fill in every section.
3. Set Status to `Proposed` until agreed, then `Accepted`.
4. Never edit an accepted ADR's decision. When a decision changes, set the
   old ADR's Status to `Deprecated` or `Superseded by ADR-NNNN` and update
   its row in the Index.
5. Add the new row to the Index table in `docs/adr/README.md`.
6. Update the ADR range in `CLAUDE.md` ("ADR-0001–NNNN") and any rule there
   that the decision changes.
7. Reference the ADR from the issue and the CHANGELOG entry.
