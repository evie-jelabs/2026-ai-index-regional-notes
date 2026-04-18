---
type: concept
tags: [capabilities, evaluation]
sources: [[ai-index-report-2026]]
created: 2026-04-17
updated: 2026-04-17
---

# Jagged Frontier

> The phenomenon where AI is **superhuman in some narrow domains and laughably weak in adjacent ones** — sometimes within the same model. Captured by the report's example: **Gemini Deep Think won IMO gold but reads analog clocks correctly only 50.1% of the time.**

## The canonical examples

- **Gemini Deep Think:** Earned a **gold medal at the International Mathematical Olympiad** — but the top model overall reads analog clocks correctly only **50.1%** of the time.
- **AI agents on real computer tasks (OSWorld):** Jumped from **12% → ~66%** task success in one year — yet still fail roughly **1 in 3** structured benchmark attempts.
- **Robotics:** **89.4% success in lab simulation** (RLBench) vs **12% in actual household tasks**.

## Why it matters for product strategy

Capability is not uniform. A model that can solve PhD-level reasoning may still fail at a mundane visual task users assume is easier. **Customer expectations are shaped by the high points** but **product reliability is gated by the low points**.

## Implications for market entry

1. **Demos are misleading.** Cherry-picked successes set user expectations that the long tail won't meet.
2. **Trust calibration matters more than capability.** Products that handle their own limitations well (uncertainty signaling, fallback paths) outperform products that paper over them.
3. **Domain-specific evaluations beat generic benchmarks.** Whatever your product does, build (or buy) evals that test *that* — not whether the model can win IMO.
4. **The "embarrassing failure" risk is high in any region.** Markets with rising AI anxiety ([india](india.md) +14pp nervousness) will punish jagged-failure moments harder than high-trust markets ([singapore](singapore.md)).

## Sources

- [ai-index-report-2026](sources/ai-index-report-2026.md)
