# TC018 - Forgot-password and reset-password workflow

| Field | Value |
|---|---|
| Test Case ID | TC018 |
| Functional area | Cross-file investigation |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Trace the full forgot/reset password flow including token handling.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace the full forgot/reset password flow including token handling.

## Expected result
Code0 traces the flow and identifies defects and inconsistencies.

## Actual result
Recorded: reset token hashed with SHA-256; 15-minute expiry; raw token logged; sendResetLink not awaited; unknown email returns 404; reset clears token data; frontend sets authenticated true and navigates to /login; AuthRoute may redirect to /profile; email template says 10 minutes while the service uses 15.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- user.model.js:106-116 randomBytes(20), SHA-256, expiry +15 min: CONFIRMED.
- auth.service.js:157 raw token logged; :164 no await; :177 404 'User not found': CONFIRMED.
- auth.service.js:220-225 password set, token fields cleared: CONFIRMED.
- emailTemplates.js:67 says 10 minutes: CONFIRMED mismatch.
- ResetPassword.jsx:37-41 setIsAuthenticated(true) then navigate('/login'); App.jsx:45-50 puts /login and /password/reset/:token under AuthRoute, which redirects authenticated users to /profile (AuthRoute.jsx:12-14): CONFIRMED statically.

## Source files investigated
- `backend/src/models/user.model.js`
- `backend/src/services/auth.service.js`
- `backend/src/utils/emailTemplates.js`
- `frontend/src/pages/auth/ForgotPassword.jsx`
- `frontend/src/pages/auth/ResetPassword.jsx`
- `frontend/src/routes/AuthRoute.jsx`
- `frontend/src/App.jsx`

## Evidence reference
EV-TC018-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-02, AF-03, AF-06, AF-13, AF-24.

Linked application findings: AF-02 (Forgot-password service does not await asynchronous e-mail sending), AF-03 (Reset-password navigation may conflict with authenticated routes), AF-06 (Reset token and request URL logging exposure), AF-13 (Reset e-mail expiry text mismatch), AF-24 (Account enumeration via differing responses)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
All recorded findings confirmed from source.
