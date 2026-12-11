# TC021 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC021 - Security middleware and configuration](../Test_Cases/TC021_Security_Middleware.md) |
| Result | **PASS - static audit** |
| Execution type | Static source review (no runtime test) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded static audit of 24 scenarios: Helmet defaults; CORS APP_ORIGIN with credentials; global rate limit 120 requests/minute; HttpOnly cookie; Secure and SameSite not explicitly set; JWT returned in JSON; reset token in application/request logs; generic errors may expose messages. Deployment TLS and reverse-proxy behaviour unknown. No runtime exploit testing claimed.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- app.js:29 helmet() defaults; :37-43 cors origin [APP_ORIGIN], credentials true; :22 trust proxy 1.
- rateLimit.middleware.js:16-17 windowMs 60000, max 120: CONFIRMED.
- sendToken.js:17-20 httpOnly only; no secure/sameSite: CONFIRMED.
- app.js:86-98 request logger logs req.url; development mode also logs headers and body (:88-93).
- error.middleware.js:68-71 returns err.message.

## Observations
- backend/README.md:152 claims 'HttpOnly, Secure, and SameSite=Strict' cookies - this is not what the code sets.
- See AF-06, AF-07, AF-08, AF-22.

## Linked application findings
AF-06, AF-07, AF-08, AF-22

## Code0 defects raised
None.

## Evidence
EV-TC021-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
List of the 24 scenarios, original prompt.
