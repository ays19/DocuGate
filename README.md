# DocuGate — Enterprise Document Clearing, Maker-Checker & Hybrid Automation Control Plane

**DocuGate** is a security-hardened, vendor-neutral enterprise platform combining a **Django + React Control Plane** (PostgreSQL Row-Level Security, TOTP MFA, HttpOnly Cookie Auth, Four-Eyes Maker-Checker, Atomic Saga Recovery, Pluggable DMS Adapter) with a **UiPath Enterprise Solution** (REFramework, Coded C# Workflows, LINQ & Lambda, AI Computer Vision, Headless WebDriver Protocol, Test Explorer & Mocking, UiPath Apps, Autopilot), **n8n Event Orchestration**, and **Selenium Pytest POM + Allure Reporting**.

> **100% Synthetic Sandbox:** DocuGate ships with a toggleable `/sandbox/*` suite (`ENABLE_SANDBOX=true` for local/demo) simulating an Intake Queue, a CoreLedger SOAP/XML Gateway, a Non-DOM HTML5 Canvas Legacy Terminal (for AI Computer Vision), a UI-only Regulatory Clearing Portal (with 3-strike lockout), and a generic VaultDMS REST Adapter. It never connects to any live corporate or banking system.

## Monorepo Layout

```text
docugate/
├── backend/                # Django 5 + DRF + PostgreSQL RLS + 19 OWASP Security Controls
├── frontend/               # Minimalist React 18 + TypeScript + Vite (sourcemap: false)
├── uipath/                 # DocuGate.Automation.Solution (Coded C#, LINQ, CV, WebDriver, Tests, App)
├── n8n/                    # 5 official-standard n8n workflows + 1 stateless sub-workflow
├── selenium/               # Python + Pytest + Page Object Model + Allure Report suite
├── synthetic_data/         # Synthetic PDF (including scanned raster FX sheet) & Excel generator
├── infra/                  # Hardened docker-compose.yaml & Nginx security config
├── .github/workflows/      # CI/CD: Backend Security Tests, pip-audit, npm audit, No-SourceMap, Selenium Allure
└── docs/                   # Formal PDD, SDD/Security Architecture (ADRs), ROI Business Case
```

## Quick Start (Local Development)

1. **Backend (Django + DRF):**
   ```powershell
   cd backend
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   copy ..\.env.example .env
   python manage.py migrate
   python manage.py seed_demo_data
   python manage.py runserver 8000
   ```
2. **Frontend (Minimalist React + TypeScript):**
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```
3. **Synthetic Test Data Generator:**
   ```powershell
   python synthetic_data/generate_fixtures.py
   ```
4. **Backend & Security Tests:**
   ```powershell
   cd backend
   pytest -v
   ```
5. **Selenium E2E + Allure Report:**
   ```powershell
   cd selenium
   pytest --alluredir=allure-results
   allure serve allure-results
   ```

## Security Highlights (19 Controls Implemented)
- Strict CORS allowlist (`CORS_ALLOW_ALL_ORIGINS=False`)
- HMAC-SHA256 webhook signing + 300s timestamp replay guard
- Production source maps disabled (`sourcemap: false`) + CI assertion
- Payload & log redaction (secrets, IBANs, XML credentials scrubbed)
- `pip-audit` + `npm audit` CI gates
- Separate `JWT_SIGNING_KEY` + short-lived access + rotating blacklisted refresh tokens
- Scoped SHA-256 hashed service API keys (`dg_svc_...`)
- **Zero tokens in `localStorage`** — `HttpOnly`, `Secure`, `SameSite=Lax` cookies + CSRF
- Zero default credentials (env-driven or randomly generated dev seed)
- Strict BOLA/IDOR tenant scoping + PostgreSQL Row-Level Security (RLS)
- Rate limiting + 3-strike account lockout (`423 Locked`)
- Argon2 password hashing + 12-char complexity enforcement
- RFC 6238 TOTP Multi-Factor Authentication + hashed backup recovery codes
- Server-side RBAC + unconditional Four-Eyes (`Maker != Checker`)
- Parameterized ORM queries (SQLi safe)
- Strict CSP, `nosniff`, `DENY`, backend HTML sanitization (XSS safe)
- Magic-byte file signature inspection + UUID storage + SHA-256 deduplication
- SSRF URL/DNS/IP-range validation blocking loopback/private/cloud metadata endpoints
