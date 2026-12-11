# TC025 - Cross-workflow regression and consistency

| Field | Value |
|---|---|
| Test Case ID | TC025 |
| Functional area | Regression and verification |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static regression review** |

## Objective
Re-open earlier findings and re-check them against source; check cross-workflow consistency.

## Preconditions
- TC001-TC024 completed

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Re-open earlier findings and re-check them against source; check cross-workflow consistency.

## Expected result
Earlier findings are re-verified and qualified correctly.

## Actual result
Recorded: 20 scenarios; 16 previous findings reopened and checked against source. Confirmed: Register catch bug; forgot-password missing await; reset navigation issue; inert verification button; validation mismatches; reset-token/request-URL logging exposure; cookie Secure/SameSite not explicit; JWT JSON response; README environment/API mismatches; no RBAC implementation (no RBAC requirement established); dependency and Node-engine concerns require qualification.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- All 16 required findings were re-checked in this documentation pass against commit c4dd29e and re-located to exact lines (see APPLICATION_FINDINGS_REGISTER.md and RETEST_REPORT.md).

## Source files investigated
- `All files listed under AF-01 to AF-16`

## Evidence reference
EV-TC025-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- The 20 scenarios were not individually retained.

Linked application findings: AF-01 (Register error handler references wrong variable), AF-02 (Forgot-password service does not await asynchronous e-mail sending), AF-03 (Reset-password navigation may conflict with authenticated routes), AF-04 (Profile verification button is inert), AF-05 (Frontend/backend validation mismatch), AF-06 (Reset token and request URL logging exposure), AF-07 (Cookie Secure/SameSite attributes not explicitly configured), AF-08 (JWT returned in JSON body in addition to the cookie), AF-09 (README environment variable mismatch (VITE_API_BASE_URL)), AF-10 (README OTP payload mismatch), AF-11 (README logout token-invalidation claim), AF-12 (README Axios interceptor claim), AF-13 (Reset e-mail expiry text mismatch), AF-14 (OTP attempt cap and message mismatch), AF-15 (User name inserted into e-mail HTML without escaping), AF-16 (No RBAC implementation found in inspected scope)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
List of the 20 scenarios; runtime re-test.

## Conclusion
All 16 findings still reproduce in the static source.
