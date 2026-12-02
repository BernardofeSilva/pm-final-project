# Spotlight Curated Rail, Simplified PRD (StreamLine)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Wanderer

## 1. The Big Picture
- **Vision:** Help Wanderers move from browsing to a worthwhile film with a human-curated Spotlight rail—without taking away the trending titles they already visit.
- **Press release:** StreamLine Spotlight gives viewers a more thoughtful way to find what to watch. Instead of relying only on trending titles or scrolling through a vast catalog, Wanderers can explore a hand-picked rail of films selected by human curators.

Choose a film, not another search session. Spotlight keeps the existing trending experience available while offering a curated path to something new, helping viewers get from discovery to viewing with less effort.
- **Success metric:** Qualified viewing rate: the percentage of eligible discovery sessions that reach at least 30 minutes of playback.  Baseline: 11%, as provided in the earlier hypothesis document; validate its cohort and calculation before using it.  Proposed target: 12.1%—a 10% relative increase from baseline—compared with a control group over the agreed test period.
- **Guardrail:** Daily active users or viewing days among eligible Wanderers: neither should materially decline versus the control group during the test. Define the population, measurement window, and acceptable decline margin before launch.

## 2. The Details
### User stories
- As a Wanderer, I want to see a Spotlight rail on the homepage so that I can explore hand-picked films without losing access to trending titles.
- As a Wanderer, I want to browse a small selection of available, curated films so that I can choose without searching the entire catalog.
- As a Wanderer, I want to see each film’s title and artwork so that I can recognize options before selecting one.
- As a Wanderer, I want selecting a Spotlight film to open its correct details or playback so that I can move smoothly from discovery to viewing.
- As a Wanderer, I want to skip the Spotlight rail and continue browsing trending titles so that I stay in control of how I find something to watch.
### Screens to build
- Entry Point — StreamLine Home
- Show a clearly labeled Spotlight rail alongside the existing trending content. Users can enter Spotlight or continue browsing as usual.
- Feature Core — Spotlight Rail
- Display a small, hand-picked set of available films with artwork and titles. Selecting a film opens its correct details or playback flow.
- Success / Confirmation — Selected Film
- Confirm the selected film with its title and a clear Play action. Keep this within the existing title-details experience where possible, rather than adding a separate confirmation step.
### Functional requirements
- Functional requirements
- Audience eligibility: Show the Spotlight rail only to users in the agreed Wanderer test cohort; users outside the cohort must not see it during the experiment.
- Homepage placement: When eligible users load the homepage, display Spotlight as a distinct rail and keep existing trending content available.
- Curated content validity: Display only editor-selected titles that are published and available to that user. If no valid titles are configured, hide the rail rather than show an empty rail or unavailable titles.
- Title-card content: Every displayed card must include the title name and artwork. Selecting a card must open the matching title’s details or playback flow.
- Rail interaction: Users must be able to skip past Spotlight and continue to trending content without completing a Spotlight action.
- Success measurement: For every eligible discovery session, record whether the user was exposed to Spotlight, selected a title, started playback, and reached 30 minutes of playback. Calculate qualified viewing rate using the agreed eligible-session denominator.
- Guardrail measurement: Track daily active users or viewing days for the eligible cohort during the experiment and compare against the agreed control or baseline. Define the measurement window and acceptable decline margin before launch.
### Smart behaviors (Situation → Outcome)
- If a user is in the eligible Wanderer test cohort, then show the Spotlight rail alongside existing trending content.
- If a user is outside the eligible cohort, then do not show the Spotlight rail during the experiment.
- If editors have configured available titles, then show those titles in the curated rail.
- If a configured title is unavailable to the user, then exclude it from the rail.
- If no valid titles remain, then hide the rail instead of showing it empty.
- If a user selects a Spotlight title, then open that title’s matching details or playback flow.
- If a user skips past Spotlight, then allow them to continue browsing trending content without interruption.
- If an eligible session reaches 30 minutes of playback, then count it as qualified viewing for the primary metric.
### Technical constraints
- Technical constraints — Spotlight Curated Rail, V1
- Build within existing infrastructure
- No new APIs, database tables, backend services, or admin tools.
- Reuse StreamLine’s existing homepage, title catalog, artwork delivery, availability checks, and title-detail/playback flow.
- Source curated titles from an existing CMS or configuration mechanism. Do not build a new curator interface.
- Use an existing feature flag or experiment mechanism for Wanderer eligibility and control-group assignment.
- Use existing analytics instrumentation for exposure, selection, playback start, 30-minute qualified viewing, and the DAU/viewing-days guardrail.
- Front-end scope
- Reuse existing rail and title-card components and design patterns wherever possible.
- Use local component state only for transient UI behavior—for example, dismissing or navigating the rail. Do not treat client-side state as the source of truth for eligibility, title availability, or experiment assignment.
- No new personalization, recommendation, search, filtering, AI, or social capabilities.
- Explicit “do not build”
- No new APIs or persistent data storage.
- No curator profiles, follow features, or self-service editorial tooling.
- No new title-detail or playback experience.
- No changes to My List sync, resume playback, or playback reliability as part of this feature.
- No custom analytics pipeline or experimentation platform.
- Launch dependency: This scope assumes existing systems can provide the curated list, cohort assignment, availability, and analytics events. If any are unavailable, treat them as dependencies to resolve or narrow the test; don’t silently replace them with useState or a hard-coded eligibility check in production.

## 3. The Logistics
### Features out
- Features Out of Scope — V1
- Replacing or removing the existing trending rail.
- AI-generated recommendations or personalized Spotlight queues.
- New search or advanced filtering capabilities.
- Curator profiles, follows, or other social features.
- Spotlight email digests.
- Watch parties.
- Offline downloads.
- Playback reliability improvements, My List sync, or cross-device resume changes. These remain separate product-health concerns.
### Edge cases & safety guard
- Unhappy paths — expected behavior
- No curated titles are configured: Hide the Spotlight rail; don’t show an empty placeholder.
- A curated title is unavailable to the user: Exclude it and show other valid titles, if any.
- All configured titles are unavailable: Hide the rail without affecting trending content or the rest of the homepage.
- Artwork fails to load: Use the existing fallback artwork behavior; keep the title card usable if possible.
- The user is outside the experiment cohort or eligibility can’t be confirmed: Don’t show Spotlight; preserve the normal homepage experience.
- The user skips the rail: Let them continue to trending content without a prompt, penalty, or forced interaction.
- A title is selected but its details or playback cannot open: Use StreamLine’s existing error and recovery behavior; don’t imply playback started or count it as qualified viewing.
- Analytics events fail or are incomplete: Don’t block browsing or playback. Exclude incomplete sessions from metric calculations according to the agreed measurement definition.
- The feature flag or experiment configuration is unavailable: Fall back to the existing homepage, including trending content.
- A title becomes unavailable after the rail loads: Re-check through existing availability behavior at selection; show the existing unavailable-title message rather than a broken playback state.
- What Spotlight must never do
- Never replace, hide, or obstruct trending content for the test cohort.
- Never show a title the user cannot access or imply that it is available when it isn’t.
- Never block the user from skipping Spotlight or require a mood, profile, or other extra step to continue browsing.
- Never count a title selection or playback start as qualified viewing; that metric requires the agreed 30-minute playback threshold.
- Never claim a title is personalized or “picked for you” unless that is actually supported by the feature.
- Never let Spotlight errors break the homepage or interfere with playback.
- Never use Spotlight eligibility or interaction data for purposes outside the agreed experiment and metrics.
- These behaviors should use existing availability, fallback, feature-flag, and analytics systems; they do not imply building new APIs or persistent storage.
### Decision log
- Decision log — scope protection
- Reuse the existing homepage rail and editorial content source; don’t build a new curator interface or recommendation system. This keeps V1 focused on testing whether hand-picked titles improve qualified viewing.
- Keep Spotlight optional and preserve the existing trending rail. Users can skip it, reducing the risk of harming DAU or viewing days while the Wanderer hypothesis is tested.
### Evals
- Evaluation targets
- Proposed targets for the experiment; confirm measurement definitions and baselines before launch.
- Accuracy — ≥99%
- In a QA audit of Spotlight impressions, at least 99% show the correct title, artwork, and destination, and the title is available to that user. Verify eligible-cohort targeting separately: 100% of audited impressions should be assigned to the intended cohort.
- Time-on-task — 20% lower median time to first playback
- Reduce the median time from homepage load to playback start for eligible Wanderers versus a comparable control group. Treat this as a directional target: Priya’s ~20-minute search is qualitative evidence from a Heavy user, not a Wanderer baseline.
- Safety / guardrail — no material engagement harm
- Keep DAU or viewing days for eligible users within 2% relative of the control group, with zero critical issues where Spotlight blocks normal browsing, hides trending content, or directs users to an unavailable title. The 2% margin is a proposed threshold and should be agreed before the experiment.

## MoSCoW scope
- **Must:** A visible Spotlight rail on the homepage for the defined Wanderer audience, using the existing homepage pattern where possible.; A small, editorially selected set of available titles. Editors must be able to choose and order titles without building a new personalization system.; Usable title cards: show artwork and title; selecting a card opens the correct title detail or playback flow.; Editorial update and fallback behavior: the rail can be refreshed through a simple agreed process; if no valid titles are available, hide the rail rather than show broken or unavailable items.; Preserve access to existing trending content. Spotlight supplements rather than replaces the Wanderer’s current discovery path, so the test does not unnecessarily disrupt familiar behavior.; Measurement needed to evaluate the hypothesis: capture eligible users/sessions, Spotlight exposure, title selection, playback start, and whether playback reaches 30 minutes. Use a consistent definition of qualified viewing rate.; Guardrail monitoring: compare DAU or viewing days for the test audience against a comparable baseline or control, using a pre-agreed definition and window.
- **Should:** A short editorial note or collection title that helps communicate the rail’s point of view, provided it does not delay the test.; A simple way for users to dismiss or skip past the rail without blocking access to trending titles.; A comparable control group or holdout, if existing experimentation tools support it within the sprint.; Basic editorial reporting on which rail titles are selected and how often each is viewed, to help interpret results.
- **Could:** Mood-based or context-led versions of the rail.; Curator names, profiles, or follow functionality.; “Why this was selected” explanations.; User feedback controls such as “more like this” or “not for me.”; Automated rotation, personalization, or optimization of title order.; Expanded rail styling or animation beyond existing design patterns.
- **Won't (now):** Replacing or removing the trending rail.; AI-generated recommendations or personalized queues.; A new search or advanced-filter system.; Curator profiles, follows, or social features.; Email digests, watch parties, or offline downloads.; Changes to playback reliability, My List sync, or cross-device resume. These are important product-health issues, but separate from this discovery-rail sprint.; A claim that the feature will reduce churn; this test measures qualified viewing and monitors DAU/viewing days, not proven retention impact.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
