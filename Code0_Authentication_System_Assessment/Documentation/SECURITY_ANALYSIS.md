# Security Analysis (static only)

**Scope.** Source review of https://github.com/SrjAdhikari/Authentication-System at commit `c4dd29e`, based on TC019-TC022 and TC025. **No runtime testing, HTTP testing or exploitation was performed.** Deployment TLS and reverse-proxy behaviour are unknown.

## Controls observed
| Area | Observation | Source |
|---|---|---|
| Password storage | bcryptjs, salt rounds 10; password `select: false` | user.model.js:31-36, :64-73 |
| Auth token | JWT signed with JWT_ACCESS_SECRET, payload `{userId}`, expiry JWT_EXPIRES_IN | user.model.js:95-98 |
| Cookie | `httpOnly` set; `secure`/`sameSite` not set | sendToken.js:17-20 |
| Security headers | `helmet()` defaults | app.js:29 |
| CORS | single origin `APP_ORIGIN`, credentials true | app.js:37-43 |
| Rate limiting | global 120 requests/minute per IP; `trust proxy` = 1 | rateLimit.middleware.js:16-17; app.js:22 |
| Reset token | random 20 bytes, SHA-256 stored, 15-minute expiry | user.model.js:104-119 |
| Body size | 1 MB JSON / urlencoded limit | app.js:50-56 |
| Sensitive field exclusion | `/users/me` excludes password and token/OTP fields | auth.middleware.js:54-56 |

## Weaknesses and concerns (see register)
| ID | Concern | Severity |
|---|---|---|
| AF-06 | Reset token and request URL logging exposure | Medium |
| AF-07 | Cookie Secure/SameSite attributes not explicitly configured | Medium |
| AF-08 | JWT returned in JSON body in addition to the cookie | Low |
| AF-15 | User name inserted into e-mail HTML without escaping | Low |
| AF-16 | No RBAC implementation found in inspected scope | Informational |
| AF-18 | No server-side token revocation after logout | Low |
| AF-22 | Development request logger prints headers and bodies; error messages echoed | Medium |
| AF-24 | Account enumeration via differing responses | Low |
| AF-25 | Possible query-operator (NoSQL injection) gap from untyped input | Medium |
| AF-27 | OTP generated with Math.random | Low |

## Items needing qualification
- Authorization (AF-16): no RBAC found; no requirement establishing it - scope finding only.
- Dependency vulnerabilities: lockfile-based; exploitability not proven (see DEPENDENCY_AUDIT_REPORT.md).
- NoSQL operator gap (AF-25) and unescaped e-mail HTML (AF-15): possible gaps, not exploited.
- Cookie behaviour in production depends on deployment (HTTPS, proxy) - unknown.

## Recommended next steps
1. Remove token logging and redact request logs (AF-06, AF-22).
2. Set cookie `secure`/`sameSite` explicitly (AF-07); decide whether the JSON token is needed (AF-08).
3. Add type/schema validation on all inputs (AF-05, AF-25); escape e-mail output (AF-15).
4. Use `crypto.randomInt` and attempt limits for OTP (AF-14, AF-27).
5. Update vulnerable dependencies and re-audit.
