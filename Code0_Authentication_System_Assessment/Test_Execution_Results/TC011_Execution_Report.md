# TC011 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC011 - Session restoration](../Test_Cases/TC011_Session_Restoration.md) |
| Result | **PASS - static investigation** |
| Execution type | Static source review (no browser run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: App calls getUser at startup; frontend calls /users/me; middleware validates the JWT; user is loaded from the database; context is updated. Observation: no clear loading state, so a protected-route redirect flicker may occur.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- App.jsx:26-40 useEffect -> getUser() (authApi.js:40-42 GET /users/me) -> setUser/setIsAuthenticated(true) or false: CONFIRMED.
- user.route.js:16 authenticate -> getUser; auth.middleware.js:29-67 verifies JWT and loads the user: CONFIRMED.
- AuthContext.jsx:12 isAuthenticated starts false; ProtectedRoute.jsx:13-15 redirects when false; no loading flag anywhere: CONFIRMED (flicker is a static inference).

## Observations
- See AF-17.

## Linked application findings
AF-17

## Code0 defects raised
None.

## Evidence
EV-TC011-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
