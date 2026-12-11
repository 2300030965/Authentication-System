# TC017 - Protected routes and logout

| Field | Value |
|---|---|
| Test Case ID | TC017 |
| Functional area | Cross-file investigation |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Trace route protection, session handling and logout.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace route protection, session handling and logout.

## Expected result
Code0 explains the guards and logout behaviour, including limits.

## Actual result
Recorded: middleware supports cookie and Bearer authentication; logout clears the cookie; no server-side token revocation list found; a copied JWT may remain valid until expiry; no loading state during session restoration.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- auth.middleware.js:14-27 cookie first, then 'Authorization: Bearer': CONFIRMED.
- auth.controller.js:60-72 only overwrites the cookie; no token store or revocation: CONFIRMED.
- auth.route.js:34 POST /logout requires authenticate: CONFIRMED.
- Logout cookie (:62-65) sets expires now but not path/sameSite/secure options.

## Source files investigated
- `frontend/src/context/AuthContext.jsx`
- `frontend/src/App.jsx`
- `frontend/src/routes/ProtectedRoute.jsx`
- `frontend/src/routes/AuthRoute.jsx`
- `backend/src/middlewares/auth.middleware.js`
- `backend/src/controllers/auth.controller.js`
- `backend/src/routes/auth.route.js`

## Evidence reference
EV-TC017-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-11, AF-17, AF-18.

Linked application findings: AF-11 (README logout token-invalidation claim), AF-17 (No loading state during session restoration (redirect flicker)), AF-18 (No server-side token revocation after logout)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Findings confirmed from source; token reuse not runtime-tested.
