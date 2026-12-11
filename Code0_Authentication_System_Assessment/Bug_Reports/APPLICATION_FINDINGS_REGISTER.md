# Application Findings Register

Repository under test: https://github.com/SrjAdhikari/Authentication-System  
Source commit inspected: `c4dd29e7bc118d1bd33aa10611e14567bf7b1609` (2025-08-19)  
Register prepared: 2026-12-11

**Classification note.** Everything in this register is a finding about the **Authentication-System application or its documentation**. None of these are Code0 product defects (see `CODE0_DEFECT_REPORTS.md`).

**Method.** All findings are **static source verifications**; no application was run, no HTTP request was sent and nothing was exploited. Line numbers were read from the cloned source at the commit above. If your local clone is at a different commit, re-check the lines (`git log -1`).

**Scope.** AF-01 to AF-16 are the sixteen findings required by the assessment brief. AF-17 to AF-29 are additional items recorded in the retained notes (TC011-TC023) or noticed while verifying line numbers (AF-19 is new in this pass).

## Summary

| ID | Title | Severity | Priority | Type | Retest |
|---|---|---|---|---|---|
| AF-01 | Register error handler references wrong variable | Medium | P2 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-02 | Forgot-password service does not await asynchronous e-mail sending | High | P1 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-03 | Reset-password navigation may conflict with authenticated routes | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-04 | Profile verification button is inert | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-05 | Frontend/backend validation mismatch | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-06 | Reset token and request URL logging exposure | Medium | P2 | Application defect - security (static) | Reproduced statically (2026-12-11) |
| AF-07 | Cookie Secure/SameSite attributes not explicitly configured | Medium | P2 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-08 | JWT returned in JSON body in addition to the cookie | Low | P3 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-09 | README environment variable mismatch (VITE_API_BASE_URL) | Medium | P2 | Documentation defect | Reproduced statically (2026-12-11) |
| AF-10 | README OTP payload mismatch | Low | P3 | Documentation defect | Reproduced statically (2026-12-11) |
| AF-11 | README logout token-invalidation claim | Low | P3 | Documentation defect | Reproduced statically (2026-12-11) |
| AF-12 | README Axios interceptor claim | Low | P4 | Documentation defect | Reproduced statically (2026-12-11) |
| AF-13 | Reset e-mail expiry text mismatch | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-14 | OTP attempt cap and message mismatch | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-15 | User name inserted into e-mail HTML without escaping | Low | P3 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-16 | No RBAC implementation found in inspected scope | Informational | N/A | Scope finding (not a defect) | Reproduced statically (2026-12-11) |
| AF-17 | No loading state during session restoration (redirect flicker) | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-18 | No server-side token revocation after logout | Low | P3 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-19 | AppError used without import in user controller | Low | P4 | Application defect (static, latent) - found in this documentation pass | Reproduced statically (2026-12-11) |
| AF-20 | JWT_REFRESH_SECRET required but unused and undocumented | Low | P3 | Application/documentation defect (static) | Reproduced statically (2026-12-11) |
| AF-21 | Cookie expiry computed once at startup; '7d' format incompatible | Medium | P2 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-22 | Development request logger prints headers and bodies; error messages echoed | Medium | P2 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-23 | Route comments do not match actual HTTP methods | Informational | P4 | Documentation defect | Reproduced statically (2026-12-11) |
| AF-24 | Account enumeration via differing responses | Low | P3 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-25 | Possible query-operator (NoSQL injection) gap from untyped input | Medium | P2 | Application observation - security (static, unverified) | Reproduced statically (2026-12-11) |
| AF-26 | Failed OTP e-mail leaves an unverified record | Low | P3 | Application defect (static) | Reproduced statically (2026-12-11) |
| AF-27 | OTP generated with Math.random | Low | P3 | Application observation - security (static) | Reproduced statically (2026-12-11) |
| AF-28 | Node version metadata gap (no engines; README says Node 18+) | Informational | P4 | Documentation/metadata gap | Reproduced statically (2026-12-11) |
| AF-29 | README reset body omits confirmPassword | Low | P3 | Documentation defect | Reproduced statically (2026-12-11) |

Severity counts: High: 1, Informational: 3, Low: 18, Medium: 7. Severity/priority are the author's proposed ratings pending project requirements.

---

## AF-01 - Register error handler references wrong variable

| Field | Value |
|---|---|
| Component | Frontend - Register page |
| File path and line number | `frontend/src/pages/auth/Register.jsx:49-52 (catch (error) at :49; err used at :51 and :52)` |
| Classification | Application defect (static) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC012, TC016, TC023, TC024, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The catch block declares the parameter 'error' but reads err?.response and err?.message. 'err' is undeclared, so a failed registration throws a ReferenceError inside the handler instead of showing the server message.

**Static verification method.** Static: open Register.jsx lines 49-52 and compare the declared parameter with the identifier used.

**Expected behavior.** On a failed API call the user sees the server message (e.g. 'User already exists') in a toast.

**Actual behavior.** Handler references undeclared 'err'; the intended toast.error call is not reached (static inference; not run in a browser).

**Recommendation.** Rename the references to 'error' (or the parameter to 'err'); add a unit test for the failure path.

## AF-02 - Forgot-password service does not await asynchronous e-mail sending

| Field | Value |
|---|---|
| Component | Backend - auth service |
| File path and line number | `backend/src/services/auth.service.js:164 (inside try :155-175; catch :165)` |
| Classification | Application defect (static) |
| Severity / Priority | High / P1 |
| Related test cases | TC008, TC010, TC018, TC023, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** sendResetLink(...) is an async function (sendResetLink.js:6, sendMail.js:13) but is called without await. A rejected promise (for example SMTP failure) is not handled by the surrounding catch, and the API still returns success.

**Static verification method.** Static: read auth.service.js:155-175 and sendResetLink.js.

**Expected behavior.** E-mail failure is caught, token fields are cleared (:166-169) and an error is returned.

**Actual behavior.** Call is fire-and-forget; the catch cannot see its rejection; controller returns 200 (auth.controller.js:83-87). Node's default handling of unhandled rejections may terminate the process (static inference, not tested).

**Recommendation.** await sendResetLink(...) inside the try block.

## AF-03 - Reset-password navigation may conflict with authenticated routes

| Field | Value |
|---|---|
| Component | Frontend - ResetPassword / AuthRoute |
| File path and line number | `frontend/src/pages/auth/ResetPassword.jsx:37-41; frontend/src/routes/AuthRoute.jsx:12-14; frontend/src/App.jsx:45-52` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC018, TC023, TC024, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** After a successful reset the page sets isAuthenticated=true and then navigates to /login. /login is inside AuthRoute, which redirects authenticated users to /profile, so the intended destination is overridden.

**Static verification method.** Static: follow ResetPassword.jsx:37-41 into App.jsx and AuthRoute.jsx.

**Expected behavior.** Behaviour is consistent: either the user lands on /login (and is not authenticated) or on /profile (authenticated) by design.

**Actual behavior.** Code sets authenticated state and requests /login, which the route guard then redirects to /profile.

**Recommendation.** Decide the intended flow; navigate directly to /profile, or do not set authenticated state before navigating to /login.

## AF-04 - Profile verification button is inert

| Field | Value |
|---|---|
| Component | Frontend - Profile page |
| File path and line number | `frontend/src/pages/user/Profile.jsx:110-114` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC024, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** For unverified users the 'Verify now via email OTP' button renders with no onClick handler and no API for resending an OTP exists in authApi.js.

**Static verification method.** Static: read Profile.jsx:110-114 and authApi.js.

**Expected behavior.** Clicking the button starts or resumes e-mail OTP verification.

**Actual behavior.** Button has no handler; no resend endpoint exists on the backend (auth.route.js).

**Recommendation.** Implement a resend-OTP endpoint and handler, or remove the button.

## AF-05 - Frontend/backend validation mismatch

| Field | Value |
|---|---|
| Component | Frontend forms and backend model/service |
| File path and line number | `frontend/src/pages/auth/Register.jsx:74-76, :90; backend/src/models/user.model.js:16-17, :26, :34; backend/src/services/auth.service.js:15` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC020, TC024, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** Name: frontend allows letters/digits/space/underscore with no maximum; model enforces 2-50 characters. E-mail: frontend accepts TLDs of 2+ characters; model regex accepts 2-3. Password: min 8 enforced by the frontend and by the model on save, but the service itself checks only presence. The name error message is a sentence fragment.

**Static verification method.** Static: compare the rules side by side.

**Expected behavior.** Client and server apply equivalent rules.

**Actual behavior.** Rules differ, so input accepted by the client can be rejected by the server with a generic combined message.

**Recommendation.** Share one validation schema or mirror the rules; validate in the service/route layer.

## AF-06 - Reset token and request URL logging exposure

| Field | Value |
|---|---|
| Component | Backend - service and request logging |
| File path and line number | `backend/src/services/auth.service.js:157; backend/src/app.js:33, :86-98` |
| Classification | Application defect - security (static) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC008, TC018, TC020, TC021, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The raw (unhashed) reset token is written to the console (auth.service.js:157). The request logger logs req.url for every request (app.js:95), and morgan('dev') logs the URL too (app.js:33); the reset URL carries the token in the path (PUT /password/reset/:token).

**Static verification method.** Static: read the listed lines.

**Expected behavior.** Secrets are never written to logs.

**Actual behavior.** Raw reset token and tokenised URLs can appear in log output; anyone with log access could use an unexpired token.

**Recommendation.** Remove the console.log; redact token path segments in request logging.

## AF-07 - Cookie Secure/SameSite attributes not explicitly configured

| Field | Value |
|---|---|
| Component | Backend - sendToken / logout |
| File path and line number | `backend/src/utils/sendToken.js:17-20; backend/src/controllers/auth.controller.js:62-65` |
| Classification | Application observation - security (static) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC013, TC021, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The auth cookie sets expires and httpOnly only. secure and sameSite are not set in the inspected source. backend/README.md:152 states the cookies are 'HttpOnly, Secure, and SameSite=Strict'.

**Static verification method.** Static: read the res.cookie options.

**Expected behavior.** Cookie has httpOnly, secure (in production) and an explicit sameSite policy as documented.

**Actual behavior.** Only httpOnly is set; actual browser behaviour depends on defaults and deployment (TLS/proxy not known).

**Recommendation.** Set secure (production) and sameSite explicitly; align README.

## AF-08 - JWT returned in JSON body in addition to the cookie

| Field | Value |
|---|---|
| Component | Backend - sendToken |
| File path and line number | `backend/src/utils/sendToken.js:23-26` |
| Classification | Application observation - security (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC013, TC021, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The token is returned in the JSON response while also being set as an HttpOnly cookie. The frontend does not use the JSON token (Login.jsx:34-41), so the body copy exposes the JWT to page scripts without being used.

**Static verification method.** Static: read sendToken.js.

**Expected behavior.** Token delivered only via the HttpOnly cookie (unless API clients require it).

**Actual behavior.** Token present in both places.

**Recommendation.** Remove the token from the body unless an API client needs it.

## AF-09 - README environment variable mismatch (VITE_API_BASE_URL)

| Field | Value |
|---|---|
| Component | Documentation vs frontend |
| File path and line number | `README.md:134; frontend/README.md:79 vs frontend/src/config/axiosClient.js:6` |
| Classification | Documentation defect |
| Severity / Priority | Medium / P2 |
| Related test cases | TC014, TC023, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** READMEs tell users to set VITE_API_BASE_URL; the code reads VITE_BACKEND_API_URL. Following the README leaves baseURL undefined.

**Static verification method.** Static: compare README snippets with axiosClient.js:6.

**Expected behavior.** Documented variable name equals the one used by code.

**Actual behavior.** Names differ.

**Recommendation.** Update the READMEs (or the code) to one name.

## AF-10 - README OTP payload mismatch

| Field | Value |
|---|---|
| Component | Documentation vs API |
| File path and line number | `backend/README.md:128 vs frontend/src/api/authApi.js:20-24 and backend/src/services/auth.service.js:60` |
| Classification | Documentation defect |
| Severity / Priority | Low / P3 |
| Related test cases | TC016, TC023, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** README documents { email, otp }; frontend and service use verificationCode.

**Static verification method.** Static comparison.

**Expected behavior.** README matches the API.

**Actual behavior.** Field name differs; a client built from the README would receive 'Email and OTP code are required'.

**Recommendation.** Change the README to verificationCode.

## AF-11 - README logout token-invalidation claim

| Field | Value |
|---|---|
| Component | Documentation vs backend |
| File path and line number | `backend/README.md:133-134 vs backend/src/controllers/auth.controller.js:60-72; backend/src/routes/auth.route.js:34` |
| Classification | Documentation defect |
| Severity / Priority | Low / P3 |
| Related test cases | TC017, TC023, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** README says logout will 'invalidate token' and omits that authentication is required. The code only overwrites the cookie; there is no server-side revocation, so a copied JWT stays valid until expiry.

**Static verification method.** Static comparison.

**Expected behavior.** Docs describe real behaviour.

**Actual behavior.** Claim overstated.

**Recommendation.** Reword the README; consider token revocation if required.

## AF-12 - README Axios interceptor claim

| Field | Value |
|---|---|
| Component | Documentation vs frontend |
| File path and line number | `frontend/README.md:53, :88, :109 vs frontend/src/config/axiosClient.js:1-21` |
| Classification | Documentation defect |
| Severity / Priority | Low / P4 |
| Related test cases | TC023, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** README claims the Axios client has interceptors for error handling. No interceptor is registered in axiosClient.js.

**Static verification method.** Static: search for interceptors in the frontend source (none).

**Expected behavior.** Docs match code.

**Actual behavior.** No interceptors exist.

**Recommendation.** Correct the README or add interceptors.

## AF-13 - Reset e-mail expiry text mismatch

| Field | Value |
|---|---|
| Component | Backend - e-mail template vs model |
| File path and line number | `backend/src/utils/emailTemplates.js:67 vs backend/src/models/user.model.js:116` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC018, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** E-mail says the link expires in 10 minutes; the token actually lasts 15 minutes.

**Static verification method.** Static comparison.

**Expected behavior.** Text equals the real expiry.

**Actual behavior.** 10 vs 15 minutes.

**Recommendation.** Use one shared constant.

## AF-14 - OTP attempt cap and message mismatch

| Field | Value |
|---|---|
| Component | Backend - registration service |
| File path and line number | `backend/src/services/auth.service.js:30-40; backend/src/utils/deleteUnverifiedAccounts.js:9-18` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC016, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The cap counts unverified records for the e-mail (>= 3), not verification attempts. The message says 'try again after an hour', but no one-hour check exists; the cleanup job deletes unverified records after 30 minutes, which is what actually lifts the block. Wrong-OTP guesses are not limited per account.

**Static verification method.** Static: read the cap logic and cleanup job.

**Expected behavior.** Message and enforcement agree; guess attempts are limited.

**Actual behavior.** Message mismatched with logic; cap based on record count.

**Recommendation.** Align message with the 30-minute cleanup or implement a real one-hour window; add per-account OTP attempt limits.

## AF-15 - User name inserted into e-mail HTML without escaping

| Field | Value |
|---|---|
| Component | Backend - e-mail templates |
| File path and line number | `backend/src/utils/emailTemplates.js:20, :64` |
| Classification | Application observation - security (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC020, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** ${name} is interpolated into HTML e-mails. The backend model applies no character pattern to name (user.model.js:12-18); only the frontend regex restricts it, which an API client can bypass.

**Static verification method.** Static: read the templates and the model.

**Expected behavior.** User-controlled values are HTML-escaped.

**Actual behavior.** No escaping. Exploitation was not tested.

**Recommendation.** Escape output and validate name on the server.

## AF-16 - No RBAC implementation found in inspected scope

| Field | Value |
|---|---|
| Component | Backend - authorization |
| File path and line number | `backend/src/models/user.model.js:10-60; backend/src/middlewares/auth.middleware.js:29-67; frontend/src/pages/user/Profile.jsx:93` |
| Classification | Scope finding (not a defect) |
| Severity / Priority | Informational / N/A |
| Related test cases | TC019, TC025 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** There is no role field, role middleware or admin route. Profile.jsx:93 shows user?.role || 'user', a display fallback only. No IDOR-prone route was found. NOT a confirmed defect: no requirement establishing RBAC was supplied.

**Static verification method.** Static: search schema, middleware and routes for role/permission logic (none).

**Expected behavior.** Depends on requirements (none supplied).

**Actual behavior.** No RBAC.

**Recommendation.** Confirm requirements; implement RBAC only if needed.

## AF-17 - No loading state during session restoration (redirect flicker)

| Field | Value |
|---|---|
| Component | Frontend - App / route guards |
| File path and line number | `frontend/src/App.jsx:26-40; frontend/src/context/AuthContext.jsx:12; frontend/src/routes/ProtectedRoute.jsx:13-15` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC011, TC017, TC024 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** isAuthenticated starts false and is only set after getUser() resolves. On refresh, ProtectedRoute can redirect to /login before the session check completes.

**Static verification method.** Static: trace initial state and guard logic.

**Expected behavior.** Guards wait for the session check.

**Actual behavior.** No loading flag (visual flicker/redirect not browser-verified).

**Recommendation.** Add an 'isLoading' state and render a placeholder until restoration finishes.

## AF-18 - No server-side token revocation after logout

| Field | Value |
|---|---|
| Component | Backend - logout/auth |
| File path and line number | `backend/src/controllers/auth.controller.js:60-72; backend/src/middlewares/auth.middleware.js:29-67` |
| Classification | Application observation - security (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC017 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** Logout clears the cookie only. A copied JWT would still pass authenticate until it expires (JWT_EXPIRES_IN).

**Static verification method.** Static.

**Expected behavior.** Depends on requirements.

**Actual behavior.** No revocation list or token version.

**Recommendation.** Add a token version or deny-list if immediate invalidation is required.

## AF-19 - AppError used without import in user controller

| Field | Value |
|---|---|
| Component | Backend - user controller |
| File path and line number | `backend/src/controllers/user.controller.js:14 (no import at :3)` |
| Classification | Application defect (static, latent) - found in this documentation pass |
| Severity / Priority | Low / P4 |
| Related test cases | (not in original recorded list) |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** getUser uses AppError but never imports it. The branch runs only if req.user is falsy, which authenticate normally prevents, so the defect is latent.

**Static verification method.** Static: read imports.

**Expected behavior.** Branch returns 404 'User not found'.

**Actual behavior.** Would throw ReferenceError if reached.

**Recommendation.** import { AppError } from '../middlewares/error.middleware.js'.

## AF-20 - JWT_REFRESH_SECRET required but unused and undocumented

| Field | Value |
|---|---|
| Component | Backend - env config |
| File path and line number | `backend/src/constants/env.js:30; backend/README.md:91-118` |
| Classification | Application/documentation defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC014 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** getEnv('JWT_REFRESH_SECRET') throws at startup if missing, yet nothing imports the value and the README .env example omits it, so a README-based setup cannot start.

**Static verification method.** Static: search for JWT_REFRESH_SECRET.

**Expected behavior.** Only needed variables are required and all are documented.

**Actual behavior.** Required, unused, undocumented.

**Recommendation.** Remove the requirement or document and use it.

## AF-21 - Cookie expiry computed once at startup; '7d' format incompatible

| Field | Value |
|---|---|
| Component | Backend - sendToken |
| File path and line number | `backend/src/utils/sendToken.js:6-9; backend/README.md:108-109` |
| Classification | Application defect (static) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC014 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** cookieExpiryDate is computed at module load, so every cookie issued by a long-running process receives the same absolute expiry. The value is treated as a number of days; the README example '7d' would produce NaN (Invalid Date) - behaviour of res.cookie with an invalid date was not run.

**Static verification method.** Static: read sendToken.js.

**Expected behavior.** Expiry computed per request from a documented numeric value.

**Actual behavior.** Computed once; README format mismatched.

**Recommendation.** Compute expiry inside sendToken; document COOKIE_EXPIRES_IN as a number of days.

## AF-22 - Development request logger prints headers and bodies; error messages echoed

| Field | Value |
|---|---|
| Component | Backend - app.js / error middleware |
| File path and line number | `backend/src/app.js:86-93; backend/src/middlewares/error.middleware.js:68-71` |
| Classification | Application observation - security (static) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC021 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** When NODE_ENV is 'development' every request's headers (including cookies) and body (including passwords) are logged. The error middleware returns err.message to clients for any error.

**Static verification method.** Static.

**Expected behavior.** Credentials never logged; internal messages hidden from clients.

**Actual behavior.** Logged in development; messages echoed.

**Recommendation.** Redact sensitive fields; use generic messages for 5xx.

## AF-23 - Route comments do not match actual HTTP methods

| Field | Value |
|---|---|
| Component | Backend - controller comments |
| File path and line number | `backend/src/controllers/auth.controller.js:57, :92 vs backend/src/routes/auth.route.js:34, :40` |
| Classification | Documentation defect |
| Severity / Priority | Informational / P4 |
| Related test cases | TC008, TC023 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** Comments say GET /logout and POST /password/reset/:token; routes are POST and PUT.

**Static verification method.** Static.

**Expected behavior.** Comments match code.

**Actual behavior.** Mismatch.

**Recommendation.** Fix comments.

## AF-24 - Account enumeration via differing responses

| Field | Value |
|---|---|
| Component | Backend - auth service |
| File path and line number | `backend/src/services/auth.service.js:127-129, :133-135, :177; :25-27` |
| Classification | Application observation - security (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC018, TC020 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** Forgot-password returns 404 'User not found' for unknown e-mails; login returns 404 for an unknown e-mail but 400 for a wrong password; register reveals 'User already exists'.

**Static verification method.** Static.

**Expected behavior.** Uniform responses.

**Actual behavior.** Responses differ (not runtime-tested).

**Recommendation.** Return uniform responses where enumeration is a concern.

## AF-25 - Possible query-operator (NoSQL injection) gap from untyped input

| Field | Value |
|---|---|
| Component | Backend - services |
| File path and line number | `backend/src/services/auth.service.js:20-23, :123, :151; backend/src/app.js:50` |
| Classification | Application observation - security (static, unverified) |
| Severity / Priority | Medium / P2 |
| Related test cases | TC020 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** Request-body values go to Mongoose filters after only a truthiness check. JSON bodies can carry objects (e.g. operator objects). Whether Mongoose's casting blocks this was not tested; no exploitation is claimed.

**Static verification method.** Static.

**Expected behavior.** Inputs are validated as strings.

**Actual behavior.** No type validation.

**Recommendation.** Validate types; consider mongoose sanitizeFilter.

## AF-26 - Failed OTP e-mail leaves an unverified record

| Field | Value |
|---|---|
| Component | Backend - registration service |
| File path and line number | `backend/src/services/auth.service.js:43-54` |
| Classification | Application defect (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC016 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** The user is created and saved before sendOTPCode; a send failure returns an error but the record remains (counting toward the 3-record cap until cleanup).

**Static verification method.** Static.

**Expected behavior.** Failure rolls back or is retried.

**Actual behavior.** Record persists up to the 30-minute cleanup.

**Recommendation.** Delete the record on failure or send first.

## AF-27 - OTP generated with Math.random

| Field | Value |
|---|---|
| Component | Backend - model |
| File path and line number | `backend/src/models/user.model.js:81-92` |
| Classification | Application observation - security (static) |
| Severity / Priority | Low / P3 |
| Related test cases | TC016 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** A 5-digit code (90,000 possibilities) from non-cryptographic Math.random; no per-account guess limit beyond the global rate limit (120 requests/minute per IP).

**Static verification method.** Static.

**Expected behavior.** Cryptographically secure generator and attempt limits.

**Actual behavior.** Math.random; limits absent.

**Recommendation.** Use crypto.randomInt; add attempt limits.

## AF-28 - Node version metadata gap (no engines; README says Node 18+)

| Field | Value |
|---|---|
| Component | Package metadata / docs |
| File path and line number | `README.md:97; backend/package.json; frontend/package.json` |
| Classification | Documentation/metadata gap |
| Severity / Priority | Informational / P4 |
| Related test cases | TC022 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** No engines.node field in either package.json. Vite 7.1.0 needs Node ^20.19.0 or >=22.12.0 and React Router 7.8.0 needs >=20, so 'Node 18+' is too low for the frontend. A metadata gap, not proof of incompatibility on the tested Node 26.15.0.

**Static verification method.** Static.

**Expected behavior.** Documented minimum equals toolchain minimum.

**Actual behavior.** Mismatch.

**Recommendation.** Add engines and update README.

## AF-29 - README reset body omits confirmPassword

| Field | Value |
|---|---|
| Component | Documentation vs API |
| File path and line number | `backend/README.md:138-139 vs backend/src/services/auth.service.js:194-196` |
| Classification | Documentation defect |
| Severity / Priority | Low / P3 |
| Related test cases | TC023 |
| Evidence | Source excerpt in `Evidence_Screenshots/SOURCE_EXCERPTS.md`; screenshot/recording: NOT SUPPLIED |
| Retest status | Reproduced in static re-check on 2026-12-11 (see RETEST_REPORT.md) |

**Description.** README body is { password } only; the service rejects requests without confirmPassword.

**Static verification method.** Static.

**Expected behavior.** Docs match API.

**Actual behavior.** Mismatch.

**Recommendation.** Update README.
