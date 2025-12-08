# HANDOVER DOCUMENT – PHARMACY POS & INVENTORY SYSTEM

> **NOTE:** Complete all [bracketed] fields with actual system details before handover. Fields marked with brackets require site-specific configuration data.

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Handover Date:** [Insert Date]
**Prepared By:** [Insert Name]

---

## 1. System Overview

The Pharmacy POS & Inventory System provides:
- Point of Sale (POS) transaction processing
- Inventory management and stock tracking
- Sales and inventory reporting (with audit logs)
- User management (authentication, Admin, Pharmacist, and Cashier roles)
- System management (settings, backup/restore)
- Hardware integration (printers, barcode scanners)

---

## 2. System Access

### 2.1 User Accounts

| Role | Username | Default Password | Notes |
|------|----------|------------------|-------|
| Admin | [admin] | [Change on first login] | Full system access, user management, backup |
| Pharmacist | [pharmacist] | [Change on first login] | POS, inventory adjustments, all reports |
| Cashier | [cashier] | [Change on first login] | POS only, view inventory, own sales summary |

> **IMPORTANT:** Change all default passwords immediately after handover.

---

## 3. System Configuration

### 3.1 Hardware Setup

> **IMPORTANT:** Both receipt printer and barcode scanner are **REQUIRED** hardware. The system will display an error and block POS operations if either device is not detected. Ensure both devices are connected and powered on before starting operations.

| Device | Location | Configuration |
|--------|----------|---------------|
| POS Terminal | [Counter] | [IP/Settings] |
| Receipt Printer | [Counter] | [Model/Port] - Must support ESC/POS protocol |
| Barcode Scanner | [Counter] | [Model/Settings] - USB HID keyboard mode |

**Hardware Detection:**
- Hardware is automatically detected on application startup
- Use **Settings → Test Printer** and **Settings → Test Scanner** to manually verify connectivity
- If hardware is disconnected during operation, reconnect and restart the application

### 3.2 Software Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Database Location | [Path] | [Backup schedule] |
| Backup Frequency | [Daily/Weekly] | [Backup location] |
| Report Storage | [Path] | [Retention period] |

---

## 4. Daily Operations

### 4.1 Opening Procedures
1. Power on POS terminal
2. Log in with user credentials
3. Confirm printer and scanner are operational
4. Verify opening cash balance

### 4.2 Closing Procedures
1. Run end-of-day sales report
2. Reconcile cash on hand
3. Perform daily backup (if manual)
4. Log out and power down terminal

---

## 5. Troubleshooting

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| Printer not working | Connection issue | Check USB connection, verify printer is set as default, restart printer |
| Scanner not reading | Dirty lens / connection | Clean scanner lens, reconnect USB, test with manual barcode entry |
| System slow | Database size | Run database maintenance (Admin → Settings → Maintenance) |
| Login failed | Wrong credentials | Use password reset (Admin only) or contact admin |
| App won't start | Antivirus blocking | Add app to antivirus whitelist, run as Administrator |
| Receipt not printing | ESC/POS issue | Check printer supports ESC/POS protocol, verify paper roll |

---

## 5.1 Session Recovery (After Crash or Power Loss)

The system automatically saves your cart every few seconds. If the application closes unexpectedly (power outage, crash, accidental close):

### What Happens
1. **On restart:** A recovery dialog will appear showing your previous cart
2. **You can choose:**
   - **"Restore Session"** - Resume where you left off with all cart items
   - **"Start Fresh"** - Discard the old cart and start a new session

### Recovery Dialog
```
┌────────────────────────────────────────────────────────┐
│   Session Recovery Available                            │
│                                                        │
│   Your previous session was interrupted.               │
│   Cart contained: 5 items (₱1,234.50)                  │
│                                                        │
│   [Restore Session]     [Start Fresh]                  │
└────────────────────────────────────────────────────────┘
```

### Important Notes
- Sessions are saved per user - each user only sees their own recovery
- Recovery data is automatically deleted after 24 hours
- Completed sales are never lost (saved to database immediately)

---

## 5.2 Offline Operation

This system is designed to work **completely offline**. No internet connection is required.

| Feature | Offline Status |
|---------|---------------|
| Sales / POS | ✓ Full functionality |
| Inventory | ✓ Full functionality |
| Reports | ✓ Full functionality |
| Printing | ✓ Full functionality |
| Backup to USB | ✓ Full functionality |
| Internet Required | ✗ Never needed |

**Important:** The system will never wait for an internet connection or display "no network" errors.

---

## 6. Support Contacts

| Type | Contact | Availability |
|------|---------|--------------|
| Technical Support | [Email/Phone] | [Hours] |
| Emergency Support | [Email/Phone] | [Hours] |
| Hardware Supplier | [Email/Phone] | [Hours] |

---

## 7. Documentation References

| Document | Location | Purpose |
|----------|----------|---------|
| User Manual | [Path/Link] | Day-to-day operations |
| Technical Guide | [Path/Link] | System administration |
| Training Materials | [Path/Link] | Staff training |

---

## 7.5 Related Documents

| Document | Location | Purpose |
|----------|----------|---------|
| Deployment Plan | [DEPLOYMENT-PLAN.md](../04-deployment-phase/deployment-plan/DEPLOYMENT-PLAN.md) | Installation procedures |
| System Architecture | [SYSTEM-ARCHITECTURE.md](../03-development-phase/technical-specifications/system-architecture/SYSTEM-ARCHITECTURE.md) | Technical reference |
| Test Plan | [TEST-PLAN.md](../03-development-phase/technical-specifications/test-plan/TEST-PLAN.md) | Test procedures |
| Risk Register | [RISK-REGISTER.md](../02-planning-phase/risk-register/RISK-REGISTER.md) | Risk mitigations |

---

## 8. Handover Acknowledgment

By signing below, the receiving party acknowledges:
- Receipt of all system access credentials
- Completion of system training
- Understanding of daily operations
- Knowledge of support contacts

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Project Manager (Handing Over) | | | |
| Pharmacy Owner (Receiving) | | | |
| Pharmacy Staff (Receiving) | | | |

---

_This document serves as the official handover record for the Pharmacy POS & Inventory System._
