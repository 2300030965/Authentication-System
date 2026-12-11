# TC014 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC014 - Environment configuration dependency analysis](../Test_Cases/TC014_Environment_Configuration.md) |
| Result | **PASS** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: README documents VITE_API_BASE_URL but source uses VITE_BACKEND_API_URL; JWT_REFRESH_SECRET is required but unused in the inspected implementation; COOKIE_EXPIRES_IN is documented as 7d while the implementation uses numeric arithmetic.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- env.js:19-39 requires 13 variables via getEnv (throws if missing, :11-13).
- axiosClient.js:6 uses import.meta.env.VITE_BACKEND_API_URL; README.md:134 and frontend/README.md:79 document VITE_API_BASE_URL: CONFIRMED.
- JWT_REFRESH_SECRET exported at env.js:30; no other file imports it: CONFIRMED. It is also absent from the backend/README.md env example (:91-118), so following the README makes startup throw.
- backend/README.md:109 COOKIE_EXPIRES_IN=7d; sendToken.js:7-9 multiplies the value by 24*60*60*1000: CONFIRMED.

## Observations
- See AF-09, AF-20, AF-21.

## Linked application findings
AF-09, AF-20, AF-21

## Code0 defects raised
None.

## Evidence
EV-TC014-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
