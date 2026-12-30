# Test Plan and Results

## Automated suite

Run from the repository root after installing `requirements-dev.txt`:

```powershell
python -m unittest discover -s tests -v
python -m coverage run --branch --source=app,booking,database -m unittest discover -s tests -v
python -m coverage report --fail-under=85
```

The suite uses Flask's test client and a fresh temporary SQLite database per test. It does not contact external services or use the local demo database.

## Requirement traceability and latest run

| Requirement | Automated test | Result |
|---|---|---|
| FR-01 | `test_fr01_login_accepts_valid_and_rejects_invalid_credentials` | Pass |
| FR-02 | `test_fr02_role_guards_and_csrf_protect_state_changes` | Pass |
| FR-03 | `test_fr03_search_filters_capacity_and_overlapping_bookings` | Pass |
| FR-04 | `test_fr04_fr05_valid_booking_conflict_adjacency_and_invalid_slots` | Pass |
| FR-05 | `test_fr04_fr05_valid_booking_conflict_adjacency_and_invalid_slots` | Pass |
| FR-06 | `test_fr06_owner_isolation_and_pending_cancellation` | Pass |
| FR-07 | `test_fr07_reschedule_keeps_identity_and_rejects_conflict` | Pass |
| FR-08 | `test_fr08_approver_records_decisions_and_rejects_repeats` | Pass |
| FR-09 | `test_fr09_admin_can_create_edit_and_deactivate_rooms` | Pass |
| FR-10 | `test_fr10_admin_manages_users_without_exposing_hashes_or_disabling_self` | Pass |
| FR-11 | `test_fr11_report_counts_each_booking_status` | Pass |
| FR-12 | `test_fr12_database_persists_after_app_restart` | Pass |

Latest run: 2026-12-30, Python 3.13.9 on Windows 11, 11 tests passed, 0 failed. Combined coverage was 89%; branch-only coverage was 81.1% (60 of 74 arcs) using coverage.py 7.18.1. Details are in [METRICS.md](METRICS.md).

## Manual acceptance

The automated route tests cover sign-in, role isolation, room requests, booking transitions, administration and persistence. A human UI review should still check keyboard flow, small-screen layout, and the complete employee/approver/admin journey in a browser before release.
