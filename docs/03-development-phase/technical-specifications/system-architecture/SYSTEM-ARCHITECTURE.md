# Minimal Domain Desktop Architecture (MDDA)

Optimized for Small Teams, Short Timelines, and High-Speed Delivery — The Pharmacy POS System is built on the belief that architecture should enable delivery, not complicate it. With a small team, a short development window, and the need for high-speed velocity, the architecture prioritizes clarity, maintainability, and execution efficiency while preserving correctness and reliability.

---

## Document Control

| Field | Value |
|-------|-------|
| **Document ID** | ARCH-001 |
| **Version** | 1.0 |
| **Status** | Draft |
| **Owner** | John Deniel Dela Peña |
| **Created** | 2025-12-07 |

### Approval Signatures

| Role | Name | Signature |
|------|------|-----------| 
| Project Manager | John Deniel Dela Peña | ✓ |
| Lead Developer | Cris Ivan C. Javen | |
| Lead QA Engineer | Jan Bryle Dionisio | |

---

## 1. Architecture Overview

### 1.1 What is MDDA?

MDDA (Minimal Domain Desktop Architecture) is a deliberately simple architecture optimized for a single-branch, offline, cash-only pharmacy POS system. Simplicity is a feature, not a limitation.

### 1.2 Architecture Identity

| Attribute | Value |
|-----------|-------|
| **Name** | Minimal Domain Desktop Architecture (MDDA) |
| **Type** | Monolithic Desktop Application |
| **Domain Approach** | DDD-Lite (Entity-Centric) |
| **Layering** | 3-Layer (UI → Domain → Infrastructure) |
| **Data Strategy** | Offline-First, Local SQLite |
| **State Management** | Zustand |
| **Deployment** | Single Windows Executable |

### 1.3 Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MDDA QUICK REFERENCE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STACK:        React + Zustand + TypeScript + Tauri + Rust + SQLite    │
│                                                                         │
│  LAYERS:       UI → Domain → Infrastructure                            │
│                                                                         │
│  ENTITIES:     Product, Sale, SaleItem, User, AuditLog, Settings       │
│                                                                         │
│  STATE:        Zustand for UI, SQLite for persistence                  │
│                                                                         │
│  DATA FLOW:    Component → invoke() → Tauri Command → SQLite           │
│                                                                         │
│  PRINCIPLES:   • Entity-centric (logic with data)                      │
│                • Offline-first (no network)                            │
│                • Minimal layers (3 only)                               │
│                • Single context (no boundaries)                        │
│                • Commands over APIs (IPC over HTTP)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.4 Architectural Constraints

| Constraint | Implication |
|------------|-------------|
| Offline-only | No network layer, no sync, no cloud |
| Cash-only | No payment gateway integration |
| Single-branch | No multi-tenant, no data isolation |
| Windows-only | Target Windows 10/11 |
| Hardware-required | USB thermal printer (ESC/POS) and barcode scanner are mandatory |

### 1.5 Out of Scope (Hard Boundaries)

These features are **architecturally excluded**:
- Multi-branch sync
- Cloud backup/sync
- Card/digital payments
- Mobile app
- Third-party API
- E-commerce integration

---

## 2. Architecture Principles

### 2.1 Core Design Principles

| Principle | Description |
|-----------|-------------|
| **Minimal Complexity** | Use only the abstractions necessary to solve the problem |
| **Entity-Centric** | Organize business logic around domain entities, not use cases |
| **Offline-First** | Design for local operation as default, not fallback |
| **Right-Sized** | Architecture proportional to problem complexity |
| **Additive Extension** | Prefer adding new code over modifying existing code |

### 2.2 Right-Sizing Matrix

| Problem Scale | Appropriate Architecture |
|---------------|--------------------------|
| Global e-commerce | Microservices, Event Sourcing, CQRS |
| Multi-branch retail | Modular Monolith, Domain Events |
| **Single-branch pharmacy POS** | **MDDA: Entity-Centric Monolith** |

### 2.3 Why Monolithic?

| Monolith Benefit | Description |
|------------------|-------------|
| Single Deployment | One `.exe` installer, one version |
| Atomic Transactions | No distributed transaction coordination |
| Simple Debugging | Full stack trace in one process |
| Guaranteed Consistency | No eventual consistency puzzles |
| Minimal Latency | In-process calls, not network hops |
| Offline Reliability | No network = no network failures |
| Easy Backup/Restore | Single SQLite file |

### 2.4 Why NOT Microservices?

| Microservices Benefit | Pharmacy POS Reality |
|-----------------------|---------------------|
| Independent team deployment | Single developer/small team |
| Horizontal scaling | Single machine, single user |
| Technology heterogeneity | Uniform stack is an advantage |
| Fault isolation | Single process is more reliable |

**Microservices would add complexity for zero benefit.**

---

## 3. Technology Stack

### 3.1 Stack Overview

| Layer | Technology |
|-------|------------|
| UI | React 18 + TypeScript |
| State | Zustand |
| Styling | Tailwind CSS |
| Desktop Shell | Tauri 1.x |
| Backend | Rust |
| Database | SQLite (rusqlite) |
| Build | Vite |

### 3.2 Technology-Architecture Mapping

| Concept | Technology | Rationale |
|---------|------------|-----------|
| UI Rendering | React 18 | Component model, ecosystem, dev experience |
| UI State | Zustand | Minimal boilerplate, TypeScript-native, ~1KB |
| Styling | Tailwind CSS | Utility-first, no context switching |
| Desktop Shell | Tauri 1.x | 10x smaller than Electron, native Rust |
| Backend Logic | Rust | Memory safety, performance, Tauri integration |
| Data Storage | SQLite (rusqlite) | Embedded, ACID, zero-config |
| IPC Protocol | Tauri Commands | Type-safe, no HTTP overhead |
| Password Hashing | Argon2 | Industry standard for password storage |
| Receipt Printing | ESC/POS | Universal thermal printer protocol |
| Build Tool | Vite | Fast dev server, optimized builds |
| Type Safety | TypeScript | Catch errors at compile time |

### 3.3 Performance Guarantees

| Metric | Target | Critical Threshold | Mechanism |
|--------|--------|-------------------|-----------|
| Application startup | < 3 seconds | < 5 seconds | Tauri (no Chromium bundle) |
| Product search (10K products) | < 100ms | < 500ms | SQLite indexed queries |
| Add item to cart | < 50ms | < 200ms | Zustand in-memory state |
| Complete sale transaction | < 500ms | < 1 second | Optimized SQL transaction |
| Generate daily report | < 2 seconds | < 5 seconds | Indexed date queries |
| Generate monthly report | < 5 seconds | < 10 seconds | Aggregation queries |
| Single database query | < 50ms | < 200ms | Proper indexing |
| Receipt generation | < 500ms | < 1 second | Template rendering |
| Receipt printing | < 3 seconds | < 5 seconds | ESC/POS protocol |
| Network failures | Zero | Zero | Offline-first (no network) |
| Data consistency | 100% | 100% | ACID transactions |

### 3.4 Security Model

| Aspect | Implementation |
|--------|----------------|
| Password storage | Argon2 hashing |
| Session management | Local process-level |
| Data protection | Local SQLite (no network exposure) |
| Role enforcement | Application-level checks |
| Failed login limiting | Lock account after 5 failed attempts (15 min cooldown) |
| Password requirements | Minimum 8 characters |
| Input validation | SQL injection and XSS prevention on all inputs |
| Data logging | Never log passwords or sensitive data |
| File permissions | Database file readable only by application |

### 3.5 User Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: all modules, stock adjustment, delete items, all reports, user management, settings, backup |
| **Pharmacist** | POS operations, inventory view + basic adjustments, all sales reports, prescription validation (future) |
| **Cashier** | POS operations only, view-only inventory, own daily sales summary only |

**Role Assignments:**
- Admin: Pharmacy owner, manager
- Pharmacist: Licensed pharmacist staff (higher trust than cashier)
- Cashier: Daily POS operators (limited permissions)

**Permission Matrix:**

| Feature | Admin | Pharmacist | Cashier |
|---------|:-----:|:----------:|:-------:|
| POS / Sales | ✓ | ✓ | ✓ |
| View Inventory | ✓ | ✓ | ✓ (read-only) |
| Stock Adjustments | ✓ | ✓ (limited) | ✗ |
| Product CRUD | ✓ | ✓ | ✗ |
| Delete Records | ✓ | ✗ | ✗ |
| All Sales Reports | ✓ | ✓ | ✗ |
| Own Sales Summary | ✓ | ✓ | ✓ |
| User Management | ✓ | ✗ | ✗ |
| System Settings | ✓ | ✗ | ✗ |
| Backup/Restore | ✓ | ✗ | ✗ |
| Audit Logs | ✓ | ✓ | ✗ |

**Pharmacist Stock Adjustment Clarification:**
- **Allowed:** Receive goods (increase stock), record damaged/expired items (decrease stock with reason)
- **NOT Allowed:** Delete products, bulk adjustments without reason, modify adjustment history

---

## 4. Layer Architecture

### 4.1 Three-Layer Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           TAURI WINDOW                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                        UI LAYER (React)                           │  │
│  │                                                                   │  │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │  │
│  │   │   Pages     │  │ Components  │  │   Stores    │              │  │
│  │   │             │  │             │  │  (Zustand)  │              │  │
│  │   │ • POSPage   │  │ • ProductCard│ │             │              │  │
│  │   │ • Inventory │  │ • CartList  │  │ • useCart   │              │  │
│  │   │ • Reports   │  │ • SaleModal │  │ • useAuth   │              │  │
│  │   │ • Settings  │  │ • AlertBadge│  │ • useUI     │              │  │
│  │   └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  │                           │                                       │  │
│  └───────────────────────────┼───────────────────────────────────────┘  │
│                              │ imports                                   │
│  ┌───────────────────────────┼───────────────────────────────────────┐  │
│  │                     DOMAIN LAYER (TypeScript)                     │  │
│  │                           │                                       │  │
│  │   ┌─────────────┐  ┌──────┴──────┐  ┌─────────────┐              │  │
│  │   │  Entities   │  │  Services   │  │    Types    │              │  │
│  │   │             │  │             │  │             │              │  │
│  │   │ • Product   │  │ • SaleService│ │ • ProductDTO│              │  │
│  │   │ • Sale      │  │ • StockService│ │ • SaleDTO  │              │  │
│  │   │ • User      │  │ • AuthService│ │ • CartItem │              │  │
│  │   │ • AuditLog  │  │             │  │             │              │  │
│  │   └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  │                           │                                       │  │
│  └───────────────────────────┼───────────────────────────────────────┘  │
│                              │ invoke()                                  │
│  ┌───────────────────────────┼───────────────────────────────────────┐  │
│  │                INFRASTRUCTURE LAYER (Rust/Tauri)                  │  │
│  │                           │                                       │  │
│  │   ┌─────────────┐  ┌──────┴──────┐  ┌─────────────┐              │  │
│  │   │  Commands   │  │   Database  │  │  Hardware   │              │  │
│  │   │             │  │             │  │             │              │  │
│  │   │ #[command]  │  │   SQLite    │  │  Printer    │              │  │
│  │   │ fn get_...  │  │   rusqlite  │  │  (ESC/POS)  │              │  │
│  │   │ fn create_..│  │             │  │             │              │  │
│  │   └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Layer Responsibilities

| Layer | Technology | Contains | Dependencies |
|-------|------------|----------|--------------|
| **UI** | React | Pages, Components, Zustand Stores, Event Handlers | Domain Layer |
| **Domain** | TypeScript | Entities, Business Rules, Services, Types | None (pure logic) |
| **Infrastructure** | Rust/Tauri | Tauri Commands, SQLite, File System, Hardware | OS, Hardware |

### 4.3 Dependency Rule

Dependencies flow **downward only**:
- UI depends on Domain
- Domain depends on nothing
- Infrastructure is invoked through `invoke()` boundary

### 4.4 Directory Structure

```
pharmacy-pos/
├── src/                          # React Frontend (UI Layer)
│   ├── pages/                    # Route-level components
│   │   ├── POSPage.tsx
│   │   ├── InventoryPage.tsx
│   │   ├── ReportsPage.tsx
│   │   ├── SettingsPage.tsx
│   │   └── LoginPage.tsx
│   ├── components/               # Reusable UI components
│   │   ├── common/               # Shared widgets
│   │   ├── pos/                  # POS-specific components
│   │   ├── inventory/            # Inventory components
│   │   └── reports/              # Report components
│   ├── stores/                   # Zustand state stores
│   │   ├── cartStore.ts
│   │   ├── authStore.ts
│   │   └── uiStore.ts
│   ├── domain/                   # Domain Layer
│   │   ├── entities/             # Entity definitions + logic
│   │   │   ├── Product.ts
│   │   │   ├── Sale.ts
│   │   │   ├── User.ts
│   │   │   └── index.ts
│   │   ├── services/             # Domain services
│   │   │   ├── SaleService.ts
│   │   │   ├── StockService.ts
│   │   │   └── index.ts
│   │   └── types/                # Shared type definitions
│   │       └── index.ts
│   ├── infrastructure/           # Frontend infrastructure
│   │   ├── commands.ts           # Tauri invoke wrappers
│   │   └── formatters.ts         # Display formatting
│   ├── App.tsx
│   └── main.tsx
│
├── src-tauri/                    # Rust Backend (Infrastructure Layer)
│   ├── src/
│   │   ├── main.rs               # Tauri entry point
│   │   ├── commands/             # Tauri command handlers
│   │   │   ├── mod.rs
│   │   │   ├── products.rs
│   │   │   ├── sales.rs
│   │   │   ├── inventory.rs
│   │   │   ├── users.rs
│   │   │   └── reports.rs
│   │   ├── database/             # SQLite operations
│   │   │   ├── mod.rs
│   │   │   ├── connection.rs
│   │   │   ├── migrations.rs
│   │   │   └── queries.rs
│   │   ├── models/               # Rust data structures
│   │   │   └── mod.rs
│   │   └── hardware/             # Printer integration
│   │       ├── mod.rs
│   │       └── printer.rs
│   ├── Cargo.toml
│   └── tauri.conf.json
│
└── docs/                         # Documentation
```

---

## 5. Data Flow Architecture

### 5.1 Command Invocation Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USER ACTION                                    │
│                      (Click "Complete Sale")                            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         REACT COMPONENT                                  │
│                                                                         │
│   const handleCompleteSale = async () => {                             │
│     const cart = useCartStore.getState().items;                        │
│     const userId = useAuthStore.getState().user.id;                    │
│                                                                         │
│     const sale = await invoke<Sale>('create_sale', {                   │
│       items: cart,                                                      │
│       userId: userId                                                    │
│     });                                                                 │
│                                                                         │
│     useCartStore.getState().clear();                                   │
│     printReceipt(sale);                                                │
│   }                                                                     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ IPC (Tauri invoke)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         TAURI COMMAND (Rust)                            │
│                                                                         │
│   #[tauri::command]                                                     │
│   fn create_sale(items: Vec<SaleItem>, user_id: i64)                   │
│       -> Result<Sale, String>                                          │
│   {                                                                     │
│       let conn = get_db_connection()?;                                 │
│       conn.execute("BEGIN TRANSACTION", [])?;                          │
│                                                                         │
│       // 1. Create sale record                                         │
│       // 2. Insert sale items                                          │
│       // 3. Update product stock                                       │
│       // 4. Create audit log entry                                     │
│                                                                         │
│       conn.execute("COMMIT", [])?;                                     │
│       Ok(sale)                                                          │
│   }                                                                     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ SQL Transaction
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                            SQLite DATABASE                              │
│                                                                         │
│   BEGIN TRANSACTION;                                                    │
│   INSERT INTO sales (...) VALUES (...);                                │
│   INSERT INTO sale_items (...) VALUES (...);                           │
│   UPDATE products SET stock_qty = stock_qty - ? WHERE id = ?;          │
│   INSERT INTO audit_logs (...) VALUES (...);                           │
│   COMMIT;                                                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ Result
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         RESPONSE PROPAGATION                            │
│                                                                         │
│   SQLite → Rust Command → IPC Response → React Component → UI Update   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Available Commands

| Command | Purpose | Returns |
|---------|---------|---------|
| `get_products` | Fetch all/filtered products | `Vec<Product>` |
| `get_product_by_barcode` | POS barcode lookup | `Option<Product>` |
| `create_sale` | Process complete sale | `Sale` |
| `update_stock` | Adjust inventory | `Product` |
| `get_daily_sales` | Reporting query | `Vec<Sale>` |
| `authenticate_user` | Login verification | `Option<User>` |
| `backup_database` | Export database file | `String` (path) |

### 5.3 State Synchronization Pattern

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  UI State    │      │ Tauri Command│      │   SQLite     │
│  (Zustand)   │      │   (Rust)     │      │   (Disk)     │
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                     │
       │ User modifies cart  │                     │
       ├────────────────────►│                     │
       │ (optimistic update) │                     │
       │                     │ Persist change      │
       │                     ├────────────────────►│
       │                     │                     │
       │                     │ Confirm success     │
       │                     │◄────────────────────┤
       │ Confirm to UI       │                     │
       │◄────────────────────┤                     │
```

**Pattern:** Optimistic Update with Confirmation
- UI updates immediately for responsiveness
- Backend confirms persistence
- On failure: rollback UI state + show error

### 5.4 Session Recovery Pattern

To protect against data loss from unexpected application closure (power outage, crash, accidental close), the system implements automatic session persistence:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SESSION RECOVERY FLOW                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DURING OPERATION (Auto-Save):                                          │
│  ┌─────────────┐      ┌─────────────────┐      ┌─────────────┐         │
│  │   Zustand   │ ───► │  Debounce 500ms │ ───► │   SQLite    │         │
│  │   (Cart)    │      │                 │      │  (sessions) │         │
│  └─────────────┘      └─────────────────┘      └─────────────┘         │
│                                                                         │
│  ON APP RESTART (Recovery Check):                                       │
│  ┌─────────────┐      ┌─────────────────┐      ┌─────────────┐         │
│  │   SQLite    │ ───► │  Pending        │ ───► │  Recovery   │         │
│  │  (sessions) │      │  Session?       │      │  Dialog     │         │
│  └─────────────┘      └─────────────────┘      └─────────────┘         │
│                              │                        │                 │
│                              │ No                     │ User Choice     │
│                              ▼                        ▼                 │
│                        ┌──────────┐           ┌─────────────┐          │
│                        │  Normal  │           │  Restore or │          │
│                        │  Start   │           │  Discard    │          │
│                        └──────────┘           └─────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Sessions Table Schema

```sql
CREATE TABLE sessions (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    session_type TEXT NOT NULL,        -- 'cart', 'form', etc.
    session_data TEXT NOT NULL,        -- JSON blob
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status TEXT DEFAULT 'active',      -- 'active', 'completed', 'abandoned'
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

#### Session Recovery Commands

| Command | Purpose | Returns |
|---------|---------|---------|
| `save_session` | Persist cart/form state (debounced) | `Session` |
| `get_pending_session` | Check for active session on startup | `Option<Session>` |
| `clear_session` | Mark session completed after sale | `()` |
| `abandon_session` | User discards recovered session | `()` |

#### Recovery Behavior

| Scenario | Behavior |
|----------|----------|
| Power loss with cart items | Recovery dialog on restart with cart contents |
| Accidental app close | Same as power loss — cart recoverable |
| Successful sale completion | Session auto-cleared, no recovery needed |
| User clicks "Start Fresh" | Session marked abandoned, cart empty |
| Multiple users on same machine | Each user sees only their own session |

#### Performance Safeguards

| Concern | Mitigation |
|---------|------------|
| Frequent writes | Debounced saves (500ms minimum between writes) |
| Large cart data | JSON storage, compression for carts > 50 items |
| Startup delay | Async session check, non-blocking UI |
| Database bloat | Auto-cleanup abandoned sessions older than 24 hours |

---

## 6. The Eight Pillars of MDDA

### Pillar 1: Entity-Centric Architecture

| Aspect | Approach |
|--------|----------|
| **Definition** | Business logic organized around domain entities |
| **Core Entities** | Product, Sale, SaleItem, User, AuditLog, Settings |
| **Rationale** | Entities are stable; use cases change |
| **Pattern** | `product.reduceStock(qty)` not `stockService.reduce(productId, qty)` |

### Pillar 2: DDD-Lite

| DDD Concept | MDDA Usage |
|-------------|------------|
| Ubiquitous Language | ✓ Same terms in code, UI, conversation |
| Entities | ✓ Core building blocks |
| Value Objects | Selective (Money, Quantity) |
| Domain Services | ✓ Cross-entity operations |
| Repository Pattern | Simplified Tauri wrappers |
| Aggregates | ✗ Overkill for SQLite + single process |
| Domain Events | ✗ No event bus complexity |
| Event Sourcing | ✗ Audit log suffices |

### Pillar 3: Single Bounded Context

```
┌─────────────────────────────────────────────────────┐
│                PHARMACY POS DOMAIN                  │
│                                                     │
│  ┌─────────┐  ┌───────────┐  ┌──────────────────┐  │
│  │   POS   │  │ Inventory │  │    Reporting     │  │
│  │ Module  │  │  Module   │  │     Module       │  │
│  └────┬────┘  └─────┬─────┘  └────────┬─────────┘  │
│       │             │                 │            │
│       └─────────────┼─────────────────┘            │
│                     │                               │
│              ┌──────┴──────┐                       │
│              │   Shared    │                       │
│              │  Entities   │                       │
│              └─────────────┘                       │
└─────────────────────────────────────────────────────┘
```

All modules share the same entity definitions. No translation layers.

### Pillar 4: Minimal 3-Layer

| Layer | Contains | Dependencies |
|-------|----------|--------------|
| UI | Pages, Components, Stores | Domain |
| Domain | Entities, Rules, Services | None |
| Infrastructure | Commands, SQLite, Hardware | OS |

### Pillar 5: Offline-First

| Principle | Implementation |
|-----------|----------------|
| Local-First Data | All data in local SQLite |
| No Network Assumptions | App never waits for network |
| Immediate Consistency | All operations immediately consistent |
| Zero Latency Dependency | Operations complete in local time |

### Pillar 6: SQLite as Authoritative Store

| Capability | SQLite |
|------------|--------|
| Offline operation | Embedded, no server |
| ACID transactions | Full support |
| Performance | 100K+ reads/sec |
| Backup | Copy single file |
| Data integrity | Constraints, FKs |

#### WAL Mode Configuration

The database operates in **Write-Ahead Logging (WAL)** mode for improved concurrency and crash recovery:

| Setting | Value | Purpose |
|---------|-------|---------|
| `PRAGMA journal_mode=WAL` | WAL | Faster writes, better crash recovery |
| `PRAGMA busy_timeout=5000` | 5000ms | Wait up to 5 seconds for locks |
| `PRAGMA foreign_keys=ON` | ON | Enforce referential integrity |

**WAL Implications:**
- **Backup:** Must include both `.db` and `.db-wal` files, OR checkpoint before backup (`PRAGMA wal_checkpoint(TRUNCATE)`)
- **Performance:** Readers don't block writers; concurrent reads during writes
- **Recovery:** Automatic recovery from WAL on startup; no manual intervention needed
- **File structure:** Creates additional files: `pharmacy.db-wal` (write-ahead log) and `pharmacy.db-shm` (shared memory)

#### Audit Logging Transaction Semantics

Audit log writes are **synchronous within the same transaction** as the operation being audited:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  AUDIT LOG TRANSACTION BOUNDARY                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BEGIN TRANSACTION;                                                     │
│      INSERT INTO sales (...);           ← Business operation            │
│      UPDATE products SET stock = ...;   ← Stock update                  │
│      INSERT INTO audit_logs (...);      ← Audit entry (SAME TX)        │
│  COMMIT;                                                                │
│                                                                         │
│  RESULT: Audit log and business operation are ATOMIC                    │
│          - If sale commits, audit log commits                           │
│          - If sale rolls back, audit log rolls back                     │
│          - No orphaned audit entries, no missing entries                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Why synchronous audit logging?**
- Offline system: No queue or message broker overhead
- Compliance: Audit entries must never be lost
- Simplicity: One transaction boundary, no eventual consistency

### Pillar 7: Command-Based Backend

```
┌──────────────────┐                    ┌──────────────────┐
│    React UI      │                    │   Rust Backend   │
│                  │                    │                  │
│  invoke("cmd")───┼───── IPC ─────────►│  #[tauri::command]│
│       │          │                    │  fn cmd() {...}  │
│       │          │◄──── Response ─────┤                  │
│       ▼          │                    │       │          │
│  Update State    │                    │       ▼          │
│                  │                    │   SQLite Query   │
└──────────────────┘                    └──────────────────┘
```

### Pillar 8: Zustand State Management

| State Category | Management | Example |
|----------------|------------|---------|
| Server State | Tauri commands + cache | Products, Sales |
| UI State | Zustand stores | Cart, Modals |
| Form State | React local state | Input values |
| Derived State | Computed in components | Totals |

#### State Ownership Clarification

**Cart State:** Lives in **Zustand** (UI state) as source-of-truth during operation. SQLite `sessions` table provides **crash recovery persistence only** via debounced writes. The cart is NOT queried from SQLite during normal operation — only on app restart to check for abandoned sessions.

```
┌─────────────────────────────────────────────────────────────────────────┐
│  CART STATE OWNERSHIP                                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SOURCE OF TRUTH (Runtime):     Zustand cartStore                       │
│  PERSISTENCE (Recovery):        SQLite sessions table                   │
│                                                                         │
│  Normal Operation:                                                      │
│  ┌──────────┐                                                           │
│  │ cartStore │ ◄──── All reads/writes during POS session               │
│  └──────────┘                                                           │
│       │                                                                 │
│       │ Debounced (500ms)                                               │
│       ▼                                                                 │
│  ┌──────────┐                                                           │
│  │ sessions │ ◄──── Background persistence for crash recovery          │
│  │ (SQLite) │                                                           │
│  └──────────┘                                                           │
│                                                                         │
│  App Restart:                                                           │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐                       │
│  │ sessions │ ───► │ Recovery │ ───► │ cartStore │                      │
│  │ (SQLite) │      │ Dialog   │      │          │                       │
│  └──────────┘      └──────────┘      └──────────┘                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Architecture Decision Records

### ADR-001: Monolithic Architecture

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Choosing system topology |
| **Decision** | Single monolithic desktop application |
| **Rationale** | Single user, offline-only, single deployment target |
| **Consequences** | Simple deployment, easy debugging, cannot scale horizontally (not needed) |

### ADR-002: SQLite Database

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Selecting database engine |
| **Decision** | SQLite with rusqlite driver |
| **Rationale** | Zero config, single-file, embedded, ACID compliant |
| **Consequences** | No network access to data, simpler backup (file copy) |

### ADR-003: Tauri Framework

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Selecting desktop framework |
| **Decision** | Tauri with Rust backend |
| **Rationale** | 10x smaller bundle, lower memory, native performance |
| **Consequences** | Must learn Rust, smaller ecosystem than Electron |

### ADR-004: Zustand State

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Selecting frontend state management |
| **Decision** | Zustand for global state |
| **Rationale** | Minimal boilerplate, ~1KB, intuitive API |
| **Consequences** | Less structured than Redux (acceptable for app size) |

### ADR-005: DDD-Lite

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Determining domain modeling approach |
| **Decision** | Apply DDD selectively (entities, services, ubiquitous language) |
| **Rationale** | Full DDD overhead not justified for stable, well-understood domain |
| **Consequences** | No domain events, easier onboarding |

### ADR-006: Single Bounded Context

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Context** | Determining context boundaries |
| **Decision** | One unified "Pharmacy POS" context |
| **Rationale** | Same team, same definitions, no external integrations |
| **Consequences** | All modules share entities directly |

---

## 8. Extensibility and Boundaries

### 8.1 Extension Effort Spectrum

| Level | Effort | Example |
|-------|--------|---------|
| **Trivial** | Hours | Add field to entity, new validation rule |
| **Easy** | Days | Customer tracking, discount system, supplier management |
| **Moderate** | 1-2 weeks | Returns/refunds, prescription tracking, inventory counts |
| **Significant** | Weeks-month | Multi-user same machine, complex permissions |
| **Boundary** | Rebuild | Cloud sync, card payments, mobile app |

### 8.2 Safe Extensions (Green Zone)

#### Trivial Extensions

| Extension | Implementation | Impact |
|-----------|---------------|--------|
| Add field to entity | Add column + update type | Single entity |
| New validation rule | Add method to entity | Single entity |
| New report query | Add SQL + UI component | Additive only |
| New setting | Add to Settings table | Additive only |

#### Easy Extensions

| Extension | Implementation |
|-----------|---------------|
| Customer tracking | New `Customer` entity + FK on Sale |
| Discount system | New `Discount` entity + `Sale.applyDiscount()` |
| Supplier management | New `Supplier` entity + FK on Product |
| Purchase orders | New `PurchaseOrder` entity |
| Receipt templates | Template engine + Settings |

#### Moderate Extensions

| Extension | Implementation |
|-----------|---------------|
| Returns/Refunds | New `Return` entity + reverse stock logic |
| Prescription tracking | `Prescription` entity + validation rules |
| Employee time tracking | `Shift` entity + clock in/out commands |
| Inventory counts | `InventoryCount` entity + variance reports |

### 8.3 System Operational Limits

These limits have been tested and validated for reliable operation:

| Resource | Tested Limit | Recommended Maximum |
|----------|--------------|---------------------|
| Product catalog | 100,000 items | 50,000 items |
| Daily transactions | 1,000 sales | 500 sales |
| Cart items | 500 items | 100 items |
| Database size | 1 GB | 500 MB |
| Continuous operation | 12 hours | 8 hours (daily restart recommended) |

**Note:** Exceeding recommended limits may result in performance degradation. Reaching tested limits requires pagination, archival, or system upgrades.

### 8.4 Hard Boundaries (Red Zone)

These features are **architecturally excluded**:

| Feature | Why Excluded | Would Require |
|---------|--------------|---------------|
| Multi-branch sync | No network layer | Sync server, conflict resolution |
| Cloud backup | Offline-only design | API layer, cloud infrastructure |
| Card payments | No network, cash-only | Payment gateway, PCI compliance |
| Mobile app | Tauri is desktop-only | Shared backend, React Native |
| Third-party API | No HTTP server | API layer, authentication |

### 8.5 Extension Checklist

Before implementing any extension, verify:

- [ ] Fits within offline-first constraint?
- [ ] Works with single-user assumption?
- [ ] Mostly additive (new files > modified files)?
- [ ] Can test in isolation?
- [ ] Follows existing patterns?
- [ ] Existing features work unchanged?
- [ ] Database migration reversible?

**Warning:** If a feature requires network connectivity, it crosses an architectural boundary and requires a different architecture discussion.

---

## 9. Anti-Patterns

### 9.1 Over-Abstraction

**Avoid:**
```
UserController → UserService → UserRepository → UserRepositoryImpl → UserDAO → Database
```

**Use:**
```
Component → invoke('get_user') → SQLite
```

### 9.2 Premature Generalization

**Avoid:**
```typescript
interface PaymentStrategy { process(amount: Money): Result<Transaction>; }
class CashPaymentStrategy implements PaymentStrategy { ... }
class CardPaymentStrategy implements PaymentStrategy { ... }  // Never used
```

**Use:**
```typescript
// Cash only. No abstraction needed.
function processCashPayment(amount: number, paid: number): number {
  return paid - amount;  // Returns change
}
```

### 9.3 Distributed Patterns (Not Needed)

| Pattern | Status | Reason |
|---------|--------|--------|
| Message queues | ✗ Skip | No async processing needed |
| Event sourcing | ✗ Skip | Audit log suffices |
| CQRS | ✗ Skip | Read/write patterns similar |
| API Gateway | ✗ Skip | No network |
| Circuit breakers | ✗ Skip | No remote calls |

### 9.4 Framework-Driven Design

**Avoid:**
- Organizing code to match framework conventions
- Adding features "because the framework supports it"

**Use:**
- Organize around domain concepts
- Add features based on requirements

---

## 10. Glossary

| Term | Definition |
|------|------------|
| **MDDA** | Minimal Domain Desktop Architecture — this architecture |
| **Entity** | A domain object with identity and business rules |
| **Command** | A Tauri function exposed to the frontend via IPC |
| **IPC** | Inter-Process Communication — Tauri's message passing |
| **DDD-Lite** | Selective application of Domain-Driven Design patterns |
| **Bounded Context** | A boundary within which a domain model is consistent |
| **ACID** | Atomicity, Consistency, Isolation, Durability — database guarantees |
| **Offline-First** | Architecture designed for local operation, not network |
| **ESC/POS** | Standard protocol for thermal receipt printers |
| **Zustand** | Lightweight React state management library |

---

*This document represents the authoritative architectural reference for the Pharmacy POS System. All implementation decisions should align with the principles and patterns defined herein.*

**Document End**
