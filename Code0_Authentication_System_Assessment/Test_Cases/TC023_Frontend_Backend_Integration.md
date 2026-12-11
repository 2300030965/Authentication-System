# TC023 - Frontend/backend API integration

| Field | Value |
|---|---|
| Test Case ID | TC023 |
| Functional area | Cross-file investigation |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Compare frontend API usage, backend routes and documentation.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Compare frontend API usage, backend routes and documentation.

## Expected result
Code0 identifies mismatches between code and documentation.

## Actual result
Recorded: VITE variable mismatch; OTP README payload mismatch; reset confirmPassword omitted from docs; logout docs omit authentication and overstate token invalidation; Register error/err bug; README claims Axios interceptors that were not found; route comments mismatch actual HTTP methods; reset navigation issue; forgot-password async e-mail issue.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- authApi.js endpoints match auth.route.js methods/paths (POST login/register/logout/verify-otp/password/forgot; PUT password/reset/:token; GET users/me): CONFIRMED.
- backend/README.md:128 'otp' vs code 'verificationCode'; :139 body shows only password but service requires confirmPassword (auth.service.js:194): CONFIRMED.
- backend/README.md:133-134 'Logout and invalidate token' with no auth noted vs auth.route.js:34 authenticate and cookie-clear only: CONFIRMED.
- frontend/README.md:53, :88, :109 claim interceptors; axiosClient.js has none: CONFIRMED.

## Source files investigated
- `frontend/src/api/authApi.js`
- `frontend/src/config/axiosClient.js`
- `backend/src/routes/auth.route.js`
- `backend/src/controllers/auth.controller.js`
- `backend/README.md`
- `frontend/README.md`
- `README.md`

## Evidence reference
EV-TC023-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-01, AF-02, AF-03, AF-09 to AF-12, AF-23, AF-29.

Linked application findings: AF-01 (Register error handler references wrong variable), AF-02 (Forgot-password service does not await asynchronous e-mail sending), AF-03 (Reset-password navigation may conflict with authenticated routes), AF-09 (README environment variable mismatch (VITE_API_BASE_URL)), AF-10 (README OTP payload mismatch), AF-11 (README logout token-invalidation claim), AF-12 (README Axios interceptor claim), AF-23 (Route comments do not match actual HTTP methods), AF-29 (README reset body omits confirmPassword)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Documentation/code mismatches confirmed.
