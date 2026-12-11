# TC008 - Authentication controller and service integration

| Field | Value |
|---|---|
| Test Case ID | TC008 |
| Functional area | Cross-file investigation |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - source findings identified** |

## Objective
Investigate how auth controllers call services and how errors propagate.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Investigate how auth controllers call services and how errors propagate.

## Expected result
Code0 explains the controller-service flow and identifies integration issues accurately.

## Actual result
Recorded: six controller exports are wrapped with catchErrors; forgotPasswordService calls sendResetLink without await; the asynchronous rejection can escape the service's catch; comments do not match the actual logout/reset HTTP methods; the raw reset token is logged.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- auth.controller.js exports register(:18), verifyOtp(:34), login(:47), logout(:60), forgotPassword(:79), resetPassword(:95) - six, all wrapped in catchErrors: CONFIRMED.
- auth.service.js:164 sendResetLink(...) has no await: CONFIRMED.
- auth.controller.js:57 comment says GET /logout; route is POST (auth.route.js:34): CONFIRMED.
- auth.controller.js:92 comment says POST reset; route is PUT (auth.route.js:40): CONFIRMED.
- auth.service.js:157 logs the raw reset token: CONFIRMED.

## Source files investigated
- `backend/src/controllers/auth.controller.js`
- `backend/src/services/auth.service.js`
- `backend/src/utils/catchErrors.js`
- `backend/src/routes/auth.route.js`

## Evidence reference
EV-TC008-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-02, AF-06, AF-23.

Linked application findings: AF-02 (Forgot-password service does not await asynchronous e-mail sending), AF-06 (Reset token and request URL logging exposure), AF-23 (Route comments do not match actual HTTP methods)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Recorded findings match the source.
