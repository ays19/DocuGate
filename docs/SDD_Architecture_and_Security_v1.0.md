# Solution Design Document (SDD) & Security Architecture — DocuGate v1.0

## 1. Architecture Decision Records (ADRs)

### ADR-01: Vendor-Neutral Pluggable DMS Adapter (`VaultDMS`)
DocuGate does not clone any proprietary DMS. Instead, `backend/apps/dms_adapter/` defines an abstract `DmsAdapterBase` interface (`authenticate`, `get_permitted_doc_types`, `upload_document`, `upload_version`, `search_documents`, `download_document_base64`, `sync_master_record`) with a default implementation targeting our synthetic `VaultDMS` sandbox. Swapping to any external enterprise DMS requires writing only one adapter class and updating `.env`.

### ADR-02: Hybrid Automation Technology Matrix (No Tool Overlap)
| Scenario | Chosen Technology | Rationale |
|---|---|---|
| Core system with SOAP/REST API (`CoreLedger`, `VaultDMS`) | **Direct Typed API (C# `HttpClient` + `System.Xml.Linq`)** | Fastest, deterministic, immune to UI layout drift |
| High-volume background portal scraping (`/sandbox/intake`) | **UiPath WebDriver Protocol (`WebDriverMode: Headless`)** | Zero browser extension required; works on GPO-locked unattended VMs |
| Legacy non-DOM / Canvas / Scanned PDF (`/sandbox/legacy-terminal`, raster FX PDF) | **UiPath AI Computer Vision (CV)** | Operates visually on pixels & anchors where DOM selectors do not exist |
| UI-only third-party regulatory portal (`/sandbox/regclear`) | **UiPath Modern UI + Object Repository** | Resilient selector descriptors with 0-retry credential lockout protection |
| Event dispatch, batched notifications, SLA monitors, rule sync | **n8n Workflows (Official Standards)** | Visual workflow orchestration with native retries, Data Tables, and Error Triggers |
| Independent Web Application QA & Security Regression | **Selenium Python + Pytest POM + Allure Report** | Software QA layer in CI/CD; never executes business RPA transactions |

### ADR-03: Zero Webhook Ping-Pong & Durable Event Batching
- Django executes synchronous domain validation and emits **one-way HMAC-SHA256 signed webhooks** to n8n only after state transitions commit.
- Volatile in-memory batching (e.g., flushing notifications every 5 in-house settlements) is moved into **n8n Data Tables** + Django `NotificationBatchRecord` idempotency keys so a robot crash never loses notifications.

### ADR-04: Atomic Saga Checkpointing
Every multi-system settlement executes 4 ordered steps (`1: CORE_LEDGER_LIQUIDATE`, `2: FINANCING_AND_LEGACY_CV`, `3: REGCLEAR_FILING`, `4: VAULT_DMS_ARCHIVE`). Each step registers a unique `idempotency_key = "{correlation_id}:{step_name}"`. Resuming a `PARTIAL_FAILURE` case automatically skips every step marked `DONE`.

---

## 2. 19-Point OWASP & Enterprise Security Specification

1. **Strict CORS Policy:** `CORS_ALLOW_ALL_ORIGINS = False`; explicit `CORS_ALLOWED_ORIGINS` env allowlist; credentials restricted to allowed origins.
2. **HMAC-SHA256 Signed Webhooks + Replay Defense:** Every inbound/outbound webhook carries `X-DocuGate-Timestamp` (rejected if older than 300s) and `X-DocuGate-Signature: sha256=<hex>` validated via constant-time `hmac.compare_digest`.
3. **Zero Production Source Maps:** `vite.config.ts` sets `build.sourcemap = false`; CI fails if any `*.map` file is emitted in `frontend/dist/`.
4. **Sensitive Data Scrubbing:** `governance.security.redact_sensitive_payload()` recursively masks `password`, `token`, `secret`, `authorization`, `cookie`, `account_number`, `iban`, and XML `<PASSWORD>`/`<USERID>` tags before persisting logs or sending telemetry to Sentry.
5. **Dependency Vulnerability Gates:** Pinned versions audited in CI via `pip-audit` (Python) and `npm audit --audit-level=high` (Node).
6. **Dedicated JWT Signing Key & Rotation:** `JWT_SIGNING_KEY` is distinct from Django `SECRET_KEY`; 15-minute Access JWT, 24-hour rotating Refresh JWT with server-side blacklisting (`ROTATE_REFRESH_TOKENS=True`, `BLACKLIST_AFTER_ROTATION=True`).
7. **Scoped Hashed API Secrets:** Machine identities (`ServiceApiKey`) store `prefix` + `key_hash = SHA256(salt + raw_key)`. Plaintext key is displayed once at creation and never persisted. Every service endpoint checks required scopes (`cases:ingest`, `saga:checkpoint`, `automation:events`).
8. **Zero Tokens in `localStorage`:** Access & Refresh JWTs are delivered exclusively via **`HttpOnly`, `Secure` (prod), `SameSite=Lax` cookies** paired with Django CSRF double-submit cookies (`X-CSRFToken`). Frontend JS cannot read tokens.
9. **Zero Default Credentials:** No hardcoded `admin/admin` passwords anywhere in code, migrations, or `docker-compose.yaml`. Dev seed management command generates strong random 16+ char passwords unless explicitly provided via environment variables and refuses to run when `DEBUG=False`.
10. **BOLA / IDOR Elimination:** Every organization-owned queryset inherits `OrganizationScopedMixin`, deriving `organization` exclusively from `request.user.profile.organization`. Cross-tenant IDs return `404 Not Found`.
11. **Multi-Tier Rate Limiting & Lockout:** Dedicated DRF throttles (`login: 5/min`, `mfa: 5/min`, `upload: 20/min`, `webhook: 60/min`, `user: 120/min`) plus persistent 3-strike 15-minute account lockout (`HTTP 423 Locked`).
12. **Argon2 Password Hardening:** `Argon2PasswordHasher` is the primary password hasher. Custom validator requires `>= 12` characters with uppercase, lowercase, numeric, and symbol characters.
13. **Multi-Factor Authentication (RFC 6238 TOTP):** Built-in `pyotp` enrollment, QR provisioning URI, 6-digit verification step on login, and 8 single-use hashed backup recovery codes.
14. **Server-Side RBAC & Four-Eyes Enforcement:** Permission classes verify role (`ORG_ADMIN`, `MAKER`, `CHECKER`, `AUDITOR`) and unconditionally block `case.maker_id == request.user.id` (`403 FOUR_EYES_VIOLATION`).
15. **PostgreSQL Row-Level Security (RLS):** Migration `governance/migrations/0002_postgres_rls.py` enables `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` and creates `tenant_isolation` policies referencing `current_setting('app.current_org_id', true)`, populated per request by `TenantRLSMiddleware` when running on PostgreSQL.
16. **SQL Injection Defense:** Strictly parameterized Django ORM queries and typed UUID path converters; zero raw interpolated SQL.
17. **XSS & Browser Security Headers:** Custom `SecurityHeadersMiddleware` injects strict `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`. Backend strips dangerous HTML/script payloads on free-text notes.
18. **Multi-Layer File Upload Validation:** Checks allowlisted extensions (`.pdf`, `.png`, `.jpg`, `.xlsx`), **inspects real binary magic bytes** (`%PDF-`, `\x89PNG`, `\xff\xd8\xff`, `PK\x03\x04`), enforces `<= 10 MB`, writes under randomized UUID storage keys (zero path traversal), checks SHA-256 duplicates, and serves downloads only via authenticated endpoints with `Content-Disposition: attachment` and `nosniff`.
19. **SSRF Outbound Guard:** `governance/ssrf.py` validates every configured webhook or DMS connector URL — restricting schemes, resolving hostnames via DNS, and blocking loopback, RFC 1918 private networks, link-local, and cloud metadata (`169.254.169.254`) ranges unless explicitly allowlisted for local development.
