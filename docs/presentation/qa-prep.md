# Q&A prep — ten questions, one-sentence answers

| # | Question | One-sentence answer | Back-pocket slide |
|---|----------|---------------------|-------------------|
| 1 | Why no backend? | Single-user offline scope and $0 constraint; ADR 0001–0003 chose static + localStorage. | 9 |
| 2 | Is data safe if the laptop dies? | Only in that browser origin—no server backup; user must export manually until assemble ships. | 16 |
| 3 | Why is Save manual? | FR-SAVE-09 and ADR 0005: explicit save enables dirty warnings; autosave was rejected as CR-005. | 10 |
| 4 | What do the 29 tests actually cover? | Domain rules, store round-trip, seed file, hostile strings as data, and implemented Must acceptance criteria. | 13 |
| 5 | Why not React? | Charter limited new tech; vanilla JS met NFR maintainability and ten-minute setup (ADR 0001). | 9 |
| 6 | What’s the biggest remaining risk? | Multi-tab last-write-wins and no export path—users can lose the only copy of a draft. | 16 |
| 7 | Did AI write your tests? | It proposed cases; I approved every assertion from requirements only and rejected wrong oracles (ai-usage.md). | — |
| 8 | Why tag 1.0.0 with Musts open? | Working core path shipped; deferred Musts are named in CHANGELOG and backlog with estimates—not hidden. | 16 |
| 9 | How do you know performance is fine? | Timed n=20 saves/loads on 2026-11-12; p95 far under 1 s / 2 s targets (performance.md). | 15 |
| 10 | What would you redo? | Freeze assemble edge cases before RC week, and implement in-place textarea edit instead of full re-render. | 17 |

**Unanswerable / deflect carefully:** institutional long-term hosting budget after graduation → “$0 on Pages today; archive plan is in succession memo.”

