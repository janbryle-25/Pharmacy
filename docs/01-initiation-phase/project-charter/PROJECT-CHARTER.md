# Pharmacy POS System – Project Charter

Modern pharmacies require fast, reliable, and offline-capable systems to manage sales and inventory efficiently. This project delivers a desktop application that streamlines daily operations, reduces errors, and ensures business continuity even in low-resource environments. The system will replace manual logs, spreadsheets, and unreliable cloud-dependent tools, improving efficiency, accuracy, and reporting for pharmacy staff.

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Date:** 2025-11-30
**Author:** John Deniel Dela Peña

---

## 1. Project Name

**Pharmacy POS System**  
A simple, descriptive, and generic name representing pharmacy sales and inventory management.

---

## 2. Purpose

The system allows pharmacy staff to:

- Process sales quickly and accurately
- Track and manage inventory efficiently
- Operate fully offline without relying on internet connectivity
- Reduce manual errors and delays
- Generate basic reports for daily operations and oversight

**Goal:** Improve operational efficiency, reduce checkout and stock management errors, and enhance business continuity.

---

## 3. Project Scope

**Payment Mode:** Cash-only

**In Scope:**

- Offline desktop application for Windows 10/11
- POS Module with barcode scanning and receipt printing (USB thermal printer - REQUIRED)
- Inventory management module with stock tracking, low-stock alerts, and expiry management
- Local SQLite database for data storage
- Reporting module (daily/monthly sales, inventory reports, audit logs, CSV/PDF export)
- User accounts: Admin, Pharmacist, and Cashier roles (separate permissions)
- User management with local authentication and password security
- Backup and restore functionality (including scheduled auto-backup)
- Integration with barcode scanner (REQUIRED) and receipt printer (REQUIRED)

**Out of Scope:**

- No credit/debit card payment (cash-only)
- No online/cloud synchronization
- No mobile applications
- No cloud storage
- No accounting/ERP features
- No advanced analytics or predictive inventory management
- No supplier management beyond basic fields
- No loyalty points
- No multi-branch support
- Can't access Login and Logout time of employees 
---

## 4. Target Users

- Pharmacist
- Cashier
- Pharmacy Owner / Manager for reporting and oversight

---

## 5. Target Platform

- **Desktop (Offline):** Windows 10/11
- **Technology Stack:** Tauri (desktop shell), React (UI), SQLite (local database)
- **Minimum Hardware:** 4 GB RAM (8 GB recommended), dual-core CPU, 500 MB free disk space, display 1366x768 minimum (1920x1080 recommended)

---

## 6. Key Functional Modules

- **POS Module:** Quick item lookup, barcode scanning, receipt printing, cart management, cash payment processing, change calculation
- **Inventory Module:** Stock tracking, low stock alerts, manual adjustments (restock/damage/expired), expiry date management
- **Reporting Module:** Daily/monthly sales reports, inventory reports, audit logs, CSV/PDF export
- **User Management Module:** Admin, Pharmacist, and Cashier roles (separate permissions), local authentication, password security
- **System Management Module:** Store settings, backup/restore, printer configuration

---

## 7. Success Metrics / KPIs

| KPI | Target |
|-----|--------|
| Checkout time reduction | 40% within first month |
| Inventory accuracy | ≥ 95% after two weeks |
| System startup time | < 3 seconds |
| Item lookup time | < 0.5 seconds |
| Internet-related downtime | Zero |
| User satisfaction | ≥ 90% after one month |

> **Note:** Detailed measurement methodology, baselines, and responsible parties are defined in the [Product Requirements Document](../../02-planning-phase/product-requirements-document/PRODUCT-REQUIREMENTS-DOCUMENT.md#6-success-metrics--kpis).

---

## 8. Stakeholders

- **Pharmacy Owner (Sponsor / Product Owner):** Provides project funding, approves features, and oversees rollout. High interest, high influence.

- **Pharmacist (End User):** Primary user of the POS system; provides workflow input, validates usability, and gives feature feedback. High interest, medium influence.

- **Cashier (End User):** Operates the POS daily; tests usability, identifies workflow issues, and supports training. High interest, low influence.

- **Project Manager:** Oversees project delivery, manages schedule, coordinates stakeholders, and resolves conflicts. High interest, high influence.

- **Developer:** Implements all modules (POS, Inventory, Reporting, User Management, System Management), integrates hardware, and develops core features. Medium interest, medium influence.

- **QA / Tester (Internal Staff):** Validates functionality, ensures software quality, and reports bugs. Medium interest, medium influence.

- **Hardware Supplier (Vendor):** Provides POS hardware and peripherals, ensures compatibility and integration. Low interest, low influence.

---

## 9. Constraints

- Must run fully offline without cloud dependencies
- Must perform efficiently on low-spec PCs (4–8 GB RAM)
- Must secure financial and inventory data
- Must be simple for non-technical staff to use
- Installation and setup must be feasible without advanced technical knowledge
- Must have USB barcode scanner and thermal receipt printer connected (mandatory hardware)

---

## 10. Assumptions

- Pharmacy staff can operate basic desktop applications
- Pharmacy operates a single physical branch
- SQLite can handle expected transaction and inventory volumes
- Barcode scanners and receipt printers are compatible and functional
- Staff will follow basic backup procedures if needed

---

## 11. Risks & Mitigation

| Risk                                     | Mitigation                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| Hardware variability (printers/scanners) | Test across multiple devices; provide driver installation instructions |
| Incorrect data entry                     | Input validation, alerts, and confirmation dialogs                     |
| Power outages                            | Encourage local backups and UPS if needed                              |
| Device loss or corruption                | Regular local backups; optional external export                        |
| Software bugs/crashes                    | Logging, recovery mechanisms, and QA testing                           |
| Staff onboarding challenges              | Simple UI and User Manual for training                                 |

---

## 12. Definition of Done

- All core modules implemented (POS, Inventory, Reporting, User Management, System Management)
- Fully functional offline operation verified
- Critical bugs resolved and tested
- User verification of essential workflows completed
- Hardware integration tested (printer, barcode scanner)
- Installer generated and successfully tested on target systems
- Documentation finalized: User Manual, Setup Instructions, and Release Notes

---

_This Project Charter outlines the objectives, scope, and operational guidelines for the Pharmacy POS System._
