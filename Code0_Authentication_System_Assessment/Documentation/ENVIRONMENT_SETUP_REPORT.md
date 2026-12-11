# Environment Setup Report

## Test environment
| Component | Version / Information |
|---|---|
| Operating System | Windows 10.0.26300.10248 |
| VS Code | 1.150.0 |
| VS Code architecture | x64 |
| VS Code commit | c1c08d4bc39acf595a956a93846b9cd257d466af |
| Node.js | v26.15.0 |
| npm | 11.21.3 |
| Git | 2.49.0.windows.1 |
| GitHub Copilot CLI | 1.0.124 |
| Code0 extension version | [FILL IN]  <- copy from VS Code > Extensions > Code0 > Details (not invented) |

## Repository
- URL: https://github.com/SrjAdhikari/Authentication-System
- Local path: `C:\Users\pasup\OneDrive\Desktop\new_updatedproject\Code0_Test_Repository`
- Commit inspected for line numbers in this package: `c4dd29e7bc118d1bd33aa10611e14567bf7b1609` (2025-08-19)
- Your local clone's commit: [FILL IN - run `git log -1 --format=%H`]

## Setup status
Code0 installed and authenticated; public repository cloned and opened in VS Code (user-reported; see TC001-TC004).

## Application prerequisites (from the project README)
Node.js 18+ (README; see AF-28), MongoDB 5+ (local or Atlas), SMTP account. Backend env vars required by `backend/src/constants/env.js`: NODE_ENV, PORT, APP_ORIGIN, MONGO_URI, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET, JWT_EXPIRES_IN, COOKIE_EXPIRES_IN, SMTP_HOST, SMTP_SERVICE, SMTP_PORT, SMTP_EMAIL, SMTP_PASSWORD. Frontend: VITE_BACKEND_API_URL (README says VITE_API_BASE_URL - AF-09).

## Runtime note
`node_modules` directories were not present during the dependency audit (TC022); the application was not started in this assessment. All source-based results are static.

## Documentation-pass environment
Files in this package were prepared on 2026-12-11 in a sandbox with Node v22.23.5 / npm 10.9.9, used only to re-run the lockfile audit. These are not the tester's environment.
