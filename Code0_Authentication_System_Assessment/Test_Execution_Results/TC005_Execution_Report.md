# TC005 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC005 - Repository architecture analysis](../Test_Cases/TC005_Repository_Architecture.md) |
| Result | **PASS** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: React 19 + Vite frontend; Node.js/Express/Mongoose backend; authentication workflows; application entry points; middleware and related components.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- frontend/package.json: react ^19.1.1, vite ^7.1.0, react-router ^7.8.0, axios ^1.11.0 - matches.
- backend/package.json: express ^5.1.0, mongoose ^8.17.0, jsonwebtoken ^9.0.2 - matches.
- Backend entry: backend/src/app.js (startServer, line 124-147). Frontend entry: frontend/src/main.jsx (line 12-21).
- Middleware chain in app.js lines 29-60: helmet, compression, morgan, cors, rate limiter, JSON/urlencoded parsers, cookie-parser; error middleware line 118.

## Observations
- Note: backend/README.md calls the hashing library 'bcrypt'; package.json uses bcryptjs.

## Linked application findings
None

## Code0 defects raised
None.

## Evidence
EV-TC005-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Not applicable.

## Open items
Original prompt and screenshot.
