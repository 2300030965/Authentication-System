# TC018 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC018 - Forgot-password and reset-password workflow](../Test_Cases/TC018_Password_Reset.md) |
| Result | **PASS** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: reset token hashed with SHA-256; 15-minute expiry; raw token logged; sendResetLink not awaited; unknown email returns 404; reset clears token data; frontend sets authenticated true and navigates to /login; AuthRoute may redirect to /profile; email template says 10 minutes while the service uses 15.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- user.model.js:106-116 randomBytes(20), SHA-256, expiry +15 min: CONFIRMED.
- auth.service.js:157 raw token logged; :164 no await; :177 404 'User not found': CONFIRMED.
- auth.service.js:220-225 password set, token fields cleared: CONFIRMED.
- emailTemplates.js:67 says 10 minutes: CONFIRMED mismatch.
- ResetPassword.jsx:37-41 setIsAuthenticated(true) then navigate('/login'); App.jsx:45-50 puts /login and /password/reset/:token under AuthRoute, which redirects authenticated users to /profile (AuthRoute.jsx:12-14): CONFIRMED statically.

## Observations
- See AF-02, AF-03, AF-06, AF-13, AF-24.

## Linked application findings
AF-02, AF-03, AF-06, AF-13, AF-24

## Code0 defects raised
None.

## Evidence
EV-TC018-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
