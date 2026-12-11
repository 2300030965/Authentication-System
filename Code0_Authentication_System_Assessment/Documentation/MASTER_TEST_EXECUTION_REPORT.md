# Master Test Execution Report

**Assessment:** Code0 VS Code Extension Evaluation - Software Test Engineer Intern, Frigga Cloud  
**Repository:** https://github.com/SrjAdhikari/Authentication-System  
**Prepared:** 2026-12-11

## Totals
| Measure | Count |
|---|---|
| Test cases | 25 |
| PASS (including static variants) | 18 |
| COMPLETED - original details not supplied (TC001-TC004, TC006, TC007) | 6 |
| COMPLETED WITH CORRECTIONS (TC022) | 1 |
| FAIL | 0 |
| Confirmed Code0 product defects | 0 |
| Application/documentation findings | 29 |

Execution type: all source-analysis tests (TC005, TC008-TC025) are static; no runtime or exploit testing is claimed.

## Results
| Test case | Name | Execution type | Status | Linked findings |
|---|---|---|---|---|
| [TC001](../Test_Cases/TC001_Installation.md) | Code0 installation and extension availability | Tool usage (UI) - original details not supplied | COMPLETED (details not supplied) | - |
| [TC002](../Test_Cases/TC002_Onboarding.md) | Code0 onboarding and authentication | Tool usage (UI) - original details not supplied | COMPLETED (details not supplied) | - |
| [TC003](../Test_Cases/TC003_Repository_Selection.md) | Repository selection and workspace loading | Tool usage (UI) - original details not supplied | COMPLETED (details not supplied) | - |
| [TC004](../Test_Cases/TC004_Environment_Setup.md) | Environment and setup information capture | Environment capture | COMPLETED (details not supplied) | - |
| [TC005](../Test_Cases/TC005_Repository_Architecture.md) | Repository architecture analysis | Code0 investigation compared with source | PASS | - |
| [TC006](../Test_Cases/TC006_Repository_Exploration.md) | Repository file and folder exploration | Code0 investigation - original details not supplied | COMPLETED (details not supplied) | - |
| [TC007](../Test_Cases/TC007_Function_Investigation.md) | Function and symbol investigation | Code0 investigation - original details not supplied | COMPLETED (details not supplied) | - |
| [TC008](../Test_Cases/TC008_Controller_Service_Integration.md) | Authentication controller and service integration | Code0 investigation compared with source | PASS - source findings identified | AF-02, AF-06, AF-23 |
| [TC009](../Test_Cases/TC009_Login_Workflow.md) | Login workflow end-to-end tracing | Code0 investigation compared with source | PASS | - |
| [TC010](../Test_Cases/TC010_Forgot_Password_Async.md) | Forgot-password asynchronous error tracing | Code0 investigation compared with source | PASS - source issue identified | AF-02 |
| [TC011](../Test_Cases/TC011_Session_Restoration.md) | Session restoration | Static source review (no browser run) | PASS - static investigation | AF-17 |
| [TC012](../Test_Cases/TC012_Authentication_Error_Handling.md) | Authentication error handling | Static source review (no runtime HTTP test) | PASS - static investigation | AF-01 |
| [TC013](../Test_Cases/TC013_Login_Consistency.md) | Repeated login question consistency | Code0 investigation compared with source | PASS | AF-07, AF-08 |
| [TC014](../Test_Cases/TC014_Environment_Configuration.md) | Environment configuration dependency analysis | Code0 investigation compared with source | PASS | AF-09, AF-20, AF-21 |
| [TC015](../Test_Cases/TC015_Dependency_Impact.md) | Dependency impact analysis | Code0 investigation compared with source | PASS | - |
| [TC016](../Test_Cases/TC016_Registration_OTP.md) | Registration and OTP workflow | Static source review (no runtime run) | PASS - static investigation | AF-01, AF-10, AF-14, AF-26, AF-27 |
| [TC017](../Test_Cases/TC017_Protected_Routes_Logout.md) | Protected routes and logout | Static source review (no runtime run) | PASS | AF-11, AF-17, AF-18 |
| [TC018](../Test_Cases/TC018_Password_Reset.md) | Forgot-password and reset-password workflow | Static source review (no runtime run) | PASS | AF-02, AF-03, AF-06, AF-13, AF-24 |
| [TC019](../Test_Cases/TC019_RBAC_Authorization.md) | Authorization and role-based access control | Static source review (no runtime run) | PASS - scope finding | AF-16 |
| [TC020](../Test_Cases/TC020_API_Validation.md) | API input validation and sanitization | Static source review (no runtime HTTP test) | PASS - static audit | AF-05, AF-06, AF-15, AF-24, AF-25 |
| [TC021](../Test_Cases/TC021_Security_Middleware.md) | Security middleware and configuration | Static source review (no runtime test) | PASS - static audit | AF-06, AF-07, AF-08, AF-22 |
| [TC022](../Test_Cases/TC022_Dependency_Security.md) | Dependency security and compatibility audit | Command execution (lockfile audit) + static review | COMPLETED WITH CORRECTIONS | AF-28 |
| [TC023](../Test_Cases/TC023_Frontend_Backend_Integration.md) | Frontend/backend API integration | Static source review (no runtime run) | PASS | AF-01, AF-02, AF-03, AF-09, AF-10, AF-11, AF-12, AF-23, AF-29 |
| [TC024](../Test_Cases/TC024_Form_Validation_UI.md) | Frontend form validation and UI behavior | Static source review (no browser run) | PASS - static review | AF-01, AF-03, AF-04, AF-05, AF-17 |
| [TC025](../Test_Cases/TC025_Regression_Testing.md) | Cross-workflow regression and consistency | Static source review (no runtime run) | PASS - static regression review | AF-01, AF-02, AF-03, AF-04, AF-05, AF-06, AF-07, AF-08, AF-09, AF-10, AF-11, AF-12, AF-13, AF-14, AF-15, AF-16 |

## Notes
- "COMPLETED (details not supplied)" means you reported the test as completed but the original prompt/observation was not in the handover. Complete these from your original reports before submitting.
- Individual reports: `../Test_Execution_Results/`. Findings: `../Bug_Reports/`.
