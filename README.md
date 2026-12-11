# Authentication-System – Comprehensive QA Assessment Using Code0

![QA Assessment](https://img.shields.io/badge/Project-Software%20QA%20Assessment-blue)
![Testing](https://img.shields.io/badge/Testing-25%20Test%20Cases-success)
![Repository](https://img.shields.io/badge/Repository-Public-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Focus](https://img.shields.io/badge/Focus-Code0%20VS%20Code%20Extension-orange)

## 1. Project Overview

This repository contains the documentation, test cases, execution records, analysis, and findings from a practical Software Quality Assurance assessment conducted using the **Code0 Visual Studio Code extension**.

The assessment evaluates how effectively Code0 supports software testing and code understanding activities, including:

- Understanding an existing software repository.
- Exploring application architecture and project structure.
- Investigating individual source files and functions.
- Tracing functionality across frontend and backend modules.
- Analyzing dependencies and component relationships.
- Identifying potential defects and security concerns.
- Reviewing error handling and application workflows.
- Performing repeated investigations and regression-oriented reviews.
- Evaluating the accuracy, consistency, reliability, and usability of AI-assisted development workflows.

The **Authentication-System** repository is the application used as the test subject during this assessment. The primary objective is to evaluate Code0 as a QA and code-analysis tool, rather than to independently certify the Authentication-System application.

## 2. Repository Information

| Field | Details |
|---|---|
| Repository Name | Authentication-System |
| GitHub Owner | 2300030965 |
| Repository Visibility | Public |
| Assessment Type | Practical Software QA Assessment |
| Assessment Focus | Code0 VS Code Extension |
| Test Application | Authentication-System |
| Primary Testing Approach | Functional, exploratory, static analysis, regression-oriented review |
| Test Case Count | 25 |
| Documentation Format | Markdown, Excel, screenshots and supporting records |
| Development Environment | Visual Studio Code |
| Operating System | Windows |

**GitHub Repository:**  
https://github.com/2300030965/Authentication-System

**Assessment Context:**  
Software Test Engineer Intern Practical Assessment – Frigga Cloud Labs.

## 3. Assessment Objective

The main objective is to evaluate the practical usefulness of Code0 when working with an existing software project.

The assessment focuses on the following questions:

1. Can Code0 understand an unfamiliar software repository?
2. Can it correctly identify the frontend and backend architecture?
3. Can it explain the responsibilities of individual files and functions?
4. Can it trace an end-to-end workflow across multiple modules?
5. Can it identify dependencies between components?
6. Can it recognize potential application defects from source code?
7. Can it explain authentication and authorization behavior?
8. Can it provide consistent results across repeated questions?
9. Can it handle follow-up questions and more complex investigations?
10. Can its findings be independently verified against the source code?

The assessment also evaluates whether AI-generated explanations are technically accurate, sufficiently detailed, and useful for practical software testing.

## 4. Application Under Test

The Authentication-System application is an authentication-focused web application with a React frontend and a Node.js backend.

The source-code investigation covered authentication-related workflows, frontend components, backend routes, controllers, services, models, middleware, configuration, and supporting utilities.

### 4.1 Main Application Technologies

| Layer | Technology |
|---|---|
| Frontend | React |
| Frontend Build Tool | Vite |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| HTTP Communication | Axios |
| Password Security | Password hashing and comparison |
| Email Functionality | Backend email utility |
| Development Environment | Visual Studio Code |

*Technology details are based on the repository source-code investigation. Exact package versions should be checked against the committed package manifests and lockfiles.*

### 4.2 Application Architecture

The application follows a frontend/backend architecture.

```text
                 USER
                  |
                  v
          REACT FRONTEND
                  |
          Authentication UI
                  |
          Axios API Requests
                  |
                  v
          EXPRESS BACKEND
                  |
             API ROUTES
                  |
                  v
             CONTROLLERS
                  |
                  v
              SERVICES
                  |
                  v
          MONGOOSE MODELS
                  |
                  v
              MONGODB
```

Supporting components include:

- Authentication middleware.
- JWT generation and verification.
- Cookie-based session handling.
- Email delivery utilities.
- OTP generation and verification.
- Password-reset token handling.
- Frontend authentication context.
- Protected and public route handling.
- Environment-based configuration.

## 5. Main Application Modules Investigated

### 5.1 Frontend Modules

The frontend investigation focused on the following responsibilities:

**Authentication Pages**
- Login page.
- Registration page.
- OTP verification page.
- Forgot password page.
- Reset password page.
- User profile page.

**Authentication State Management**
- Authentication context.
- Current-user restoration.
- Login and logout state.
- Protected route behavior.
- Public route behavior.

**API Communication**
- Axios client configuration.
- API request handling.
- Frontend/backend integration.
- Authentication-related request and response handling.

### 5.2 Backend Modules

The backend investigation covered:

**Environment Configuration**
- Required environment variables.
- Configuration initialization.
- Environment-dependent application behavior.

**Database Configuration**
- MongoDB connection.
- Database initialization.
- Connection error handling.

**User Model**
- User information.
- Password-related operations.
- Email verification fields.
- OTP-related information.
- Password-reset token information.

**Email Utilities**
- Email delivery.
- OTP email functionality.
- Password-reset email functionality.
- Asynchronous error handling.

**Authentication Utilities**
- JWT generation.
- Token delivery.
- Cookie configuration.
- Token verification.

**Authentication Middleware**
- Cookie-based authentication.
- Bearer-token authentication.
- User identity verification.
- Protected endpoint access.

## 6. Assessment Scope

The assessment covered the following major areas.

| Testing Area | What Was Evaluated |
|---|---|
| Installation and configuration | Code0 installation, setup and onboarding |
| Repository understanding | Project structure and architecture |
| File investigation | Individual files, functions and responsibilities |
| Cross-file analysis | Relationships between frontend and backend |
| Dependency analysis | Impact of changes to shared components |
| Authentication workflows | Login, registration, OTP and password reset |
| Session management | Session restoration, protected routes and logout |
| Error handling | Missing values, invalid credentials and asynchronous errors |
| Security analysis | JWT, cookies, validation and configuration |
| Dependency security | Package audit results and advisory applicability |
| Integration analysis | API contracts and frontend/backend consistency |
| Regression review | Rechecking previously identified findings |
| Reliability | Repeated questions and consistency of explanations |
| Usability | Clarity and usefulness of Code0 responses |

## 7. Testing Methodology

The assessment followed a structured QA workflow.

### Phase 1 – Environment Setup

1. Prepared the Windows development environment.
2. Opened Visual Studio Code.
3. Installed the Code0 extension.
4. Completed the available onboarding and authentication process.
5. Cloned the public Authentication-System repository.
6. Opened the repository in Visual Studio Code.
7. Explored the project folders and source files.
8. Recorded available environment and tool information.

### Phase 2 – Repository Exploration

The repository was investigated to understand:

- Frontend and backend separation.
- Application entry points.
- Authentication-related components.
- API route organization.
- Controller and service responsibilities.
- Database model relationships.
- Middleware and utility dependencies.

### Phase 3 – Functional Testing of Code0

Code0 was evaluated through practical prompts and follow-up investigations.

The testing examined whether it could:

- Explain the purpose of source files.
- Identify functions and their responsibilities.
- Trace application workflows.
- Connect related files.
- Analyze dependencies.
- Identify potential issues.
- Explain technical consequences.
- Maintain consistency across repeated investigations.

### Phase 4 – Application Source-Code Verification

Potential findings identified during Code0-assisted investigations were checked against the relevant source files.

This verification was important because an AI-generated explanation should not automatically be treated as a confirmed defect.

Each finding was considered in terms of:

- Source-code evidence.
- Expected behavior.
- Actual implementation.
- Technical impact.
- Conditions required for the issue to occur.
- Whether further runtime verification was necessary.

### Phase 5 – Regression-Oriented Review

Previously investigated areas were reopened and reviewed to check whether the earlier findings were supported by the current source code.

This included checking authentication controllers, registration behavior, password-reset functionality, API integration, middleware, configuration, and frontend navigation.

## 8. Test Execution Summary

**A total of 25 test cases were performed.**

The following table summarizes the known execution coverage.

| Test Case | Investigation Area | Recorded Result |
|---|---|---|
| TC001–TC004 | Initial setup and foundational exploration | Executed – see individual records |
| TC005 | Repository architecture analysis | PASS |
| TC006–TC007 | Repository and file investigation | Executed – see individual records |
| TC008 | Authentication controller/service integration | PASS |
| TC009 | Login workflow analysis | PASS |
| TC010 | Forgot-password asynchronous error handling | PASS |
| TC011 | Session restoration | PASS |
| TC012 | Authentication error handling | PASS |
| TC013 | Repeated login consistency | PASS |
| TC014 | Environment configuration analysis | PASS |
| TC015 | Dependency impact analysis | PASS |
| TC016 | Registration and OTP workflow | PASS |
| TC017 | Protected routes and logout | PASS |
| TC018 | Forgot-password and reset-password workflow | PASS |
| TC019 | Authorization and role-based access control | PASS |
| TC020 | API validation and sanitization | PASS |
| TC021 | Security middleware and configuration | PASS |
| TC022 | Dependency security analysis | PASS |
| TC023 | Frontend/backend integration | PASS |
| TC024 | Frontend form validation and UI analysis | PASS |
| TC025 | Cross-workflow regression review | PASS |

**Important interpretation:** PASS indicates that the corresponding assessment investigation was completed and recorded. It does not mean that every behavior in the application is defect-free.

The detailed steps, prompts, expected results, actual results and execution evidence should be maintained in the individual test-case and execution-record files.

## 9. Important Application Findings

During source-code investigation, several potential application issues and improvement areas were identified.

These findings relate to the **Authentication-System application**, not confirmed defects in the Code0 extension.

### 9.1 Registration Error-Handling Issue

The registration component contains an error-handling inconsistency.

The catch handler receives an error parameter but references a different variable name.

**Potential impact:**
- The intended error message may not be displayed.
- Registration failures may not be handled as expected.
- Debugging becomes more difficult.

**Recommended improvement:** Use the same error variable consistently throughout the catch block and validate the behavior with a failed registration request.

### 9.2 Forgot-Password Asynchronous Error Handling

The password-reset email operation is asynchronous.

The service invokes the email-sending function without awaiting its completion.

**Potential impact:**
- Email-delivery failures may not propagate through the expected service error-handling path.
- The calling function may complete before the email operation finishes.
- Failure reporting may be inconsistent.

**Recommended improvement:** Await the asynchronous email operation and handle failures explicitly.

### 9.3 Password-Reset Token Logging

The investigation identified logging of the raw password-reset token.

**Potential impact:**
- Sensitive reset credentials may become accessible through application logs.
- Anyone with access to those logs could potentially obtain information that should remain confidential.

**Recommended improvement:** Never log raw password-reset tokens. Log a safe event identifier or a redacted value instead.

### 9.4 Password-Reset Expiration Inconsistency

The investigation found a difference between the expiration duration described in the email template and the duration implemented in the backend.

**Potential impact:**
- Users may receive incorrect information about how long their reset link remains valid.
- Support and debugging may become more difficult.

**Recommended improvement:** Maintain a single authoritative expiration configuration and use it consistently.

### 9.5 Password-Reset Navigation

The frontend reset-password workflow changes authentication state and navigates to the login route.

The interaction between authentication state and public-route handling may produce unexpected navigation.

**Recommended improvement:** Define the intended post-reset state and navigation flow consistently, then verify it in the browser.

### 9.6 OTP Workflow and Validation

The OTP workflow was investigated across registration, OTP generation, email delivery and verification.

Areas identified for review include:

- OTP attempt limits.
- Expiration enforcement.
- Cleanup of old unverified records.
- Email-delivery failure handling.
- Consistency between frontend and backend field names.
- Accuracy of user-facing retry messages.

**Recommended improvement:** Implement clear attempt limits, consistent validation, appropriate rate limiting and reliable cleanup behavior.

### 9.7 Session Restoration

The application restores the authenticated user through a request to the backend.

The investigation identified an area where the frontend does not clearly represent the loading state during session restoration.

**Potential impact:** A protected page may briefly redirect or display an incorrect state before the authentication request completes.

**Recommended improvement:** Introduce an explicit authentication-loading state and delay protected-route decisions until restoration finishes.

### 9.8 Logout and Token Revocation

The logout workflow clears the authentication cookie.

However, clearing a client-side cookie is not equivalent to immediately revoking an already copied JWT.

**Potential impact:** A copied token may remain usable until its expiry if the backend does not implement token revocation or another invalidation mechanism.

**Recommended improvement:** Evaluate the required session-security model and implement server-side revocation where immediate invalidation is required.

### 9.9 Environment Configuration

The investigation identified documentation and configuration inconsistencies.

Examples include:

- A mismatch between the documented frontend API environment-variable name and the name used in the source.
- A refresh-token secret listed as required despite no corresponding use being identified in the inspected workflow.
- A cookie-expiration example whose format may not match the implementation's expected calculation.

**Recommended improvement:** Align the README, environment example, configuration code and deployment instructions.

### 9.10 Frontend/Backend API Contract

The frontend and backend were investigated together to identify differences in API contracts.

Areas reviewed included:

- OTP field names.
- Password-reset request fields.
- HTTP methods.
- Authentication headers.
- Logout documentation.
- Error-response handling.

**Recommended improvement:** Maintain consistent API documentation and validate request and response contracts across both layers.

### 9.11 Form Validation and UI Behavior

The frontend review identified validation and usability areas requiring attention.

These include:

- Differences between frontend and backend validation.
- Name, email, password and OTP validation.
- Error-message handling.
- An apparently inactive verification button.
- Accessibility and form interaction.
- Loading-state behavior.

**Recommended improvement:** Align validation rules across the frontend and backend, and verify each control through browser-based testing.

### 9.12 Authorization and Role-Based Access Control

The source-code investigation did not identify a complete role-based authorization implementation in the inspected application.

The presence of a user identity in a JWT does not, by itself, establish role-based authorization.

**Important:** This observation is not automatically a defect. It should be treated as a requirement gap only if the application is expected to support roles and permissions.

### 9.13 Dependency Security Review

Dependency security was reviewed using package audit information.

The recorded lockfile-only audit results were:

| Project Area | Reported Advisory Entries |
|---|---:|
| Backend | 15 |
| Frontend | 20 |
| Total | 35 |

The backend results included 3 critical, 10 high and 2 moderate entries.

The frontend results included 2 critical, 14 high, 3 moderate and 1 low entry.

These counts represent reported audit entries, not necessarily unique vulnerabilities or confirmed exploitable application defects.

Each advisory must be checked for:

- Affected package and version.
- Dependency path.
- Fixed version.
- Runtime usage.
- Relevant configuration.
- Actual application exposure.

A version-range match alone does not establish exploitability.

## 10. Security Testing Coverage

The security investigation included the following areas:

| Security Area | Investigation |
|---|---|
| Authentication | Login and identity verification |
| JWT | Token generation and verification |
| Password security | Password hashing and comparison |
| Cookie security | HttpOnly and other cookie attributes |
| Reset tokens | Token generation, storage and expiration |
| OTP security | Generation, verification and expiration |
| API validation | Missing, invalid and unexpected inputs |
| Error handling | Authentication and server errors |
| Rate limiting | Request-limit configuration |
| CORS | Allowed-origin and credential configuration |
| Authorization | Role and permission implementation |
| Dependency security | Package audit and advisory review |
| Logging | Exposure of sensitive information |

**Testing limitation:** These findings were primarily obtained through static source-code inspection and dependency audit output. They should not be interpreted as proof that every possible runtime attack was successfully executed.

## 11. Dependency Impact Analysis

The dependency impact investigation covered the following important components:

1. `backend/src/constants/env.js`
2. `backend/src/config/db.js`
3. `backend/src/models/user.model.js`
4. `backend/src/utils/sendMail.js`
5. `backend/src/utils/sendToken.js`
6. `backend/src/middlewares/auth.middleware.js`
7. `frontend` Axios client configuration
8. `frontend` authentication context

The investigation examined:

- Which modules import each component.
- What functionality depends on it.
- What may break if its behavior changes.
- Whether errors propagate to calling modules.
- Whether frontend behavior depends on backend responses.
- Whether configuration changes affect multiple workflows.

This analysis helps identify the potential regression impact of modifying shared authentication components.

## 12. Regression Testing

The final cross-workflow review revisited previously investigated source-code areas.

The review included:

- Registration and login.
- OTP generation and verification.
- Forgot-password behavior.
- Reset-password behavior.
- Authentication state restoration.
- Protected routes.
- Logout behavior.
- Environment configuration.
- API contract consistency.
- Security-sensitive logging.
- Dependency findings.

Previously identified findings were checked again against the relevant source code.

The regression review was static and source-based. It should not be described as a complete end-to-end browser or production regression test.

## 13. Test Environment

The following environment information was recorded during the assessment.

| Component | Version / Details |
|---|---|
| Operating System | Windows 10.0.26300.10248 |
| Visual Studio Code | 1.150.0 |
| VS Code Architecture | x64 |
| VS Code Commit | `c1c08d4bc39acf595a956a93846b9cd257d466af` |
| Node.js | v26.15.0 |
| npm | 11.21.3 |
| Git | 2.49.0.windows.1 |
| Code0 Extension | Record the installed version from VS Code Extensions |

### Code0 Version Verification

To record the exact Code0 version:

1. Open Visual Studio Code.
2. Open Extensions.
3. Search for Code0.
4. Select the installed Code0 extension.
5. Locate the extension version.
6. Update the environment documentation with the exact version.

Do not enter an estimated version.

## 14. Project Folder Structure

The assessment documentation is organized to keep test cases, execution records, findings, evidence and reports separate.

```text
Authentication-System/
│
├── README.md
│
└── Code0_Authentication_System_Assessment/
    │
    ├── Test_Cases/
    │   ├── TC001.md
    │   ├── TC002.md
    │   ├── TC003.md
    │   ├── ...
    │   └── TC025.md
    │
    ├── Test_Execution_Results/
    │   ├── TC001_Execution.md
    │   ├── TC002_Execution.md
    │   ├── ...
    │   └── TC025_Execution.md
    │
    ├── Bug_Reports/
    │   └── BUG_Report_Template.md
    │
    ├── Evidence_Screenshots/
    │   └── README_Evidence_To_Add.md
    │
    └── Documentation/
        ├── Environment_Setup_Report.md
        ├── Master_Test_Execution_Tracker.xlsx
        ├── Test_Coverage_Matrix.xlsx
        ├── Code0_Bug_Summary.md
        ├── Final_Assessment_Report.md
        └── AI_Tool_Usage_Reflection.md
```

The actual repository contents should be checked before treating this example structure as a complete file inventory.

## 15. Test Case Documentation Format

Each individual test case should contain the following information:

| Field | Description |
|---|---|
| Test Case ID | Unique identifier |
| Test Scenario | What is being tested |
| Preconditions | Required setup |
| Test Steps | Actions performed |
| Expected Result | Expected Code0 behavior |
| Actual Result | Observed Code0 behavior |
| Status | PASS, FAIL or BLOCKED |
| Evidence | Screenshot, recording or supporting output |
| Remarks | Additional observations |

The test cases are designed to provide traceability between assessment requirements, executed tests and recorded results.

## 16. Code0 Assessment and AI-Assisted Testing

The Code0 extension was used as an AI-assisted code investigation tool.

The practical assessment examined its ability to support:

**Repository Understanding**
- Identify project architecture.
- Explain major folders.
- Identify frontend and backend entry points.
- Describe application responsibilities.

**Source-Code Investigation**
- Explain functions.
- Trace execution paths.
- Identify dependencies.
- Connect related modules.

**Workflow Analysis**
- Trace login and registration.
- Follow OTP verification.
- Investigate password-reset operations.
- Explain session restoration.
- Examine protected routes and logout.

**Quality and Security Investigation**
- Identify inconsistent error handling.
- Examine input validation.
- Analyze authentication behavior.
- Investigate security-sensitive operations.
- Review dependency audit output.

**Consistency and Follow-Up**
- Ask additional questions.
- Revisit previous findings.
- Verify explanations against source code.
- Compare related workflows.

### Independent Verification

Code0-generated explanations were treated as investigation results, not unquestionable facts.

Important conclusions were checked against the source code and relevant configuration.

This is essential because AI tools can produce incomplete explanations, misunderstand context or infer behavior that is not actually implemented.

## 17. Code0 Defects Versus Application Findings

A key distinction in this assessment is the difference between a defect in the AI tool and a defect in the application being investigated.

| Category | Meaning |
|---|---|
| Code0 Product Defect | A reproducible failure or incorrect behavior in the Code0 extension |
| Application Finding | A potential issue in the Authentication-System source code |
| Usability Improvement | A change that could make Code0 easier to use |
| Feature Request | A capability that would improve Code0 but is not currently available |

The application findings documented in this repository must not automatically be reported as Code0 product defects.

A Code0 bug should only be reported when the extension itself demonstrates a reproducible problem, supported by clear evidence.

No confirmed, reproducible Code0 product defect is established by the currently recorded findings. This statement should be updated if additional verified Code0 defects are discovered.

## 18. Evidence and Reproducibility

Evidence is important for making QA findings understandable and independently reproducible.

Where available, evidence should include:

- Code0 installation and extension details.
- Repository opening and exploration.
- Representative Code0 prompts.
- Code0 responses.
- Source-code verification.
- Test execution results.
- Error messages.
- Repeated test observations.
- Regression-review records.

Each screenshot should have a meaningful filename and be referenced from the corresponding test execution or bug report.

Do not treat a written description as a substitute for an actual screenshot or recording.

## 19. Limitations of the Assessment

The assessment was primarily based on Code0-assisted source-code investigation, static analysis, repository exploration and dependency audit output.

The following limitations must be considered:

1. Source-code findings do not automatically prove runtime failures.
2. No production environment was used to establish deployment behavior.
3. Deployment-specific TLS, proxy and cookie settings require separate verification.
4. Dependency advisory matches require individual applicability analysis.
5. A missing feature is not necessarily a defect without a corresponding requirement.
6. No role-based authorization requirement was assumed.
7. Screenshots and recordings should only be claimed when actual evidence has been captured.
8. A completed static review does not replace browser-based, API-level or integration testing.

## 20. How to Access This Assessment

### Clone the Repository

```bash
git clone https://github.com/2300030965/Authentication-System.git
```

### Navigate to the Repository

```bash
cd Authentication-System
```

### Open in Visual Studio Code

```bash
code .
```

### Navigate to the Assessment Documentation

Open the `Code0_Authentication_System_Assessment` folder and explore:

- `Test_Cases` for individual scenarios.
- `Test_Execution_Results` for recorded outcomes.
- `Bug_Reports` for defect-reporting documentation.
- `Evidence_Screenshots` for supporting evidence.
- `Documentation` for reports, trackers and coverage information.

## 21. Recommendations

Based on the assessment, the following improvements are recommended.

### For the Authentication-System Application

- Standardize asynchronous error handling.
- Avoid logging sensitive reset tokens.
- Align API documentation and implementation.
- Improve OTP attempt controls and validation.
- Introduce clear authentication-loading states.
- Review cookie security settings for the deployment environment.
- Align environment configuration documentation.
- Review dependency advisories individually.
- Verify password-reset navigation and email expiration messages.
- Conduct additional browser and API-level testing.

### For AI-Assisted QA Workflows

- Verify AI-generated findings against source code.
- Use precise prompts and relevant file references.
- Ask follow-up questions for complex workflows.
- Record the actual output for reproducibility.
- Distinguish confirmed defects from possible risks.
- Maintain test execution records.
- Recheck important findings during regression reviews.

## 22. Final Assessment Conclusion

This practical assessment provided an opportunity to evaluate Code0 through a real-world software repository.

The investigation covered repository understanding, source-code analysis, cross-module workflows, dependency impact, authentication, error handling, security considerations and regression-oriented review.

A total of 25 test cases were performed and recorded. The work also produced a structured set of application findings and recommendations.

One of the most important outcomes was the use of independent source-code verification to evaluate AI-generated explanations. This helps prevent assumptions from being reported as confirmed defects.

The assessment demonstrates a structured QA approach involving:

- Requirement-oriented test coverage.
- Exploratory investigation.
- Functional analysis of AI-assisted workflows.
- Static source-code verification.
- Defect classification.
- Dependency impact analysis.
- Security-focused investigation.
- Regression-oriented review.
- Technical documentation and evidence management.

**Overall, this repository serves as the documentation and deliverable location for the Code0 practical QA assessment, with Authentication-System acting as the application under investigation.**

## 23. Author

**Pasupuleti Vamshi Karthik**

- GitHub: https://github.com/2300030965
- Repository: https://github.com/2300030965/Authentication-System
- Assessment: Software Test Engineer Intern – Practical QA Assessment
- Organization: Frigga Cloud Labs

## 24. Acknowledgement

Thanks to Frigga Cloud Labs for providing the opportunity to evaluate Code0 through a practical software testing assignment.

The assessment provided hands-on experience in AI-assisted code investigation, software quality analysis, defect identification, dependency review, and technical documentation.

---

**Repository:** https://github.com/2300030965/Authentication-System

**Project:** Code0 – Practical QA Assessment

**Application Under Test:** Authentication-System

**Test Cases:** 25
