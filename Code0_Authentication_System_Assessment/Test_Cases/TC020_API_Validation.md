# TC020 - API input validation and sanitization

| Field | Value |
|---|---|
| Test Case ID | TC020 |
| Functional area | Security-oriented investigation |
| Execution type | Static source review (no runtime HTTP test) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static audit** |

## Objective
Statically audit API input handling.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Statically audit API input handling.

## Expected result
Code0 identifies validation and sanitisation gaps without claiming exploitation.

## Actual result
Recorded static audit of 16 scenarios: reset token logging; unescaped name in e-mail HTML; missing/null body and type validation gaps; possible NoSQL injection gap; frontend/backend validation mismatch; account enumeration. No live exploitation or HTTP testing is claimed.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Services only check truthiness (auth.service.js:15, :62, :118, :146, :190-196); no type checks: CONFIRMED. Express JSON parsing (app.js:50) can deliver objects as field values.
- emailTemplates.js:20,64 interpolate ${name} unescaped: CONFIRMED.
- auth.service.js:151 and :123 pass request-derived email to findOne unvalidated: possible operator-object gap (not exploited).
- auth.service.js:177 404 'User not found' enables enumeration: CONFIRMED.

## Source files investigated
- `backend/src/services/auth.service.js`
- `backend/src/utils/emailTemplates.js`
- `backend/src/models/user.model.js`
- `backend/src/app.js`
- `frontend/src/pages/auth/Register.jsx`

## Evidence reference
EV-TC020-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- The exact list of 16 scenarios was not retained; findings map to AF-05, AF-06, AF-15, AF-24, AF-25.

Linked application findings: AF-05 (Frontend/backend validation mismatch), AF-06 (Reset token and request URL logging exposure), AF-15 (User name inserted into e-mail HTML without escaping), AF-24 (Account enumeration via differing responses), AF-25 (Possible query-operator (NoSQL injection) gap from untyped input)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
List of the 16 scenarios, original prompt.

## Conclusion
Static gaps confirmed; exploitability not tested.
