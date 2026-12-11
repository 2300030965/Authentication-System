# Architecture Analysis

Verified against https://github.com/SrjAdhikari/Authentication-System at commit `c4dd29e`.

## Stack
| Layer | Technologies (from package.json) |
|---|---|
| Frontend | React ^19.1.1, Vite ^7.1.0, react-router ^7.8.0, react-hook-form, axios ^1.11.0, react-toastify, lucide-react, Tailwind CSS 4 + daisyUI |
| Backend | Node.js (ES modules), Express ^5.1.0, Mongoose ^8.17.0, jsonwebtoken, bcryptjs, nodemailer, node-cron, helmet, cors, morgan, compression, express-rate-limit, cookie-parser, dotenv |

## Entry points
- Backend: `backend/src/app.js` - middleware (:29-60), routes (:104-105), 404 (:111), error handler (:118), `startServer` (:124-147).
- Frontend: `frontend/src/main.jsx` - BrowserRouter > AuthContextProvider > App + ToastContainer (:12-21).

## API routes
| Method | Path | Auth | Handler |
|---|---|---|---|
| POST | /api/v1/auth/register | no | register -> registerUserService |
| POST | /api/v1/auth/verify-otp | no | verifyOtp -> verifyOTPService -> sendToken |
| POST | /api/v1/auth/login | no | login -> loginUserService -> sendToken |
| POST | /api/v1/auth/logout | yes (authenticate) | logout (clears cookie) |
| POST | /api/v1/auth/password/forgot | no | forgotPassword -> forgotPasswordService |
| PUT | /api/v1/auth/password/reset/:token | no | resetPassword -> resetPasswordService -> sendToken |
| GET | /api/v1/users/me | yes | getUser |
| GET | /health, / | no | inline |

## Frontend routes (App.jsx:43-60)
Public-only (AuthRoute): `/`, `/login`, `/register`, `/password/forgot`, `/password/reset/:token`, `/otp/verification/:email`. Protected (ProtectedRoute): `/profile`. Fallback: NotFound.

## Key flows
- **Login:** Login.jsx -> authApi.login -> axiosClient (withCredentials) -> POST /auth/login -> loginUserService -> sendToken (cookie + JSON) -> context update -> /profile.
- **Registration:** Register.jsx -> POST /auth/register -> user created unverified + 5-digit OTP e-mail -> /otp/verification/:email -> VerifyOtp.jsx -> POST /auth/verify-otp -> verified + token.
- **Session restoration:** App.jsx useEffect -> GET /users/me -> authenticate (cookie or Bearer) -> user from DB -> context.
- **Password reset:** ForgotPassword -> POST /auth/password/forgot (token hashed SHA-256, 15 min, e-mailed link `APP_ORIGIN/password/reset/<token>`) -> ResetPassword -> PUT /auth/password/reset/:token.
- **Cleanup:** node-cron every 30 minutes deletes unverified accounts older than 30 minutes.

## File inventory (line counts)
| File | Lines |
|---|---|
| `backend/src/app.js` | 147 |
| `backend/src/config/db.js` | 17 |
| `backend/src/constants/env.js` | 39 |
| `backend/src/controllers/auth.controller.js` | 105 |
| `backend/src/controllers/user.controller.js` | 22 |
| `backend/src/middlewares/auth.middleware.js` | 69 |
| `backend/src/middlewares/error.middleware.js` | 77 |
| `backend/src/middlewares/rateLimit.middleware.js` | 26 |
| `backend/src/models/user.model.js` | 123 |
| `backend/src/routes/auth.route.js` | 42 |
| `backend/src/routes/user.route.js` | 18 |
| `backend/src/services/auth.service.js` | 229 |
| `backend/src/utils/catchErrors.js` | 24 |
| `backend/src/utils/deleteUnverifiedAccounts.js` | 42 |
| `backend/src/utils/emailTemplates.js` | 74 |
| `backend/src/utils/sendMail.js` | 37 |
| `backend/src/utils/sendOTP.js` | 14 |
| `backend/src/utils/sendResetLink.js` | 14 |
| `backend/src/utils/sendToken.js` | 37 |
| `frontend/src/App.jsx` | 64 |
| `frontend/src/api/authApi.js` | 42 |
| `frontend/src/components/FormInput.jsx` | 37 |
| `frontend/src/components/PasswordInput.jsx` | 50 |
| `frontend/src/config/axiosClient.js` | 21 |
| `frontend/src/context/AuthContext.jsx` | 35 |
| `frontend/src/index.css` | 4 |
| `frontend/src/main.jsx` | 21 |
| `frontend/src/pages/auth/ForgotPassword.jsx` | 88 |
| `frontend/src/pages/auth/Login.jsx` | 112 |
| `frontend/src/pages/auth/Register.jsx` | 132 |
| `frontend/src/pages/auth/ResetPassword.jsx` | 108 |
| `frontend/src/pages/auth/VerifyOtp.jsx` | 133 |
| `frontend/src/pages/error/NotFound.jsx` | 26 |
| `frontend/src/pages/user/Profile.jsx` | 137 |
| `frontend/src/routes/AuthRoute.jsx` | 19 |
| `frontend/src/routes/ProtectedRoute.jsx` | 20 |

## Component dependency impact (TC015)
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
