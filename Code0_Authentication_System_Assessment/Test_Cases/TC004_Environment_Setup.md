# TC004 - Environment and setup information capture

| Field | Value |
|---|---|
| Test Case ID | TC004 |
| Functional area | Installation and onboarding |
| Execution type | Environment capture |
| Tool under test | Code0 VS Code extension (version: [FILL IN]) |
| Repository | https://github.com/SrjAdhikari/Authentication-System |
| Status | **COMPLETED (details not supplied)** |

## Objective
Record OS, VS Code, Node.js, npm, Git and Code0 versions.

## Preconditions
- TC001-TC003 completed

## Test data
Environment values listed under Actual result.

## Exact prompt or steps performed
1. Collect version information from the machine and VS Code (Help > About, node -v, npm -v, git --version).
2. Read the Code0 version from the Extensions view.

## Expected result
All versions recorded; Code0 version captured.

## Actual result
Recorded: OS Windows 10.0.26300.10248; VS Code 1.150.0 x64 (commit c1c08d4bc39acf595a956a93846b9cd257d466af); Node.js v26.15.0; npm 11.21.3; Git 2.49.0.windows.1; GitHub Copilot CLI 1.0.124. Code0 version: NOT YET CONFIRMED.

## Source verification (documentation pass, 2026-12-11, commit c4dd29e)
- Values copied from the handover; not independently re-measured.

## Source files investigated
None (not a source-code test).

## Evidence reference
EV-TC004-01 (NOT SUPPLIED - add file to Evidence_Screenshots/)

## Defects or observations
- Code0 version field is intentionally left blank: [FILL IN] - do not guess it.

No application findings linked.

Code0 product defects raised: **None** (no confirmed reproducible Code0 defect was established in the retained notes).

## Missing information to complete
Code0 extension version; original screenshot of version output.

## Conclusion
Environment recorded except the Code0 version, which the tester must fill in.
