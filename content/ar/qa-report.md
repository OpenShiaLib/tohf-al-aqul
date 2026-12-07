# Source QA — tohf-al-aqul (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 25 |
| blocks | 5007 |
| source → extracted chars | 746,196 → 746,207 (-0.001% lost) |
| print page markers | 450 |
| footnote refs / bodies | 1232 / 1229 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: اشارة
- 35 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 2 footnote reference(s) with no body (first: ch-014: ['7'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
