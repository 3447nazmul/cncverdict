# PROJECT-LOG — cncverdict

## 2026-12-17 — v0.1.0 built and tested (not yet pushed)
- What: CNC/laser sign + shape toolpaths to GRBL G-code. Pure Rust zero-crate binary (463 KB),
  JSON spec in, PNG + JSON verdict out, MCP server (`make_cnc_job`),
  agent skill, fixtures, demo example with picture.
- Spec source: `~/workspace/research_notes/tomorrow-10-tools-20261217/`
  (name verified free 2026-12-16, see NAME-CHECK.md).
- Shared core with the other nine tools: minimal JSON parser, PNG encoder
  (own DEFLATE), RGB canvas, stroke font. Domain logic in `src/main.rs`.
- Tests: demo 3x byte-identical; broken spec exits 2 cleanly; edge cases:
  depth>thickness FAIL [pass]; text too wide FAIL [pass]; feed 0 -> error [pass]; 100x50 rect offset path = 308mm [pass]; gcode has units/spindle-off/air-cut note [pass].
  Demo picture visually verified.
- Problems fixed during build: see session notes in the 2026-12-17 test
  report (shared-core PNG compression, domain fixes per tool).
- Current state: complete locally, ZIP ready in ~/workspace/your_files/.
  NOT pushed to GitHub, NOT published on Agensi — waiting for the user's
  confirmation after the test report (test-first-then-push rule).
- Next step: user confirms -> create GitHub repo, push, publish on Agensi,
  add website card.
- 2026-12-17 quality audit fix applied and retested (see research_notes/tomorrow-10-tools-20261217/QUALITY-AUDIT-2026-12-17.md); ZIP rebuilt.
- 2026-12-17 published: GitHub https://github.com/3447nazmul/cncverdict (SEO description), Agensi submitted pending review, website card live (34 tools & skills).
