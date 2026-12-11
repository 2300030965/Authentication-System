# Dependency Audit Report (TC022)

## Method
`npm audit --package-lock-only --json`, executed separately in `backend/` and `frontend/`. No `node_modules` directories were present, so the results are **lockfile-based**. A vulnerable-version match is **not** proof that the application is exploitable.

## Recorded results (tester)
| Project | Vulnerable entries | Critical | High | Moderate | Low |
|---|---|---|---|---|---|
| Backend | 15 | 3 | 10 | 2 | 0 |
| Frontend | 20 | 2 | 14 | 3 | 1 |

## Re-run during documentation pass (2026-12-11)
Re-running the same command on the cloned lockfiles returned the **same totals**: backend 15 (critical 3, high 10, moderate 2, low 0); frontend 20 (critical 2, high 14, moderate 3, low 1). The advisory database changes over time, so numbers may differ when you re-run later. The per-package tables below come from this re-run and supplement, not replace, your original JSON output files (not supplied).

### Backend
| Package | Severity | Direct | Advisories (GHSA IDs) | Fix available |
|---|---|---|---|---|
| mongodb | critical | no | GHSA-qmhq-mh7j-xr7c, GHSA-77w5-j825-v4qm | True |
| mongoose | critical | yes | GHSA-wpg9-53fq-2r8h, GHSA-664h-wqgq-64gw | True |
| proxy-addr | critical | no | GHSA-jqcg-44mw-7w3h | True |
| body-parser | high | no | GHSA-wqch-xfxh-vrr4, GHSA-v422-hmwv-36x6 | True |
| brace-expansion | high | no | GHSA-f886-m6hf-6m8v, GHSA-3jxr-9vmj-r5cp | True |
| compression | high | yes | GHSA-vc2v-76pw-4v95 | True |
| express-rate-limit | high | yes | GHSA-46wh-pxpv-q5gq | True |
| ip-address | high | no | GHSA-v2v4-37r5-5v8g, GHSA-mwp4-54f8-5fhr | True |
| jws | high | no | GHSA-869p-cjfg-cm3x | True |
| minimatch | high | no | GHSA-3ppc-4f35-3m26, GHSA-7r86-cg39-jmmj | True |
| nodemailer | high | yes | GHSA-mm7p-fcc7-pg87, GHSA-c7w3-x93f-qmm8 | nodemailer@10.6.6 |
| path-to-regexp | high | no | GHSA-j3q9-mxjg-w52f, GHSA-27v5-c462-wpq7 | True |
| picomatch | high | no | GHSA-3v7f-55p6-f55p, GHSA-c2c7-rcm5-vvqj | True |
| morgan | moderate | yes | GHSA-4vj7-5mj6-jm8m, GHSA-jxfw-x594-9x9m | True |
| qs | moderate | no | GHSA-w7fw-mjwx-w883, GHSA-6rw7-vpxm-498p | True |

### Frontend
| Package | Severity | Direct | Advisories (GHSA IDs) | Fix available |
|---|---|---|---|---|
| cross-spawn | critical | no | GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh | True |
| tar | critical | no | GHSA-34x7-hfp2-rc4v, GHSA-8qq5-rm4j-mr97 | True |
| axios | high | yes | GHSA-4hjh-wcwx-xvwj, GHSA-3p68-rc4w-qgx5 | True |
| brace-expansion | high | no | GHSA-f886-m6hf-6m8v, GHSA-3jxr-9vmj-r5cp | True |
| browserslist | high | no | GHSA-c83g-rgw3-j3cx, GHSA-73wf-gq98-2v4g | True |
| flatted | high | no | GHSA-25h7-pfq9-p65f, GHSA-rf6f-7fwh-wjgh | True |
| form-data | high | no | GHSA-hmw2-7cc7-3qxx | True |
| js-yaml | high | no | GHSA-mh29-5h37-fv8m, GHSA-h67p-54hq-rp68 | True |
| minimatch | high | no | GHSA-3ppc-4f35-3m26, GHSA-7r86-cg39-jmmj | True |
| nanoid | high | no | GHSA-28wg-ghj8-5hjv, GHSA-2v37-7h3g-55p8 | True |
| picomatch | high | no | GHSA-3v7f-55p6-f55p, GHSA-c2c7-rcm5-vvqj | True |
| postcss | high | no | GHSA-qx2v-qp2m-jg93, GHSA-6g55-p6wh-862q | True |
| react-router | high | yes | GHSA-2w69-qvjg-hvjx, GHSA-9jcx-v3wj-wh4m | True |
| rollup | high | no | GHSA-mw96-cpmx-2vgc | True |
| source-map-js | high | no | GHSA-68fv-2mgg-jv7q | True |
| vite | high | yes | GHSA-g4jq-h2w9-997c, GHSA-jqfw-vq24-v9c3 | True |
| @humanfs/node | moderate | no | GHSA-p498-v437-472g | True |
| ajv | moderate | no | GHSA-2g4f-4pwh-qvx6 | True |
| follow-redirects | moderate | no | GHSA-r4q5-vmmm-2653 | True |
| @babel/core | low | no | GHSA-4x5r-pxfx-6jf8 | True |


## MongoDB driver advisory (GHSA-qmhq-mh7j-xr7c)
- Lockfile versions: mongodb 6.18.0 (via mongoose 8.17.0).
- Recorded affected range: >=3.3.3 and <7.8.0; concerns crafted DNS SRV targets.
- Standard `mongodb://` connection strings are not affected by that specific SRV issue.
- `backend/README.md:102` shows a `mongodb+srv://` example; the real production URI and DNS control conditions are unknown.
- **Conclusion:** version match only; exploitability not established.

## jws advisory
`jws` is a transitive dependency of `jsonwebtoken`. Applications using jsonwebtoken's `jws.verify()` interface are not affected by the specific advisory described in the earlier investigation; this advisory must not be reported as an exploitable weakness of this application without further analysis.

## Node.js compatibility
| Item | Requirement | Source |
|---|---|---|
| README | Node 18+ | README.md:97 |
| Vite 7.1.0 | ^20.19.0 or >=22.12.0 | recorded in TC022 |
| React Router 7.8.0 | >=20 | recorded in TC022 |
| Local Node | v26.15.0 - satisfies the frontend requirements above | TC004 |
| backend/package.json `engines.node` | not declared | metadata gap, not proof of incompatibility |

## Recommendations
Update direct dependencies (mongoose, express-rate-limit, nodemailer, compression, morgan; axios, react-router, vite) after reviewing changelogs; re-run `npm audit` and tests; declare `engines.node`; correct the README Node version (AF-28).
