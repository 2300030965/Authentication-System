# TC009 - Login workflow end-to-end tracing

| Field | Value |
|---|---|
| Test Case ID | TC009 |
| Functional area | Cross-file investigation |
| Execution type | Code0 investigation compared with source |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **PASS** |

## Objective
Trace the login flow from UI to database and back.

## Preconditions
- Repository open; Code0 ready

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Trace the login flow from UI to database and back.

## Expected result
Code0 traces every hop of the login flow correctly.

## Actual result
Recorded: Login.jsx -> authApi -> axiosClient -> backend route -> controller -> service -> model -> sendToken -> AuthContext/App.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Login.jsx:34 login() -> authApi.js:6-8 axiosClient.post('/auth/login') -> auth.route.js:31 -> auth.controller.js:47-53 -> auth.service.js:116-139 (findOne verified:true, comparePassword) -> user.model.js:76-78 -> sendToken.js:12-35 -> Login.jsx:37-38 setUser/setIsAuthenticated, :41 navigate('/profile'): CONFIRMED.

## Source files investigated
- `frontend/src/pages/auth/Login.jsx`
- `frontend/src/api/authApi.js`
- `frontend/src/config/axiosClient.js`
- `backend/src/routes/auth.route.js`
- `backend/src/controllers/auth.controller.js`
- `backend/src/services/auth.service.js`
- `backend/src/models/user.model.js`
- `backend/src/utils/sendToken.js`
- `frontend/src/context/AuthContext.jsx`

## Evidence reference
EV-TC009-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Unknown email -> 404 'Invalid credentials' (service :128); wrong password -> 400 'Invalid credentials' (:134) - differing status codes (see AF-24).

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt and screenshot.

## Conclusion
Recorded chain is accurate end to end.
