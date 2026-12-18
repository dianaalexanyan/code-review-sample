![Code review: the code ran, but the answer was wrong. Revenue for each $1 spent on ads: 5.25 before, 0.59 after](docs/banner-code-review.png)

# Code review sample

[![tests](https://github.com/dianaalexanyan/code-review-sample/actions/workflows/tests.yml/badge.svg)](https://github.com/dianaalexanyan/code-review-sample/actions/workflows/tests.yml) ![Python](docs/badges/python-59636e.svg) ![SQLite](docs/badges/sqlite-59636e.svg) ![Security](docs/badges/security-59636e.svg) ![pytest](docs/badges/pytest-59636e.svg)

What I deliver when I review code: a short written report in order of priority, the fixed code, and tests that prove each finding.

![Seven findings in order of priority](docs/code-review-sample.png)

- [`REVIEW.md`](REVIEW.md): the report
- [`before/sync_ads.py`](before/sync_ads.py): the code under review. **It has mistakes on purpose; don't reuse it.**
- [`after/sync_ads.py`](after/sync_ads.py): the fixed version
- [`tests/test_findings.py`](tests/test_findings.py): one test per finding, run against both versions

The script was written for this sample. It is not client code, and the API key in it is not real.

## Run the tests

```bash
pip install pytest requests
pytest
```
