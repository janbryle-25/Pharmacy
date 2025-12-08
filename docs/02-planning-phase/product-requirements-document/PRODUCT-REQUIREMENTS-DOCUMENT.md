# PRODUCT REQUIREMENTS DOCUMENT (PRD) – PHARMACY POS SYSTEM

This Product Requirements Document (PRD) outlines the detailed functional and non-functional specifications for the Pharmacy POS System. It is intended to guide developers, QA, and stakeholders in building and validating the product to meet business needs.

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Date:** 2025-11-30
**Author:** John Deniel Dela Peña

---

## 1. PURPOSE

The Pharmacy POS System is designed to streamline pharmacy operations by providing a fast, reliable, and offline-capable desktop application. It replaces manual logs, spreadsheets, and cloud-dependent tools to allow staff to process sales, manage inventory, and generate reports efficiently.

**Goals:**

- Reduce cashier checkout and inventory errors.
- Improve operational efficiency and accuracy.
- Ensure uninterrupted business operations, even offline.
- Enable clear reporting for management oversight.

---

## 2. SCOPE

**Project:** Offline Pharmacy POS & Inventory System
**Payment Mode:** Cash-only
**Platform:** Desktop (Tauri + React)
**Database:** SQLite

**In Scope:**

- Offline desktop application for Windows 10/11
- POS module with barcode scanning, pricing, and receipt printing (USB thermal printer)
- Inventory module with stock tracking, low-stock alerts, expiry management
- User accounts: Admin, Pharmacist, Cashier (separate roles with distinct permissions)
- Local SQLite database storage
- Reporting module: sales reports, inventory reports, audit logs
- Backup and restore functionality (USB export/import, auto-backup)
- Integration with compatible barcode scanners and receipt printers

**Out of Scope:**

- No credit/debit card payment (cash-only)
- No online sync
- No mobile app
- No cloud storage
- No accounting/ERP features
- No advanced analytics or predictive inventory management
- No supplier management beyond basic fields
- No loyalty points
- No multi-branch support
- No data archival procedures (not in scope for v1.0 - manual database maintenance recommended for large datasets)

---

## 3. TARGET USERS & STAKEHOLDERS

- **Pharmacy Owner (Sponsor / Product Owner):** Approves features, oversees rollout, monitors reporting.
- **Pharmacist (End User):** Primary POS user; provides workflow input, validates usability, gives feature feedback.
- **Cashier (End User):** Daily POS operator; tests usability, identifies workflow issues.
- **Project Manager:** Oversees project delivery, manages schedule, coordinates stakeholders, ensures requirements are met.
- **Developer:** Implements all modules (POS, Inventory, Reporting, User Management, System Management), integrates hardware, develops core features.
- **QA / Tester (Internal Staff):** Validates functionality, ensures software quality, reports bugs.
- **Hardware Supplier (Vendor):** Provides hardware, ensures compatibility and integration.

---

## 4. FUNCTIONAL REQUIREMENTS

### 4.1 POS Module

#### 4.1.1 Core POS Functions

- Create new sale
- Search product by name / barcode
- Add product to cart
- Edit quantity in cart
- Remove item from cart
- Apply automatic price per unit
- Compute total amount automatically
- Cash payment only
- Compute change
- Confirm & finalize sale
- Auto-deduct stock from inventory after sale
- Print receipt (USB thermal printer)
- Daily sales summary view

#### 4.1.2 Safety & Validation

- Prevent selling items with zero stock
- Warn when stock is below minimum threshold
- Prevent negative quantity
- Admin-only price editing (price changes restricted to Admin role)

### 4.2 Inventory Module

#### 4.2.1 Medicine & Product Records

- Add new product (name, barcode, category, supplier, price, cost, expiry)
- Edit product details
- Delete product (admin only)
- Maintain stock quantity
- Track expiry dates

#### 4.2.2 Stock Controls

- Increase stock (restock)
- Decrease stock (adjustment: damaged/expired)
- Stock count & corrections
- Low-stock warnings
- Expired items report

### 4.3 Reporting Module

#### 4.3.1 Sales Reports

- Daily Sales Report
- Monthly Sales Summary
- Top-selling medicines

#### 4.3.2 Inventory Reports

- Low Stock Report
- Expiring Soon Report
- Full Inventory List

#### 4.3.3 Audit Logs

- List of all actions:
  - Sales transactions
  - Inventory adjustments
  - User logins/logouts

#### 4.3.4 Export Options

- Export reports to CSV
- Export reports to PDF

### 4.4 User Management Module

#### 4.4.1 Roles

**Admin:**

- Full access to all modules
- Can adjust stock
- Can delete items
- Can see all reports
- User management and settings access
- Backup and restore operations

**Pharmacist:**

- POS operations
- Inventory view and basic stock adjustments
- All sales reports access
- Cannot delete records
- Cannot manage users or settings
- Cannot backup/restore

**Cashier:**

- POS operations only
- View inventory (read-only)
- View own daily sales summary only
- Cannot adjust stock
- Cannot delete records
- Cannot access full reports or audit logs

#### 4.4.2 Authentication

- Local offline login
- Password hashing (offline security)

### 4.5 System Management Module

#### 4.5.1 Offline-First System

- Runs fully offline
- Local database (SQLite)

#### 4.5.2 Backup and Restore

- Export database to USB
- Import/restore database
- Auto-backup on schedule

#### 4.5.3 Settings

- Store profile (name, address)
- Receipt header/footer
- Minimum stock threshold setting
- Printer selection

### 4.6 Hardware Integration (Required)

**Mandatory Hardware:**

- USB thermal receipt printer (ESC/POS protocol) - **REQUIRED**
- USB barcode scanner (HID keyboard wedge mode) - **REQUIRED**

**Pre-deployment Verification:**

- Verify printer connectivity and ESC/POS compatibility
- Verify scanner input capture and barcode format support
- System will display error and block operations if hardware not detected

---

## 5. NON-FUNCTIONAL REQUIREMENTS

**Performance:**

- Fast startup time (<3 seconds)
- Item lookup ≤ 0.5 seconds

**Reliability:**

- Offline-only operation (no internet required)
- Reliable local data storage
- Minimal downtime

**Usability:**

- Lightweight UI (Tauri framework)
- Clear and simple workflow for pharmacists
- Intuitive interface for non-technical staff
- Easy installation and setup

**Security:**

- User authentication for all accounts
- Password hashing for user credentials (offline security)
- Regular local backups for data protection

**Compatibility:**

- Windows 10+ compatible
- Minimum 4 GB RAM (8 GB recommended), dual-core CPU, 500 MB free disk
- Display: 1366x768 minimum (1920x1080 recommended)

---

## 6. SUCCESS METRICS / KPIS

| KPI | Target | Baseline | Measurement Method | Measured By | Frequency |
|-----|--------|----------|-------------------|-------------|-----------|
| Checkout time reduction | 40% reduction | Measure current avg checkout time before deployment | Time 10 transactions before/after, calculate average | QA / Project Manager | Week 1 vs Week 4 |
| Inventory accuracy | ≥ 95% | Current accuracy from manual counts | Compare system stock vs physical count (sample 50 items) | Pharmacist / QA | After 2 weeks |
| System startup time | < 3 seconds | N/A (new system) | Stopwatch from click to ready state | QA / Developer | During UAT |
| Item lookup time | < 0.5 seconds | N/A (new system) | Measure search response time (10 random items) | QA / Developer | During UAT |
| User satisfaction | ≥ 90% | N/A (new system) | Anonymous survey (5-point scale) to all users | Project Manager | After 1 month |
| Internet-related downtime | Zero | N/A (offline system) | Log any system unavailability caused by connectivity | Pharmacist / Cashier | Ongoing |

---

## 7. ASSUMPTIONS

- Staff can operate basic desktop applications.
- Single physical pharmacy branch.
- SQLite can handle expected transaction volumes.
- Barcode scanners and printers are compatible and functional.
- Staff will perform basic backup procedures.

---

## 8. CONSTRAINTS

- Must operate fully offline.
- Must perform efficiently on low-spec PCs (4–8 GB RAM).
- Must be simple for non-technical staff.
- Installation/setup requires minimal technical knowledge.

---

## 9. RISKS & MITIGATION

| Risk                                     | Mitigation                                                |
| ---------------------------------------- | --------------------------------------------------------- |
| Hardware variability (printers/scanners) | Test across multiple devices; provide driver instructions |
| Incorrect data entry                     | Input validation, alerts, confirmation dialogs            |
| Power outages                            | Encourage local backups and UPS usage                     |
| Device loss or corruption                | Regular local backups; optional external export           |
| Software bugs/crashes                    | Logging, recovery mechanisms, and QA testing              |
| Staff onboarding challenges              | Simple UI and User Manual for training                    |

---

## 10. TRACEABILITY MATRIX

| Requirement               | Source / Stakeholder    | RACI Responsible | RACI Accountable | Priority |
| ------------------------- | ----------------------- | ---------------- | ---------------- | -------- |
| POS barcode scanning      | Pharmacist / Cashier    | Developer        | Project Manager  | High     |
| POS cart management       | Pharmacist / Cashier    | Developer        | Project Manager  | High     |
| POS receipt printing      | Cashier / Owner         | Developer        | Project Manager  | High     |
| Inventory stock tracking  | Pharmacist / Owner      | Developer        | Project Manager  | High     |
| Inventory low-stock alert | Pharmacist / Owner      | Developer        | Project Manager  | High     |
| Inventory expiry tracking | Pharmacist / Owner      | Developer        | Project Manager  | Medium   |
| Sales reports (daily/monthly) | Pharmacy Owner      | Developer        | Project Manager  | Medium   |
| Inventory reports         | Pharmacy Owner          | Developer        | Project Manager  | Medium   |
| Audit logs                | Pharmacy Owner          | Developer        | Project Manager  | Medium   |
| CSV/PDF export            | Pharmacy Owner          | Developer        | Project Manager  | Medium   |
| User authentication       | Project Manager / Owner | Developer        | Project Manager  | High     |
| Role-based access control | Project Manager / Owner | Developer        | Project Manager  | High     |
| Security implementation   | Project Manager / Owner | Developer        | Project Manager  | High     |
| Backup and restore        | Pharmacy Owner          | Developer        | Project Manager  | High     |
| Auto-backup on schedule   | Pharmacy Owner          | Developer        | Project Manager  | Medium   |
| Offline capability        | All Stakeholders        | Developer        | Project Manager  | High     |
| Hardware integration      | Developer / Supplier    | Developer / Hardware Supplier | Project Manager | High |
| User Acceptance Testing   | Pharmacist / Cashier    | Pharmacist / Cashier / QA | Project Manager | High |

---

_This Product Requirements Document (PRD) provides a clear reference for all stakeholders, ensuring alignment on features, functionality, and quality expectations for the Pharmacy POS System._
