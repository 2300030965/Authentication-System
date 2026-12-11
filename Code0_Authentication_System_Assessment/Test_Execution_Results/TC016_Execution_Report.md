# TC016 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC016 - Registration and OTP workflow](../Test_Cases/TC016_Registration_OTP.md) |
| Result | **PASS - static investigation** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: 5-digit OTP from Math.random; 5-minute expiry; VerifyOtp sends verificationCode; service deletes older unverified records before validation; OTP cap counts unverified records not attempts; 'wait an hour' message has no matching one-hour check; cleanup uses 30 minutes; README uses 'otp' instead of 'verificationCode'; email failure may leave an unverified record; Register error/err mismatch.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- user.model.js:81-92: first digit 1-9 + 4 digits via Math.random -> 5 digits; expiry Date.now()+5*60*1000: CONFIRMED.
- authApi.js:20-24 sends verificationCode; backend/README.md:128 documents otp: CONFIRMED.
- auth.service.js:79-86 deletes other unverified entries before the OTP check (:89): CONFIRMED.
- auth.service.js:30-40 cap = attempts.length >= 3 of unverified records; message says 'try again after an hour' but no time check exists: CONFIRMED.
- deleteUnverifiedAccounts.js:9,18 30-minute interval/cut-off: CONFIRMED.
- auth.service.js:43-54 user created and saved (:43-51) before sendOTPCode (:54); a send failure leaves the unverified record: CONFIRMED.
- Register.jsx:49-52 error/err: CONFIRMED.

## Observations
- See AF-01, AF-10, AF-14, AF-26, AF-27.

## Linked application findings
AF-01, AF-10, AF-14, AF-26, AF-27

## Code0 defects raised
None.

## Evidence
EV-TC016-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
