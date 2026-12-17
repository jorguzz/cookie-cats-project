# cookie-cats-project

Gate placement A/B test: should the first gate move from level 30 to 40?

Scenario is illustrative; data is the public Cookie Cats A/B test. This is a portfolio project, not work for any company.

Decision: Ship the level-40 gate to all new players, keep the level-30 gate, or run a larger test.
Primary metric: Day-7 retention. Guardrail: Day-1 retention.
Status: Checkpoint 0. The brief and analysis plan are committed before any analysis.
Result: To come.

Documentation
Project brief: the question, stakeholders, scope and risks
Analysis plan: metrics, tests and the decision rule, committed before any results
Run it

Requires Python 3.12 or later.

make setup     # install pinned dependencies
make data      # download and validate the raw file (Checkpoint 1)
make analysis  # tests, intervals, robustness checks (Checkpoint 3)
make report    # figures and memo (Checkpoints 5-6)
make test      # run all tests

The raw data is not committed. To download it you need a Kaggle API token saved as ~/.kaggle/kaggle.json. Never commit that file.

Repo guide
docs/: brief, plan, data dictionary, audit, memo, decision log
data/raw/: downloaded data, never edited (not committed)
src/: analysis code
tests/: data checks and unit tests
reports/figures/: charts
Limits

The data has no revenue, install dates or platform. See the brief for details.
