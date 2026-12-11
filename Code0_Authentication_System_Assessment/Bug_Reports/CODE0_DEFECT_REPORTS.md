# Code0 Defect Reports

**Tool under test:** Code0 VS Code extension (version: [FILL IN])

## Result
**No confirmed, reproducible Code0 product defect was established in the retained assessment notes.**

This file is intentionally a conclusion, not an empty template. Application issues found by Code0-assisted investigation (AF-01 to AF-29) are *not* Code0 defects and are tracked in `APPLICATION_FINDINGS_REGISTER.md`.

## Code0-related observations (not defects)
- **TC022 corrections.** Earlier statements from the dependency investigation had to be corrected: the missing `engines.node` field is a metadata gap rather than proof of incompatibility, and the `jws` advisory must not be overstated (applications using jsonwebtoken's `jws.verify()` interface are not affected by the specific advisory described). The notes do not record whether the overstatement originated from Code0 or from the analyst's reading, so it is **not** logged as a Code0 defect.
- **Scope of verification.** Code0's findings were confirmed against source code only. Runtime behaviour (browser, HTTP, e-mail delivery) was not exercised, so statements about runtime effects (e.g. the UI redirect flicker, unhandled-rejection process behaviour) remain unverified inferences.
- **TC001-TC004, TC006, TC007.** Original prompts and observations were not retained in the handover, so no tool-behaviour defects can be assessed for those tests.

## If you find a Code0 defect
Add it here using the layout in `BUG_REPORT_TEMPLATE.md`, with reproduction steps, the Code0 version, the prompt, the incorrect answer, the correct source reference and a screenshot. Do not log a defect without evidence.
