# TC023 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC023 - Frontend/backend API integration](../Test_Cases/TC023_Frontend_Backend_Integration.md) |
| Result | **PASS** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: VITE variable mismatch; OTP README payload mismatch; reset confirmPassword omitted from docs; logout docs omit authentication and overstate token invalidation; Register error/err bug; README claims Axios interceptors that were not found; route comments mismatch actual HTTP methods; reset navigation issue; forgot-password async e-mail issue.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- authApi.js endpoints match auth.route.js methods/paths (POST login/register/logout/verify-otp/password/forgot; PUT password/reset/:token; GET users/me): CONFIRMED.
- backend/README.md:128 'otp' vs code 'verificationCode'; :139 body shows only password but service requires confirmPassword (auth.service.js:194): CONFIRMED.
- backend/README.md:133-134 'Logout and invalidate token' with no auth noted vs auth.route.js:34 authenticate and cookie-clear only: CONFIRMED.
- frontend/README.md:53, :88, :109 claim interceptors; axiosClient.js has none: CONFIRMED.

## Observations
- See AF-01, AF-02, AF-03, AF-09 to AF-12, AF-23, AF-29.

## Linked application findings
AF-01, AF-02, AF-03, AF-09, AF-10, AF-11, AF-12, AF-23, AF-29

## Code0 defects raised
None.

## Evidence
EV-TC023-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
