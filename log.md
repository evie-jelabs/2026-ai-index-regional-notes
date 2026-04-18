---
type: overview
tags: [log]
created: 2026-04-17
updated: 2026-04-17
---

# Log

Append-only chronological record. Entry format:

```
## [YYYY-MM-DD] <op> | <title>
<one-line note>
```

Where `<op>` is one of: `ingest`, `query`, `lint`, `setup`.

Recent entries (run `grep "^## \[" log.md | tail -n 10` for the last ten):

## [2026-04-17] setup | Wiki initialized
Directory structure, schema (CLAUDE.md), [index](index.md), and log created. No sources yet.

## [2026-04-17] setup | Schema specialized for regional market intelligence
User clarified focus: regional AI market intelligence to inform AI product market-entry strategy. Three lenses: tech development, user adoption/penetration, AI education. Added `region` as primary entity type to CLAUDE.md and a region-page template (Tech development / Adoption & penetration / Education & talent / Policy & regulation / Public opinion / Market-entry implications / Sources).

## [2026-04-17] ingest | AI Index Report 2026 (Stanford HAI)
Ingested top-level summary and regional data from 5 of 9 chapters (R&D, Economy, Education, Policy, Public Opinion). 423-page PDF; full chapter deep-dives deferred. Created:
- 1 source page: [ai-index-report-2026](sources/ai-index-report-2026.md)
- 19 region pages: NA (US, CA), Europe (EU, UK, DE, FR, IT, CH), East Asia (CN, JP, KR, TW), SEA (SG, ID, MY, TH), South Asia (IN), MENA (UAE, SA), Africa (NG, ZA), LatAm (CL)
- 7 concept pages: [generative-ai-adoption](generative-ai-adoption.md), [ai-sovereignty](ai-sovereignty.md), [ai-education-globally](ai-education-globally.md), [ai-investment-flows](ai-investment-flows.md), [ai-talent-mobility](ai-talent-mobility.md), [public-trust-in-ai](public-trust-in-ai.md), [jagged-frontier](jagged-frontier.md)
- Updated [index](index.md) with full catalog organized by region.

Key headlines worth flagging back: U.S.–China model gap effectively closed (2.7%); U.S. ranks 24th in population Gen AI adoption (28.3%) despite leading in capital and capability; Singapore (61%) and UAE (54%) outperform GDP-predicted adoption; Southeast Asia is the highest-trust, highest-optimism region; India shows sharpest rise in AI anxiety; UAE and China mandated K-12 AI education starting 2025-26.

## [2026-04-17] query | More counterintuitive regional findings → filed as synthesis
User asked for additional counterintuitive findings beyond the initial five. Surfaced 10 cross-region inversions of common assumptions (US most data-flow-permissive; NA PhD pipeline now flowing to academia; public procurement is rounding error in US but real channel in Europe; South Korea under-discussed; workplace AI clusters around mobile-first emerging markets; Saudi Arabia leads female AI talent; US state-level regulation rising while federal deregulates; China + EU growing org adoption fastest; Africa's first AI factory in Zimbabwe not Nigeria/SA; Singapore vs South Korea need different playbooks). Also flagged 3 "signals to track" (India regulatory window, infrastructure layer concentration, $0 price ceiling). Filed as *regional-counterintuitive-findings*.

## [2026-04-17] draft | Article: 全球 AI 市场 10 个反直觉
User chose article direction B (counterintuitive listicle) from 5 proposed frameworks. Drafted Chinese GTM-focused article (~4200 字) at `drafts/global-ai-market-10-myths.md` based on *regional-counterintuitive-findings* synthesis. Each of 10 myths follows hook → data → conventional view → reality → GTM implication structure. Includes 3 bonus "signals to track" + editor memo with platform suggestions, image ideas, CTA options, and a credibility note about the single-source caveat.

Note: introduced new top-level vault folder `drafts/` for publishable artifacts (kept separate from `wiki/` knowledge base). Schema in CLAUDE.md may need an update on next pass to document this convention.

## [2026-04-17] draft | Article rewrite for natural voice
User requested article be rewritten to feel less AI-generated. Rewrote `drafts/global-ai-market-10-myths.md` with: opening scene/dialogue instead of meta-introduction; varied section structures (different lengths, no rigid template); colloquial connectors ("说白了", "我注意到", "你想想看"); first-person voice with mild opinion ("我觉得", "我个人会这样划"); mixed sentence rhythm; reduced bold/em-dash usage; reflective rather than mechanical close. Same data + same 10 findings; only voice and structure changed.

## [2026-04-17] draft | Restored structured v1 alongside natural v2
User requested the original (structured-template) version be preserved as a separate file for comparison. Restored as `drafts/global-ai-market-10-myths-structured.md` (frontmatter status: archived-v1). Both versions now coexist in `drafts/`: v1 = structured listicle template, v2 = natural conversational voice.
