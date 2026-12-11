# TC013 - Repeated login question consistency

| Field | Value |
|---|---|
| Test Case ID | TC013 |
| Functional area | Repeated and follow-up questions |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Ask repeated and rephrased questions about login internals and compare answers.

## Preconditions
- TC009 completed

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Ask repeated and rephrased questions about login internals and compare answers.

## Expected result
Repeated explanations remain consistent with each other and with the source.

## Actual result
Investigated: password hashing; password comparison; JWT generation; cookie and JSON token responses; frontend authentication behaviour. Repeated explanations were checked for consistency.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Hashing: bcryptjs, salt 10, pre-save hook user.model.js:64-73. Compare: :76-78. JWT: :95-98 payload {userId}, expiry JWT_EXPIRES_IN.
- sendToken.js:17-20 sets 'token' cookie (httpOnly) and :23-26 also returns token in JSON: CONFIRMED.
- Login.jsx:37-41 stores user in context and navigates to /profile; the JSON token is not stored by the frontend.

## Source files investigated
- `backend/src/models/user.model.js`
- `backend/src/utils/sendToken.js`
- `backend/src/services/auth.service.js`
- `frontend/src/pages/auth/Login.jsx`

## Evidence reference
EV-TC013-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-07 and AF-08.

Linked application findings: AF-07 (Cookie Secure/SameSite attributes not explicitly configured), AF-08 (JWT returned in JSON body in addition to the cookie)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompts/answers per repetition.

## Conclusion
Answers consistent with the source.
