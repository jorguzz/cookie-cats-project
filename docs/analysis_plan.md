# Analysis Plan: Gate 30 vs Gate 40 Decision

Committed: December 14th, 2026.

## Hypotheses
H0: Day-7 retention is the same in both arms.
H1: Day-7 retention differs (two-sided test).

## Metrics
Primary: Day-7 retention, the share of players with retention_7 = True.
Guardrail: Day-1 retention, the share of players with retention_1 = True.
Secondary (descriptive): rounds played in the first 14 days (sum_gamerounds).
Guardrails not in this data: revenue, ad impressions (requested).

## Method
alpha = 0.05, two-sided. Two-proportion z-test. 95% interval for the
difference (Newcombe), cross-checked by bootstrap with 10,000 resamples.
Holm correction across the secondary metrics.
Minimum worthwhile effect: +1.0 points, because going from 19% to 20% means 
about 1 in 20 more players still playing after a week. That's about a 5% improvement. 
Revenue would also be another backer, but that data is a limitation and not available to us.

## Method
alpha = 0.05, two-sided.
- Retention (D7 and D1): two-proportion z-test. 95% interval for the
  difference (Newcombe), cross-checked by bootstrap with 10,000 resamples.
- Rounds: Mann-Whitney rank test, because the distribution is heavily
  skewed. 95% bootstrap interval for the difference in means and medians.
- Multiple comparisons: Holm correction across the secondary p-values
  (D1 and rounds). D7 is the only primary test and is not adjusted.
- The D1 guardrail is judged by its 95% interval against the margin
  below, not by a p-value.

Minimum worthwhile effect: +1.0 percentage point in Day-7 retention.
Going from about 19% to 20% means about 1 in 20 more players still
playing after a week, which is about a 5% relative improvement. Revenue
data would be another way to justify this number, but it is not available.

Day-1 margin: 0.5 percentage points, half the minimum worthwhile effect,
because players lost on Day 1 never reach a monetization point.

## Checks before analysis
- Sample ratio mismatch: chi-square test on arm sizes against a 50/50
  split. If p < 0.01, stop and report before running any comparisons.
- Duplicates, missing values and ranges are checked in the data audit.

## Risks
- No revenue or ad data: a retention gain could still cost money, so any
  "ship" recommendation is conditional on a revenue check.
- Randomization may have failed: handled by the sample ratio check above.
- Outliers (players with thousands of rounds) can distort means: rounds use
  a rank test, and a robustness check reruns results with the top 0.1% trimmed.
- The result may be inconclusive: the power analysis (Checkpoint 2) states
  the smallest effect the test can detect.

## Open data requests
- Revenue per player and ad impressions for both arms.
- Install dates, for a true retention curve and novelty-effect checks.
- Day-14 and Day-30 retention for both arms.
