# Starter Makefile. Each target is filled in at a later checkpoint.

.PHONY: all setup data analysis report test lint

all: data analysis report

setup:
	pip install -r requirements.txt

data:  # Checkpoint 1: download and validate the raw file
	@echo "make data: not built yet (Checkpoint 1)"

analysis:  # Checkpoint 3: tests, intervals, robustness checks
	@echo "make analysis: not built yet (Checkpoint 3)"

report:  # Checkpoints 5-6: figures and memo
	@echo "make report: not built yet (Checkpoints 5-6)"

test:
	pytest -q

lint:
	ruff check .
