# TC012 - Authentication error handling

| Field | Value |
|---|---|
| Test Case ID | TC012 |
| Functional area | Error handling and recovery |
| Execution type | Static source review (no runtime HTTP test) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static investigation** |

## Objective
Review how authentication errors are produced and returned.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Review how authentication errors are produced and returned.

## Expected result
Code0 maps each failure scenario to the handling code correctly.

## Actual result
Investigated: wrong password; unknown email; missing JWT; invalid JWT; expired JWT; Mongoose validation errors; duplicate-key errors; internal server errors. Finding: the Register catch block declares 'error' but references 'err'.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Wrong password: service :133-135 -> 400. Unknown email: :127-129 -> 404.
- Missing/invalid/expired JWT: auth.middleware.js:32-34, :40-45 -> 401 'Unauthorized' (expired and invalid are handled identically).
- Validation errors: error.middleware.js:31-38 -> 400. Duplicate key: :41-44 -> 400. Default 500: :21.
- Register.jsx:49 catch (error) but :51-52 use err: CONFIRMED.

## Source files investigated
- `backend/src/middlewares/error.middleware.js`
- `backend/src/middlewares/auth.middleware.js`
- `backend/src/services/auth.service.js`
- `frontend/src/pages/auth/Register.jsx`

## Evidence reference
EV-TC012-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-01. error.middleware.js:70 returns err.message for any error, which may expose internal messages (see AF-22).

Linked application findings: AF-01 (Register error handler references wrong variable)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Error paths documented and finding confirmed from source.
