# TC007 - Function and symbol investigation

| Field | Value |
|---|---|
| Test Case ID | TC007 |
| Functional area | File and function investigation |
| Execution type | Code0 investigation - original details not supplied |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **COMPLETED (details not supplied)** |

## Objective
Verify Code0's ability to identify functions, explain their responsibilities and locate their source.

## Preconditions
- TC006 completed

## Test data
Repository source at commit c4dd29e (https://github.com/SrjAdhikari/Authentication-System). No application runtime data; static investigation.

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Verify Code0's ability to identify functions, explain their responsibilities and locate their source.

## Expected result
Code0 locates named functions and explains their purpose accurately.

## Actual result
User-reported: completed. The exact functions queried and Code0's answers were not retained in the handover.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Reference locations for later reconciliation: comparePassword user.model.js:76; generateOTPCode :81; generateToken :95; generateResetPasswordToken :104; registerUserService auth.service.js:13; verifyOTPService :60; loginUserService :116; forgotPasswordService :144; resetPasswordService :184; sendToken sendToken.js:12.

## Source files investigated
- `backend/src/models/user.model.js`
- `backend/src/services/auth.service.js`
- `backend/src/utils/sendToken.js`

## Evidence reference
EV-TC007-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Retrieve the original prompt and answer from your original report.

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original prompt, Code0 response, screenshot.

## Conclusion
Reported as completed; to be reconciled with the original report.
