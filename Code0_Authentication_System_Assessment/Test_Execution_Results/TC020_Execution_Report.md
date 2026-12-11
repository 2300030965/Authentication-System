# TC020 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC020 - API input validation and sanitization](../Test_Cases/TC020_API_Validation.md) |
| Result | **PASS - static audit** |
| Execution type | Static source review (no runtime HTTP test) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded static audit of 16 scenarios: reset token logging; unescaped name in e-mail HTML; missing/null body and type validation gaps; possible NoSQL injection gap; frontend/backend validation mismatch; account enumeration. No live exploitation or HTTP testing is claimed.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- Services only check truthiness (auth.service.js:15, :62, :118, :146, :190-196); no type checks: CONFIRMED. Express JSON parsing (app.js:50) can deliver objects as field values.
- emailTemplates.js:20,64 interpolate ${name} unescaped: CONFIRMED.
- auth.service.js:151 and :123 pass request-derived email to findOne unvalidated: possible operator-object gap (not exploited).
- auth.service.js:177 404 'User not found' enables enumeration: CONFIRMED.

## Observations
- The exact list of 16 scenarios was not retained; findings map to AF-05, AF-06, AF-15, AF-24, AF-25.

## Linked application findings
AF-05, AF-06, AF-15, AF-24, AF-25

## Code0 defects raised
None.

## Evidence
EV-TC020-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
List of the 16 scenarios, original prompt.
