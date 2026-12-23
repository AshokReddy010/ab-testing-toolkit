# Changelog

## 1.2.0 (23 December 2026)

- Python 3.11 or later (3.10 reached end of life in October 2026).
- Stricter CI: formatting checked, type checks with mypy, and a 90% coverage floor (98% today).
- Licence metadata as an SPDX expression, which setuptools requires from February 2027.
- Dependency audits with pip-audit, CodeQL static analysis and weekly Dependabot updates; a security policy.

## 1.1.0 (18 October 2026)

- Experiment Desk: a browser page that runs this package in Pyodide to plan a test, read out an experiment from a
  CSV and run the peeking simulation, without the data leaving the browser.

## 1.0.0 (5 October 2026)

First release.

- Sample size and duration for proportions and means; sample-ratio-mismatch check; z and Welch tests; CUPED;
  Bonferroni, Holm and Benjamini–Hochberg corrections; a ship / don't ship / inconclusive / don't trust readout.
- A validation study by simulation: false-positive rates, power, interval coverage, and the cost of peeking.
