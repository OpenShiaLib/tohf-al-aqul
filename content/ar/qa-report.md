# Source QA — tohf-al-aqul (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 27 |
| blocks | 4504 |
| source → extracted chars | 745,631 → 746,130 (0.0% lost) |
| print page markers | 450 |
| footnote refs / bodies | 1232 / 1227 |

## Blocking (0)

- none

## Warnings (5)

- 14 paragraph(s) shorter than 12 chars — check for fragments
- 4 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 8 footnote reference(s) with no body (first: ch-009: ['2'])
- 4 orphan footnote body(ies) (first: ch-009: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
