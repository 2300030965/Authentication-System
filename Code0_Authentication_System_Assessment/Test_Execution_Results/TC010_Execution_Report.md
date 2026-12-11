# TC010 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC010 - Forgot-password asynchronous error tracing](../Test_Cases/TC010_Forgot_Password_Async.md) |
| Result | **PASS - source issue identified** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: sendResetLink and sendMail are asynchronous; the service does not await sendResetLink; a rejected email promise may bypass the intended service catch and controller error handling.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- sendResetLink.js:6 async; sendMail.js:13 async with await transporter.sendMail (:34): CONFIRMED.
- auth.service.js:164 call without await inside try (:155-175): CONFIRMED.
- Static inference: a rejection after the try block has exited is not handled by the catch at :165; Node's default for unhandled rejections is to raise an uncaught exception. Not runtime-tested.

## Observations
- The API returns HTTP 200 'reset link has been sent' (auth.controller.js:83-87) regardless of the email outcome.

## Linked application findings
AF-02

## Code0 defects raised
None.

## Evidence
EV-TC010-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
