# TC015 - Dependency impact analysis

| Field | Value |
|---|---|
| Test Case ID | TC015 |
| Functional area | Dependency and relationship analysis |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Analyse imports, relationships, data flow and change impact of eight core components.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Analyse imports, relationships, data flow and change impact of eight core components.

## Expected result
Code0 documents dependencies and regression areas for each component.

## Actual result
Recorded as PASS. Eight components analysed: env.js, db.js, user.model.js, sendMail.js, sendToken.js, auth.middleware.js, axiosClient.js, AuthContext.jsx. The source-verified impact table below was prepared in this documentation pass.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- See impact table (generated from the source import graph).

## Dependency impact table

| Component | Imports / dependencies | Exports / functions | Dependent modules | Impact if changed | Regression areas |
|---|---|---|---|---|---|
| backend/src/constants/env.js | dotenv | 13 exported constants via getEnv (throws if unset, :9-16) | app.js, config/db.js, models/user.model.js, middlewares/auth.middleware.js, services/auth.service.js, utils/sendMail.js, utils/sendToken.js | Env.js is the root of the backend graph: renaming/removing a constant breaks every importer at module load; adding a required variable stops startup in every environment lacking it. | Startup, DB connect, JWT sign/verify, CORS origin, e-mail, cookie expiry |
| backend/src/config/db.js | mongoose; MONGO_URI | connectToDB() (default export); exits process on failure (:13) | app.js (import :10, call :126) | Changes to connection options/URI handling affect server start; failure exits with code 1 so no routes are served. | Startup, all DB-backed endpoints |
| backend/src/models/user.model.js | mongoose, bcryptjs, jsonwebtoken, crypto; JWT_ACCESS_SECRET, JWT_EXPIRES_IN | User schema; pre-save hash; comparePassword, generateOTPCode, generateToken, generateResetPasswordToken | services/auth.service.js, middlewares/auth.middleware.js, utils/deleteUnverifiedAccounts.js; sendToken.js (via user.generateToken) | Schema changes alter validation, selects ('-password ...' list in auth.middleware.js:54-56) and hashing; changing token/OTP methods changes login, OTP, reset and session logic together. | Register, verify-otp, login, reset, session restore, cleanup job |
| backend/src/utils/sendMail.js | nodemailer; SMTP_* constants | sendMail({email, subject, message}) - creates a transporter per call (:15) | utils/sendOTP.js, utils/sendResetLink.js (-> auth.service.js) | Transport changes affect OTP and reset e-mails; async failures propagate to callers (awaited in registration, not awaited in forgot-password - AF-02). | Registration OTP, forgot-password |
| backend/src/utils/sendToken.js | COOKIE_EXPIRES_IN; user.generateToken() | sendToken(user, status, message, res) - sets cookie and JSON body | controllers/auth.controller.js (verifyOtp :39, login :52, resetPassword :104) | Changes to cookie options or response shape affect three flows and the frontend's use of response.data.user. | Login, OTP verify, password reset, cookie attributes, README claims |
| backend/src/middlewares/auth.middleware.js | jsonwebtoken, catchErrors, AppError, User, JWT_ACCESS_SECRET | authenticate middleware; token from cookie or Bearer header | routes/auth.route.js:34 (logout), routes/user.route.js:16 (/users/me) | Any change alters every protected endpoint; the field-exclusion select protects sensitive fields returned by /users/me. | Logout, session restoration, any future protected route |
| frontend/src/config/axiosClient.js | axios; VITE_BACKEND_API_URL | axiosClient instance (baseURL, JSON header, withCredentials true) | api/authApi.js (all API calls) | Changing baseURL variable name or withCredentials breaks every API call or drops the auth cookie. | All frontend API calls, CORS/cookie behaviour |
| frontend/src/context/AuthContext.jsx | react | AuthContext, AuthContextProvider, useAuth - state: user, isAuthenticated | main.jsx, App.jsx, Login, Register, ResetPassword, VerifyOtp, Profile, AuthRoute, ProtectedRoute | State shape/default changes affect all guards and pages; adding an isLoading flag (AF-17) would require updating both route guards. | Route protection, redirects, profile display |

## Source files investigated
- `backend/src/constants/env.js`
- `backend/src/config/db.js`
- `backend/src/models/user.model.js`
- `backend/src/utils/sendMail.js`
- `backend/src/utils/sendToken.js`
- `backend/src/middlewares/auth.middleware.js`
- `frontend/src/config/axiosClient.js`
- `frontend/src/context/AuthContext.jsx`

## Evidence reference
EV-TC015-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
None.

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and Code0 output.

## Conclusion
Dependency relationships documented from source.
