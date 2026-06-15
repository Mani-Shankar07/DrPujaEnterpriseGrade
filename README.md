# Dr Puja Prasad — Enterprise Grade EMR Platform

Production-grade unified women's healthcare platform for Dr Puja Prasad, Gynaecologist & Obstetrician, Delhi, India.

## Stack

| Layer | Technology |
|---|---|
| Frontend & API | Next.js 15 App Router + TypeScript Strict |
| UI | Tailwind CSS + Shadcn/UI |
| Database | Supabase PostgreSQL (6 schemas) |
| Auth | Supabase Auth + TOTP MFA |
| PII Encryption | AWS KMS + AES-256-GCM (envelope encryption) |
| Concurrency | Upstash Redis (slot locks + queue locks) |
| Payments | Razorpay |
| Messaging | Meta WhatsApp Cloud API |
| Calendar / Meet | Google Calendar API + Google Meet |
| AI Assistant | Claude API (claude-sonnet-4-6) |
| Hosting | Vercel + Supabase Cloud (ap-south-1 Mumbai) |

## Clinical Modules (Phase 1)

- Patient Booking Engine (7-rule conflict detection)
- WhatsApp FSM (booking, OTP, reminders, emergency triage)
- Doctor EMR (encounters, prescriptions, drug safety alerts)
- Ultrasound Reporting (6 scan types, follicular tracking)
- Colposcopy Reporting (Reid Colposcopic Index, SVG quadrant map)
- ANC Dashboard (trimester tracking, risk stratification)
- Fertility Tracking (AMH, AFC, semen analysis)
- PNDT Form F (digital fill, DB-level validation, emergency bypass)
- Nurse Portal (touchscreen triage, vitals, vaccinations)
- Reception Portal (OPD queue, Redis concurrency locks)
- Patient Portal (OTP login, appointments, documents, consents)
- Teleconsultation (Google Meet, Razorpay pre-payment)
- Billing & Invoicing (auto-draft from encounter event)
- Cryptographic Audit Log (SHA-256 hash chain, INSERT-only)
- DPDP Act 2023 Compliance (KMS crypto-shredding for erasure)

## Security Baseline

- AES-256-GCM envelope encryption for all PII fields (AWS KMS)
- Row-Level Security on all Supabase tables
- TOTP MFA mandatory for Doctor and SuperAdmin roles
- CSP / HSTS / X-Frame-Options / CORS headers (next.config.ts)
- Webhook HMAC verification (Razorpay + WhatsApp)
- Idempotency keys for all webhooks
- Rate limiting via Upstash Redis on all 16 endpoints
- OWASP Top 10 test checklist (pre-launch gate)

## Data Residency

All patient data stays in **AWS ap-south-1 (Mumbai)** — DPDP Act 2023 compliant.

## Getting Started

```bash
# 1. Clone
git clone git@github.com:Mani-Shankar07/DrPujaEnterpriseGradeEMR.git
cd DrPujaEnterpriseGradeEMR

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env.local
# Fill in all values in .env.local

# 4. Start local Supabase (Docker required)
npx supabase start

# 5. Apply migrations
npx supabase db reset

# 6. Start dev server
npm run dev

# 7. Verify
curl http://localhost:3000/api/health
```

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Production — CI/CD deploys to Vercel prod. Never push directly. |
| `staging` | Pre-release — CI/CD deploys to staging Vercel + staging Supabase. |
| `feat/*` | Feature branches — branch from staging, PR back to staging. |
| `fix/*` | Bug fixes — branch from main for hotfixes, merge to main + staging. |

## Commit Convention

Follows [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(booking): add 7-rule conflict detection with optimistic lock
fix(auth): resolve JWT refresh race condition across browser tabs
feat(emr): add gestational drug safety BLOCK/WARN engine
chore(ci): add supabase db push to staging workflow
```

## Clinic Locations

| Code | Location |
|---|---|
| LOC-01 | Dr Puja's Clinic, Madhu Vihar, Patparganj *(PRIMARY — USG / Colposcopy / Procedures)* |
| LOC-02 | Max Super Speciality Hospital, Patparganj |
| LOC-03 | Pushpanjali Hospital, Karkardooma |
| LOC-04 | FemmeNest, Karkardooma |

---

**CONFIDENTIAL — Dr Puja Prasad Clinic**
