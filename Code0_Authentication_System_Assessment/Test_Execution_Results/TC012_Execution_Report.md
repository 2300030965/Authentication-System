# TC012 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC012 - Authentication error handling](../Test_Cases/TC012_Authentication_Error_Handling.md) |
| Result | **PASS - static investigation** |
| Execution type | Static source review (no runtime HTTP test) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Investigated: wrong password; unknown email; missing JWT; invalid JWT; expired JWT; Mongoose validation errors; duplicate-key errors; internal server errors. Finding: the Register catch block declares 'error' but references 'err'.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- Wrong password: service :133-135 -> 400. Unknown email: :127-129 -> 404.
- Missing/invalid/expired JWT: auth.middleware.js:32-34, :40-45 -> 401 'Unauthorized' (expired and invalid are handled identically).
- Validation errors: error.middleware.js:31-38 -> 400. Duplicate key: :41-44 -> 400. Default 500: :21.
- Register.jsx:49 catch (error) but :51-52 use err: CONFIRMED.

## Observations
- See AF-01. error.middleware.js:70 returns err.message for any error, which may expose internal messages (see AF-22).

## Linked application findings
AF-01

## Code0 defects raised
None.

## Evidence
EV-TC012-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
