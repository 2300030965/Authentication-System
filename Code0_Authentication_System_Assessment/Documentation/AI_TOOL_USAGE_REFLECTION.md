# AI Tool Usage Reflection

> Draft written from the recorded assessment notes. Edit it so it reflects your own experience, and add concrete examples where marked.

## How Code0 was used
- **Repository understanding (TC005, TC006):** Code0 summarised the stack, entry points and folder structure. I compared this with `package.json`, `app.js` and `main.jsx`.
- **File exploration and function analysis (TC006, TC007):** Used to locate files and explain functions. [ADD the actual prompts/answers from your original report.]
- **Authentication workflow tracing (TC009, TC011, TC016-TC018):** Code0 followed flows across UI, API client, route, controller, service and model, e.g. login from `Login.jsx` to `sendToken`, and registration to OTP cleanup.
- **Cross-file dependency investigation (TC008, TC014, TC015):** Used for controller/service integration, environment-variable usage and eight-component impact analysis.
- **Security analysis (TC019-TC021):** Used for static review of RBAC, input validation and middleware; I limited conclusions to what the source shows.
- **Dependency analysis (TC022):** Combined with `npm audit --package-lock-only`; results needed qualification.
- **Follow-up questions (TC013):** Repeated and rephrased login questions to check consistency.
- **Regression verification (TC025):** Re-opened sixteen earlier findings and re-checked them against source.

## Strengths
The traces matched the source, and several non-obvious defects were found (missing `await`, `error`/`err`, documentation drift, logging exposure). It saved time connecting files that a manual review would visit one by one.

## Limitations
- It reported statically; anything about runtime (browser flicker, process behaviour on unhandled rejections) is inference until run.
- Dependency results required correction: version matches are not exploitability (MongoDB SRV, jws), and a missing `engines.node` is only metadata.
- Absence of a feature (RBAC) is not a defect without a requirement.

## Source verification
Every finding was checked against the actual files, and line numbers were taken from the source, not from the AI's answer. In this documentation pass all 29 findings were re-located by line number at commit `c4dd29e`.

## Importance of human review
AI answers can be fluent but overstated. A tester must (1) confirm claims in code, (2) separate static findings from runtime evidence, (3) keep tool defects separate from application defects, and (4) decide severity using requirements. Documentation drift, severity and exploitability judgments in this assessment were therefore human decisions.
