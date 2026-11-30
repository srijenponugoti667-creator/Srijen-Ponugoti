# Security Summary

**Reviewed Files**: 6 (`server.ts`, `package.json`, `package-lock.json`, `bun.lock`, `src/components/AdminManagementDashboard.tsx`, `src/components/admin/SubscriptionManagement.tsx`)
**Issues Resolved**: 6

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Browser Security Headers | `server.ts` | 52 | Security header middleware had Content Security Policy disabled (`contentSecurityPolicy: false`), leaving pages without script/frame origin restrictions. | High | Fixed | Enabled explicit CSP directives allowing self-hosted scripts, Razorpay checkout, Firebase, Google Fonts, and controlled `frame-ancestors` for preview embedding. |
| Cross-Origin Access Control | `server.ts` | 100 | CORS accepted requests from any website origin (`origin: true`) while allowing credentials. | Medium | Fixed | Replaced wildcard reflection with an explicit allowlist (`localhost:3000`, `justicebridge.in`, and HTTPS preview/hosting domains). |
| Prototype Pollution & Object Mutation | `server.ts` | 637 | User storage previously relied on a plain object proxy and in-place property mutations across request handlers, including unvalidated `req.body` spreads in subscription routes. | Medium | Fixed | Removed the object proxy in favor of an isolated `Map` with strict identifier validation (`isSafeIdentifier`), whitelisted subscription fields, and immutable object updates across all routes. |
| Missing Server-Side Staff & Case Auth | `server.ts` | 1388 | Admin overview, team management, verification actions, subscription CRUD, FCM token writes, and case status updates trusted request body/query fields or lacked session verification. | High | Fixed | Enforced server-side cryptographic session checks (`getAuthenticatedUser`) and role validation on all admin, subscription, FCM, and case status endpoints, and updated frontend admin components to send Bearer tokens. |
| Webhook Signature & ID Handling | `server.ts` | 371 | Webhook handlers used non-constant-time string equality for HMAC checks and unvalidated event IDs in Firestore document paths. | Medium | Fixed | Switched HMAC verification to `crypto.timingSafeEqual` and validated/normalized event and user IDs before Firestore access. |
| Dependency Vulnerabilities | `package.json` | 26 | 23 known vulnerabilities existed across direct and transitive dependencies (`vite`, `body-parser`, `follow-redirects`, `re2js`, `dompurify`, `fast-uri`, `fast-xml-parser`, `glob`, `ip-address`, `minimatch`, `qs`, `serialize-javascript`). | High | Fixed | Upgraded `express` (`^4.22.3`) and `vite` (`^6.4.6`), applied patched version overrides in `package.json`, and regenerated both `package-lock.json` and `bun.lock` cleanly. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| API Keys & Secrets | `server.ts` | Razorpay, Gemini, and Firebase Admin credentials are read strictly from server environment variables (`process.env`) and never exposed in client bundles. |
| Session Identity & Revocation | `server.ts` | Cryptographic 256-bit `jb_sess_` session tokens are verified on the server with 24-hour expiry and immediate revocation on logout or account deletion (`DELETE /api/account`). |
| Client & Case Isolation | `server.ts` | Clients can read only their own matters; confidential case files require both advocate assignment and Bar Council verification approval. |
| Payment Integrity | `server.ts` | Orders are pre-recorded server-side, amounts are checked against server-configured plan fees, replay transactions are blocked, and webhooks require valid HMAC-SHA256 signatures. |
| Dependency Hygiene | `package.json` | Both `npm audit` and `bun audit` report 0 known vulnerabilities across all resolved packages. |

---

## PoC Verification

### 1. Disabled Content Security Policy Header
#### Summary
| Field | Value |
|---|---|
| Issue Type | Missing Browser Content Security Policy |
| Impact | High |
| Affected File | `server.ts:52` |
| Test Scenario | `GET /api/health` inspecting HTTP response headers for `Content-Security-Policy` |

#### How It Was Fixed
Configured `helmet()` with an explicit `contentSecurityPolicy` directive set (`defaultSrc`, `scriptSrc`, `styleSrc`, `fontSrc`, `imgSrc`, `connectSrc`, `frameSrc`, and `frameAncestors`) while keeping `frameguard: false` so preview framing is governed strictly by `frame-ancestors`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Client sends `GET /api/health` to Express server | Request enters global middleware chain |
| 2 | Middleware at `server.ts:52` attaches `Content-Security-Policy` header | Explicit script, connect, and frame-ancestor directives applied |
| 3 | Response returns HTTP `200 OK` with full CSP header | **Handled Safely** |

#### Conclusion
**Fix Verified** - Browsers now receive strict Content Security Policy rules preventing unauthorized inline/third-party script execution or clickjacking from untrusted origins.

---

### 2. Permissive Cross-Origin Resource Sharing (CORS)
#### Summary
| Field | Value |
|---|---|
| Issue Type | Arbitrary Cross-Origin Credential Reflection |
| Impact | Medium |
| Affected File | `server.ts:100` |
| Test Scenario | `OPTIONS /api/health` with `Origin: https://evil-attacker.example` |

#### How It Was Fixed
Replaced `origin: true` with `isAllowedCorsOrigin(origin)` (`server.ts:82`), allowing only exact development/production origins (`http://localhost:3000`, `https://justicebridge.in`) and verified HTTPS hosting domains (`*.justicebridge.in`, `*.run.app`, `*.web.app`, `*.firebaseapp.com`).

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Request arrives with `Origin: https://evil-attacker.example` | Enters `cors()` origin callback at `server.ts:101` |
| 2 | `isAllowedCorsOrigin('https://evil-attacker.example')` parses host and returns `false` | Origin rejected at `server.ts:105` |
| 3 | Response omits `Access-Control-Allow-Origin` header | **Handled Safely** |

#### Conclusion
**Fix Verified** - Untrusted third-party sites can no longer make credentialed cross-origin requests to API endpoints.

---

### 3. Prototype Pollution & Unvalidated Request Spreads
#### Summary
| Field | Value |
|---|---|
| Issue Type | Prototype-Polluting Assignment & Mass Assignment |
| Impact | Medium |
| Affected File | `server.ts:637` |
| Test Scenario | `POST /api/auth/switch-persona` with `{"userId": "__proto__"}` and `POST /api/subscriptions` with `{"__proto__": {"isAdmin": true}, "planId": "client_annual"}` |

#### How It Was Fixed
Eliminated the `Proxy`-wrapped `users` object in favor of an isolated `Map` (`usersMap`) guarded by `isSafeIdentifier()` (`server.ts:637`), replaced in-place mutations across handlers with fresh immutable object spreads, and whitelisted explicit fields in subscription handlers (`server.ts:304`).

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Payload with `__proto__` reaches `/api/auth/switch-persona` or `/api/subscriptions` | Enters handler |
| 2 | `isSafeIdentifier("__proto__")` returns `false` (HTTP `400`), and subscription creation extracts only explicit scalar fields | `__proto__` never touches any object prototype or Map key |
| 3 | Object prototype remains unmodified; invalid ID rejected | **Handled Safely** |

#### Conclusion
**Fix Verified** - Prototype pollution and mass-assignment payloads cannot modify global object prototypes or inject unexpected fields.

---

### 4. Unauthenticated Admin & Case Mutation Endpoints
#### Summary
| Field | Value |
|---|---|
| Issue Type | Missing Server-Side Authorization Check |
| Impact | High |
| Affected File | `server.ts:1448` |
| Test Scenario | `POST /api/admin/team` with `{"email": "rogue@example.com", "adminEmail": "srijenponugoti667@gmail.com"}` and no valid admin session token |

#### How It Was Fixed
Added `getAuthenticatedUser(req)` session checks and role enforcement to `/api/admin/overview`, `/api/admin/team`, `/api/admin/lawyers/:id/verify-action`, `/api/subscriptions*`, `/api/fcm/token`, and `PATCH /api/cases/:id/status`, ignoring client-spoofed role/email body fields.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Unauthenticated `POST /api/admin/team` arrives with spoofed `adminEmail` in JSON body | Enters handler at `server.ts:1448` |
| 2 | `getAuthenticatedUser(req)` resolves guest session (`role: 'client'`) | Role check at `server.ts:1450` rejects request |
| 3 | Server responds with HTTP `403 Forbidden` | **Handled Safely** |

#### Conclusion
**Fix Verified** - Privileged administrative and case-status operations now require a verified server-side session bound to an authorized account.
