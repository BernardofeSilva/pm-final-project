# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | A1 Spotlight Curated Rail |
| Persona | The wanderer |
| Expected outcome | · |
| Primary success metric | Increase in the sessions that started to play a movie |
| Baseline rate | only 11% Sessions reaching 30+ min |
| Guardrail metric | Daily users should not go down |
| Guardrail boundary | Daily users should not go down at all |
| Second guardrail | · |
| Minimum Detectable Effect | 2 points |
| Sample size per arm | 733 |
| Traffic split | 50/50 |
| Test duration | 14 days |
| Significance threshold | 95% |

## Control vs. Variant
- **Control (A):** Priya scrolls for about 20 minutes, finds nothing she wants, and closes the app without watching—so she goes back to a DVD.
- **Variant (B):** Screens to build
Entry Point — StreamLine Home
Show a clearly labeled Spotlight rail alongside the existing trending content. Users can enter Spotlight or continue browsing as usual.
Feature Core — Spotlight Rail
Display a small, hand-picked set of available films with artwork and titles. Selecting a film opens its correct details or playback flow.
Success / Confirmation — Selected Film
Confirm the selected film with its title and a clear Play action. Keep this within the existing title-details experience where possible, rather than adding a separate confirmation step.
Functional requirements
Functional requirements
Audience eligibility: Show the Spotlight rail only to users in the agreed Wanderer test cohort; users outside the cohort must not see it during the experiment.
Homepage placement: When eligible users load the homepage, display Spotlight as a distinct rail and keep existing trending content available.
Curated content validity: Display only editor-selected titles that are published and available to that user. If no valid titles are configured, hide the rail rather than show an empty rail or unavailable titles.
Title-card content: Every displayed card must include the title name and artwork. Selecting a card must open the matching title’s details or playback flow.
Rail interaction: Users must be able to skip past Spotlight and continue to trending content without completing a Spotlight action.
Success measurement: For every eligible discovery session, record whether the user was exposed to Spotlight, selected a title, started playback, and reached 30 minutes of playback. Calculate qualified viewing rate using the agreed eligible-session denominator.
Guardrail measurement: Track daily active users or viewing days for the eligible cohort during the experiment and compare against the agreed control or baseline. Define the measurement window and acceptable decline margin before launch.
- **Held constant (isolation check):** Nothing else changed

## Hypothesis
> I believe that A1 Spotlight Curated Rail for The wanderer will result in _(not filled in)_, as measured by a 2 points change in Increase in the sessions that started to play a movie within 14 days. We will protect Daily users should not go down throughout the test.

## Shipping criteria
> We will **ship** if Increase in the sessions that started to play a movie improves by ≥ 2 points at 95% and Daily users should not go down does not reach Daily users should not go down at all after 14 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days, no results reviewed before this date.
