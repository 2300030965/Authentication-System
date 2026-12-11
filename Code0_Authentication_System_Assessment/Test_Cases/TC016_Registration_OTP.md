# TC016 - Registration and OTP workflow

| Field | Value |
|---|---|
| Test Case ID | TC016 |
| Functional area | Cross-file investigation |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static investigation** |

## Objective
Trace registration and OTP verification from UI to database cleanup.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace registration and OTP verification from UI to database cleanup.

## Expected result
Code0 traces every stage and notes edge cases.

## Actual result
Recorded: 5-digit OTP from Math.random; 5-minute expiry; VerifyOtp sends verificationCode; service deletes older unverified records before validation; OTP cap counts unverified records not attempts; 'wait an hour' message has no matching one-hour check; cleanup uses 30 minutes; README uses 'otp' instead of 'verificationCode'; email failure may leave an unverified record; Register error/err mismatch.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- user.model.js:81-92: first digit 1-9 + 4 digits via Math.random -> 5 digits; expiry Date.now()+5*60*1000: CONFIRMED.
- authApi.js:20-24 sends verificationCode; backend/README.md:128 documents otp: CONFIRMED.
- auth.service.js:79-86 deletes other unverified entries before the OTP check (:89): CONFIRMED.
- auth.service.js:30-40 cap = attempts.length >= 3 of unverified records; message says 'try again after an hour' but no time check exists: CONFIRMED.
- deleteUnverifiedAccounts.js:9,18 30-minute interval/cut-off: CONFIRMED.
- auth.service.js:43-54 user created and saved (:43-51) before sendOTPCode (:54); a send failure leaves the unverified record: CONFIRMED.
- Register.jsx:49-52 error/err: CONFIRMED.

## Source files investigated
- `frontend/src/pages/auth/Register.jsx`
- `frontend/src/pages/auth/VerifyOtp.jsx`
- `frontend/src/api/authApi.js`
- `backend/src/services/auth.service.js`
- `backend/src/models/user.model.js`
- `backend/src/utils/deleteUnverifiedAccounts.js`
- `backend/src/utils/emailTemplates.js`
- `backend/README.md`

## Evidence reference
EV-TC016-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-01, AF-10, AF-14, AF-26, AF-27.

Linked application findings: AF-01 (Register error handler references wrong variable), AF-10 (README OTP payload mismatch), AF-14 (OTP attempt cap and message mismatch), AF-26 (Failed OTP e-mail leaves an unverified record), AF-27 (OTP generated with Math.random)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
All recorded findings confirmed from source.
