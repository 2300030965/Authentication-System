# TC022 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC022 - Dependency security and compatibility audit](../Test_Cases/TC022_Dependency_Security.md) |
| Result | **COMPLETED WITH CORRECTIONS** |
| Execution type | Command execution (lockfile audit) + static review |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Backend: 15 vulnerable entries (3 critical, 10 high, 2 moderate). Frontend: 20 vulnerable entries (2 critical, 14 high, 3 moderate, 1 low). These are lockfile-based findings; not every advisory is necessarily exploitable. Corrections were applied to earlier statements (see below).

## Static vs runtime
Tool-usage or command test. See actual result.

## Source cross-check
- Re-run on 2026-12-11 against the cloned lockfiles: backend 15 (3/10/2/0) and frontend 20 (2/14/3/1) - totals identical to the recorded results. Per-package detail is in DEPENDENCY_AUDIT_REPORT.md.
- Lockfile versions: mongodb 6.18.0, mongoose 8.17.0, vite 7.1.0, react-router 7.8.0: CONFIRMED.
- Neither backend/package.json nor frontend/package.json declares engines.node; README.md:97 says Node 18+.

## Observations
- MongoDB: GHSA-qmhq-mh7j-xr7c concerns crafted DNS SRV targets; standard mongodb:// connections are not affected by that issue; backend/README.md:102 uses a mongodb+srv:// example; real production URI and DNS control are unknown. Version match is not proof of exploitability.
- Corrections: missing engines.node is a metadata gap, not proof of incompatibility. The jws advisory must not be overstated: applications using jsonwebtoken's jws.verify() interface are not affected by the specific advisory described.
- Vite 7.1.0 requires ^20.19.0 or >=22.12.0; React Router 7.8.0 requires Node >=20; local Node 26.15.0 satisfies these (as recorded). README's 'Node 18+' is therefore too low for the frontend toolchain (AF-28).

## Linked application findings
AF-28

## Code0 defects raised
None.

## Evidence
EV-TC022-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Static re-check performed in the documentation pass (2026-12-11): linked findings still present at commit c4dd29e.

## Open items
Original audit JSON files (not supplied).
