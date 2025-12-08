# DEPLOYMENT PLAN – PHARMACY POS SYSTEM

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Date:** 2025-11-30
**Author:** John Deniel Dela Peña

## 1. Overview

This document outlines the installation, setup, and deployment procedures for the Pharmacy POS System.

---

## 2. Pre-Deployment Checklist

| #   | Task                           | Status |
| --- | ------------------------------ | ------ |
| 1   | Hardware requirements verified | ☐      |
| 2   | Windows 10/11 installed        | ☐      |
| 3   | Barcode scanner available      | ☐      |
| 4   | Receipt printer available      | ☐      |
| 5   | Installer file ready           | ☐      |
| 6   | Initial product data prepared  | ☐      |
| 7   | User accounts planned          | ☐      |

---

## 3. System Requirements

| Component | Minimum     | Recommended |
| --------- | ----------- | ----------- |
| OS        | Windows 10  | Windows 11  |
| CPU       | Dual-core   | Quad-core   |
| RAM       | 4 GB        | 8 GB        |
| Storage   | 500 MB free | 1 GB free   |
| Display   | 1366x768    | 1920x1080   |

---

## 4. Installation Steps

### 4.1 Install Application

```
1. Download PharmacyPOS-Setup.exe
2. Right-click → Run as Administrator
3. Follow installation wizard
4. Select installation directory (default: C:\Program Files\PharmacyPOS)
5. Click Install
6. Wait for completion
7. Click Finish
```

### 4.2 First Launch

```
1. Launch Pharmacy POS from desktop shortcut
2. Wait for database initialization
3. Default login credentials will be provided separately by the Developer
4. IMMEDIATELY change admin password on first login
```

> **SECURITY NOTE:** Default credentials are provided in a separate secure document and must be changed immediately upon first login. Do not share or document default passwords in project documentation.

---

## 5. Hardware Setup

### 5.1 Barcode Scanner

| Step | Action                                     |
| ---- | ------------------------------------------ |
| 1    | Connect USB barcode scanner                |
| 2    | Wait for Windows driver installation       |
| 3    | Test scan in POS screen                    |
| 4    | Scanner should input barcode automatically |

### 5.2 Receipt Printer

| Step | Action                                |
| ---- | ------------------------------------- |
| 1    | Connect USB/Serial receipt printer    |
| 2    | Install printer driver (if required)  |
| 3    | Set as default printer in Windows     |
| 4    | Test print from Settings → Print Test |

---

## 6. Initial Configuration

### 6.1 System Settings

| Setting             | Action                    |
| ------------------- | ------------------------- |
| Business Name       | Enter pharmacy name       |
| Address             | Enter pharmacy address    |
| Receipt Header      | Customize receipt header  |
| Receipt Footer      | Customize receipt message |
| Low Stock Threshold | Set default alert level   |
| Printer Selection   | Select receipt printer    |

### 6.2 User Setup

| Step | Action                                       |
| ---- | -------------------------------------------- |
| 1    | Create Admin account (replace default)       |
| 2    | Create Pharmacist account and Cashier account (separate roles) |
| 3    | Test each account login                      |

### 6.3 Product Data Entry

| Method | Steps                                 |
| ------ | ------------------------------------- |
| Manual | Add products one by one via Inventory |

---

## 7. Deployment Flow

```mermaid
flowchart TD
    A[Pre-Deployment Check] --> B[Install Application]
    B --> C[First Launch]
    C --> D[Change Admin Password]
    D --> E[Configure Settings]
    E --> F[Setup Hardware]
    F --> G[Create Users]
    G --> H[Enter Products]
    H --> I[Test All Features]
    I --> J{Tests Pass?}
    J -->|Yes| K[Go Live]
    J -->|No| L[Troubleshoot]
    L --> I
```

---

## 8. Go-Live Checklist

| #   | Task                                    | Status | Mandatory |
| --- | --------------------------------------- | ------ | :-------: |
| 1   | Admin password changed                  | ☐      | ✓ |
| 2   | All users created (Admin, Pharmacist, Cashier roles) | ☐ | ✓ |
| 3   | Products entered                        | ☐      | ✓ |
| 4   | **Barcode scanner detected and tested** | ☐      | ✓ REQUIRED |
| 5   | **Receipt printer detected and tested** | ☐      | ✓ REQUIRED |
| 6   | ESC/POS test page printed successfully  | ☐      | ✓ REQUIRED |
| 7   | Sample transaction completed            | ☐      | ✓ |
| 8   | **Session recovery tested** (add items to cart, force-close app, verify recovery dialog on restart) - See TEST-PLAN.md E2E-007 | ☐ | ✓ |
| 9   | **Offline operation verified** (disconnect network, complete sale) | ☐ | ✓ |
| 10  | Backup procedure tested (export to USB) | ☐      | ✓ |
| 11  | Restore procedure tested                | ☐      | ✓ |
| 12  | Role-based permissions verified (test Cashier cannot access admin features) | ☐ | ✓ |
| 13  | Login lockout tested (5 failed attempts) | ☐     | ○ |
| 14  | Low stock alert triggered correctly     | ☐      | ○ |
| 15  | Expiry warning displayed correctly      | ☐      | ○ |
| 16  | Daily sales report generated            | ☐      | ✓ |
| 17  | CSV export tested                       | ☐      | ✓ |
| 18  | Staff trained                           | ☐      | ✓ |

**Legend:** ✓ = Mandatory for go-live, ○ = Recommended

---

## 9. Rollback Procedure

If critical issues occur after deployment:

| Step | Action                                       |
| ---- | -------------------------------------------- |
| 1    | Stop using the application                   |
| 2    | Document the issue                           |
| 3    | Restore from last backup (if data corrupted) |
| 4    | Reinstall application (if software issue)    |
| 5    | Contact developer for support                |

---

## 10. Post-Deployment Support

### 10.1 First Week

- Monitor for issues daily
- Collect user feedback
- Address critical bugs immediately

### 10.2 Ongoing

- Regular backup reminders
- Periodic software updates
- User retraining as needed

---

## 11. Troubleshooting

| Issue                | Solution                              |
| -------------------- | ------------------------------------- |
| App won't start      | Run as Administrator, check antivirus |
| Scanner not working  | Reconnect USB, check driver           |
| Printer not printing | Check connection, set as default      |
| Slow performance     | Close other apps, check RAM           |
| Database error       | Restore from backup                   |

---

## 12. Contact Information

| Role              | Contact             |
| ----------------- | ------------------- |
| Developer         | [Developer contact] |
| Hardware Supplier | [Vendor contact]    |
| Project Manager   | [PM contact]        |

---

## 13. Related Documents

| Document | Purpose | Location |
|----------|---------|----------|
| Product Requirements Document | Hardware integration requirements | [PRD Section 4.6](../../02-planning-phase/product-requirements-document/PRODUCT-REQUIREMENTS-DOCUMENT.md) |
| System Architecture | Technical design and constraints | [SYSTEM-ARCHITECTURE.md](../../03-development-phase/technical-specifications/system-architecture/SYSTEM-ARCHITECTURE.md) |
| Test Plan | Testing procedures and E2E scenarios | [TEST-PLAN.md](../../03-development-phase/technical-specifications/test-plan/TEST-PLAN.md) |
| Handover Document | Operational procedures for staff | [HANDOVER-DOCUMENT.md](../../05-closing-phase/handover-document/HANDOVER-DOCUMENT.md) |
| Risk Register | Risk mitigations to verify | [RISK-REGISTER.md](../../02-planning-phase/risk-register/RISK-REGISTER.md) |
