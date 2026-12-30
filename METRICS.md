# Software Metrics and Results

Measurements from the final review run on 2026-12-30. Targets are shown separately from measured results; local timings are not production guarantees.

| Metric | Definition and method | Target | Result |
|---|---|---|---|
| Requirement coverage | SRS requirements with an implementation and at least one mapped automated test / 12 | 100% | 12/12 = 100% |
| Test pass rate | Passing tests / tests executed | 100% | 11/11 = 100% |
| Branch coverage | Executed branch arcs / total branch arcs, coverage.py 7.18.1 with `--branch` over `app.py`, `booking.py`, `database.py` | Report measured result | 60/74 = 81.1% |
| Combined code coverage | coverage.py statement and branch coverage | CI floor 85% | 89% |
| Defect density | Known open defects / application SLOC | Report count and source-line basis | 0 known open / 444 SLOC = 0.00 known open defects/KLOC after this review; not a claim of defect-free software |
| Search response time | p95 Flask test-client route time with 1,000 seeded bookings, 250 measured requests | < 1 second | 4.571 ms |
| Summary response time | p95 Flask test-client report route time with the same dataset | < 1 second | 29.426 ms |
| Maintainability | Radon 6.0.1 cyclomatic complexity and source size for application modules | Report tool, scope and results | Mean complexity 3.0 (A); highest block `parse_slot` 6 (B); 444 SLOC |

## Measurement environment

- Date: 2026-12-30
- OS: Windows 11, build 10.0.26300
- Python: 3.13.9 (Anaconda)
- CPU identifier: Intel64 Family 6 Model 126 Stepping 5, GenuineIntel
- Dataset: 1,000 SQLite booking rows across the three seeded rooms
- Route benchmark: `python tools/measure_metrics.py`; 25 warm-ups and 250 samples per route using Flask's in-process test client
- Test and coverage: `python -m coverage run --branch --source=app,booking,database -m unittest discover -s tests -v`
- Source size: Radon SLOC for `app.py` (271), `booking.py` (101), and `database.py` (72), total 444

The benchmark excludes network latency and is a local development measurement. A passing test suite and zero known open defects do not prove absence of defects. Branch coverage describes the exercised code paths; it does not measure requirement correctness by itself.