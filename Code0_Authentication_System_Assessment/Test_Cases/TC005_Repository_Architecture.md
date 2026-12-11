# TC005 - Repository architecture analysis

| Field | Value |
|---|---|
| Test Case ID | TC005 |
| Functional area | Repository understanding |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Verify Code0's ability to understand the overall architecture of the repository.

## Preconditions
- Repository open in VS Code with Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Verify Code0's ability to understand the overall architecture of the repository.

## Expected result
Code0 identifies the stack, entry points, main workflows and middleware correctly.

## Actual result
Recorded: React 19 + Vite frontend; Node.js/Express/Mongoose backend; authentication workflows; application entry points; middleware and related components.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- frontend/package.json: react ^19.1.1, vite ^7.1.0, react-router ^7.8.0, axios ^1.11.0 - matches.
- backend/package.json: express ^5.1.0, mongoose ^8.17.0, jsonwebtoken ^9.0.2 - matches.
- Backend entry: backend/src/app.js (startServer, line 124-147). Frontend entry: frontend/src/main.jsx (line 12-21).
- Middleware chain in app.js lines 29-60: helmet, compression, morgan, cors, rate limiter, JSON/urlencoded parsers, cookie-parser; error middleware line 118.

## Source files investigated
- `backend/src/app.js`
- `frontend/src/main.jsx`
- `frontend/src/App.jsx`
- `frontend/package.json`
- `backend/package.json`

## Evidence reference
EV-TC005-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Note: backend/README.md calls the hashing library 'bcrypt'; package.json uses bcryptjs.

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Architecture description is consistent with the source.
