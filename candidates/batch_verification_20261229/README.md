# Batch verification 2026-12-29

This directory contains an independent GitHub-only audit of five book IDs against `feiniu2022/fanqie-novel-fulltext` `main`. It checks identity, source chapter headings/counts, numbering gaps/duplicates, candidate source coverage, and whether any artifact overstates completion. It does **not** assess literary quality or perform prose distillation.

All records below keep `training_eligible=false`. Structural coverage is not semantic verification. Serial/current snapshots are not treated as final endings. Books with unresolved count/numbering conflicts are explicitly parked.

- `verification_summary.json`: compact batch table.
- `FQ_*.json`: per-book evidence and disposition.
