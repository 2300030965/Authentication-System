# TC025 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC025 - Cross-workflow regression and consistency](../Test_Cases/TC025_Regression_Testing.md) |
| Result | **PASS - static regression review** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: 20 scenarios; 16 previous findings reopened and checked against source. Confirmed: Register catch bug; forgot-password missing await; reset navigation issue; inert verification button; validation mismatches; reset-token/request-URL logging exposure; cookie Secure/SameSite not explicit; JWT JSON response; README environment/API mismatches; no RBAC implementation (no RBAC requirement established); dependency and Node-engine concerns require qualification.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- All 16 required findings were re-checked in this documentation pass against commit c4dd29e and re-located to exact lines (see APPLICATION_FINDINGS_REGISTER.md and RETEST_REPORT.md).

## Observations
- The 20 scenarios were not individually retained.

## Linked application findings
AF-01, AF-02, AF-03, AF-04, AF-05, AF-06, AF-07, AF-08, AF-09, AF-10, AF-11, AF-12, AF-13, AF-14, AF-15, AF-16

## Code0 defects raised
None.

## Evidence
EV-TC025-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
List of the 20 scenarios; runtime re-test.
