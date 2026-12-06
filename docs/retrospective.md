# Retrospective — Content Creation Project (16 weeks)

**Author:** Reggie Johnson  
**Tag intent:** v1.0.1  
**Date:** 2026-12-06  

## 1. Numbers from the logs

| Measure | Value | Source |
|---------|-------|--------|
| Automated tests at freeze | **29 pass / 0 fail** | `bash script/test` |
| Defects logged (M11) | **10** | `docs/defect-log.md` |
| Open S2 product gaps | **3** (NAV partial, checklist, assemble) | DEF-006/007/008 |
| Verified-Must coverage | **~78%** (gaps explicit) | `docs/traceability.csv` |
| NFR-PERF-02 save p95 | **~3 ms** vs ≤1 s target | `docs/performance.md` |
| Hours logged (from Week 7 onward in csv) | **~70+ h** in structured rows | `docs/hours-log.csv` |
| ADRs | **6** (0001–0005 + index) | `docs/adr/` |
| Change requests dispositioned | **5** (2 REJECT, 3 DEFER patterns) | `docs/change-requests/` |

Early weeks (1–6) were proposal, requirements, and architecture; the CSV is densest from the plan onward. Where early rows were reconstructed for the final package, they are labeled in the hours log notes.

## 2. What went better than expected

- **Walking skeleton + CI (Week 9)** forced the real Persistence hop early. Smoke red-path (`FORCE_STORAGE_DOWN`) paid off every week after.
- **Explicit Save (ADR 0005)** kept dirty-state and NAV warnings meaningful; rejecting autosave (CR-005) was the right call.
- **Honest gaps** in the matrix and Known issues cost fewer points than a fake-green story would have.

## 3. What hurt

- **Horizontal temptation** early in construction (tables/models first) wasted mental energy until vertical slices (Week 10) fixed the board.
- **Assemble (FR-ASM-05)** never got edge cases frozen before RC week — capacity was real, but avoidance of design detail was also real.
- **Full re-render on keystroke** left DEF-005 (caret) as permanent friction in the demo path.

## 4. One decision I would remake

**Remake:** Schedule a one-page **assemble edge-case table** in Week 11 (with tests named) before any RC polish.

**Then:** I deferred assemble purely as “capacity.”  
**Now:** Without the edge-case freeze, the feature was never truly scheduled—only postponed. Cost today: still ~9 h plus the table (~2 h). Worth doing before any successor picks B-04.

## 5. Same 240 hours — spent better

If the semester restarted with the same 240-hour budget:

| Block | Hours | Why |
|-------|------:|-----|
| Requirements + thin vertical spike of map→save | 40 | Prove Persistence in week 3, not week 9 |
| Domain + tests for Must core | 50 | Same as shipped core |
| Assemble edge cases + implementation | 25 | Pull forward from “someday” |
| Checklist + NAV force | 15 | Close Must gaps |
| Docs, CI, security, perf, handoff | 70 | Keep as heavy as this semester |
| Presentation + audit buffer | 40 | Rehearsal is the work |
| **Total** | **240** | |

**Rule with a number:** Never defer a Must without a written edge-case list and a calendar week attached—otherwise it is not a deferral, it is a deletion you have not admitted.

## 6. Portable rule about how I work

When the board is horizontal, stop coding features and cut a vertical slice that a stranger can watch. When documentation disagrees with the command output, fix the doc the same day. When an assistant proposes tests, keep the requirement text and throw away the implementation context—or you will lock in bugs.

## 7. Truth about the state of the project

**Works:** map sections, draft body, set status, save/load in localStorage, seeded demo, 29 automated tests, CI scripts, Pages-ready static deploy, handoff package.

**Does not work / not shipped:** checklist (FR-CHECK-12), assemble Markdown (FR-ASM-05), full force-navigation (FR-NAV-06), multi-user, rich mobile layout.

Those gaps are named in README Known issues, CHANGELOG, defect log, and backlog—not discovered by the grader.

---

*Signed:* `Reginald Johnson`, `December 6, 2026.`
