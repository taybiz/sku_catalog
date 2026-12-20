---
id: SKU-1
title: Delete the dangling doc comment on IMetaRepository
status: To Do
assignee: []
created_date: '2026-12-20T05:22:45Z'
labels: []
dependencies: []
priority: low
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
lib/src/domain/contracts/meta_repository.dart carries an orphaned dartdoc comment — `/// Remove the current meta (factory reset support).` — with no member after it. It documents a `remove()` the package deliberately does not ship (3.0.0 removed clearAll from every contract: clearing a store is not model vocabulary, and the operation that writes more than once owns the transaction). The comment is a fragment of that rejected intent and misleads a reader into thinking a delete seam exists. Fix: delete the comment. Do NOT add `remove()` speculatively — no consumer calls it; add the seam only when a product actually writes the meta row. Doc-only, no API change; can ride the next release.
<!-- SECTION:DESCRIPTION:END -->
