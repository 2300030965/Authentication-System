# TC003 - Repository selection and workspace loading

| Field | Value |
|---|---|
| Test Case ID | TC003 |
| Functional area | Installation and onboarding |
| Execution type | Tool usage (UI) - original details not supplied |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **COMPLETED (details not supplied)** |

## Objective
Verify that the public Authentication-System repository is selected and accessible in Code0.

## Preconditions
- TC002 completed
- Repository cloned: https://github.com/SrjAdhikari/Authentication-System
- Local path: C:\Users\pasup\OneDrive\Desktop\new_updatedproject\Code0_Test_Repository

## Test data
Repository: https://github.com/SrjAdhikari/Authentication-System

## Exact prompt or steps performed
**Exact Code0 prompt:** [ORIGINAL CODE0 PROMPT NOT RETAINED IN THE HANDOVER - paste it here from your original report]

**Investigation scope as recorded:** Verify that the public Authentication-System repository is selected and accessible in Code0.

## Expected result
Repository folder opens in VS Code and Code0 can access its files.

## Actual result
User-reported: the public repository was cloned and opened in VS Code and was accessible to Code0. Exact observations were not retained.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Repository is publicly reachable; cloned for this documentation pass at commit c4dd29e7bc118d1bd33aa10611e14567bf7b1609 (2025-08-19). Top-level folders: backend/, frontend/.

## Source files investigated
- `README.md`
- `backend/`
- `frontend/`

## Evidence reference
EV-TC003-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Compare your local clone's commit (git log -1) with the documentation-pass commit; line numbers in this package refer to that commit.

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Original observations, workspace screenshot, local commit hash.

## Conclusion
Reported as completed; repository structure confirmed to exist as described.
