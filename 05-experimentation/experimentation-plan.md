# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | a curator-written "Why You'll Love This" label on Spotlight movie cards and the movie detail screen |
| Persona | Tom, The Lapsed Cinephile (UXR-04): a discerning film lover who cancelled StreamLine because it felt like "a warehouse" |
| Expected outcome | more Wanderers find something and press play in their first month, so fewer cancel |
| Primary success metric | month-one retention for new Wanderers |
| Baseline rate | ~77% (Spotlight cohorts at month one: 74–79%) |
| Guardrail metric | Power User sessions per week (baseline 4.8) |
| Guardrail boundary | 5% drop |
| Second guardrail | Movie completion rate must not decrease (catches labels that oversell a film) |
| Minimum Detectable Effect | +5 pts |
| Sample size per arm | 1,023 |
| Traffic split | 50 / 50, new Wanderers randomized by user ID |
| Test duration | 60 days |
| Significance threshold | 95% confidence (p < 0.05) |

## Control vs. Variant
- **Control (A):** Home: Spotlight collection of eight movie cards with no recommendation label. Movie details: poster, description, genre, runtime and Play button. Now playing: confirmation screen with a Back to Home button. Today nothing tells viewers why a pick is worth their evening; Tom cancelled after his rows filled with sequels (UXR-04), and only 29% of visitors press play (M3 funnel).
- **Variant (B):** Same as control, plus one change: a curator-written "Why You'll Love This" label (20 words or fewer) on every Spotlight movie card, with the same label on the movie detail screen. If a label is missing, it's hidden rather than shown empty.
- **Held constant (isolation check):** Same eight Spotlight movies in the same order, same card and poster design, same detail screen layout, same Play flow and Now Playing screen, same home rows outside Spotlight, same recommendation algorithm, same app version on all devices, same randomization (new Wanderers by user ID) and same 60-day window.

## Hypothesis
> I believe that a curator-written "Why You'll Love This" label on Spotlight movie cards and the movie detail screen for Tom, The Lapsed Cinephile (UXR-04): a discerning film lover who cancelled StreamLine because it felt like "a warehouse" will result in more Wanderers find something and press play in their first month, so fewer cancel, as measured by a +5 pts change in month-one retention for new Wanderers within 60 days. We will protect Power User sessions per week (baseline 4.8) throughout the test.

## Shipping criteria
> We will **ship** if month-one retention for new Wanderers improves by ≥ +5 pts at 95% confidence (p < 0.05) and Power User sessions per week (baseline 4.8) does not reach 5% drop after 60 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 60 days, no results reviewed before this date.
