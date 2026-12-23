# Clinic Scheduling and Patient Records

Scheduling and charting for small clinics, built with Next.js, TypeScript and Supabase (Postgres).

<a href="https://github.com/fmn00/clinic-patient-records/issues/new?template=request-access.yml"><img src="docs/request-access.svg" height="44" alt="Request access to the code"></a>

This is a demo project. Every patient, doctor and clinic in it is invented. It is designed around the technical safeguards in the HIPAA Security Rule, and it has not been used with real patient data. See [Before real patients](#before-real-patients).

![Day schedule with one column per doctor](docs/schedule.png)

## What it does

| Role | Can do |
|---|---|
| Doctor | Schedule, charts, visit notes, signing, prescriptions |
| Nurse | Schedule, charts, vitals, allergies |
| Front desk | Schedule, patient registration, contact and insurance details. No clinical data |
| Practice admin | Staff access and the audit log. No clinical data |

- Day schedule per doctor. Postgres refuses double bookings, even when two people book at the same moment.
- Visit notes start as private drafts. Once signed they are locked, and corrections are added as addenda.
- Prescribing checks recorded allergies by name. Going ahead needs a written reason, which is kept.
- Admins can see who opened which chart and when, filter the log, and export it.

![Patient chart](docs/chart.png)

## How patient data is protected

**The database makes the decisions.** The app hides what a role should not see, but it is not trusted to. Permissions live in Postgres, so a bug in a page, or someone calling the API directly with a valid login, meets the same rules.

- Clinics are isolated with row level security. Composite foreign keys also stop cross-clinic references from code that bypasses it.
- Clinical tables have no direct access. `open_chart()` writes the audit entry and returns the chart in one transaction, so there is no unlogged way to read it through the API.
- The audit log is append-only. It stores the names of changed fields, never their values.
- Clinics can require 2-step verification. A password-only session then reads zero rows, whatever the app does.
- Removing someone's access takes effect on their next request, not when their token expires.
- Sessions end after 15 minutes without activity, enforced by the server.
- Insurance member IDs are encrypted with AES-256-GCM before they reach the database, bound to the patient they belong to.
- The browser never talks to Supabase. Session cookies are `httpOnly`, scripts need a per-request CSP nonce, and pages are never cached.

![Audit log](docs/audit-log.png)

## Tests

The tests run the real migrations on a real Postgres, then try to break the rules by calling the API directly: reading another clinic's chart, raising your own role, editing a signed note, double booking at the same instant, deleting from the audit log.

A browser test walks through the app in Chrome as each role, including 2-step verification and the idle timeout.

## Before real patients

Software alone does not make a clinic compliant. At minimum:

- Sign a Business Associate Agreement with every vendor that touches the data, including Supabase and the host. Both charge extra for this.
- Turn off the demo accounts, require 2-step verification for every clinic, and keep the encryption key in a secrets manager with a rotation plan.
- Complete a risk assessment, backup and recovery tests, and staff policies. Have the whole setup reviewed by someone qualified.

## Limits

- The allergy check matches names only. It does not know that amoxicillin is a penicillin. A real system needs a drug database.
- Searching the patient list is not logged. Opening a record is.
- A database owner could still disable the audit triggers. Ship the log to separate write-once storage if that matters.
- Staff accounts are created in Supabase. There is no invitation screen yet.
- The automated tests use the local stand-in for sign-in, not Supabase's hosted auth service.

## See the code

The code is private. I give access to people who ask.

1. [Request access](https://github.com/fmn00/clinic-patient-records/issues/new?template=request-access.yml) and say who you are and what you need it for. The form is public, so if you would rather not say it here, write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).
2. I read every request myself. If I approve it, you get an invitation to a private copy that you can read and run.
3. Access is for evaluation. Using it in a product or a business needs a license.

**You can also** buy it, license it, or have me build a version for your company. Write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).

Copyright © 2026 Farrukh Muhammad Nasir. All rights reserved. See [LICENSE](LICENSE).
