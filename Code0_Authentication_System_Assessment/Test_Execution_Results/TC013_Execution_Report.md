# TC013 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC013 - Repeated login question consistency](../Test_Cases/TC013_Login_Consistency.md) |
| Result | **PASS** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Investigated: password hashing; password comparison; JWT generation; cookie and JSON token responses; frontend authentication behaviour. Repeated explanations were checked for consistency.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- Hashing: bcryptjs, salt 10, pre-save hook user.model.js:64-73. Compare: :76-78. JWT: :95-98 payload {userId}, expiry JWT_EXPIRES_IN.
- sendToken.js:17-20 sets 'token' cookie (httpOnly) and :23-26 also returns token in JSON: CONFIRMED.
- Login.jsx:37-41 stores user in context and navigates to /profile; the JSON token is not stored by the frontend.

## Observations
- See AF-07 and AF-08.

## Linked application findings
AF-07, AF-08

## Code0 defects raised
None.

## Evidence
EV-TC013-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompts/answers per repetition.
