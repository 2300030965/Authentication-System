# TC008 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC008 - Authentication controller and service integration](../Test_Cases/TC008_Controller_Service_Integration.md) |
| Result | **PASS - source findings identified** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: six controller exports are wrapped with catchErrors; forgotPasswordService calls sendResetLink without await; the asynchronous rejection can escape the service's catch; comments do not match the actual logout/reset HTTP methods; the raw reset token is logged.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- auth.controller.js exports register(:18), verifyOtp(:34), login(:47), logout(:60), forgotPassword(:79), resetPassword(:95) - six, all wrapped in catchErrors: CONFIRMED.
- auth.service.js:164 sendResetLink(...) has no await: CONFIRMED.
- auth.controller.js:57 comment says GET /logout; route is POST (auth.route.js:34): CONFIRMED.
- auth.controller.js:92 comment says POST reset; route is PUT (auth.route.js:40): CONFIRMED.
- auth.service.js:157 logs the raw reset token: CONFIRMED.

## Observations
- See AF-02, AF-06, AF-23.

## Linked application findings
AF-02, AF-06, AF-23

## Code0 defects raised
None.

## Evidence
EV-TC008-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
