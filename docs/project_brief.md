# Project brief: first-gate placement (level 30 vs 40)
Author: [Jordan Guzman] · Date: [December 14th, 2026]


> Scenario is illustrative; data is the public Cookie Cats A/B test.

The goal of this project is a decision memo that tells a product manager whether to ship the later gate to all new players, backed by a reproducible analysis of a randomized test. The data is the public Cookie Cats A/B test, described in the DataCamp project: players were randomly assigned at install to a first gate at level 30 or level 40. I used Claude to play the product manager, outline the scenario, and define the checkpoints each deliverable must meet.

## Background scenario
Cookie Cats is a free-to-play, mobile puzzle game of the "connect-three" style that was popularized by games like Candy Crush. 
In this illustrative scenario, the game's live-ops team is considering moving the first time gate 
from level 30 to 40. A time gate is usually seen in free-to-play games as a way for the developers to create pacing that doesn't
allow players to blow through content. There is usually a way to skip them, but often requires players to spend real money or 
premium currency, creating a cycle of micro transactions.

## Decision
**Question:** Should new players get the first gate at level 40 instead of level 30?

| Option | What happens | When we would choose it |
| --- | --- | --- |
| **Ship gate 40** | Engineering moves the gate for all new installs | Day-7 retention is clearly higher under gate 40 and Day-1 retention is not meaningfully hurt |
| **Keep gate 30** | No change | Day-7 retention is clearly lower under gate 40 |
| **Run a larger test** | Re-run with more players or a longer horizon | The result is inconclusive: the test cannot tell the two gates apart |

## Hypothesis, metrics and decision rule


**Hypothesis.** Moving the first gate to level 40 lets players enjoy more of the game before the first pause, so a larger share of them are still playing 7 days after install.

| Metric | Definition | Role |
| --- | --- | --- |
| **Day-7 retention** | Share of installs who played 7 days after install (`retention_7`) | **Primary**: drives the decision |
| **Day-1 retention** | Share of installs who played 1 day after install (`retention_1`) | Secondary, and a guardrail |
| **Game rounds** | Rounds played in the first 14 days (`sum_gamerounds`) | Secondary, descriptive |

**Decision rule** 

- **Ship gate 40** if the 95% confidence interval for the Day-7 difference (gate 40 minus gate 30) lies entirely above 0, the Day-7 estimate is at least **+1.0 percentage point**, **and** the lower end of the 95% interval for the Day-1 difference is above **−0.5 percentage points**.
- **Keep gate 30** if the 95% interval for the Day-7 difference lies entirely below 0, or if it is above 0 but the estimate is under +1.0 point (a real but too-small gain).
- **Keep gate 30 and flag the trade-off** if Day-7 meets the ship bar but the Day-1 check fails. The memo reports both numbers for the product manager to weigh.
- **Run a larger test** if the Day-7 interval includes 0. The memo will report "no detectable effect", the minimum detectable effect, and the sample size a conclusive test would need.

**Minimum worthwhile effect: +1.0 percentage point in Day-7 retention.** Moving the gate takes engineering, QA and design time, and carries an unmeasured monetization risk. A lift smaller than one point is unlikely to justify that cost and risk.

**Statistical settings:** two-sided tests, alpha = 0.05; Holm correction across the secondary metrics. Full method details are in [the analysis plan](analysis_plan.md).


## Data

| Item | Detail |
| --- | --- |
| **Source** | Cookie Cats mobile game A/B test, public dataset on Kaggle |
| **Unit** | One row per player |
| **Size** | 90,189 players |
| **Assignment** | Random, at install, to `gate_30` or `gate_40` |
| **Columns** | `userid`, `version`, `sum_gamerounds`, `retention_1`, `retention_7` |
| **Access** | Downloaded by script (`make data`); raw file is never edited and not committed |

**Known limitations**

- **No revenue or ad data.** We cannot check whether a later gate costs money. This is the largest gap for the decision.
- **Two retention points only** (Day 1 and Day 7). No full retention curve and no long-term effect.
- **No install date, platform or country.** No time trends, novelty effects or segment cuts.
- **`sum_gamerounds` is measured after assignment** and can be influenced by the gate itself, so any split on it is exploratory only.


## Assumptions and risks

**Assumptions**

| Assumption | Why it matters | How we check it |
| --- | --- | --- |
| Assignment was truly random and 50/50 | Every comparison depends on it | Sample ratio mismatch test in Checkpoint 1 |
| Each player appears once | Duplicates would inflate the sample | Uniqueness test on `userid` |
| Retention flags are measured the same way in both groups | Otherwise the difference is an artifact | Confirm with the data dictionary; flag if unclear |
| The players in the test resemble future new players | The decision applies to future installs | Cannot check (no dates); stated as a limitation |

**Risks**

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Result is inconclusive | Medium | Medium | Power analysis sets expectations up front; "run a larger test" is a defined outcome |
| Choosing tests or thresholds after seeing results (p-hacking) | Low | High | Analysis plan committed before any results; git history as evidence |
| Outliers (players with thousands of rounds) distort averages | High | Low | Rank tests and trimmed robustness checks |
| Randomization failed | Low | High | Sample ratio check; if it fails, stop and report before analysis |


## Stakeholders

| Person / role | Interest | Involvement |
| --- | --- | --- |
| **Product Manager, Live Ops** | Owns the decision; wants a clear yes, no or "not yet" | Approves this brief; receives the memo |
| **Game Designer** | Proposed the change; cares about player experience | Reviews the brief for accuracy of the design rationale |
| **Monetization Lead** | Concerned a later gate reduces early purchases | Reviews risks; owns the revenue guardrail data request |
| **Engineer (Live Ops)** | Would implement the change | Informed of the recommendation; estimates ship effort |
| **Product Analyst (author)** | Runs the analysis | Responsible for all deliverables |

