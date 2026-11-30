# Evidence numbers (sourced)

## Verification
- **29 / 29** tests pass (`bash script/test`, unit + integration + acceptance) — `docs/test-results.md`, 2026-11-21 path
- Verified-requirement coverage **70%**; verified-Must **77.8%** — `tools/coverage_report.py` / `docs/traceability.csv`
- **Not tested in suite:** full browser-driver UI paths; multi-tab localStorage races; FR-ASM-05 / FR-CHECK-12 (gaps, not silent pass)

## Defects
- **10** defects logged in Milestone 11 (`docs/defect-log.md`)
- Fixed examples: DEF-001 empty name, DEF-003 invalid status, DEF-010 missing CSS in CI
- Open (honest): DEF-005 caret (S3), DEF-006 NAV (S2), DEF-007 checklist (S2), DEF-008 assemble (S2)

## Non-functional
- **NFR-PERF-02** save: p95 ≈ **3.1 ms** (MemoryAdapter, n=20) vs target ≤ 1.0 s — **PASS**
- **NFR-PERF-01** load/store path: p95 ≈ **9–11 ms** vs ≤ 2.0 s — **PASS**
- Method/date: `docs/performance.md`, measured 2026-11-12, re-measured after seed expansion

