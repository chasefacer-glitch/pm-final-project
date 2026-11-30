# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | a "Why You'll Love This" label on Spotlight movie cards and the movie detail screen |
| Persona | Wanderers (subscribers who scroll and give up before pressing play) |
| Expected outcome | more of them pressing play in their first month and fewer canceling |
| Primary success metric | month-one retention |
| Baseline rate | ~65% (full catalog: 63-68%) |
| Guardrail metric | Power User sessions per week (baseline 4.8) |
| Guardrail boundary | 5% drop |
| Second guardrail | Movie completion rate (M4 PRD), must not decrease |
| Minimum Detectable Effect | +10 pts |
| Sample size per arm | 329 |
| Traffic split | 50 / 50, new Wanderers randomized by user ID |
| Test duration | 60 days |
| Significance threshold | 95% confidence (p < 0.05) |

## Control vs. Variant
- **Control (A):** Home: Spotlight collection of eight movie cards with no recommendation label. Movie details: poster, description, genre, runtime and Play button. Now playing: confirmation screen with a Back to Home button. Today Wanderers scroll for ~20 minutes and leave without watching (UXR-01); only 29% of visitors press play (M3 funnel).
- **Variant (B):** Same as control, plus one change: a "Why You'll Love This" label (20 words or fewer) on every Spotlight movie card, with the same label on the movie detail screen. If a label is missing, it's hidden rather than shown empty.
- **Held constant (isolation check):** Same eight Spotlight movies in the same order, same card and poster design, same detail screen layout, same Play flow and Now Playing screen, same home rows outside Spotlight, same recommendation algorithm, same app version on all devices, same randomization (new Wanderers by user ID) and same 60-day window.

## Hypothesis
> I believe that a "Why You'll Love This" label on Spotlight movie cards and the movie detail screen for Wanderers (subscribers who scroll and give up before pressing play) will result in more of them pressing play in their first month and fewer canceling, as measured by a +10 pts change in month-one retention within 60 days. We will protect Power User sessions per week (baseline 4.8) throughout the test.

## Shipping criteria
> We will **ship** if month-one retention improves by ≥ +10 pts at 95% confidence (p < 0.05) and Power User sessions per week (baseline 4.8) does not reach 5% drop after 60 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 60 days, no results reviewed before this date.
