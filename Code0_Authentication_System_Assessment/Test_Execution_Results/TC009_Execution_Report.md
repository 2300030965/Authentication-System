# TC009 - Execution Report

| Field | Value |
|---|---|
| Test Case | [TC009 - Login workflow end-to-end tracing](../Test_Cases/TC009_Login_Workflow.md) |
| Result | **PASS** |
| Execution type | Code0 investigation compared with source |
| Executed by | [FILL IN - tester name] |
| Execution date | [FILL IN - original execution date] |
| Environment | Windows 10.0.26300.10248; VS Code 1.150.0 x64; Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; Code0 [FILL IN] |
| Repository / commit | https://github.com/SrjAdhikari/Authentication-System ; documentation-pass commit c4dd29e |

## Execution summary
Recorded: Login.jsx -> authApi -> axiosClient -> backend route -> controller -> service -> model -> sendToken -> AuthContext/App.

## Static vs runtime
Code0 investigation of source files; findings were cross-checked against the source in the documentation pass. No application runtime test is claimed.

## Source cross-check
- Login.jsx:34 login() -> authApi.js:6-8 axiosClient.post('/auth/login') -> auth.route.js:31 -> auth.controller.js:47-53 -> auth.service.js:116-139 (findOne verified:true, comparePassword) -> user.model.js:76-78 -> sendToken.js:12-35 -> Login.jsx:37-38 setUser/setIsAuthenticated, :41 navigate('/profile'): CONFIRMED.

## Observations
- Unknown email -> 404 'Invalid credentials' (service :128); wrong password -> 400 'Invalid credentials' (:134) - differing status codes (see AF-24).

## Linked application findings
None

## Code0 defects raised
None.

## Evidence
EV-TC009-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Retest
Not applicable.

## Open items
Original prompt and screenshot.
