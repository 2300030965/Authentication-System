# TC021 - Security middleware and configuration

| Field | Value |
|---|---|
| Test Case ID | TC021 |
| Functional area | Security-oriented investigation |
| Execution type | Static source review (no runtime test) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static audit** |

## Objective
Statically audit middleware and security configuration.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Statically audit middleware and security configuration.

## Expected result
Code0 reports configuration strengths and gaps accurately and notes unknowns.

## Actual result
Recorded static audit of 24 scenarios: Helmet defaults; CORS APP_ORIGIN with credentials; global rate limit 120 requests/minute; HttpOnly cookie; Secure and SameSite not explicitly set; JWT returned in JSON; reset token in application/request logs; generic errors may expose messages. Deployment TLS and reverse-proxy behaviour unknown. No runtime exploit testing claimed.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- app.js:29 helmet() defaults; :37-43 cors origin [APP_ORIGIN], credentials true; :22 trust proxy 1.
- rateLimit.middleware.js:16-17 windowMs 60000, max 120: CONFIRMED.
- sendToken.js:17-20 httpOnly only; no secure/sameSite: CONFIRMED.
- app.js:86-98 request logger logs req.url; development mode also logs headers and body (:88-93).
- error.middleware.js:68-71 returns err.message.

## Source files investigated
- `backend/src/app.js`
- `backend/src/middlewares/rateLimit.middleware.js`
- `backend/src/middlewares/error.middleware.js`
- `backend/src/utils/sendToken.js`
- `backend/src/services/auth.service.js`

## Evidence reference
EV-TC021-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- backend/README.md:152 claims 'HttpOnly, Secure, and SameSite=Strict' cookies - this is not what the code sets.
- See AF-06, AF-07, AF-08, AF-22.

Linked application findings: AF-06 (Reset token and request URL logging exposure), AF-07 (Cookie Secure/SameSite attributes not explicitly configured), AF-08 (JWT returned in JSON body in addition to the cookie), AF-22 (Development request logger prints headers and bodies; error messages echoed)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
List of the 24 scenarios, original prompt.

## Conclusion
Configuration findings confirmed from source; production behaviour unknown.
