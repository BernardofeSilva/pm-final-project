# GTM Launch Plan, StreamLine (B2C)

| Field | Value |
|---|---|
| Feature | Spotlight Curated Rail |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, Directly replaces endless browsing with a hand-picked path to worthwhile titles, making it the strongest near-term bet to lift qualified viewing rate without risking DAU through added friction.
- **Target audience:** The Wanderer

## Launch Tier
- **M, Targeted**, Spotlight is an optional, human-curated discovery rail for a defined Wanderer test cohort, not a platform-wide release. Focused in-app communication can help eligible viewers notice and try it while preserving their familiar Trending experience. The potential value is improved viewing and, eventually, retention—not proven new revenue. Staying silent risks too little use to evaluate the feature; a multi-channel launch would overstate an unvalidated benefit. Test against a control group before expanding.

## Channels
1. **Owned: Eligible users**
2. **Earned: Pitch entertainment editors on human curation**
3. **Paid: Short paid social demo**

## Enablement & Assets
Support FAQ/macros for eligibility, availability and fall back
30 sec demo
Launch copy

## Ownership, Budget & Timeline
- **Ownership & budget:** Product Manager (single accountable DRI): owns scope, launch readiness, success metrics, and the post-launch decision. Designer: finalizes the rail and tests the prototype with target users. Engineering lead + second engineer: implement the rail, exposure/playback events, and experiment or comparison setup. Editorial/curation owner: selects and refreshes the hand-picked titles. Data/analytics owner: validates instrumentation and reports results. QA + Support: test supported devices and prepare a short issue-response guide.

Keep the first release focused on the curated rail; scope and validate the Personalized Spotlight Queue rather than committing to build it. Confirm editorial capacity, event tracking, and content availability before beta. No paid campaign is assumed.
- **Timeline:** Week 1 — Scope and baseline: agree on the qualified-view definition and guardrail thresholds; check event tracking and content readiness; usability-test the rail prototype.
Week 2 — Build and QA: implement the rail; test discovery, playback handoff, and supported devices; fix launch-blocking issues.
Week 3 — Phase 1 beta: release to a limited cohort, monitor the metrics and support feedback, and fix critical problems.
Phase 2 — Launch moment: expand only after beta review; keep the release focused on the curated rail.
Phase 3 — Post-launch: review results after two weeks or once the planned sample is reached; decide whether to expand, iterate, or pause.

## Success Metrics
- **Metrics:** Primary — Qualified viewing rate: percentage of Spotlight-exposed sessions that lead to a play and a pre-agreed meaningful watch (for example, at least 10 minutes). Compare beta/launch results with a baseline or holdout if available.

Time to first play: median time from opening the experience to starting a title.

Guardrail — DAU / viewing days: confirm the rail does not reduce overall active use or viewing frequency.
- **Bad signal to watch for:** The rail gets clicks, but qualified viewing does not improve—or falls—while time to first play or abandonment rises. Also watch for a meaningful decline in DAU/viewing days, repeated reports that picks feel irrelevant, or playback failures after selecting a title. Playback and cross-device continuity are known broader product-health issues, so track those separately rather than assuming Spotlight will solve them.
- **Likely post-launch decision:** Iterate first; expand only if the primary metric improves without breaching the guardrail. Double down by widening availability if the agreed improvement is met and guardrails hold. Iterate the curation or placement if engagement rises but qualified viewing does not. Pause or deprioritize if qualified viewing declines or DAU/viewing days breach the agreed limit. Do not advance the Personalized Spotlight Queue until the curated-rail test shows that better discovery is helping users reach worthwhile viewing.
