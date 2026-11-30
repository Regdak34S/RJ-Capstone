# Credibility Memo — Milestone 15

**To:** Capstone committee  
**From:** Reggie Johnson  
**Date:** 2026-11-30  

## 1. Claim least able to defend

Slide claim: “Verified-Must coverage is 77.8%.”  
The evidence is real (`traceability.csv`), but the denominator includes unimplemented Must rows, so the number understates the quality of *shipped* behavior and overstates the completeness of the Must set. If asked: “Among implemented Iteration-1 Musts, acceptance tests pass; ASM and CHECK are explicit gaps.”

## 2. Self-flattering framing removed

Before: “Full offline content-creation suite for capstone writing.”  
After: “Maps, drafts, tracks status, and saves one project in localStorage; assemble and checklist deferred.”  
The first version implied export and checklist completeness the product does not have.

## 3. Question most afraid of

“Why should we trust a 1.0.0 tag with three open Musts?”  
Ninety-second answer: The tag marks a reproducible, tested core path and a written handoff; CHANGELOG Known issues and CR deferrals name what is out; an honest 0.9 would also have been defensible—1.0.0 here means shippable core, not finished specification. That is an accurate scope claim, not a deflection, if I keep Known issues on screen.

## 4. AI accounting

Assistant drafted README/runbook structure and presentation outlines. I executed every command, pasted real outputs, wrote dispositions and hour estimates, and rejected test oracles that mirrored buggy code. I refused to let the model invent advisory IDs or demo timings. Reconciled with `docs/ai-usage.md`.

## 5. Honest grade (self)

Against Week-16 documentation/implementation themes: strong on reproducibility and honesty; weaker on full Must delivery and browser-level acceptance automation. Gap to “want” score is mostly FR-ASM-05 / FR-CHECK-12 product depth, not missing paperwork.
ploading credibility-memo.md…]()
