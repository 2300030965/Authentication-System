# TC022 - Dependency security and compatibility audit

| Field | Value |
|---|---|
| Test Case ID | TC022 |
| Functional area | Security-oriented investigation |
| Execution type | Command execution (lockfile audit) + static review |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **COMPLETED WITH CORRECTIONS** |

## Objective
Run lockfile-based npm audit and check Node compatibility.

## Preconditions
- No node_modules directories present
- npm available

## Test data
Commands: `npm audit --package-lock-only --json` run separately in `backend/` and `frontend/`.

## Exact prompt or steps performed
1. In backend: npm audit --package-lock-only --json
2. In frontend: npm audit --package-lock-only --json
3. Compare engine requirements with the README and local Node version.

## Expected result
Vulnerable entries reported without overstating exploitability; Node requirements checked.

## Actual result
Backend: 15 vulnerable entries (3 critical, 10 high, 2 moderate). Frontend: 20 vulnerable entries (2 critical, 14 high, 3 moderate, 1 low). These are lockfile-based findings; not every advisory is necessarily exploitable. Corrections were applied to earlier statements (see below).

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Re-run on 2026-12-11 against the cloned lockfiles: backend 15 (3/10/2/0) and frontend 20 (2/14/3/1) - totals identical to the recorded results. Per-package detail is in DEPENDENCY_AUDIT_REPORT.md.
- Lockfile versions: mongodb 6.18.0, mongoose 8.17.0, vite 7.1.0, react-router 7.8.0: CONFIRMED.
- Neither backend/package.json nor frontend/package.json declares engines.node; README.md:97 says Node 18+.

## Source files investigated
- `backend/package.json`
- `backend/package-lock.json`
- `frontend/package.json`
- `frontend/package-lock.json`
- `README.md`

## Evidence reference
EV-TC022-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- MongoDB: GHSA-qmhq-mh7j-xr7c concerns crafted DNS SRV targets; standard mongodb:// connections are not affected by that issue; backend/README.md:102 uses a mongodb+srv:// example; real production URI and DNS control are unknown. Version match is not proof of exploitability.
- Corrections: missing engines.node is a metadata gap, not proof of incompatibility. The jws advisory must not be overstated: applications using jsonwebtoken's jws.verify() interface are not affected by the specific advisory described.
- Vite 7.1.0 requires ^20.19.0 or >=22.12.0; React Router 7.8.0 requires Node >=20; local Node 26.15.0 satisfies these (as recorded). README's 'Node 18+' is therefore too low for the frontend toolchain (AF-28).

Linked application findings: AF-28 (Node version metadata gap (no engines; README says Node 18+))

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original audit JSON files (not supplied).

## Conclusion
Audit completed and qualified; vulnerability counts are not exploit claims.
