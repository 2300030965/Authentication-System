# TC019 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC019 - Authorization and role-based access control](../Test_Cases/TC019_RBAC_Authorization.md) |
| Result | **PASS - scope finding** |
| Execution type | Static source review (no runtime run) |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: no role or permission implementation found; no role middleware; no admin routes; JWT contains userId only; user?.role || "user" is a frontend fallback and not proof of backend authorization; no IDOR route found in the inspected scope.

## Static vs runtime
This test was a **static source investigation / audit**. No live HTTP request, browser run or exploit attempt is claimed.

## Source cross-check
- user.model.js:10-60 schema has no role field: CONFIRMED.
- user.model.js:96 payload { userId }: CONFIRMED.
- Only two protected routes (auth.route.js:34, user.route.js:16); both use authenticate only; /users/me returns req.user: CONFIRMED.
- Profile.jsx:93 renders user?.role || 'user': CONFIRMED.

## Observations
- Classified as a SCOPE FINDING, not a confirmed defect: no requirement establishing RBAC was supplied (AF-16).

## Linked application findings
AF-16

## Code0 defects raised
None.

## Evidence
EV-TC019-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original prompt and screenshot.
