# TC014 - Environment configuration dependency analysis

| Field | Value |
|---|---|
| Test Case ID | TC014 |
| Functional area | Dependency and relationship analysis |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Analyse environment variable requirements and where they are used and documented.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Analyse environment variable requirements and where they are used and documented.

## Expected result
Code0 lists variables, usage and documentation mismatches accurately.

## Actual result
Recorded: README documents VITE_API_BASE_URL but source uses VITE_BACKEND_API_URL; JWT_REFRESH_SECRET is required but unused in the inspected implementation; COOKIE_EXPIRES_IN is documented as 7d while the implementation uses numeric arithmetic.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- env.js:19-39 requires 13 variables via getEnv (throws if missing, :11-13).
- axiosClient.js:6 uses import.meta.env.VITE_BACKEND_API_URL; README.md:134 and frontend/README.md:79 document VITE_API_BASE_URL: CONFIRMED.
- JWT_REFRESH_SECRET exported at env.js:30; no other file imports it: CONFIRMED. It is also absent from the backend/README.md env example (:91-118), so following the README makes startup throw.
- backend/README.md:109 COOKIE_EXPIRES_IN=7d; sendToken.js:7-9 multiplies the value by 24*60*60*1000: CONFIRMED.

## Source files investigated
- `backend/src/constants/env.js`
- `frontend/src/config/axiosClient.js`
- `README.md`
- `backend/README.md`
- `frontend/README.md`
- `backend/src/utils/sendToken.js`

## Evidence reference
EV-TC014-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-09, AF-20, AF-21.

Linked application findings: AF-09 (README environment variable mismatch (VITE_API_BASE_URL)), AF-20 (JWT_REFRESH_SECRET required but unused and undocumented), AF-21 (Cookie expiry computed once at startup; '7d' format incompatible)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
All recorded findings confirmed.
