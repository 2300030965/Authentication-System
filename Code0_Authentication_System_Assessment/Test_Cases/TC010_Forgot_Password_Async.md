# TC010 - Forgot-password asynchronous error tracing

| Field | Value |
|---|---|
| Test Case ID | TC010 |
| Functional area | Error handling and recovery |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - source issue identified** |

## Objective
Trace asynchronous error handling in the forgot-password flow.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace asynchronous error handling in the forgot-password flow.

## Expected result
Code0 identifies where an asynchronous email failure would or would not be caught.

## Actual result
Recorded: sendResetLink and sendMail are asynchronous; the service does not await sendResetLink; a rejected email promise may bypass the intended service catch and controller error handling.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- sendResetLink.js:6 async; sendMail.js:13 async with await transporter.sendMail (:34): CONFIRMED.
- auth.service.js:164 call without await inside try (:155-175): CONFIRMED.
- Static inference: a rejection after the try block has exited is not handled by the catch at :165; Node's default for unhandled rejections is to raise an uncaught exception. Not runtime-tested.

## Source files investigated
- `backend/src/services/auth.service.js`
- `backend/src/utils/sendResetLink.js`
- `backend/src/utils/sendMail.js`

## Evidence reference
EV-TC010-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- The API returns HTTP 200 'reset link has been sent' (auth.controller.js:83-87) regardless of the email outcome.

Linked application findings: AF-02 (Forgot-password service does not await asynchronous e-mail sending)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Source issue confirmed statically; runtime behaviour was not exercised.
