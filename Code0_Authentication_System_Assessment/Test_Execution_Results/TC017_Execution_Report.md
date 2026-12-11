# TC017 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC017 - Protected routes and logout](../Test_Cases/TC017_Protected_Routes_Logout.md) |
| Result | **PASS** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: middleware supports cookie and Bearer authentication; logout clears the cookie; no server-side token revocation list found; a copied JWT may remain valid until expiry; no loading state during session restoration.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- auth.middleware.js:14-27 cookie first, then 'Authorization: Bearer': CONFIRMED.
- auth.controller.js:60-72 only overwrites the cookie; no token store or revocation: CONFIRMED.
- auth.route.js:34 POST /logout requires authenticate: CONFIRMED.
- Logout cookie (:62-65) sets expires now but not path/sameSite/secure options.

## Observations
- See AF-11, AF-17, AF-18.

## Linked application findings
AF-11, AF-17, AF-18

## Code0 defects raised
None.

## Evidence
EV-TC017-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
