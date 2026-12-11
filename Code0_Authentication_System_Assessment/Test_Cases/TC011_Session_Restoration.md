# TC011 - Session restoration

| Field | Value |
|---|---|
| Test Case ID | TC011 |
| Functional area | Cross-file investigation |
| Execution type | Static source review (no browser run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - static investigation** |

## Objective
Trace how the session is restored on page load.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace how the session is restored on page load.

## Expected result
Code0 traces startup restoration and notes edge cases.

## Actual result
Recorded: App calls getUser at startup; frontend calls /users/me; middleware validates the JWT; user is loaded from the database; context is updated. Observation: no clear loading state, so a protected-route redirect flicker may occur.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- App.jsx:26-40 useEffect -> getUser() (authApi.js:40-42 GET /users/me) -> setUser/setIsAuthenticated(true) or false: CONFIRMED.
- user.route.js:16 authenticate -> getUser; auth.middleware.js:29-67 verifies JWT and loads the user: CONFIRMED.
- AuthContext.jsx:12 isAuthenticated starts false; ProtectedRoute.jsx:13-15 redirects when false; no loading flag anywhere: CONFIRMED (flicker is a static inference).

## Source files investigated
- `frontend/src/App.jsx`
- `frontend/src/api/authApi.js`
- `frontend/src/context/AuthContext.jsx`
- `frontend/src/routes/ProtectedRoute.jsx`
- `backend/src/middlewares/auth.middleware.js`
- `backend/src/routes/user.route.js`

## Evidence reference
EV-TC011-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- See AF-17.

Linked application findings: AF-17 (No loading state during session restoration (redirect flicker))

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Workflow and the missing loading state are confirmed from source; visual flicker not browser-verified.
