# Pharmacy POS System

**Offline-first. Local-only. Built to last.**

A pharmacy doesn't stop when the internet goes down. Neither should its software. This system runs entirely on Windows, stores everything in a single SQLite file, and never phones home. When the power comes back, your data is exactly where you left it.

## Module Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                         PHARMACY POS SYSTEM                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │             │  │             │  │             │  │             │    │
│  │     POS     │  │  INVENTORY  │  │   REPORTS   │  │    USERS    │    │
│  │             │  │             │  │             │  │             │    │
│  │  ─────────  │  │  ─────────  │  │  ─────────  │  │  ─────────  │    │
│  │  Barcode    │  │  Products   │  │  Daily      │  │  Auth       │    │
│  │  Cart       │  │  Stock      │  │  Monthly    │  │  Roles      │    │
│  │  Checkout   │  │  Expiry     │  │  Export     │  │  Permissions│    │
│  │  Receipt    │  │  Alerts     │  │  History    │  │  Sessions   │    │
│  │             │  │             │  │             │  │             │    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
│         │                │                │                │           │
│         └────────────────┴────────────────┴────────────────┘           │
│                                   │                                    │
│                          ┌────────┴────────┐                           │
│                          │                 │                           │
│                          │     SYSTEM      │                           │
│                          │                 │                           │
│                          │  ─────────────  │                           │
│                          │  Backup/Restore │                           │
│                          │  Printer Config │                           │
│                          │  Settings       │                           │
│                          │  Database       │                           │
│                          │                 │                           │
│                          └─────────────────┘                           │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

| Module | Purpose |
|--------|---------|
| **POS** | Scan, sell, print receipt. The fundamentals, done right. |
| **Inventory** | Track stock, catch expiries, know when to reorder. |
| **Reports** | See what sold, when, and to whom. Export when needed. |
| **Users** | Admin runs the show. Cashiers run the register. Simple roles, clear boundaries. |
| **System** | Backup your data. Configure your printer. No cloud required. |

### The Stack Philosophy

React for the interface. Rust for the engine. SQLite for the truth. Tauri holds it together.

No microservices. No containers. No Kubernetes. Just one executable that does its job.

---

*This system is deliberately simple. Not because we couldn't make it complex, but because we chose not to. Complexity is not a badge of honor. The best architecture is the one that disappears—where the pharmacist sees only the sale, the stock, the customer in front of them. Everything else is noise.*
