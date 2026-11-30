# Demo Script — Content Creation Project

```
Demo target:      local  ->  http://127.0.0.1:8080/
Account used:     none (single-user, no auth)
Seed command:     reload page on empty localStorage OR ensure seed via app boot
Reset command:    DevTools → Application → Local Storage → clear origin; hard refresh
Network needed:   no (static files + localStorage)
Time budget:      7 minutes
Fallback:         docs/presentation/demo-fallback.mp4 (or fallback-link.txt)
```

## Failure protocol

1. One retry maximum on the failed step.  
2. Say the defect ID out loud if known (e.g. DEF-005 caret).  
3. Jump to fallback at the timestamp in the table; narrate; continue.  
4. Do not debug live past 20 seconds.

## Steps

| # | Action (exact) | Expected result | Sec | Req ID | Failure → fallback @ |
|---|----------------|-----------------|----:|--------|----------------------|
| 1 | Open app after reset/seed | Heading **Capstone Content Project**; row **Introduction — draft** | 45 | FR-VIEW-11, FR-LOAD-10 | 0:00 |
| 2 | Point at Methods row | Second section **Methods — not_started** visible | 30 | FR-VIEW-11, FR-SEC-07 | 0:45 |
| 3 | Add section named “Results” | New row appears with status not_started | 60 | FR-MAP-01 | 1:15 |
| 4 | Select Introduction; edit body text; **Save** | Body persists; dirty cleared | 75 | FR-DRAFT-02, FR-SAVE-09 | 2:15 |
| 5 | Set status to **in_review** | Status text updates on the row | 45 | FR-PROG-03 | 3:30 |
| 6 | Hard refresh browser | Same sections and body return from localStorage | 60 | FR-LOAD-10, FR-SAVE-09 | 4:15 |
| 7 | Optional: note FORCE_STORAGE_DOWN smoke offline | (verbal) CI proves STORAGE_UNAVAILABLE path | 30 | NFR-REL | 5:15 |

**Close:** “That is the core path: map, draft, status, save, reload — no server.”

