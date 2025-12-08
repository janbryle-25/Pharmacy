# Test Plan

Quality is not an afterthought — it is engineered from the start. The Pharmacy POS System testing strategy is built on the belief that every test should earn its place. This document is structured in accordance with **IEEE 829-2008** (Standard for Software and System Test Documentation) and incorporates principles from **ISO/IEC 29119** (Software Testing Standards) and **ISTQB** (International Software Testing Qualifications Board) guidelines. Security testing follows **OWASP Desktop Application Security** standards. With limited resources and a tight timeline, we prioritize tests that catch real bugs, validate business logic, and build confidence for deployment.

### Standards Compliance

| Standard | Description | Application |
|----------|-------------|-------------|
| **IEEE 829-2008** | Standard for Software Test Documentation | Document structure, test case format, reporting |
| **ISO/IEC 29119** | Software and Systems Engineering Testing | Test process, techniques, documentation |
| **ISTQB Foundation** | International Testing Qualifications | Test levels, types, terminology |
| **OWASP ASVS** | Application Security Verification Standard | Security test requirements |
| **ISO 25010** | Software Quality Model | Quality characteristics and metrics |

---

## Document Control

| Field | Value |
|-------|-------|
| **Document ID** | TEST-001 |
| **Version** | 1.0 |
| **Status** | Draft |
| **Owner** | John Deniel Dela Peña |
| **Created** | 2025-12-08 |

### Approval Signatures

| Role | Name | Signature |
|------|------|-----------|
| Project Manager | John Deniel Dela Peña | ✓ |
| Lead Developer | Cris Ivan C. Javen | |
| Lead QA Engineer | Jan Bryle Dionisio | |

---

## 1. Test Strategy Overview

### 1.1 What is the Test Strategy?

The test strategy follows a **risk-based, pyramid-driven** approach optimized for a desktop offline-first application. We test what matters most: business logic correctness, data integrity, and user-critical workflows.

### 1.2 Strategy Identity

| Attribute | Value |
|-----------|-------|
| **Approach** | Risk-Based Testing |
| **Model** | Test Pyramid (Unit → Integration → E2E) |
| **Automation** | 80%+ automated |
| **Coverage Target** | 80% code coverage |
| **Primary Tools** | Vitest (Frontend), Cargo Test (Backend), Playwright (E2E) |
| **Philosophy** | Test behavior, not implementation |

### 1.3 Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     TEST STRATEGY QUICK REFERENCE                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PYRAMID:      Unit (60%) → Integration (30%) → E2E (10%)              │
│                                                                         │
│  FRONTEND:     Vitest + React Testing Library + Playwright             │
│                                                                         │
│  BACKEND:      Cargo test + rstest + in-memory SQLite                  │
│                                                                         │
│  COVERAGE:     c8/Istanbul (TS) + Tarpaulin (Rust)                     │
│                                                                         │
│  PRIORITIES:   1. Domain Entities    (business logic)                  │
│                2. Rust Commands      (data integrity)                  │
│                3. Critical Workflows (checkout, auth)                  │
│                                                                         │
│  PRINCIPLES:   • Test behavior, not implementation                     │
│                • Fast feedback (< 1 min for unit tests)                │
│                • Isolated tests (no shared state)                      │
│                • Deterministic (no flaky tests)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.4 Quality Objectives

| Objective | Target | Measurement |
|-----------|--------|-------------|
| Code Coverage (Frontend) | ≥ 80% | Istanbul/c8 |
| Code Coverage (Backend) | ≥ 80% | Tarpaulin |
| Critical Path Coverage | 100% | Manual verification |
| Test Pass Rate | 100% | CI pipeline |
| Defect Escape Rate | < 5% | Production incidents |
| Test Execution Time | < 5 min | CI metrics |

### 1.5 Out of Scope

These testing types are **excluded** for this project:

| Excluded Test | Reason |
|---------------|--------|
| Network Testing | Offline-only architecture |
| Load Testing (concurrent users) | Single-user application |
| Mobile Testing | Desktop-only target |
| API Testing (HTTP) | No HTTP API (Tauri IPC only) |
| Cross-browser Testing | WebView only |

---

## 2. Test Pyramid Architecture

### 2.1 Pyramid Distribution

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          TEST PYRAMID                                    │
│                                                                         │
│                              /\                                         │
│                             /  \         E2E TESTS (10%)                │
│                            /    \        • Critical user journeys       │
│                           /      \       • 5-10 tests maximum           │
│                          /────────\                                     │
│                         /          \     INTEGRATION TESTS (30%)        │
│                        /            \    • Command + Database           │
│                       /              \   • Store + Backend              │
│                      /────────────────\                                 │
│                     /                  \ UNIT TESTS (60%)               │
│                    /                    \• Domain entities              │
│                   /                      \• Services, utilities         │
│                  /                        \• Component rendering        │
│                 /──────────────────────────\                            │
│                                                                         │
│  EXECUTION:    Fast ◄────────────────────────────────────► Slow        │
│  ISOLATION:    High ◄────────────────────────────────────► Low         │
│  CONFIDENCE:   Low  ◄────────────────────────────────────► High        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Layer Mapping

| Test Type | Layer | Technology | Execution Time |
|-----------|-------|------------|----------------|
| Unit | Domain | Vitest / Cargo test | < 1ms per test |
| Unit | UI Components | Vitest + RTL | < 10ms per test |
| Integration | Commands + DB | Cargo test + SQLite | < 100ms per test |
| Integration | Stores + Backend | Vitest + MSW | < 50ms per test |
| E2E | Full Stack | Playwright | 5-30s per test |

### 2.3 Why This Ratio?

| Ratio | Reasoning |
|-------|-----------|
| **60% Unit** | Fast, isolated, catch logic bugs early |
| **30% Integration** | Verify component interactions, database operations |
| **10% E2E** | Validate critical paths, avoid brittleness |

---

## 3. Test Types Catalog

### 3.1 Unit Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate individual functions/methods in isolation |
| **Scope** | Domain entities, services, utilities, component rendering |
| **Dependencies** | All mocked |
| **Speed** | < 1ms per test |
| **Volume** | Hundreds of tests |

**Target Areas:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         UNIT TEST TARGETS                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  DOMAIN ENTITIES (Highest Priority)                              │   │
│  │                                                                  │   │
│  │  Product.ts    → calculateProfitMargin(), isLowStock(),         │   │
│  │                  isExpiringSoon(), validateBarcode()            │   │
│  │                                                                  │   │
│  │  Sale.ts       → calculateTotal(), calculateTax(),              │   │
│  │                  applyDiscount(), validatePayment()             │   │
│  │                                                                  │   │
│  │  SaleItem.ts   → calculateLineTotal(), validateQuantity(),      │   │
│  │                  applyItemDiscount()                            │   │
│  │                                                                  │   │
│  │  User.ts       → validatePassword(), hasPermission(),           │   │
│  │                  isSessionExpired()                             │   │
│  │                                                                  │   │
│  │  AuditLog.ts   → formatDetails(), filterByDateRange()           │   │
│  │                                                                  │   │
│  │  Settings.ts   → validateStoreProfile(), getDefaultThreshold(), │   │
│  │                  validatePrinterConfig()                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SERVICES                                                        │   │
│  │                                                                  │   │
│  │  SaleService   → validateCartItems(), calculateChange()         │   │
│  │  StockService  → checkAvailability(), calculateReorderPoint()   │   │
│  │  AuthService   → validateCredentials(), generateSession()       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  UTILITIES                                                       │   │
│  │                                                                  │   │
│  │  formatters.ts → formatCurrency(), formatDate(), formatReceipt()│   │
│  │  validators.ts → isValidBarcode(), isValidPrice()               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.2 Integration Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Verify component interactions and data flow |
| **Scope** | Tauri commands + SQLite, Zustand stores + backend |
| **Dependencies** | Real database (in-memory), mocked hardware |
| **Speed** | < 100ms per test |
| **Volume** | Dozens of tests |

**Integration Test Architecture:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    INTEGRATION TEST ARCHITECTURE                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  RUST COMMAND INTEGRATION                                        │   │
│  │                                                                  │   │
│  │  Test Setup:                                                     │   │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │   │
│  │  │  In-Memory   │◄───│   Command    │◄───│  Test Case   │       │   │
│  │  │   SQLite     │    │   Handler    │    │              │       │   │
│  │  └──────────────┘    └──────────────┘    └──────────────┘       │   │
│  │                                                                  │   │
│  │  Tests:                                                          │   │
│  │  • get_products → verify filtering and pagination               │   │
│  │  • get_product_by_barcode → verify barcode lookup               │   │
│  │  • create_sale → verify stock decremented                       │   │
│  │  • create_sale → verify audit log created                       │   │
│  │  • update_stock → verify transaction atomicity                  │   │
│  │  • get_daily_sales → verify date range filtering                │   │
│  │  • authenticate → verify password hash comparison               │   │
│  │  • backup_database → verify file creation and integrity         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  STORE + BACKEND INTEGRATION                                     │   │
│  │                                                                  │   │
│  │  Test Setup:                                                     │   │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │   │
│  │  │  MSW Mock    │◄───│   Zustand    │◄───│  Test Case   │       │   │
│  │  │  (invoke)    │    │    Store     │    │              │       │   │
│  │  └──────────────┘    └──────────────┘    └──────────────┘       │   │
│  │                                                                  │   │
│  │  Tests:                                                          │   │
│  │  • cartStore.addItem → backend stock validation                 │   │
│  │  • authStore.login → session state management                   │   │
│  │  • uiStore.showModal → component state sync                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SESSION RECOVERY INTEGRATION                                    │   │
│  │                                                                  │   │
│  │  Tests:                                                          │   │
│  │  • save_session → verify cart state persisted to SQLite         │   │
│  │  • save_session → verify debounce (no duplicate writes)         │   │
│  │  • get_pending_session → verify active session retrieved        │   │
│  │  • get_pending_session → verify no session after clear          │   │
│  │  • clear_session → verify session marked completed              │   │
│  │  • abandon_session → verify session marked abandoned            │   │
│  │  • Multi-user → verify user isolation (user A can't see B's)   │   │
│  │  • Auto-cleanup → verify abandoned sessions > 24h deleted       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.3 End-to-End (E2E) Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate complete user workflows |
| **Scope** | Critical business paths only |
| **Dependencies** | Full application stack |
| **Speed** | 5-30 seconds per test |
| **Volume** | 5-10 tests maximum |

**E2E Test Scenarios:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        E2E CRITICAL PATHS                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-001: COMPLETE SALE WORKFLOW                                 │   │
│  │                                                                  │   │
│  │  Login ──► Search Product ──► Add to Cart ──► Complete Sale     │   │
│  │    │              │                │                │            │   │
│  │    ▼              ▼                ▼                ▼            │   │
│  │  Auth OK    Product Found    Cart Updated    Receipt Printed    │   │
│  │                                                    │            │   │
│  │                                                    ▼            │   │
│  │                                              Stock Reduced      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-002: INVENTORY MANAGEMENT                                   │   │
│  │                                                                  │   │
│  │  Login ──► Navigate Inventory ──► Adjust Stock ──► Verify Log   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-003: DAILY REPORT GENERATION                                │   │
│  │                                                                  │   │
│  │  Login ──► Reports ──► Select Date Range ──► Generate ──► Export│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-004: USER AUTHENTICATION FLOW                               │   │
│  │                                                                  │   │
│  │  Invalid Login ──► Error Shown ──► Valid Login ──► Dashboard    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-005: BACKUP AND RESTORE                                     │   │
│  │                                                                  │   │
│  │  Create Backup ──► Modify Data ──► Restore ──► Verify Original  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-006: SETTINGS CONFIGURATION                                 │   │
│  │                                                                  │   │
│  │  Login (Admin) ──► Settings ──► Update Store Info ──► Verify    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E2E-007: SESSION RECOVERY (CRASH PROTECTION)                    │   │
│  │                                                                  │   │
│  │  Login ──► Add Items to Cart ──► Force Close App ──► Reopen     │   │
│  │    │              │                    │                │        │   │
│  │    ▼              ▼                    ▼                ▼        │   │
│  │  Auth OK    Cart Has Items      App Terminated    Recovery       │   │
│  │                                                   Dialog Shows   │   │
│  │                                                        │         │   │
│  │                                        ┌───────────────┼───────┐ │   │
│  │                                        ▼               ▼       │ │   │
│  │                                   [Restore]       [Discard]    │ │   │
│  │                                        │               │       │ │   │
│  │                                        ▼               ▼       │ │   │
│  │                                   Cart Restored   Cart Empty   │ │   │
│  │                                        │                       │ │   │
│  │                                        ▼                       │ │   │
│  │                                   Complete Sale                │ │   │
│  │                                        │                       │ │   │
│  │                                        ▼                       │ │   │
│  │                                   No Recovery on Next Start    │ │   │
│  │                                                                │ │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.4 Smoke Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Quick sanity check after builds |
| **Scope** | Application launch, core navigation, basic functionality |
| **Trigger** | Every build, before deployment |
| **Speed** | < 2 minutes total |
| **Blocking** | Fails block deployment |

**Smoke Test Checklist:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       SMOKE TEST CHECKLIST                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [ ] SM-001  Application launches within 3 seconds                      │
│  [ ] SM-002  Login page renders correctly                               │
│  [ ] SM-003  Database connection established                            │
│  [ ] SM-004  Navigation to all main pages works                         │
│  [ ] SM-005  Product search returns results                             │
│  [ ] SM-006  Add item to cart succeeds                                  │
│  [ ] SM-007  Logout returns to login screen                             │
│                                                                         │
│  PASS CRITERIA: All checks must pass                                    │
│  FAIL ACTION:   Block deployment, investigate immediately               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.5 Regression Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Ensure changes don't break existing functionality |
| **Scope** | Full automated test suite |
| **Trigger** | Before each release, after major changes |
| **Strategy** | Run all unit + integration + E2E tests |

**Regression Strategy by Change Type:**

| Change Type | Regression Scope |
|-------------|-----------------|
| Bug Fix | Related module tests + smoke |
| New Feature | Full suite |
| Refactoring | Affected area + full unit suite |
| Hotfix | Smoke + critical paths |
| Dependency Update | Full suite |

---

### 3.6 Performance Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate response times meet requirements |
| **Scope** | Startup, queries, transactions, reports |
| **Tools** | Custom benchmarks, Rust criterion |

**Performance Benchmarks:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     PERFORMANCE BENCHMARKS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPERATION                          TARGET        CRITICAL THRESHOLD    │
│  ─────────────────────────────────────────────────────────────────────  │
│  Application cold start             < 3s          < 5s                  │
│  Product search (10K products)      < 100ms       < 500ms               │
│  Add item to cart                   < 50ms        < 200ms               │
│  Complete sale transaction          < 500ms       < 1s                  │
│  Generate daily report              < 2s          < 5s                  │
│  Generate monthly report            < 5s          < 10s                 │
│  Single database query              < 50ms        < 200ms               │
│  Receipt generation                 < 500ms       < 1s                  │
│  Receipt printing                   < 3s          < 5s                  │
│                                                                         │
│  MEASUREMENT: Automated benchmarks in CI                                │
│  FAILURE: Critical threshold breach blocks release                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.7 Stress Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Identify system limits and breaking points |
| **Scope** | Data volume, rapid operations, extended use |
| **Frequency** | Before major releases |

**Stress Test Scenarios:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      STRESS TEST SCENARIOS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO                           LOAD              EXPECTED          │
│  ─────────────────────────────────────────────────────────────────────  │
│  ST-001 Large product catalog       100,000 products  Responsive        │
│  ST-002 High daily transactions     1,000 sales/day   No degradation    │
│  ST-003 Large cart                  500 items         Cart functional   │
│  ST-004 Rapid barcode scanning      10 scans/second   All captured      │
│  ST-005 Large database file         1 GB              Operations OK     │
│  ST-006 Extended operation          12 hours          No memory leaks   │
│  ST-007 Massive audit log           100,000 entries   Query acceptable  │
│                                                                         │
│  BREAKING POINTS (Expected Limits):                                     │
│  ─────────────────────────────────────────────────────────────────────  │
│  Products        500,000      → Pagination required                     │
│  Daily sales     10,000       → Archive recommended                     │
│  Cart items      1,000        → Warning displayed                       │
│  Database size   5 GB         → Backup reminder triggered               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.8 Security Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Identify vulnerabilities, validate data protection |
| **Scope** | Authentication, authorization, input validation, data storage |
| **Standards** | OWASP Desktop Application Security |

**Security Test Matrix:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     SECURITY TEST MATRIX                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CATEGORY              TEST                              PRIORITY       │
│  ─────────────────────────────────────────────────────────────────────  │
│  AUTHENTICATION                                                         │
│  ├─ SEC-001  Password hash verification (Argon2)        Critical       │
│  ├─ SEC-002  Failed login attempt limiting              High           │
│  ├─ SEC-003  Session timeout enforcement                High           │
│  └─ SEC-004  Password complexity validation             Medium         │
│                                                                         │
│  AUTHORIZATION                                                          │
│  ├─ SEC-005  Cashier cannot access admin functions      Critical       │
│  ├─ SEC-006  Role-based menu visibility                 High           │
│  └─ SEC-007  Command-level permission checks            Critical       │
│                                                                         │
│  INPUT VALIDATION                                                       │
│  ├─ SEC-008  SQL injection in search fields             Critical       │
│  ├─ SEC-009  XSS prevention in text inputs              High           │
│  └─ SEC-010  Numeric field boundary validation          Medium         │
│                                                                         │
│  DATA PROTECTION                                                        │
│  ├─ SEC-011  Sensitive data not logged                  High           │
│  ├─ SEC-012  Database file permissions                  Medium         │
│  └─ SEC-013  Backup file security                       Medium         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 3.9 Database Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate data integrity, CRUD operations, transactions |
| **Scope** | Schema, constraints, migrations, backup/restore |
| **Database** | SQLite (in-memory for tests, file for E2E) |

**Database Test Categories:**

| Category | Tests |
|----------|-------|
| Schema Validation | Tables created, indexes exist, constraints defined |
| CRUD Operations | Create, read, update, delete for all entities |
| Referential Integrity | Foreign keys enforced, cascade behavior |
| Transaction Handling | Atomicity, rollback on error |
| Migration Scripts | Upgrade preserves data, downgrade works |
| Backup/Restore | Restore produces identical state |

---

### 3.10 Usability Testing (UAT)

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate system meets user expectations |
| **Participants** | Pharmacy staff (owner, cashier) |
| **Method** | Guided task completion |

**UAT Scenarios:**

| ID | Actor | Task | Success Criteria |
|----|-------|------|------------------|
| UAT-001 | Cashier | Complete 10 sales | No assistance needed |
| UAT-002 | Manager | Generate daily report | Understands data |
| UAT-003 | Manager | Add new product | All fields completed |
| UAT-004 | Admin | Create user account | Account functional |
| UAT-005 | Admin | Perform backup | Backup verified |

---

### 3.11 Compatibility Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Ensure application works across target environments |
| **Scope** | Windows versions, screen resolutions, DPI scaling |

**Compatibility Matrix:**

| Environment | Variants | Priority |
|-------------|----------|----------|
| Windows 10 | 21H2, 22H2 | Critical |
| Windows 11 | 22H2, 23H2 | Critical |
| Resolution | 1366x768, 1920x1080, 2560x1440 | High |
| DPI Scaling | 100%, 125%, 150% | High |
| Thermal Printers | Generic ESC/POS | Medium |

---

### 3.12 Installation Testing

| Aspect | Details |
|--------|---------|
| **Purpose** | Validate installation and upgrade process |
| **Scope** | Fresh install, upgrade, uninstall, reinstall |

**Installation Test Cases:**

| ID | Scenario | Expected Result |
|----|----------|-----------------|
| INS-001 | Fresh installation | Completes without errors |
| INS-002 | Upgrade from previous version | Data preserved |
| INS-003 | Uninstallation | Clean removal |
| INS-004 | Reinstallation | Works on same machine |
| INS-005 | Path with spaces | Handles correctly |

---

## 4. Test Environment

### 4.1 Environment Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TEST ENVIRONMENT ARCHITECTURE                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  DEVELOPER LOCAL                                                   │  │
│  │                                                                   │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐               │  │
│  │  │  Unit Tests │  │ Integration │  │    E2E      │               │  │
│  │  │   (watch)   │  │   Tests     │  │   (manual)  │               │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘               │  │
│  │        │                │                │                        │  │
│  │        ▼                ▼                ▼                        │  │
│  │  ┌─────────────────────────────────────────────┐                 │  │
│  │  │           In-Memory SQLite                  │                 │  │
│  │  └─────────────────────────────────────────────┘                 │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  CI/CD PIPELINE                                                    │  │
│  │                                                                   │  │
│  │  Lint ──► Unit ──► Integration ──► Build ──► Smoke ──► E2E       │  │
│  │   │        │            │           │         │         │        │  │
│  │   ▼        ▼            ▼           ▼         ▼         ▼        │  │
│  │  Block   Block       Block       Block     Block    Optional     │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  UAT/STAGING                                                       │  │
│  │                                                                   │  │
│  │  Windows VM + Test Database + Sample Data + Printer Emulator     │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Processor | Intel i3 / AMD Ryzen 3 | Intel i5 / AMD Ryzen 5 |
| RAM | 4 GB | 8 GB |
| Storage | 256 GB SSD | 512 GB SSD |
| Display | 1366x768 | 1920x1080 |

### 4.3 Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| Windows | 10/11 | Target OS |
| Node.js | 18.x LTS | Frontend runtime |
| Rust | 1.70+ | Backend compilation |
| pnpm | Latest | Package management |
| Git | Latest | Version control |

### 4.4 Test Data Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       TEST DATA STRATEGY                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DATA TYPE          SOURCE              VOLUME                          │
│  ─────────────────────────────────────────────────────────────────────  │
│  Seed Data          SQL scripts         50 products, 3 users            │
│  Test Fixtures      JSON files          Per-scenario data               │
│  Generated Data     Faker/Factories     Stress test volumes             │
│                                                                         │
│  DATABASE ISOLATION:                                                    │
│  ─────────────────────────────────────────────────────────────────────  │
│  Unit Tests         In-memory SQLite    Fresh per test                  │
│  Integration        In-memory SQLite    Fresh per suite                 │
│  E2E Tests          File-based SQLite   Reset between runs              │
│  Performance        File-based SQLite   Seeded with volume data         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Test Tools and Frameworks

### 5.1 Technology Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| **Frontend Unit** | Vitest | Test runner, assertions |
| **Component Testing** | React Testing Library | Component interaction |
| **Mocking** | MSW (Mock Service Worker) | API/IPC mocking |
| **E2E** | Playwright | Browser automation |
| **Coverage (TS)** | c8 / Istanbul | Code coverage |
| **Backend Unit** | Cargo test | Rust test runner |
| **Parameterized** | rstest | Data-driven tests |
| **Mocking (Rust)** | mockall | Trait mocking |
| **Coverage (Rust)** | tarpaulin | Code coverage |

### 5.2 Configuration Files

**Frontend (vitest.config.ts):**

```typescript
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
    coverage: {
      provider: 'c8',
      reporter: ['text', 'html', 'lcov'],
      exclude: ['src/test/**', '**/*.d.ts'],
      thresholds: {
        global: { lines: 80, branches: 80, functions: 80, statements: 80 }
      }
    }
  }
});
```

**Backend (Cargo.toml):**

```toml
[dev-dependencies]
rstest = "0.18"
mockall = "0.11"

[[test]]
name = "integration"
path = "tests/integration.rs"
```

### 5.3 Directory Structure

```
pharmacy-pos/
├── src/
│   ├── domain/
│   │   └── entities/
│   │       ├── Product.ts
│   │       ├── Product.test.ts          # Unit tests co-located
│   │       ├── Sale.ts
│   │       └── Sale.test.ts
│   ├── stores/
│   │   ├── cartStore.ts
│   │   └── cartStore.test.ts
│   └── test/
│       ├── setup.ts                     # Test setup
│       ├── fixtures/                    # Test data
│       └── mocks/                       # MSW handlers
│
├── src-tauri/
│   ├── src/
│   │   ├── commands/
│   │   │   ├── mod.rs
│   │   │   └── products.rs              # Includes #[cfg(test)] module
│   │   └── database/
│   │       └── mod.rs                   # Includes test module
│   └── tests/
│       └── integration.rs               # Integration tests
│
├── e2e/
│   ├── playwright.config.ts
│   ├── fixtures/
│   └── specs/
│       ├── checkout.spec.ts
│       ├── inventory.spec.ts
│       ├── auth.spec.ts
│       └── settings.spec.ts
│
└── package.json                         # Test scripts
```

---

## 6. Test Execution

### 6.1 Execution Commands

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TEST EXECUTION COMMANDS                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FRONTEND                                                               │
│  ─────────────────────────────────────────────────────────────────────  │
│  pnpm test                    Run all frontend tests                    │
│  pnpm test:watch              Run tests in watch mode                   │
│  pnpm test:coverage           Run with coverage report                  │
│  pnpm test:ui                 Open Vitest UI                            │
│                                                                         │
│  BACKEND                                                                │
│  ─────────────────────────────────────────────────────────────────────  │
│  cargo test                   Run all Rust tests                        │
│  cargo test -- --nocapture    Run with stdout visible                   │
│  cargo tarpaulin              Run with coverage                         │
│                                                                         │
│  E2E                                                                    │
│  ─────────────────────────────────────────────────────────────────────  │
│  pnpm test:e2e                Run all E2E tests                         │
│  pnpm test:e2e:headed         Run with browser visible                  │
│  pnpm test:e2e:debug          Run in debug mode                         │
│                                                                         │
│  FULL SUITE                                                             │
│  ─────────────────────────────────────────────────────────────────────  │
│  pnpm test:all                Run complete test suite                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CI/CD PIPELINE                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STAGE           TOOLS                 GATE                             │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. LINT         ESLint + Clippy       Errors = Block                   │
│       │                                                                 │
│       ▼                                                                 │
│  2. UNIT         Vitest + Cargo test   < 80% coverage = Block           │
│       │                                                                 │
│       ▼                                                                 │
│  3. INTEGRATION  Vitest + Cargo test   Any failure = Block              │
│       │                                                                 │
│       ▼                                                                 │
│  4. BUILD        Vite + Cargo          Build failure = Block            │
│       │                                                                 │
│       ▼                                                                 │
│  5. SMOKE        Automated checklist   Any failure = Block              │
│       │                                                                 │
│       ▼                                                                 │
│  6. E2E          Playwright            Critical failure = Block         │
│       │                                                                 │
│       ▼                                                                 │
│  7. DEPLOY       Tauri build           Manual approval for production   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Entry and Exit Criteria

### 7.1 Phase Entry Criteria

| Phase | Entry Criteria |
|-------|---------------|
| Unit Testing | Code compiles, linting passes |
| Integration Testing | Unit tests pass (>95%) |
| System Testing | Integration tests pass (>90%) |
| UAT | System tests pass, no critical defects |
| Release | All exit criteria met, UAT sign-off |

### 7.2 Phase Exit Criteria

| Phase | Exit Criteria |
|-------|--------------|
| Unit Testing | 80% coverage, all tests pass |
| Integration Testing | All tests pass, no critical defects |
| System Testing | E2E pass, performance targets met |
| UAT | Stakeholder sign-off |
| Release | Zero critical/high defects |

### 7.3 Quality Gates

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         QUALITY GATES                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  GATE 1: Development Complete                                           │
│  ─────────────────────────────────────────────────────────────────────  │
│  [ ] All unit tests pass                                                │
│  [ ] Code coverage ≥ 80%                                                │
│  [ ] No linting errors                                                  │
│  [ ] Code review approved                                               │
│                                                                         │
│  GATE 2: Integration Complete                                           │
│  ─────────────────────────────────────────────────────────────────────  │
│  [ ] All integration tests pass                                         │
│  [ ] Smoke tests pass                                                   │
│  [ ] No critical defects open                                           │
│                                                                         │
│  GATE 3: System Test Complete                                           │
│  ─────────────────────────────────────────────────────────────────────  │
│  [ ] All E2E tests pass                                                 │
│  [ ] Performance targets met                                            │
│  [ ] Security tests pass                                                │
│  [ ] No high/critical defects open                                      │
│                                                                         │
│  GATE 4: Release Ready                                                  │
│  ─────────────────────────────────────────────────────────────────────  │
│  [ ] UAT sign-off received                                              │
│  [ ] All defects resolved or deferred with approval                     │
│  [ ] Release notes prepared                                             │
│  [ ] Backup procedures verified                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Defect Management

### 8.1 Severity Classification

| Severity | Definition | Example |
|----------|------------|---------|
| **Critical** | System unusable, data loss | Cannot complete sales, DB corruption |
| **High** | Major feature broken | Reports fail, login broken |
| **Medium** | Feature impaired, workaround exists | Search slow, minor calculation error |
| **Low** | Cosmetic, minor inconvenience | UI misalignment, typo |

### 8.2 Priority Classification

| Priority | Response | Resolution Target |
|----------|----------|-------------------|
| **P1 - Urgent** | Immediate | Same day |
| **P2 - High** | < 4 hours | 2 days |
| **P3 - Medium** | < 1 day | 1 week |
| **P4 - Low** | < 1 week | Next release |

### 8.3 Defect Workflow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DEFECT WORKFLOW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────┐    ┌──────────┐    ┌────────────┐    ┌──────────┐         │
│  │   New   │───►│ Assigned │───►│ In Progress│───►│  Fixed   │         │
│  └─────────┘    └──────────┘    └────────────┘    └──────────┘         │
│                      │                                  │               │
│                      ▼                                  ▼               │
│                ┌──────────┐                      ┌──────────┐          │
│                │ Rejected │                      │ Verified │          │
│                └──────────┘                      └──────────┘          │
│                                                       │                │
│                                                       ▼                │
│                                                 ┌──────────┐           │
│                                                 │  Closed  │           │
│                                                 └──────────┘           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Test Coverage by Module

### 9.1 Coverage Matrix

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    TEST COVERAGE BY MODULE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  MODULE            UNIT    INT     E2E     PERF    SEC     PRIORITY    │
│  ─────────────────────────────────────────────────────────────────────  │
│  POS                                                                    │
│  ├─ Product search   ✓       ✓       ✓       ✓       -      Critical   │
│  ├─ Cart management  ✓       ✓       ✓       ✓       -      Critical   │
│  ├─ Sale completion  ✓       ✓       ✓       ✓       -      Critical   │
│  └─ Receipt print    -       ✓       ✓       -       -      High       │
│                                                                         │
│  INVENTORY                                                              │
│  ├─ Product CRUD     ✓       ✓       ✓       -       -      High       │
│  ├─ Stock adjustment ✓       ✓       ✓       -       -      High       │
│  ├─ Low stock alerts ✓       ✓       -       -       -      Medium     │
│  └─ Expiry tracking  ✓       ✓       -       -       -      Medium     │
│                                                                         │
│  REPORTING                                                              │
│  ├─ Daily report     ✓       ✓       ✓       ✓       -      High       │
│  ├─ Monthly report   ✓       ✓       -       ✓       -      Medium     │
│  └─ Export (CSV/PDF) ✓       ✓       ✓       -       -      Medium     │
│                                                                         │
│  USER MANAGEMENT                                                        │
│  ├─ Authentication   ✓       ✓       ✓       -       ✓      Critical   │
│  ├─ Authorization    ✓       ✓       ✓       -       ✓      Critical   │
│  └─ User CRUD        ✓       ✓       -       -       -      High       │
│                                                                         │
│  SYSTEM                                                                 │
│  ├─ Backup/Restore   ✓       ✓       ✓       ✓       -      High       │
│  ├─ Settings         ✓       ✓       ✓       -       -      Medium     │
│  └─ Printer config   -       ✓       ✓       -       -      Medium     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 9.2 Code Coverage Requirements

| Module | Minimum Coverage |
|--------|-----------------|
| Domain Entities | 90% |
| Domain Services | 85% |
| Zustand Stores | 80% |
| UI Components | 70% |
| Rust Commands | 85% |
| Database Operations | 90% |
| Utilities | 80% |

### 9.3 Function ID Traceability Matrix

This matrix maps Function Catalog IDs (see [FUNCTION-CATALOG.md](../function-catalog/FUNCTION-CATALOG.md)) to test requirements.

| Phase | Function Range | Functions | Test Coverage | Priority |
|:-----:|:---------------|:---------:|:--------------|:--------:|
| **0** | F0.1.01 - F0.4.05 | 30 | Unit: All DB functions, Integration: Connection pool | Critical |
| **1** | F1.1.01 - F1.5.15 | 46 | Unit: Hash/validation, Integration: Auth flow, E2E: Login, Security: SEC-001 to SEC-007 | Critical |
| **2** | F2.1.01 - F2.4.09 | 33 | Unit: Stock calculations, Integration: CRUD + alerts, E2E: Inventory mgmt | Critical |
| **3** | F3.1.01 - F3.5.02 | 29 | Unit: Cart/totals, Integration: Checkout flow, E2E: E2E-001, Performance: Cart ops | Critical |
| **4** | F4.1.01 - F4.2.09 | 19 | Integration: Printer detection, E2E: Receipt print | High |
| **5** | F5.1.01 - F5.2.04 | 10 | Integration: Scanner input handling | High |
| **6** | F6.1.01 - F6.4.07 | 28 | Unit: Calculations, Integration: Report queries, E2E: E2E-003, Performance: Report gen | High |
| **7** | F7.1.01 - F7.3.05 | 14 | Unit: Formatting, Integration: Audit write/read | High |
| **8** | F8.1.01 - F8.3.03 | 15 | Unit: Validation, Integration: Settings CRUD, E2E: E2E-006 | High |
| **9** | F9.1.01 - F9.4.06 | 18 | Integration: Backup/restore, E2E: E2E-005, Security: SEC-011 to SEC-013 | Critical |
| **10** | F10.1.01 - F10.3.13 | 30 | Unit: Utilities, Integration: DB maintenance, Stress: ST-001 to ST-007 | Medium |

**Key Function-to-Test Mappings:**

| Function ID | Function Name | Primary Test | Test Reference |
|:------------|:--------------|:-------------|:---------------|
| F1.1.01 | `hashPassword()` | Security | SEC-001 |
| F1.2.05 | `lockAccountAfterFailedAttempts()` | Security | SEC-002 |
| F1.3.07 | `isSessionExpired()` | Security | SEC-003 |
| F1.5.03 | `hasPermission()` | Security | SEC-007 |
| F0.2.01 | `sanitizeInput()` | Security | SEC-008 |
| F3.2.01 | `addToCart()` | E2E | E2E-001 |
| F3.3.05 | `finalizeCheckout()` | E2E | E2E-001 |
| F3.4.01-05 | Session Recovery | E2E | E2E-007 |
| F6.1.01 | `getDailySales()` | E2E | E2E-003 |
| F9.1.02 | `backupDatabase()` | E2E | E2E-005 |
| F9.2.01 | `restoreBackup()` | E2E | E2E-005 |

---

## 10. Risk Management

### 10.1 Testing Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Insufficient coverage | Medium | High | Coverage enforcement in CI |
| Flaky E2E tests | High | Medium | Retry logic, stable selectors |
| Test data inconsistency | Medium | Medium | Automated seed scripts |
| Performance baseline missing | Medium | Medium | Establish baselines early |
| Security gaps | Low | Critical | OWASP checklist in CI |
| Hardware unavailable | Medium | Medium | Mock printers for most tests |

### 10.2 Risk Response Matrix

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      RISK RESPONSE MATRIX                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  IF Critical defect found:                                              │
│  ─────────────────────────────────────────────────────────────────────  │
│  1. Stop feature development immediately                                │
│  2. Assign senior developer                                             │
│  3. Daily status updates until resolved                                 │
│  4. Post-mortem after fix                                               │
│                                                                         │
│  IF Performance targets missed:                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│  1. Profile to identify bottlenecks                                     │
│  2. Prioritize by user impact                                           │
│  3. Establish acceptable thresholds                                     │
│  4. Document limitations if not fixable                                 │
│                                                                         │
│  IF Test coverage drops below threshold:                                │
│  ─────────────────────────────────────────────────────────────────────  │
│  1. Block PR merge                                                      │
│  2. Identify uncovered code paths                                       │
│  3. Add required tests before merge                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Test Decision Records

### TDR-001: Test Pyramid Distribution

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Determining test type distribution |
| **Decision** | 60% Unit, 30% Integration, 10% E2E |
| **Rationale** | Fast feedback, isolated tests, minimize brittleness |
| **Consequences** | More unit tests to write, fewer flaky tests |

### TDR-002: Vitest over Jest

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Selecting frontend test runner |
| **Decision** | Vitest for all frontend tests |
| **Rationale** | Native ESM, Vite integration, faster execution |
| **Consequences** | Aligned with build tooling, modern API |

### TDR-003: In-Memory SQLite for Tests

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Test database strategy |
| **Decision** | In-memory SQLite for unit/integration, file-based for E2E |
| **Rationale** | Fast, isolated, no cleanup needed |
| **Consequences** | Each test starts with clean state |

### TDR-004: Playwright for E2E

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Selecting E2E test framework |
| **Decision** | Playwright for browser automation |
| **Rationale** | Modern API, auto-wait, cross-browser (future-proof) |
| **Consequences** | Learning curve, but reliable tests |

### TDR-005: Co-located Test Files

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Test file organization |
| **Decision** | Place `.test.ts` files next to source files |
| **Rationale** | Easy to find, encourages testing, clear ownership |
| **Consequences** | More files in source directories |

---

## 12. Glossary

| Term | Definition |
|------|------------|
| **Unit Test** | Test of a single function/method in isolation |
| **Integration Test** | Test of multiple components working together |
| **E2E Test** | End-to-end test of complete user workflow |
| **Smoke Test** | Quick sanity check of basic functionality |
| **Regression Test** | Test to ensure changes don't break existing features |
| **Stress Test** | Test to find system limits under extreme load |
| **UAT** | User Acceptance Testing by end users |
| **Code Coverage** | Percentage of code executed by tests |
| **Test Fixture** | Pre-defined data used for testing |
| **Mock** | Simulated object that mimics real behavior |
| **Flaky Test** | Test that sometimes passes and sometimes fails |
| **Test Pyramid** | Strategy with many unit tests, fewer integration, fewest E2E |
| **CI/CD** | Continuous Integration / Continuous Deployment |
| **Quality Gate** | Checkpoint that must pass before proceeding |

---

*This document represents the authoritative test strategy for the Pharmacy POS System. All testing activities should align with the principles and practices defined herein.*

**Document End**
