# TC024 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC024 - Frontend form validation and UI behavior](../Test_Cases/TC024_Form_Validation_UI.md) |
| Result | **PASS - static review** |
| Execution type | Static source review (no browser run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded 27 static scenarios. Findings: Register catch bug; reset navigation issue; profile verification button has no onClick/resend API; name, e-mail, password and OTP validation mismatches; React Hook Form onChange behaviour; OTP controls remain active; accessibility concerns; protected-route loading/redirect flicker. No browser runtime test claimed.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- Register.jsx:49-52 err vs error: CONFIRMED.
- Profile.jsx:110-114 button has no onClick: CONFIRMED.
- Register.jsx:74 name regex /^[A-Za-z0-9 _]{2,}$/ vs model maxlength 50 (user.model.js:17): CONFIRMED mismatch; message text at :75 is a sentence fragment.
- All forms use mode 'onChange' (e.g. Login.jsx:23).
- VerifyOtp.jsx:15 five inputs; :83-87 auto-submit effect; input has no label/aria-label (:107-117): CONFIRMED.
- Backend email regex (user.model.js:26) accepts TLDs of 2-3 chars; frontend regex (Register.jsx:90) accepts 2+: CONFIRMED mismatch.

## Observations
- The exact 27 scenarios were not retained; mapped findings: AF-01, AF-03, AF-04, AF-05, AF-17.

## Linked application findings
AF-01, AF-03, AF-04, AF-05, AF-17

## Code0 defects raised
None.

## Evidence
EV-TC024-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
List of the 27 scenarios.
