# Retest Report

**Retest type:** static source re-check (no application run)  
**Date:** 2026-12-11  
**Source:** https://github.com/SrjAdhikari/Authentication-System at commit `c4dd29e7bc118d1bd33aa10611e14567bf7b1609`  
**Outcome:** all 29 findings are still present in the inspected source. No fixes exist in the repository version inspected, so status for every finding is **Open - reproduced statically**.

| Finding | Check performed | Location re-checked | Result |
|---|---|---|---|
| AF-01 | Static: open Register.jsx lines 49-52 and compare the declared parameter with the identifier used. | `frontend/src/pages/auth/Register.jsx:49-52 (catch (error) at :49` | Reproduced statically |
| AF-02 | Static: read auth.service.js:155-175 and sendResetLink.js. | `backend/src/services/auth.service.js:164 (inside try :155-175` | Reproduced statically |
| AF-03 | Static: follow ResetPassword.jsx:37-41 into App.jsx and AuthRoute.jsx. | `frontend/src/pages/auth/ResetPassword.jsx:37-41` | Reproduced statically |
| AF-04 | Static: read Profile.jsx:110-114 and authApi.js. | `frontend/src/pages/user/Profile.jsx:110-114` | Reproduced statically |
| AF-05 | Static: compare the rules side by side. | `frontend/src/pages/auth/Register.jsx:74-76, :90` | Reproduced statically |
| AF-06 | Static: read the listed lines. | `backend/src/services/auth.service.js:157` | Reproduced statically |
| AF-07 | Static: read the res.cookie options. | `backend/src/utils/sendToken.js:17-20` | Reproduced statically |
| AF-08 | Static: read sendToken.js. | `backend/src/utils/sendToken.js:23-26` | Reproduced statically |
| AF-09 | Static: compare README snippets with axiosClient.js:6. | `README.md:134` | Reproduced statically |
| AF-10 | Static comparison. | `backend/README.md:128 vs frontend/src/api/authApi.js:20-24 and backend/src/services/auth.service.js:60` | Reproduced statically |
| AF-11 | Static comparison. | `backend/README.md:133-134 vs backend/src/controllers/auth.controller.js:60-72` | Reproduced statically |
| AF-12 | Static: search for interceptors in the frontend source (none). | `frontend/README.md:53, :88, :109 vs frontend/src/config/axiosClient.js:1-21` | Reproduced statically |
| AF-13 | Static comparison. | `backend/src/utils/emailTemplates.js:67 vs backend/src/models/user.model.js:116` | Reproduced statically |
| AF-14 | Static: read the cap logic and cleanup job. | `backend/src/services/auth.service.js:30-40` | Reproduced statically |
| AF-15 | Static: read the templates and the model. | `backend/src/utils/emailTemplates.js:20, :64` | Reproduced statically |
| AF-16 | Static: search schema, middleware and routes for role/permission logic (none). | `backend/src/models/user.model.js:10-60` | Reproduced statically |
| AF-17 | Static: trace initial state and guard logic. | `frontend/src/App.jsx:26-40` | Reproduced statically |
| AF-18 | Static. | `backend/src/controllers/auth.controller.js:60-72` | Reproduced statically |
| AF-19 | Static: read imports. | `backend/src/controllers/user.controller.js:14 (no import at :3)` | Reproduced statically |
| AF-20 | Static: search for JWT_REFRESH_SECRET. | `backend/src/constants/env.js:30` | Reproduced statically |
| AF-21 | Static: read sendToken.js. | `backend/src/utils/sendToken.js:6-9` | Reproduced statically |
| AF-22 | Static. | `backend/src/app.js:86-93` | Reproduced statically |
| AF-23 | Static. | `backend/src/controllers/auth.controller.js:57, :92 vs backend/src/routes/auth.route.js:34, :40` | Reproduced statically |
| AF-24 | Static. | `backend/src/services/auth.service.js:127-129, :133-135, :177` | Reproduced statically |
| AF-25 | Static. | `backend/src/services/auth.service.js:20-23, :123, :151` | Reproduced statically |
| AF-26 | Static. | `backend/src/services/auth.service.js:43-54` | Reproduced statically |
| AF-27 | Static. | `backend/src/models/user.model.js:81-92` | Reproduced statically |
| AF-28 | Static. | `README.md:97` | Reproduced statically |
| AF-29 | Static. | `backend/README.md:138-139 vs backend/src/services/auth.service.js:194-196` | Reproduced statically |

## Corrections noted during retest (TC022 / TC025)
- Dependency findings are lockfile-based and do not prove exploitability.
- Missing `engines.node` is a metadata gap, not an incompatibility.
- Missing RBAC (AF-16) is a scope finding, not a defect, until a requirement exists.

## Not retested
Runtime behaviour. A runtime retest requires running the backend (MongoDB, SMTP) and frontend; none was performed.
