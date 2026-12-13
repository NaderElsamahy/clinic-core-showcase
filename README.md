# Dentical (دنتكال)

**An offline-first, bilingual (Arabic / English) dental clinic system for Windows — patients, odontogram, appointments, billing and installments, with encrypted local data.**

## The problem
Small dental clinics often run on paper, spreadsheets, or cloud tools that need constant internet and send patient data off-site. They need something fast, private, and simple enough for a reception desk — that still keeps the money side exactly right.

## Key features
- **Patients & dental chart** — searchable patient list with photos, full profile, interactive 2D odontogram (surfaces, conditions, history), a 3D jaw view and a periodontal exam.
- **Appointments** — daily schedule, status tracking, WhatsApp reminders (click-to-chat; nothing is sent automatically).
- **Billing you can trust** — integer-based ledger, invoices, payments, installments, credit notes, closed cash days, built-in self-checks that the books add up.
- **Reports & exports** — analytics dashboard with animated charts, Excel / CSV / PDF exports, A4 / A5 / thermal receipts.
- **Privacy by design** — data is encrypted at rest on the clinic's own PC; works fully offline; encrypted backups.
- **Arabic (RTL) and English (LTR)**, light branding per clinic (name, logo, colours).
- **Simple / Advanced mode** — new clinics see only what they need; advanced screens (stock, lab work, advanced reports) are one switch away.
- **Licensing & optional updates** — offline activation with signed keys; opt-in, signed software updates with automatic rollback.

## Tech stack
Electron · React · TypeScript · Tailwind CSS · SQLite (sql.js) with encrypted storage · Node.js · Playwright (end-to-end tests) · property-based tests for the money engine.

## Architecture (high level)
```mermaid
flowchart LR
  UI["React UI<br/>(Arabic / English)"] -- "typed IPC" --> Core["Application core<br/>(Electron main process)"]
  Core --> DB[("Encrypted local database")]
  Core --> Files[("Encrypted attachments<br/>X-rays & documents")]
  Core --> Lic["Offline licensing<br/>(signed keys)"]
  Core -. "opt-in, signed releases" .-> Upd["Update service"]
```

## Screenshots
All data below is fake demo data (invented clinic, patients and phone numbers). Screens from the version 7 redesign, December 2026.

| English | العربية |
|---|---|
| ![Dashboard](screenshots/en/01-dashboard.png) | ![لوحة التحكم](screenshots/ar/01-dashboard.png) |
| ![Reports & analytics](screenshots/en/02-analytics.png) | ![التقارير والتحليلات](screenshots/ar/02-analytics.png) |
| ![Patients](screenshots/en/03-patients.png) | ![المرضى](screenshots/ar/03-patients.png) |
| ![Patient file](screenshots/en/04-patient-file.png) | ![ملف المريض](screenshots/ar/04-patient-file.png) |
| ![Dental chart](screenshots/en/05-odontogram.png) | ![خريطة الأسنان](screenshots/ar/05-odontogram.png) |
| ![3D jaw view](screenshots/en/06-odontogram-3d.png) | ![المجسّم](screenshots/ar/06-odontogram-3d.png) |
| ![Appointments](screenshots/en/07-appointments.png) | ![المواعيد](screenshots/ar/07-appointments.png) |
| ![Invoices & payments](screenshots/en/08-billing.png) | ![الفواتير والمدفوعات](screenshots/ar/08-billing.png) |
| ![Installments](screenshots/en/09-installments.png) | ![الأقساط](screenshots/ar/09-installments.png) |
| ![Cash close](screenshots/en/10-cash-close.png) | ![تقفيل الخزنة](screenshots/ar/10-cash-close.png) |
| ![Settings](screenshots/en/11-settings.png) | ![الإعدادات](screenshots/ar/11-settings.png) |
| ![Dark mode](screenshots/en/12-dark-dashboard.png) | ![الوضع الداكن](screenshots/ar/12-dark-dashboard.png) |

## My role
Solo developer: product design, architecture, implementation, testing, packaging and licensing.

## Status
- **Released:** version 1.2.0 is the current release.
- **In progress:** the version 7 interface redesign (cleaner layout, Phosphor duotone icons, new charts, patient photos, 3D jaw view). Screens above are from this work and may still change.

> Source code is private — available for a walkthrough on request.

---
© 2026 Nader Elsamahy. All rights reserved.
