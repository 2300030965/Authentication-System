# TC019 - Authorization and role-based access control

| Field | Value |
|---|---|
| Test Case ID | TC019 |
| Functional area | Security-oriented investigation |
| Execution type | Static source review (no runtime run) |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS - scope finding** |

## Objective
Determine whether role/permission-based access control exists in the inspected scope.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Determine whether role/permission-based access control exists in the inspected scope.

## Expected result
Code0 reports accurately what authorization exists, without inventing roles.

## Actual result
Recorded: no role or permission implementation found; no role middleware; no admin routes; JWT contains userId only; user?.role || "user" is a frontend fallback and not proof of backend authorization; no IDOR route found in the inspected scope.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- user.model.js:10-60 schema has no role field: CONFIRMED.
- user.model.js:96 payload { userId }: CONFIRMED.
- Only two protected routes (auth.route.js:34, user.route.js:16); both use authenticate only; /users/me returns req.user: CONFIRMED.
- Profile.jsx:93 renders user?.role || 'user': CONFIRMED.

## Source files investigated
- `backend/src/models/user.model.js`
- `backend/src/middlewares/auth.middleware.js`
- `backend/src/routes/auth.route.js`
- `backend/src/routes/user.route.js`
- `frontend/src/pages/user/Profile.jsx`

## Evidence reference
EV-TC019-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Classified as a SCOPE FINDING, not a confirmed defect: no requirement establishing RBAC was supplied (AF-16).

Linked application findings: AF-16 (No RBAC implementation found in inspected scope)

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
No RBAC exists in scope; reported as an observation pending a requirement.
