# TC024 - Frontend form validation and UI behavior

| Field | Value |
|---|---|
| Test Case ID | TC024 |
| Functional area | Error handling and recovery |
| Execution type | Static source review (no browser run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static review** |

## Objective
Statically review form validation and UI behaviour across forms.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Statically review form validation and UI behaviour across forms.

## Expected result
Code0 reports validation, UI and accessibility issues accurately.

## Actual result
Recorded 27 static scenarios. Findings: Register catch bug; reset navigation issue; profile verification button has no onClick/resend API; name, e-mail, password and OTP validation mismatches; React Hook Form onChange behaviour; OTP controls remain active; accessibility concerns; protected-route loading/redirect flicker. No browser runtime test claimed.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Register.jsx:49-52 err vs error: CONFIRMED.
- Profile.jsx:110-114 button has no onClick: CONFIRMED.
- Register.jsx:74 name regex /^[A-Za-z0-9 _]{2,}$/ vs model maxlength 50 (user.model.js:17): CONFIRMED mismatch; message text at :75 is a sentence fragment.
- All forms use mode 'onChange' (e.g. Login.jsx:23).
- VerifyOtp.jsx:15 five inputs; :83-87 auto-submit effect; input has no label/aria-label (:107-117): CONFIRMED.
- Backend email regex (user.model.js:26) accepts TLDs of 2-3 chars; frontend regex (Register.jsx:90) accepts 2+: CONFIRMED mismatch.

## Source files investigated
- `frontend/src/pages/auth/Register.jsx`
- `frontend/src/pages/auth/Login.jsx`
- `frontend/src/pages/auth/ResetPassword.jsx`
- `frontend/src/pages/auth/VerifyOtp.jsx`
- `frontend/src/pages/user/Profile.jsx`
- `frontend/src/components/FormInput.jsx`
- `frontend/src/components/PasswordInput.jsx`

## Evidence reference
EV-TC024-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- The exact 27 scenarios were not retained; mapped findings: AF-01, AF-03, AF-04, AF-05, AF-17.

Linked application findings: AF-01 (Register error handler references wrong variable), AF-03 (Reset-password navigation may conflict with authenticated routes), AF-04 (Profile verification button is inert), AF-05 (Frontend/backend validation mismatch), AF-17 (No loading state during session restoration (redirect flicker))

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
List of the 27 scenarios.

## Conclusion
Static findings confirmed; UI behaviour not run in a browser.
