<div align="center">

# Function Catalog
### Pharmacy POS System

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![Status](https://img.shields.io/badge/status-Draft-yellow)
![Functions](https://img.shields.io/badge/functions-272-green)
![Last Updated](https://img.shields.io/badge/updated-December%202025-lightgrey)

*Complete function reference organized by development phase*

</div>

---

## Quick Navigation by Role

| Developer Role | Layer | Go To |
|:---------------|:------|:------|
| **React/TypeScript Developer** | 🟦 Frontend | [Frontend Functions](#-frontend-functions-typescript) |
| **Rust/Tauri Developer** | 🟧 Backend | [Backend Functions](#-backend-functions-rust) |
| **Full-Stack Developer** | 🟪 Bridge | [Cross-Layer Functions](#-cross-layer-functions-ipc-bridge) |

---

## Table of Contents

### By Layer (Recommended)

| Layer | Section | Functions |
|:-----:|:--------|:---------:|
| 🟦 | [Frontend Functions (TypeScript)](#-frontend-functions-typescript) | 81 |
| 🟧 | [Backend Functions (Rust)](#-backend-functions-rust) | 135 |
| 🟪 | [Cross-Layer Functions (IPC Bridge)](#-cross-layer-functions-ipc-bridge) | 46 |

### By Development Phase

| Phase | Section | Functions |
|:-----:|:--------|:---------:|
| 0 | [Project Setup & Foundation](#phase-0-project-setup--foundation) | 30 |
| 1 | [Authentication & User Management](#phase-1-authentication--user-management) | 46 |
| 2 | [Product & Inventory Management](#phase-2-product--inventory-management) | 33 |
| 3 | [POS & Sales Module](#phase-3-pos--sales-module) | 29 |
| 4 | [Receipt & Printing](#phase-4-receipt--printing) | 19 |
| 5 | [Barcode Scanner Integration](#phase-5-barcode-scanner-integration) | 10 |
| 6 | [Reports & Analytics](#phase-6-reports--analytics) | 28 |
| 7 | [Audit Logging](#phase-7-audit-logging) | 14 |
| 8 | [System Settings & Configuration](#phase-8-system-settings--configuration) | 15 |
| 9 | [Backup & Recovery](#phase-9-backup--recovery) | 18 |
| 10 | [System Health & Maintenance](#phase-10-system-health--maintenance) | 30 |
| | [Development Progress](#-development-progress) | **272** |

---

## Legend

### Function ID Format
`FX.Y.ZZ` where X = Phase, Y = Section, ZZ = Function number

**Example:** `F0.1.01` = Phase 0, Section 1, Function 01

### Priority Levels
| Icon | Level | Description |
|:----:|:------|:------------|
| 🔴 | Critical | Must have for MVP |
| 🟠 | High | Important for core functionality |
| 🟡 | Medium | Enhances user experience |
| 🟢 | Low | Nice to have |

### Status Definitions
| Status | Description |
|:-------|:------------|
| Pending | Not started |
| In Progress | Currently being implemented |
| Done | Completed and tested |
| Blocked | Waiting on dependency |

### Layer Indicators

| Icon | Layer | Description | Implemented In |
|:----:|:------|:------------|:---------------|
| 🟦 | Frontend | TypeScript only - runs in React/browser | `src/` TypeScript files |
| 🟧 | Backend | Rust only - Tauri commands | `src-tauri/` Rust files |
| 🟪 | Bridge | TypeScript invokes Rust via IPC | Both layers |

### Tauri Command Naming Convention

All functions that interact with the Rust backend use Tauri's IPC invoke system. The naming convention is:

| Layer | Convention | Example |
|:------|:-----------|:--------|
| **TypeScript (Frontend)** | camelCase | `createProduct()`, `getUser()`, `searchByBarcode()` |
| **Rust (Backend Command)** | snake_case | `create_product`, `get_user`, `search_by_barcode` |

**Conversion Rule:** `camelCase` → `snake_case`
- `createProduct()` → invoke `create_product`
- `getUserById(id)` → invoke `get_user_by_id`
- `validateStockAvailability()` → invoke `validate_stock_availability`

**Frontend-Only Functions** (no Tauri command):
- UI helpers: `formatCurrency()`, `formatDate()`, `showError()`
- Validation: `isValidBarcode()`, `isValidPrice()`, `isRequired()`
- State management: `getCart()`, `clearCart()`, `addToCart()`

**Backend Commands** (Rust `#[tauri::command]`):
- Database operations: `get_products`, `create_sale`, `update_stock`
- Hardware: `detect_printers`, `print_receipt`, `detect_barcode_scanner`
- System: `backup_database`, `restore_backup`, `get_system_status`

---

## 🟦 Frontend Functions (TypeScript)

**Total: 81 functions** - Pure TypeScript, no Tauri invoke calls

These functions run entirely in the browser/React layer. Use directly in components.

### Validators (5 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F0.2.02 | `isValidBarcode(value)` | Validates barcode format: EAN-13, EAN-8, or UPC-A with checksum |
| F0.2.03 | `isValidPrice(value)` | Validates price is positive number with max 2 decimal places |
| F0.2.04 | `isValidQuantity(value)` | Validates quantity is positive integer (1-99999) |
| F0.2.05 | `isRequired(value)` | Checks value is not null, undefined, or empty string |
| F0.2.09 | `isValidEmail(value)` | Validates email format using RFC 5322 regex pattern |

### Formatters (4 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F0.2.06 | `formatCurrency(amount)` | Formats number as Philippine Peso (₱1,234.50) |
| F0.2.07 | `formatDate(date)` | Formats Date object as 'MM/DD/YYYY' string |
| F0.2.08 | `formatDateTime(datetime)` | Formats Date as 'MM/DD/YYYY hh:mm AM/PM' |
| F0.2.10 | `formatQuantity(qty)` | Formats integer quantity with thousand separators |

### Notifications (5 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F0.3.01 | `showError(message)` | Displays red error toast, auto-dismisses after 5 seconds |
| F0.3.02 | `showSuccess(message)` | Displays green success toast, auto-dismisses after 3 seconds |
| F0.3.03 | `showWarning(message)` | Displays yellow warning toast, auto-dismisses after 4 seconds |
| F0.3.04 | `showConfirm(message)` | Displays modal dialog with Yes/No buttons, returns Promise<boolean> |
| F0.3.05 | `dismissNotification()` | Manually closes current toast notification |

### Error Display (2 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F0.4.03 | `handleValidationError(field, msg)` | Displays inline validation error below form field |
| F0.4.05 | `displayErrorNotification(msg)` | Shows error notification with retry option |

### Cart State Management (9 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F3.2.01 | `addToCart(productId, qty)` | Adds product to cart with specified quantity |
| F3.2.02 | `getCart()` | Returns current cart state array of CartItem objects |
| F3.2.03 | `getCartTotal()` | Calculates cart total: subtotal, tax, total |
| F3.2.04 | `updateCartItem(itemId, qty)` | Changes quantity of cart item |
| F3.2.05 | `removeFromCart(itemId)` | Removes single item from cart |
| F3.2.06 | `clearCart()` | Removes all items from cart |
| F3.2.07 | `validateCart()` | Pre-checkout validation: stock, expiry, prices |
| F3.2.09 | `preventNegativeQuantity(qty)` | Guards against negative quantities in cart |
| F3.2.10 | `checkStockThreshold(productId)` | Checks if sale will bring stock below minimum |

### Authorization UI (15 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F1.5.01 | `getRole(userId)` | Returns user's role string: 'admin' or 'cashier' |
| F1.5.02 | `isAdmin(userId)` | Shorthand check if user has admin role |
| F1.5.03 | `hasPermission(userId, action)` | Checks if user's role grants permission for action |
| F1.5.04 | `enforceRole(requiredRole)` | Guard that throws UnauthorizedError if lacking role |
| F1.5.05 | `enforceRoleBasedAccess(role)` | HOC that renders children only if user has role |
| F1.5.06 | `validateCommandPermission(cmd, userId)` | Validates user can execute Tauri command |
| F1.5.07 | `getAdminPermissions()` | Returns full list of admin permissions |
| F1.5.08 | `getCashierPermissions()` | Returns cashier permissions list |
| F1.5.09 | `enforceMenuVisibility()` | Filters navigation menu items based on role |
| F1.5.10 | `restrictAdminOnlyFeatures()` | Disables/hides UI elements requiring admin role |
| F1.5.11 | `restrictStockAdjustments()` | Prevents cashiers from manual stock adjustments |
| F1.5.12 | `restrictDeletion()` | Prevents cashiers from deleting records |
| F1.5.13 | `restrictPriceEditing()` | Prevents cashiers from modifying product prices |
| F1.5.14 | `restrictReportAccess()` | Limits cashier report access to own sales only |
| F1.5.15 | `unlockAccount(username)` | Admin function to manually unlock locked account |

### Session Checks (4 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F1.3.02 | `getSession()` | Retrieves current active session from local storage |
| F1.3.05 | `isSessionValid()` | Checks if current session is valid and not expired |
| F1.3.07 | `isSessionExpired()` | Compares session expiry with current timestamp |
| F1.3.11 | `getSessionTimeout()` | Returns configured session timeout in minutes |

### Alerts Display (2 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F2.3.04 | `showLowStockWarning(product)` | Displays yellow warning toast for low stock |
| F2.4.09 | `showExpiryWarning(product, days)` | Displays orange warning during POS scan for expiring items |

### Report Filters (5 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F6.3.01 | `selectDateRange()` | Opens date picker for report filtering |
| F6.3.02 | `filterReportByCategory()` | Adds category filter to report query |
| F6.3.03 | `filterReportByUser()` | Filters report by cashier or admin |
| F6.3.04 | `sortReportResults()` | Applies column sorting to report data |
| F6.4.07 | `selectExportFormat(format)` | Opens format selection dialog: CSV, PDF, Excel |

### Receipt Format (3 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F4.2.05 | `formatReceipt()` | Applies formatting: center align header, right align prices |
| F4.2.06 | `formatReceiptHeader()` | Formats header: store name, address, phone, transaction ID |
| F4.2.07 | `formatReceiptFooter()` | Formats footer: thank you message, return policy |

### Scanner UI (2 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F5.2.02 | `enableBarcodeScannerMode()` | Activates scanner input capture on POS screen |
| F5.2.03 | `disableBarcodeScannerMode()` | Deactivates scanner capture when leaving POS |

### Misc Helpers (6 functions)

| ID | Function | Description |
|:---|:---------|:------------|
| F7.2.03 | `formatAuditLogDetails()` | Formats JSON details field for display |
| F10.3.09 | `formatTimestamp(datetime)` | Formats datetime for log display |
| F10.3.10 | `isValidCurrency(value)` | Validates currency value format |
| F10.3.11 | `isRequiredFieldPresent(field)` | Checks if form field has value |
| F10.3.12 | `isBoundaryValueValid(val, min, max)` | Range validation helper |
| F10.3.13 | `formatPercentage(value)` | Formats decimal as percentage string |

### Usage Example

```typescript
// Direct use in React components - no invoke needed
const price = formatCurrency(1234.50);  // "₱1,234.50"
const isValid = isValidBarcode("4806512345678");  // true
showSuccess("Sale completed!");
```

---

## 🟧 Backend Functions (Rust)

**Total: 135 functions** - Rust `#[tauri::command]` implementations

These functions are implemented in Rust and called via `invoke()`. They handle database, hardware, and system operations.

### Database Core (10 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F0.1.01 | `initializeDatabase()` | `initialize_database` | Creates SQLite database file and schema on first launch |
| F0.1.02 | `createDatabaseSchema()` | `create_database_schema` | Executes CREATE TABLE statements for all entities |
| F0.1.03 | `runMigrations()` | `run_migrations` | Applies pending database migrations sequentially |
| F0.1.04 | `openDatabaseConnection()` | `open_database_connection` | Opens SQLite connection pool with WAL mode |
| F0.1.05 | `closeDatabaseConnection()` | `close_database_connection` | Gracefully closes all active connections |
| F0.1.06 | `executeDatabaseQuery()` | `execute_database_query` | Executes parameterized SQL query |
| F0.1.07 | `beginTransaction()` | `begin_transaction` | Starts ACID transaction for multi-statement ops |
| F0.1.08 | `commitTransaction()` | `commit_transaction` | Commits all changes within transaction |
| F0.1.09 | `rollbackTransaction()` | `rollback_transaction` | Reverts all changes within transaction |
| F0.1.10 | `getConnectionStatus()` | `get_connection_status` | Returns current database connection state |

### Password & Authentication (11 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F1.1.01 | `hashPassword(password)` | `hash_password` | Generates Argon2id hash with salt |
| F1.1.02 | `validatePassword(plain, hash)` | `validate_password` | Compares plaintext against stored hash |
| F1.1.03 | `validateCredentials()` | `validate_credentials` | Orchestrates login: fetch user, validate hash |
| F1.1.04 | `requireMinimumPassword(len)` | `require_minimum_password` | Enforces password policy |
| F1.2.01 | `login(username, password)` | `login` | Main authentication entry point |
| F1.2.02 | `logout()` | `logout` | Ends current session, clears tokens |
| F1.2.03 | `authenticateUser()` | `authenticate_user` | Low-level authentication logic |
| F1.2.04 | `trackFailedLogin(username)` | `track_failed_login` | Increments failed_attempts counter |
| F1.2.05 | `lockAccountAfterFailedAttempts()` | `lock_account_after_failed_attempts` | Locks account after 5 failures |
| F1.2.06 | `resetAccountLockout()` | `reset_account_lockout` | Clears failed_attempts counter |
| F1.2.07 | `isAccountLocked(username)` | `is_account_locked` | Checks if account is currently locked |

### Session Database (7 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F1.3.01 | `createSession(userId)` | `create_session` | Creates new session record with token |
| F1.3.03 | `generateSessionToken()` | `generate_session_token` | Generates 256-bit random token |
| F1.3.04 | `validateSessionToken()` | `validate_session_token` | Verifies session exists and not expired |
| F1.3.06 | `endSession()` | `end_session` | Deletes session from database |
| F1.3.08 | `refreshSession()` | `refresh_session` | Extends session expiry by 8 hours |
| F1.3.09 | `saveSessionToDatabase()` | `save_session_to_database` | Persists session state for crash recovery |
| F1.3.10 | `restoreSessionOnRestart()` | `restore_session_on_restart` | Recovers session after app crash |

### User CRUD (9 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F1.4.01 | `createUser(data)` | `create_user` | Creates new user account |
| F1.4.02 | `getUser(id)` | `get_user` | Fetches single user by ID |
| F1.4.03 | `getUsers()` | `get_users` | Returns array of all users |
| F1.4.04 | `assignRole(id, role)` | `assign_role` | Updates user's role |
| F1.4.05 | `updateUser(id, data)` | `update_user` | Updates user profile |
| F1.4.06 | `deleteUser(id)` | `delete_user` | Permanently deletes user |
| F1.4.07 | `changePassword(id, old, new)` | `change_password` | User self-service password change |
| F1.4.08 | `resetPassword(id, new)` | `reset_password` | Admin password reset |
| F1.4.09 | `deactivateUser(id)` | `deactivate_user` | Soft-disables user account |

### Product CRUD (7 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F2.1.01 | `createProduct(data)` | `create_product` | Creates new product |
| F2.1.02 | `getProduct(id)` | `get_product` | Fetches single product by ID |
| F2.1.03 | `getProducts(filters?)` | `get_products` | Returns paginated product list |
| F2.1.04 | `searchProducts(query)` | `search_products` | Full-text search across products |
| F2.1.05 | `updateProduct(id, data)` | `update_product` | Updates product details |
| F2.1.07 | `deleteProduct(id)` | `delete_product` | Permanently removes product |
| F2.1.08 | `archiveProduct(id)` | `archive_product` | Soft-deletes product |

### Stock Management (10 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F2.2.01 | `getStockLevel(productId)` | `get_stock_level` | Returns current stock quantity |
| F2.2.02 | `adjustStock(id, qty, reason)` | `adjust_stock` | Creates stock adjustment record |
| F2.2.03 | `setStock(id, qty)` | `set_stock` | Sets absolute stock quantity |
| F2.2.04 | `increaseStock(id, qty, reason)` | `increase_stock` | Adds quantity to stock |
| F2.2.05 | `checkAvailability(id, qty)` | `check_availability` | Verifies requested quantity available |
| F2.2.06 | `decreaseStock(id, qty, reason)` | `decrease_stock` | Reduces stock quantity |
| F2.2.07 | `reserveStock(id, qty)` | `reserve_stock` | Temporarily holds stock for sale |
| F2.2.08 | `releaseReservation(id)` | `release_reservation` | Cancels stock reservation |
| F2.2.09 | `correctStockVariance()` | `correct_stock_variance` | Reconciles physical vs system count |
| F2.2.10 | `performStockCount()` | `perform_stock_count` | Initiates physical inventory process |

### Expiry Tracking (8 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F2.4.01 | `recordExpiryDate(productId, date)` | `record_expiry_date` | Records batch expiry date |
| F2.4.02 | `isExpired(productId)` | `is_expired` | Checks if any batch has passed expiry |
| F2.4.03 | `preventSaleOfExpiredItems()` | `prevent_sale_of_expired_items` | Blocks expired products from cart |
| F2.4.04 | `trackExpiryDates()` | `track_expiry_dates` | Background job scanning all products |
| F2.4.05 | `isExpiringSoon(productId)` | `is_expiring_soon` | Checks if product expires within 30 days |
| F2.4.06 | `getExpiringProducts(days)` | `get_expiring_products` | Returns products expiring within N days |
| F2.4.07 | `getExpiredProducts()` | `get_expired_products` | Returns all expired stock |
| F2.4.08 | `removeExpiredFromInventory(id)` | `remove_expired_from_inventory` | Deducts expired batch from stock |

### Sales Processing (6 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F3.3.01 | `calculateTotal()` | `calculate_total` | Computes final sale amount |
| F3.3.02 | `calculateChange(paid)` | `calculate_change` | Computes change due |
| F3.3.04 | `processCashPayment(amount, paid)` | `process_cash_payment` | Records cash payment |
| F3.3.06 | `completeSale(items, userId)` | `complete_sale` | Creates sale record in database |
| F3.3.07 | `deductStock(items)` | `deduct_stock` | Bulk stock reduction for sold items |
| F3.3.08 | `calculateTax()` | `calculate_tax` | Computes tax amount based on settings |

### Session Recovery (5 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F3.4.01 | `saveCartSession()` | `save_cart_session` | Persists cart to database for recovery |
| F3.4.02 | `getPendingSession()` | `get_pending_session` | Checks for abandoned cart |
| F3.4.03 | `recoverSession(sessionId)` | `recover_session` | Restores cart from saved session |
| F3.4.04 | `abandonSession()` | `abandon_session` | Discards saved cart session |
| F3.4.05 | `discardSession(sessionId)` | `discard_session` | Deletes specific cart session |

### Printer Hardware (8 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F4.1.01 | `detectPrinters()` | `detect_printers` | Scans for USB thermal printers |
| F4.1.02 | `selectPrinter(deviceId)` | `select_printer` | Sets active printer by device ID |
| F4.1.03 | `configureESCPOS()` | `configure_escpos` | Initializes ESC/POS command set |
| F4.1.05 | `testPrinter()` | `test_printer` | Prints test page |
| F4.1.06 | `testPrinterConnection()` | `test_printer_connection` | Lightweight connectivity check |
| F4.1.07 | `getPrinterStatus()` | `get_printer_status` | Returns current printer state |
| F4.1.08 | `validatePrinterConfig()` | `validate_printer_config` | Validates saved printer configuration |
| F4.2.04 | `sendPrintCommand(receipt)` | `send_print_command` | Low-level print command |

### Scanner Hardware (4 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F5.1.01 | `initializeBarcodeScanner()` | `initialize_barcode_scanner` | Sets up scanner input listener |
| F5.1.02 | `detectBarcodeScanner()` | `detect_barcode_scanner` | Scans USB ports for scanners |
| F5.1.05 | `getScannerStatus()` | `get_scanner_status` | Returns scanner state |
| F5.1.06 | `calibrateBarcode()` | `calibrate_barcode` | Adjusts scanner settings |

### Sales Reports (8 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F6.1.01 | `getDailySales(date)` | `get_daily_sales` | Returns sales summary for specific date |
| F6.1.02 | `getMonthlySales(month, year)` | `get_monthly_sales` | Returns monthly sales summary |
| F6.1.03 | `getTransactionCount(range)` | `get_transaction_count` | Returns number of transactions |
| F6.1.04 | `getSalesTransactionLog(range)` | `get_sales_transaction_log` | Returns detailed transaction list |
| F6.1.05 | `getTopProducts(limit, range)` | `get_top_products` | Returns best-selling products |
| F6.1.06 | `getSalesByCategory(range)` | `get_sales_by_category` | Groups sales by product category |
| F6.1.07 | `getAverageTransaction(range)` | `get_average_transaction` | Calculates mean transaction value |
| F6.1.08 | `getSalesByTimeOfDay(range)` | `get_sales_by_time_of_day` | Groups transactions by hour |

### Inventory Reports (9 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F6.2.01 | `getLowStockReport()` | `get_low_stock_report` | Returns products below threshold |
| F6.2.02 | `getExpiryReport(days)` | `get_expiry_report` | Returns products expiring within N days |
| F6.2.03 | `getExpiredItemsReport()` | `get_expired_items_report` | Returns all expired stock |
| F6.2.04 | `generateExpiredItemsReport()` | `generate_expired_items_report` | Creates formatted expiry report |
| F6.2.05 | `getFullInventory()` | `get_full_inventory` | Complete stock snapshot |
| F6.2.06 | `getInventoryValue()` | `get_inventory_value` | Calculates total inventory value |
| F6.2.07 | `getInventoryAdjustmentLog(range)` | `get_inventory_adjustment_log` | Returns stock adjustment history |
| F6.2.08 | `getSlowMovingItems()` | `get_slow_moving_items` | Identifies low sales velocity products |
| F6.2.09 | `getStockAgeReport()` | `get_stock_age_report` | Groups inventory by age |

### Export (6 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F6.4.01 | `exportToCSV(data, filename)` | `export_to_csv` | Exports report data to CSV file |
| F6.4.02 | `exportToPDF(data, filename)` | `export_to_pdf` | Generates PDF report |
| F6.4.03 | `exportDailySalesAsCSV()` | `export_daily_sales_as_csv` | Quick export of daily sales |
| F6.4.04 | `exportInventoryAsCSV()` | `export_inventory_as_csv` | Exports full inventory list |
| F6.4.05 | `downloadExport(fileId)` | `download_export` | Triggers browser download |
| F6.4.06 | `exportAuditLogsAsCSV()` | `export_audit_logs_as_csv` | Exports audit trail to CSV |

### Audit Logging (11 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F7.1.01 | `createAuditEntry(action, details)` | `create_audit_entry` | Creates audit log record |
| F7.1.02 | `getAuditLogs(filters?)` | `get_audit_logs` | Retrieves audit log entries |
| F7.1.03 | `getLoginHistory(userId?)` | `get_login_history` | Returns login/logout events |
| F7.1.04 | `getStockAdjustments(range)` | `get_stock_adjustments` | Returns inventory adjustment entries |
| F7.1.05 | `getUserActivityLog(userId, range)` | `get_user_activity_log` | Returns all actions by user |
| F7.1.06 | `archiveOldAuditLogs()` | `archive_old_audit_logs` | Moves old logs to archive |
| F7.3.01 | `enableAuditLogging()` | `enable_audit_logging` | Activates audit logging system |
| F7.3.02 | `logSystemEvent(type, details)` | `log_system_event` | Records system-level events |
| F7.3.03 | `logApplicationStartup()` | `log_application_startup` | Creates entry on app launch |
| F7.3.04 | `logApplicationShutdown()` | `log_application_shutdown` | Creates entry on app close |
| F7.3.05 | `rotateLogFiles()` | `rotate_log_files` | Archives old log files |

### Settings (12 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F8.1.01 | `loadSettings()` | `load_settings` | Reads all settings from database |
| F8.1.02 | `getSettings()` | `get_settings` | Returns current settings object |
| F8.1.03 | `updateSetting(key, value)` | `update_setting` | Updates single setting |
| F8.1.05 | `setLowStockThreshold(value)` | `set_low_stock_threshold` | Updates global threshold |
| F8.1.06 | `setSessionTimeout(minutes)` | `set_session_timeout` | Sets session timeout duration |
| F8.2.01 | `getStoreProfile()` | `get_store_profile` | Returns store information |
| F8.2.02 | `updateStoreProfile(data)` | `update_store_profile` | Updates store information |
| F8.2.04 | `setReceiptHeader(text)` | `set_receipt_header` | Sets custom receipt header |
| F8.2.05 | `setReceiptFooter(text)` | `set_receipt_footer` | Sets custom receipt footer |
| F8.3.01 | `configurePrinterWidth(mm)` | `configure_printer_width` | Sets receipt paper width |
| F8.3.02 | `setPrinterPageWidth(mm)` | `set_printer_page_width` | Alias for configurePrinterWidth |
| F8.3.03 | `setPrintTimeout(ms)` | `set_print_timeout` | Sets max wait time for print job |

### Backup & Restore (12 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F9.1.01 | `createBackup(destination)` | `create_backup` | Creates SQLite database backup |
| F9.1.02 | `backupDatabase(destination)` | `backup_database` | Full backup with timestamp |
| F9.1.03 | `exportDatabaseToUSB()` | `export_database_to_usb` | Copies backup to removable media |
| F9.1.05 | `listBackups()` | `list_backups` | Scans backup directory |
| F9.1.06 | `verifyBackupIntegrity(file)` | `verify_backup_integrity` | Validates backup file |
| F9.1.07 | `deleteBackup(backupId)` | `delete_backup` | Removes backup file |
| F9.1.08 | `deleteOldBackups(daysOld)` | `delete_old_backups` | Removes backups older than N days |
| F9.2.01 | `restoreBackup(file)` | `restore_backup` | Restores database from backup |
| F9.2.02 | `importDatabaseFromUSB()` | `import_database_from_usb` | Imports backup from USB |
| F9.3.01 | `scheduleAutoBackup(interval)` | `schedule_auto_backup` | Sets automatic backup schedule |
| F9.3.02 | `autoBackupOnSchedule()` | `auto_backup_on_schedule` | Background backup task |

### Security (6 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F9.4.01 | `encryptSensitiveData()` | `encrypt_sensitive_data` | Ensures passwords are hashed |
| F9.4.02 | `neverLogPasswords()` | `never_log_passwords` | Filters passwords from logging |
| F9.4.03 | `validateInputData()` | `validate_input_data` | Sanitizes all database inputs |
| F9.4.04 | `validateUserInput(input)` | `validate_user_input` | Strips HTML/script tags |
| F9.4.05 | `securizeBackupFiles()` | `securize_backup_files` | Sets restrictive file permissions |
| F9.4.06 | `setDatabaseFilePermissions()` | `set_database_file_permissions` | Restricts database file access |

### Maintenance (26 functions)

| ID | Function | Rust Command | Description |
|:---|:---------|:-------------|:------------|
| F10.1.01 | `getSystemStatus()` | `get_system_status` | Returns overall system health |
| F10.1.02 | `getDatabaseStatus()` | `get_database_status` | Returns database connection state |
| F10.1.03 | `getDatabaseFileSize()` | `get_database_file_size` | Returns SQLite file size |
| F10.1.04 | `getSystemEventLog()` | `get_system_event_log` | Returns recent system events |
| F10.1.05 | `getMemoryUsage()` | `get_memory_usage` | Returns app memory consumption |
| F10.1.06 | `checkDiskSpace()` | `check_disk_space` | Returns available disk space |
| F10.1.07 | `monitorApplicationHealth()` | `monitor_application_health` | Background health tracking |
| F10.1.08 | `generateSystemReport()` | `generate_system_report` | Creates diagnostic report |
| F10.2.01 | `repairDatabase()` | `repair_database` | Attempts to recover corrupted DB |
| F10.2.02 | `checkDatabaseIntegrity()` | `check_database_integrity` | Runs SQLite integrity_check |
| F10.2.03 | `checkForDataCorruption()` | `check_for_data_corruption` | Scans for data anomalies |
| F10.2.04 | `optimizeDatabase()` | `optimize_database` | Runs VACUUM and REINDEX |
| F10.2.05 | `rebuildIndexes()` | `rebuild_indexes` | Drops and recreates indices |
| F10.2.06 | `compactDatabase()` | `compact_database` | Runs VACUUM to reduce size |
| F10.2.07 | `validateDataIntegrity()` | `validate_data_integrity` | Checks foreign key relationships |
| F10.2.08 | `archiveOldData()` | `archive_old_data` | Moves historical data to archive |
| F10.2.09 | `monitorDatabasePerformance()` | `monitor_database_performance` | Tracks query execution times |
| F10.3.01 | `handleAuthenticationError()` | `handle_authentication_error` | Centralizes auth error handling |
| F10.3.02 | `handleAuthorizationError()` | `handle_authorization_error` | Handles permission denied errors |
| F10.3.03 | `cleanupAbandonedSessions()` | `cleanup_abandoned_sessions` | Removes expired session records |
| F10.3.04 | `cleanupExpiredLogins()` | `cleanup_expired_logins` | Removes old login attempt records |
| F10.3.05 | `wipeTemporaryFiles()` | `wipe_temporary_files` | Deletes temp files |
| F10.3.06 | `retryFailedOperation(op, max)` | `retry_failed_operation` | Generic retry wrapper |
| F10.3.07 | `handleNetworkError(error)` | `handle_network_error` | Handles offline scenarios |
| F10.3.08 | `queueNotification(msg, priority)` | `queue_notification` | Queues multiple notifications |

### Usage Example

```typescript
// Call via Tauri invoke - executes in Rust
import { invoke } from '@tauri-apps/api/tauri';

const products = await invoke('get_products', { filters: {} });
const sale = await invoke('complete_sale', { items, userId });
await invoke('backup_database', { destination: '/backups' });
```

---

## 🟪 Cross-Layer Functions (IPC Bridge)

**Total: 46 functions** - TypeScript orchestrates, Rust executes

These functions coordinate between layers. TypeScript initiates the action, Rust performs the heavy lifting.

### Input Sanitization (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F0.2.01 | `sanitizeInput(value)` | 🟦 TS validates input → 🟧 Rust sanitizes for DB → 🟦 TS receives safe string |

### Error Handling (3 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F0.4.01 | `handleDatabaseError(error)` | 🟦 TS catches exception → 🟧 Rust logs to file → 🟦 TS displays user message |
| F0.4.02 | `rollbackOnError(transaction)` | 🟦 TS detects error → 🟧 Rust rolls back transaction → 🟦 TS confirms rollback |
| F0.4.04 | `logErrorToFile(error)` | 🟦 TS captures error → 🟧 Rust writes to logs/error.log → 🟦 TS continues |

### Authentication (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F1.2.03 | `authenticateUser(username, password)` | 🟦 TS sends credentials → 🟧 Rust validates hash → 🟦 TS stores session token |

### Product Validation (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F2.1.06 | `validateProductData()` | 🟦 TS validates form → 🟧 Rust checks barcode uniqueness → 🟦 TS shows result |

### Stock Checks (5 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F2.3.01 | `isLowStock(productId)` | 🟦 TS requests check → 🟧 Rust compares stock vs threshold → 🟦 TS displays alert |
| F2.3.02 | `getLowStockProducts()` | 🟦 TS requests list → 🟧 Rust queries all low stock → 🟦 TS renders dashboard |
| F2.3.03 | `generateLowStockAlert()` | 🟧 Rust detects low stock after sale → 🟦 TS shows notification |
| F2.3.05 | `getMinimumThreshold(productId)` | 🟦 TS requests threshold → 🟧 Rust returns product/global setting → 🟦 TS uses value |
| F2.3.06 | `getReorderPoint(productId)` | 🟦 TS requests suggestion → 🟧 Rust calculates based on sales → 🟦 TS displays |

### Expiry Checks (2 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F2.4.04 | `trackExpiryDates()` | 🟧 Rust scans all products daily → 🟧 Rust flags expiring items → 🟦 TS displays warnings |
| F2.4.05 | `isExpiringSoon(productId)` | 🟦 TS requests check → 🟧 Rust checks expiry date → 🟦 TS shows warning if < 30 days |

### Barcode Lookup (4 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F3.1.01 | `searchByBarcode(barcode)` | 🟦 TS receives scan → 🟧 Rust queries product → 🟦 TS adds to cart |
| F3.1.02 | `searchByName(query)` | 🟦 TS gets user input → 🟧 Rust searches products → 🟦 TS displays results |
| F3.1.03 | `getProduct(productId)` | 🟦 TS requests details → 🟧 Rust fetches from DB → 🟦 TS displays in cart |
| F3.1.04 | `validateBarcode(barcode)` | 🟦 TS receives input → 🟧 Rust validates format → 🟦 TS proceeds or shows error |

### Stock Validation (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F3.2.08 | `validateStockAvailability(id, qty)` | 🟦 TS requests validation → 🟧 Rust checks stock → 🟦 TS blocks checkout if unavailable |

### Checkout (2 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F3.3.03 | `validatePayment(amount)` | 🟦 TS sends payment → 🟧 Rust verifies amount ≥ total → 🟦 TS proceeds or blocks |
| F3.3.05 | `finalizeCheckout()` | 🟦 TS orchestrates → 🟧 Rust processes sale + deducts stock → 🟦 TS shows receipt |

### Daily Summary (2 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F3.5.01 | `getDailySalesSummary(userId?)` | 🟦 TS requests summary → 🟧 Rust aggregates today's sales → 🟦 TS displays metrics |
| F3.5.02 | `getDailyRevenue()` | 🟦 TS requests revenue → 🟧 Rust sums completed sales → 🟦 TS shows total |

### Receipt Print (4 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F4.2.01 | `generateReceipt(sale)` | 🟦 TS passes sale data → 🟧 Rust formats receipt → 🟦 TS receives receipt object |
| F4.2.02 | `generateReceiptContent(sale)` | 🟦 TS requests content → 🟧 Rust builds text → 🟦 TS displays preview |
| F4.2.03 | `printReceipt(sale)` | 🟦 TS triggers print → 🟧 Rust sends to printer → 🟦 TS shows status |
| F4.2.08 | `verifyPrinterConnection()` | 🟦 TS checks before print → 🟧 Rust polls printer → 🟦 TS proceeds or warns |

### Printer Errors (3 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F4.1.09 | `handlePrinterOfflineError()` | 🟧 Rust detects offline → 🟦 TS displays error → 🟦 TS offers retry |
| F4.1.10 | `calibratePrinter()` | 🟦 TS initiates calibration → 🟧 Rust runs routine → 🟦 TS shows progress |
| F4.2.09 | `handlePrinterError(error)` | 🟧 Rust detects failure → 🟦 TS shows specific error → 🟦 TS offers reprint |

### Scanner Input (4 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F5.2.01 | `handleScannerInput(barcode)` | Hardware → 🟧 Rust captures → 🟦 TS adds to cart |
| F5.1.03 | `testScanner()` | 🟦 TS prompts scan → Hardware → 🟧 Rust validates → 🟦 TS shows result |
| F5.1.04 | `testScannerConnection()` | 🟦 TS requests check → 🟧 Rust checks HID device → 🟦 TS displays status |
| F5.2.04 | `handleScannerOfflineError()` | 🟧 Rust detects disconnect → 🟦 TS shows warning → 🟦 TS shows reconnection steps |

### Audit Display (3 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F7.1.02 | `getAuditLogs(filters?)` | 🟦 TS sends filters → 🟧 Rust queries logs → 🟦 TS renders table |
| F7.2.01 | `filterAuditLogsByDateRange(start, end)` | 🟦 TS selects dates → 🟧 Rust filters → 🟦 TS updates display |
| F7.2.02 | `filterAuditLogsByAction(type)` | 🟦 TS selects action → 🟧 Rust filters → 🟦 TS updates display |

### Settings UI (3 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F8.1.04 | `getDefaultThreshold()` | 🟦 TS requests setting → 🟧 Rust returns value → 🟦 TS populates form |
| F8.1.07 | `enableDisableFeature(name, enabled)` | 🟦 TS toggles switch → 🟧 Rust persists → 🟦 TS updates UI |
| F8.2.03 | `validateStoreProfile()` | 🟦 TS validates form → 🟧 Rust checks required fields → 🟦 TS shows errors |

### Backup UI (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F9.1.04 | `selectBackupDestination()` | 🟦 TS opens folder picker → User selects → 🟧 Rust validates permissions → 🟦 TS receives path |

### Import (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F9.2.02 | `importDatabaseFromUSB()` | 🟦 TS shows file picker → User selects → 🟧 Rust imports → 🟦 TS restarts app |

### System Report (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F10.1.08 | `generateSystemReport()` | 🟦 TS requests report → 🟧 Rust gathers diagnostics → 🟦 TS formats & downloads |

### Error Recovery (2 functions)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F10.3.06 | `retryFailedOperation(op, max)` | 🟦 TS catches error → 🟧 Rust retries with backoff → 🟦 TS shows result |
| F10.3.07 | `handleNetworkError(error)` | 🟦 TS detects offline → 🟧 Rust queues operations → 🟦 TS shows offline indicator |

### Temp Cleanup (1 function)

| ID | Function | Data Flow |
|:---|:---------|:----------|
| F10.3.05 | `wipeTemporaryFiles()` | 🟦 TS triggers on shutdown → 🟧 Rust deletes temp files → App closes |

### Usage Example

```typescript
// Cross-layer: TypeScript orchestrates, Rust executes
async function finalizeCheckout() {
  // 1. TS validates cart locally
  const validation = validateCart();  // 🟦 Frontend
  if (!validation.valid) return;

  // 2. Rust checks stock availability
  const available = await invoke('validate_stock_availability', { items });  // 🟧 Backend
  if (!available) { showError("Stock unavailable"); return; }

  // 3. Rust processes sale
  const sale = await invoke('complete_sale', { items, userId });  // 🟧 Backend

  // 4. Rust prints receipt
  await invoke('print_receipt', { sale });  // 🟧 Backend

  // 5. TS shows success
  showSuccess("Sale completed!");  // 🟦 Frontend
  clearCart();  // 🟦 Frontend
}
```

---

## Phase 0: Project Setup & Foundation
![Phase](https://img.shields.io/badge/Phase-0-blue) ![Functions](https://img.shields.io/badge/Functions-30-green) ![Priority](https://img.shields.io/badge/Priority-Critical-red)

> Tauri + React + SQLite scaffolding, utilities, and base infrastructure

### 0.1 Database Foundation
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F0.1.01 | `initializeDatabase()` | Creates SQLite database file and schema on first app launch. Called once during initial setup. Returns `Promise<boolean>` indicating success. | 🔴 Critical | Pending | | |
| F0.1.02 | `createDatabaseSchema()` | Executes CREATE TABLE statements for all entities (users, products, sales, audit_logs, settings). Uses migrations table to track schema version. | 🔴 Critical | Pending | | |
| F0.1.03 | `runMigrations()` | Applies pending database migrations sequentially. Compares current version against migration files. Rolls back on failure. Returns migration count. | 🔴 Critical | Pending | | |
| F0.1.04 | `openDatabaseConnection()` | Opens SQLite connection pool via Tauri SQL plugin. Configures WAL mode, busy timeout (5000ms), and foreign keys. Returns `Connection` handle. | 🔴 Critical | Pending | | |
| F0.1.05 | `closeDatabaseConnection()` | Gracefully closes all active connections, flushes WAL, and releases file locks. Called on app shutdown. Returns `Promise<void>`. | 🔴 Critical | Pending | | |
| F0.1.06 | `executeDatabaseQuery(sql, params)` | Executes parameterized SQL query with bound parameters to prevent injection. Returns `Promise<QueryResult>` with rows and affected count. | 🔴 Critical | Pending | | |
| F0.1.07 | `beginTransaction()` | Starts ACID transaction for multi-statement operations. Returns `Transaction` object. Must call commit() or rollback() to complete. | 🔴 Critical | Pending | | |
| F0.1.08 | `commitTransaction()` | Commits all changes made within transaction to database. Releases locks. Throws if transaction already closed. | 🔴 Critical | Pending | | |
| F0.1.09 | `rollbackTransaction()` | Reverts all changes made within transaction. Releases locks. Safe to call multiple times. Used in error handlers. | 🔴 Critical | Pending | | |
| F0.1.10 | `getConnectionStatus()` | Returns current database connection state: 'connected', 'disconnected', or 'error'. Includes last error message if applicable. | 🟠 High | Pending | | |

### 0.2 Utility Functions
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F0.2.01 | `sanitizeInput(value)` | Escapes special characters to prevent SQL injection and XSS attacks. Trims whitespace. Returns sanitized string or throws on malicious patterns. | 🔴 Critical | Pending | | |
| F0.2.02 | `isValidBarcode(value)` | Validates barcode format: EAN-13 (13 digits), EAN-8 (8 digits), or UPC-A (12 digits). Checks checksum digit. Returns `boolean`. | 🟠 High | Pending | | |
| F0.2.03 | `isValidPrice(value)` | Validates price is positive number with max 2 decimal places. Range: 0.01 to 999999.99. Returns `boolean`. | 🟠 High | Pending | | |
| F0.2.04 | `isValidQuantity(value)` | Validates quantity is positive integer. Range: 1 to 99999. Rejects decimals and negative values. Returns `boolean`. | 🟠 High | Pending | | |
| F0.2.05 | `isRequired(value)` | Checks value is not null, undefined, empty string, or whitespace-only. Used for form validation. Returns `boolean`. | 🟠 High | Pending | | |
| F0.2.06 | `formatCurrency(amount)` | Formats number as Philippine Peso (₱). Uses locale 'en-PH', 2 decimal places. Example: 1234.5 → "₱1,234.50". | 🟠 High | Pending | | |
| F0.2.07 | `formatDate(date)` | Formats Date object as 'MM/DD/YYYY' string for display. Handles null/undefined by returning empty string. | 🟠 High | Pending | | |
| F0.2.08 | `formatDateTime(datetime)` | Formats Date as 'MM/DD/YYYY hh:mm AM/PM' for timestamps. Uses 12-hour format. Example: "12/08/2025 02:30 PM". | 🟠 High | Pending | | |
| F0.2.09 | `isValidEmail(value)` | Validates email format using RFC 5322 regex pattern. Checks for @ symbol, domain, and TLD. Returns `boolean`. | 🟡 Medium | Pending | | |
| F0.2.10 | `formatQuantity(qty)` | Formats integer quantity with thousand separators. Example: 1000 → "1,000". Returns formatted string. | 🟡 Medium | Pending | | |

### 0.3 Notification System
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F0.3.01 | `showError(message)` | Displays red error toast notification. Auto-dismisses after 5 seconds. Logs to console. Used for operation failures. | 🔴 Critical | Pending | | |
| F0.3.02 | `showSuccess(message)` | Displays green success toast. Auto-dismisses after 3 seconds. Used for completed operations like "Sale completed". | 🟠 High | Pending | | |
| F0.3.03 | `showWarning(message)` | Displays yellow warning toast. Auto-dismisses after 4 seconds. Used for low stock alerts and expiry warnings. | 🟠 High | Pending | | |
| F0.3.04 | `showConfirm(message)` | Displays modal dialog with Yes/No buttons. Returns `Promise<boolean>` - true if confirmed. Used for destructive actions. | 🟠 High | Pending | | |
| F0.3.05 | `dismissNotification()` | Manually closes current toast notification. Called when user clicks dismiss or navigates away. | 🟡 Medium | Pending | | |

### 0.4 Error Handling
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F0.4.01 | `handleDatabaseError(error)` | Catches database exceptions, logs full stack trace to file, shows user-friendly message. Triggers rollback if in transaction. | 🔴 Critical | Pending | | |
| F0.4.02 | `rollbackOnError(transaction)` | Safely rolls back transaction on any error. Catches rollback failures. Ensures database consistency on exceptions. | 🔴 Critical | Pending | | |
| F0.4.03 | `handleValidationError(field, msg)` | Displays inline validation error below form field. Scrolls field into view. Focuses field for correction. | 🟠 High | Pending | | |
| F0.4.04 | `logErrorToFile(error)` | Appends error with timestamp, stack trace, and context to logs/error.log. Rotates file at 10MB. Used for debugging. | 🟠 High | Pending | | |
| F0.4.05 | `displayErrorNotification(msg)` | Shows error notification with retry option for recoverable errors. Includes error code for support reference. | 🟠 High | Pending | | |

**Phase 0 Total: 30 functions**

---

## Phase 1: Authentication & User Management
![Phase](https://img.shields.io/badge/Phase-1-blue) ![Functions](https://img.shields.io/badge/Functions-46-green) ![Priority](https://img.shields.io/badge/Priority-Critical-red)

> Login system, sessions, roles, and permissions

### 1.1 Password & Hashing
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F1.1.01 | `hashPassword(password)` | Generates Argon2id hash with salt. Parameters: memory=65536KB, iterations=3, parallelism=4. Returns hash string for storage. | 🔴 Critical | Pending | | |
| F1.1.02 | `validatePassword(plain, hash)` | Compares plaintext password against stored Argon2 hash using constant-time comparison. Returns `boolean`. Never logs passwords. | 🔴 Critical | Pending | | |
| F1.1.03 | `validateCredentials()` | Orchestrates login: fetches user by username, validates password hash, checks account status. Returns `User` or throws AuthError. | 🔴 Critical | Pending | | |
| F1.1.04 | `requireMinimumPassword(len)` | Enforces password policy: minimum 8 characters, at least 1 uppercase, 1 lowercase, 1 digit. Returns validation result with specific failures. | 🟠 High | Pending | | |

### 1.2 Authentication
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F1.2.01 | `login(username, password)` | Main authentication entry point. Validates credentials, creates session, logs attempt, returns user data with token. Throws on failure. | 🔴 Critical | Pending | | |
| F1.2.02 | `logout()` | Ends current session, clears local storage tokens, resets app state to login screen. Logs logout event to audit. | 🔴 Critical | Pending | | |
| F1.2.03 | `authenticateUser(username, password)` | Low-level authentication: queries user, verifies hash, updates last_login timestamp. Called by login(). Returns `User` object. | 🔴 Critical | Pending | | |
| F1.2.04 | `trackFailedLogin(username)` | Increments failed_attempts counter in users table. Records IP, timestamp. Used for lockout detection. Creates audit entry. | 🟠 High | Pending | | |
| F1.2.05 | `lockAccountAfterFailedAttempts()` | Locks account after 5 consecutive failures. Sets locked_until to now + 15 minutes. Notifies admin via audit log. | 🟠 High | Pending | | |
| F1.2.06 | `resetAccountLockout()` | Clears failed_attempts counter and locked_until after successful login or cooldown period expires. | 🟠 High | Pending | | |
| F1.2.07 | `isAccountLocked(username)` | Checks if user account is currently locked. Returns `{locked: boolean, remainingMinutes?: number}`. | 🟠 High | Pending | | |

### 1.3 Session Management
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F1.3.01 | `createSession(userId)` | Creates new session record with unique token, user ID, created timestamp, and expiry (8 hours). Returns `Session` object. | 🔴 Critical | Pending | | |
| F1.3.02 | `getSession()` | Retrieves current active session from local storage. Returns `Session` with user data or null if expired/missing. | 🔴 Critical | Pending | | |
| F1.3.03 | `generateSessionToken()` | Generates cryptographically secure 256-bit random token using Tauri's crypto API. Returns base64-encoded string. | 🔴 Critical | Pending | | |
| F1.3.04 | `validateSessionToken()` | Verifies session token exists in database, not expired, and user is active. Returns `boolean`. Called on protected routes. | 🔴 Critical | Pending | | |
| F1.3.05 | `isSessionValid()` | Checks if current session is valid and not expired. Compares expiry timestamp with current time. Returns `boolean`. | 🔴 Critical | Pending | | |
| F1.3.06 | `endSession()` | Deletes session from database and local storage. Fires logout event. Used by logout() and session timeout. | 🔴 Critical | Pending | | |
| F1.3.07 | `isSessionExpired()` | Compares session.expires_at with current timestamp. Returns true if expired. Triggers auto-logout if true. | 🟠 High | Pending | | |
| F1.3.08 | `refreshSession()` | Extends session expiry by 8 hours from current time. Called on user activity. Updates database and local storage. | 🟠 High | Pending | | |
| F1.3.09 | `saveSessionToDatabase()` | Persists session state to database for crash recovery. Stores cart state, current screen, user preferences. | 🟠 High | Pending | | |
| F1.3.10 | `restoreSessionOnRestart()` | Recovers session after app crash/restart. Validates token, restores cart if exists. Shows recovery dialog to user. | 🟠 High | Pending | | |
| F1.3.11 | `getSessionTimeout()` | Returns configured session timeout in minutes from settings. Default: 480 (8 hours). Used for expiry calculation. | 🟡 Medium | Pending | | |

### 1.4 User CRUD
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F1.4.01 | `createUser(data)` | Creates new user account. Requires: username, password, role, full_name. Hashes password, sets active=true. Returns created `User`. | 🔴 Critical | Pending | | |
| F1.4.02 | `getUser(id)` | Fetches single user by ID. Returns `User` object with role, status, last_login. Excludes password hash. Throws if not found. | 🔴 Critical | Pending | | |
| F1.4.03 | `getUsers()` | Returns array of all users sorted by full_name. Excludes password hashes. Includes role and active status. For admin user list. | 🔴 Critical | Pending | | |
| F1.4.04 | `assignRole(id, role)` | Updates user's role. Valid roles: 'admin', 'cashier'. Logs role change to audit. Admin only. Returns updated `User`. | 🔴 Critical | Pending | | |
| F1.4.05 | `updateUser(id, data)` | Updates user profile: full_name, email, phone. Cannot change username or role (use assignRole). Returns updated `User`. | 🟠 High | Pending | | |
| F1.4.06 | `deleteUser(id)` | Permanently deletes user and all sessions. Cannot delete last admin. Creates audit entry. Admin only operation. | 🟠 High | Pending | | |
| F1.4.07 | `changePassword(id, old, new)` | User self-service password change. Validates old password first. Hashes and stores new. Invalidates other sessions. | 🟠 High | Pending | | |
| F1.4.08 | `resetPassword(id, new)` | Admin password reset without old password. Hashes new password, sets must_change_password flag. Logs to audit. | 🟠 High | Pending | | |
| F1.4.09 | `deactivateUser(id)` | Soft-disables user account. Sets active=false. Ends all active sessions. User cannot login but data preserved. | 🟡 Medium | Pending | | |

### 1.5 Authorization & Permissions
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F1.5.01 | `getRole(userId)` | Returns user's role string: 'admin' or 'cashier'. Fetches from database. Used for permission checks throughout app. | 🔴 Critical | Pending | | |
| F1.5.02 | `isAdmin(userId)` | Shorthand check if user has admin role. Returns `boolean`. Use for admin-only feature gates. | 🔴 Critical | Pending | | |
| F1.5.03 | `hasPermission(userId, action)` | Checks if user's role grants permission for specific action. Actions: 'manage_users', 'adjust_stock', 'view_reports', etc. | 🔴 Critical | Pending | | |
| F1.5.04 | `enforceRole(requiredRole)` | Middleware/guard that throws UnauthorizedError if current user lacks required role. Use on protected routes. | 🔴 Critical | Pending | | |
| F1.5.05 | `enforceRoleBasedAccess(role)` | Higher-order function wrapping component/route. Renders children only if user has matching role. Shows access denied otherwise. | 🔴 Critical | Pending | | |
| F1.5.06 | `validateCommandPermission(cmd, userId)` | Validates user can execute Tauri command. Maps commands to required permissions. Throws if unauthorized. | 🟠 High | Pending | | |
| F1.5.07 | `getAdminPermissions()` | Returns full list of admin permissions: all CRUD, reports, settings, user management. Used for role display. | 🟠 High | Pending | | |
| F1.5.08 | `getCashierPermissions()` | Returns cashier permissions: POS, view inventory, view own sales. No user management or settings. | 🟠 High | Pending | | |
| F1.5.09 | `enforceMenuVisibility()` | Filters navigation menu items based on current user's role. Hides admin-only items from cashiers. | 🟠 High | Pending | | |
| F1.5.10 | `restrictAdminOnlyFeatures()` | Disables/hides UI elements requiring admin role: user management, settings, delete buttons. | 🟠 High | Pending | | |
| F1.5.11 | `restrictStockAdjustments()` | Prevents cashiers from manual stock adjustments. Only admins can add/remove/correct inventory. | 🟠 High | Pending | | |
| F1.5.12 | `restrictDeletion()` | Prevents cashiers from deleting records (products, sales, users). Delete buttons hidden for non-admins. | 🟠 High | Pending | | |
| F1.5.13 | `restrictPriceEditing()` | Prevents cashiers from modifying product prices. Price fields read-only for non-admin users. | 🟠 High | Pending | | |
| F1.5.14 | `restrictReportAccess()` | Limits cashier report access to own sales only. Admins see all reports. Filters data by user_id. | 🟡 Medium | Pending | | |
| F1.5.15 | `unlockAccount(username)` | Admin function to manually unlock locked user account. Clears failed_attempts and locked_until. Logs action. | 🟡 Medium | Pending | | |

**Phase 1 Total: 46 functions**

---

## Phase 2: Product & Inventory Management
![Phase](https://img.shields.io/badge/Phase-2-blue) ![Functions](https://img.shields.io/badge/Functions-33-green) ![Priority](https://img.shields.io/badge/Priority-Critical-red)

> Product catalog, stock tracking, expiry management

### 2.1 Product CRUD
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F2.1.01 | `createProduct(data)` | Creates new product. Required: name, barcode, price, category. Optional: description, min_stock, supplier. Returns created `Product` with ID. | 🔴 Critical | Pending | | |
| F2.1.02 | `getProduct(id)` | Fetches single product by ID with current stock level and expiry dates. Returns `Product` object. Throws ProductNotFoundError if missing. | 🔴 Critical | Pending | | |
| F2.1.03 | `getProducts(filters?)` | Returns paginated product list. Filters: category, in_stock, search_term, sort_by. Default: all products sorted by name. | 🔴 Critical | Pending | | |
| F2.1.04 | `searchProducts(query)` | Full-text search across product name, barcode, description. Returns matching products ranked by relevance. Min query length: 2 chars. | 🔴 Critical | Pending | | |
| F2.1.05 | `updateProduct(id, data)` | Updates product details: name, price, category, min_stock, description. Cannot change barcode. Logs changes to audit. | 🔴 Critical | Pending | | |
| F2.1.06 | `validateProductData()` | Validates product object: required fields present, barcode unique, price positive, category exists. Returns `ValidationResult`. | 🟠 High | Pending | | |
| F2.1.07 | `deleteProduct(id)` | Permanently removes product. Fails if product has sales history (use archive instead). Admin only. Cascades to stock records. | 🟠 High | Pending | | |
| F2.1.08 | `archiveProduct(id)` | Soft-deletes product by setting active=false. Preserves sales history. Product hidden from POS but exists in reports. | 🟡 Medium | Pending | | |

### 2.2 Stock Management
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F2.2.01 | `getStockLevel(productId)` | Returns current stock quantity for product. Calculates from stock_movements table. Returns integer >= 0. | 🔴 Critical | Pending | | |
| F2.2.02 | `adjustStock(id, qty, reason)` | Creates stock adjustment record. Positive qty = add, negative = subtract. Reason required: 'restock', 'damage', 'theft', 'correction'. | 🔴 Critical | Pending | | |
| F2.2.03 | `setStock(id, qty)` | Sets absolute stock quantity. Creates adjustment record with difference. Used for physical inventory counts. Admin only. | 🔴 Critical | Pending | | |
| F2.2.04 | `increaseStock(id, qty, reason)` | Adds quantity to stock. Wrapper around adjustStock with positive value. Creates audit entry. Used for receiving goods. | 🔴 Critical | Pending | | |
| F2.2.05 | `checkAvailability(id, qty)` | Verifies requested quantity is available in stock. Returns `{available: boolean, currentStock: number}`. Used before sale. | 🔴 Critical | Pending | | |
| F2.2.06 | `decreaseStock(id, qty, reason)` | Reduces stock quantity. Validates sufficient stock exists. Reasons: 'sale', 'damage', 'expired', 'adjustment'. | 🟠 High | Pending | | |
| F2.2.07 | `reserveStock(id, qty)` | Temporarily holds stock for in-progress sale. Prevents overselling. Creates pending reservation. Released on cart clear. | 🟠 High | Pending | | |
| F2.2.08 | `releaseReservation(id)` | Cancels stock reservation when cart item removed or sale abandoned. Returns reserved quantity to available pool. | 🟠 High | Pending | | |
| F2.2.09 | `correctStockVariance(id, expected, actual)` | Reconciles physical count with system count. Creates adjustment with 'variance' reason. Logs discrepancy to audit. | 🟡 Medium | Pending | | |
| F2.2.10 | `performStockCount()` | Initiates physical inventory process. Locks affected products. Generates count sheet. Creates variance report on completion. | 🟡 Medium | Pending | | |

### 2.3 Low Stock Alerts
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F2.3.01 | `isLowStock(productId)` | Checks if product stock is at or below minimum threshold. Returns `boolean`. Threshold from product.min_stock or global default. | 🟠 High | Pending | | |
| F2.3.02 | `getLowStockProducts()` | Returns all products where current_stock <= min_stock. Sorted by urgency (lowest stock first). Used for dashboard alert. | 🟠 High | Pending | | |
| F2.3.03 | `generateLowStockAlert()` | Creates system notification when product drops below threshold. Triggers after sale completion. Includes product name and current qty. | 🟠 High | Pending | | |
| F2.3.04 | `showLowStockWarning(product)` | Displays yellow warning toast with product name and stock level. Appears during POS scan if item is low. | 🟠 High | Pending | | |
| F2.3.05 | `getMinimumThreshold(productId)` | Returns minimum stock threshold for product. Uses product-specific value if set, otherwise global default (10). | 🟠 High | Pending | | |
| F2.3.06 | `getReorderPoint(productId)` | Calculates suggested reorder quantity based on avg daily sales × lead time. Returns integer. Used for purchase suggestions. | 🟡 Medium | Pending | | |

### 2.4 Expiry Tracking
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F2.4.01 | `recordExpiryDate(productId, date)` | Records batch expiry date for product stock. Links to stock_movements entry. Enables FEFO (First Expired First Out) tracking. | 🔴 Critical | Pending | | |
| F2.4.02 | `isExpired(productId)` | Checks if any batch of product has passed expiry date. Returns `boolean`. Considers earliest expiry date in stock. | 🔴 Critical | Pending | | |
| F2.4.03 | `preventSaleOfExpiredItems()` | Blocks addition of expired products to cart. Shows error: "Cannot sell expired product". Enforced at POS scan. | 🔴 Critical | Pending | | |
| F2.4.04 | `trackExpiryDates()` | Background job that scans all products daily. Flags items expiring within 30 days. Updates expiry_status field. | 🟠 High | Pending | | |
| F2.4.05 | `isExpiringSoon(productId)` | Checks if product expires within configured warning period (default: 30 days). Returns `{expiring: boolean, daysLeft: number}`. | 🟠 High | Pending | | |
| F2.4.06 | `getExpiringProducts(days)` | Returns products expiring within specified days. Default: 30. Sorted by expiry date ascending. For expiry report. | 🟠 High | Pending | | |
| F2.4.07 | `getExpiredProducts()` | Returns all products with stock past expiry date. Includes quantity and expiry date. For disposal processing. | 🟠 High | Pending | | |
| F2.4.08 | `removeExpiredFromInventory(id)` | Deducts expired batch from stock. Creates adjustment with 'expired' reason. Logs to audit. Returns removed quantity. | 🟠 High | Pending | | |
| F2.4.09 | `showExpiryWarning(product, days)` | Displays orange warning during POS scan: "Product expires in X days". Allows sale but alerts cashier. | 🟠 High | Pending | | |

**Phase 2 Total: 33 functions**

---

## Phase 3: POS & Sales Module
![Phase](https://img.shields.io/badge/Phase-3-blue) ![Functions](https://img.shields.io/badge/Functions-29-green) ![Priority](https://img.shields.io/badge/Priority-Critical-red)

> Cart, checkout, payment, and transaction processing

### 3.1 Product Lookup
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F3.1.01 | `searchByBarcode(barcode)` | Finds product by exact barcode match. Returns `Product` or null. Primary lookup method from scanner input. O(1) via index. | 🔴 Critical | Pending | | |
| F3.1.02 | `searchByName(query)` | Searches products by name substring. Case-insensitive. Returns array of matches. Used for manual product search in POS. | 🔴 Critical | Pending | | |
| F3.1.03 | `getProduct(productId)` | Fetches product details for cart display: name, price, stock, expiry. Returns `Product`. Used after barcode lookup. | 🔴 Critical | Pending | | |
| F3.1.04 | `validateBarcode(barcode)` | Validates barcode format and checksum before database lookup. Returns `{valid: boolean, format: string}`. Prevents invalid queries. | 🟠 High | Pending | | |

### 3.2 Cart Operations
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F3.2.01 | `addToCart(productId, qty)` | Adds product to cart with specified quantity. Validates stock availability. If product exists in cart, increments quantity. Returns updated cart. | 🔴 Critical | Pending | | |
| F3.2.02 | `getCart()` | Returns current cart state: array of `CartItem` objects with product details, quantities, line totals. Stored in Zustand state. | 🔴 Critical | Pending | | |
| F3.2.03 | `getCartTotal()` | Calculates cart total: sum of (price × quantity) for all items. Returns `{subtotal, tax, total}` object. | 🔴 Critical | Pending | | |
| F3.2.04 | `updateCartItem(itemId, qty)` | Changes quantity of cart item. Validates against stock. If qty=0, removes item. Returns updated cart. | 🔴 Critical | Pending | | |
| F3.2.05 | `removeFromCart(itemId)` | Removes single item from cart by cart item ID. Releases any stock reservation. Returns updated cart. | 🔴 Critical | Pending | | |
| F3.2.06 | `clearCart()` | Removes all items from cart. Releases all stock reservations. Resets totals to zero. Returns empty cart. | 🔴 Critical | Pending | | |
| F3.2.07 | `validateCart()` | Pre-checkout validation: verifies all items still in stock, no expired products, prices unchanged. Returns `ValidationResult`. | 🔴 Critical | Pending | | |
| F3.2.08 | `validateStockAvailability(id, qty)` | Real-time stock check for specific product/quantity. Called on quantity change. Returns `{available: boolean, maxQty: number}`. | 🔴 Critical | Pending | | |
| F3.2.09 | `preventNegativeQuantity(qty)` | Guards against negative quantities in cart. Throws ValidationError if qty < 1. Applied on all quantity inputs. | 🔴 Critical | Pending | | |
| F3.2.10 | `checkStockThreshold(productId)` | Checks if sale will bring stock below minimum. Returns warning flag. Displays alert but allows sale to proceed. | 🟠 High | Pending | | |

### 3.3 Checkout & Payment
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F3.3.01 | `calculateTotal()` | Computes final sale amount: subtotal + tax (if applicable). Rounds to 2 decimal places. Returns `number`. | 🔴 Critical | Pending | | |
| F3.3.02 | `calculateChange(paid)` | Computes change due: paid amount minus total. Validates paid >= total. Returns `number`. Displayed on receipt. | 🔴 Critical | Pending | | |
| F3.3.03 | `validatePayment(amount)` | Verifies payment amount covers cart total. Returns `{valid: boolean, shortfall?: number}`. Blocks checkout if insufficient. | 🔴 Critical | Pending | | |
| F3.3.04 | `processCashPayment(amount, paid)` | Records cash payment. Creates payment record with amount, tendered, change. Links to sale. Returns `Payment` object. | 🔴 Critical | Pending | | |
| F3.3.05 | `finalizeCheckout()` | Orchestrates sale completion: validates cart, processes payment, deducts stock, creates sale record, triggers receipt. Returns `Sale`. | 🔴 Critical | Pending | | |
| F3.3.06 | `completeSale(items, userId)` | Creates sale record in database: header (total, timestamp, cashier) and line items. Returns `Sale` with generated ID. | 🔴 Critical | Pending | | |
| F3.3.07 | `deductStock(items)` | Bulk stock reduction for sold items. Creates stock_movement for each. Runs in transaction. Rolls back on any failure. | 🔴 Critical | Pending | | |
| F3.3.08 | `calculateTax()` | Computes tax amount based on settings (VAT percentage). Returns `number`. Tax can be disabled in settings (default: 0%). | 🟠 High | Pending | | |

### 3.4 Session Recovery
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F3.4.01 | `saveCartSession()` | Persists cart to database. Debounced 500ms to prevent excessive writes. Called on cart changes. Enables crash recovery. | 🔴 Critical | Pending | | |
| F3.4.02 | `getPendingSession()` | Checks for abandoned cart from previous session. Returns `CartSession` or null. Called on app startup. | 🔴 Critical | Pending | | |
| F3.4.03 | `recoverSession(sessionId)` | Restores cart from saved session. Validates products still exist and in stock. Shows recovery confirmation dialog. | 🔴 Critical | Pending | | |
| F3.4.04 | `abandonSession()` | Discards saved cart session without recovery. Clears database record. User chose "Start Fresh" on recovery dialog. | 🟠 High | Pending | | |
| F3.4.05 | `discardSession(sessionId)` | Deletes specific cart session by ID. Called after successful checkout or explicit abandonment. | 🟠 High | Pending | | |

### 3.5 Daily Sales View
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F3.5.01 | `getDailySalesSummary(userId?)` | Returns today's sales summary: transaction count, total revenue, items sold. Optional filter by cashier. | 🟠 High | Pending | | |
| F3.5.02 | `getDailyRevenue()` | Returns total cash revenue for current day. Sum of all completed sales. Updated after each transaction. | 🟠 High | Pending | | |

**Phase 3 Total: 29 functions**

---

## Phase 4: Receipt & Printing
![Phase](https://img.shields.io/badge/Phase-4-blue) ![Functions](https://img.shields.io/badge/Functions-19-green) ![Priority](https://img.shields.io/badge/Priority-High-orange)

> Thermal printer integration and receipt generation

### 4.1 Printer Setup
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F4.1.01 | `detectPrinters()` | Scans for USB thermal printers. Returns array of `{deviceId, name, status}`. Uses Tauri's system API. Called on settings page. | 🔴 Critical | Pending | | |
| F4.1.02 | `selectPrinter(deviceId)` | Sets active printer by device ID. Saves to settings. Tests connection. Returns `boolean` success status. | 🔴 Critical | Pending | | |
| F4.1.03 | `configureESCPOS()` | Initializes ESC/POS command set for thermal printer. Sets character encoding (UTF-8), print density, paper width. | 🔴 Critical | Pending | | |
| F4.1.04 | `selectUSBPrinter(deviceName)` | Selects printer by display name. Resolves to device ID internally. Convenience wrapper around selectPrinter. | 🟠 High | Pending | | |
| F4.1.05 | `testPrinter()` | Prints test page with store name, date, and alignment patterns. Used to verify printer setup. Returns success status. | 🟠 High | Pending | | |
| F4.1.06 | `testPrinterConnection()` | Lightweight connectivity check without printing. Sends status request. Returns `{connected: boolean, error?: string}`. | 🟠 High | Pending | | |
| F4.1.07 | `getPrinterStatus()` | Returns current printer state: 'ready', 'offline', 'paper_out', 'cover_open', 'error'. Polls printer status. | 🟠 High | Pending | | |
| F4.1.08 | `validatePrinterConfig()` | Validates saved printer configuration. Checks device exists and responds. Returns `ValidationResult`. | 🟠 High | Pending | | |
| F4.1.09 | `handlePrinterOfflineError()` | Displays error when printer disconnected: "Printer offline. Check connection." Offers retry option. | 🟠 High | Pending | | |
| F4.1.10 | `calibratePrinter()` | Runs printer calibration routine. Adjusts paper feed, alignment. Shows progress dialog. Requires user interaction. | 🟡 Medium | Pending | | |

### 4.2 Receipt Generation
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F4.2.01 | `generateReceipt(sale)` | Creates complete receipt from Sale object. Includes header, items, totals, footer. Returns `Receipt` object. | 🔴 Critical | Pending | | |
| F4.2.02 | `generateReceiptContent(sale)` | Builds receipt text content: store info, line items with qty/price, subtotal, tax, total, change. Returns formatted string. | 🔴 Critical | Pending | | |
| F4.2.03 | `printReceipt(sale)` | Main print function. Generates receipt, sends to printer, handles errors. Shows success/failure notification. | 🔴 Critical | Pending | | |
| F4.2.04 | `sendPrintCommand(receipt)` | Low-level print command. Sends ESC/POS byte stream to printer. Includes paper cut command. Returns `Promise<void>`. | 🔴 Critical | Pending | | |
| F4.2.05 | `formatReceipt()` | Applies formatting: center align header, right align prices, separator lines. Uses ESC/POS commands. | 🟠 High | Pending | | |
| F4.2.06 | `formatReceiptHeader()` | Formats header section: store name (bold, centered), address, phone, transaction ID, date/time. | 🟠 High | Pending | | |
| F4.2.07 | `formatReceiptFooter()` | Formats footer: thank you message, return policy, custom text from settings. Centered alignment. | 🟠 High | Pending | | |
| F4.2.08 | `verifyPrinterConnection()` | Pre-print check. Verifies printer online before attempting print. Prevents hanging on offline printer. | 🟠 High | Pending | | |
| F4.2.09 | `handlePrinterError(error)` | Handles print failures: paper jam, offline, buffer full. Shows specific error message. Offers reprint option. | 🟠 High | Pending | | |

**Phase 4 Total: 19 functions**

---

## Phase 5: Barcode Scanner Integration
![Phase](https://img.shields.io/badge/Phase-5-blue) ![Functions](https://img.shields.io/badge/Functions-10-green) ![Priority](https://img.shields.io/badge/Priority-High-orange)

> USB barcode scanner setup and input handling

### 5.1 Scanner Setup
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F5.1.01 | `initializeBarcodeScanner()` | Sets up scanner input listener on app startup. Configures as keyboard wedge device. Registers global key handler. | 🔴 Critical | Pending | | |
| F5.1.02 | `detectBarcodeScanner()` | Scans USB ports for HID barcode scanners. Returns `{detected: boolean, device?: DeviceInfo}`. Called from settings. | 🔴 Critical | Pending | | |
| F5.1.03 | `testScanner()` | Prompts user to scan test barcode. Validates input received. Returns `{success: boolean, barcode?: string}`. | 🟠 High | Pending | | |
| F5.1.04 | `testScannerConnection()` | Verifies scanner device is connected and responding. Non-interactive check. Returns `boolean`. | 🟠 High | Pending | | |
| F5.1.05 | `getScannerStatus()` | Returns scanner state: 'connected', 'disconnected', 'unknown'. Checks HID device presence. | 🟠 High | Pending | | |
| F5.1.06 | `calibrateBarcode()` | Adjusts scanner settings: prefix/suffix characters, scan speed, beep confirmation. Saves to device memory. | 🟡 Medium | Pending | | |

### 5.2 Scanner Operations
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F5.2.01 | `handleScannerInput(barcode)` | Main scan handler. Receives barcode string, looks up product, adds to cart. Shows error if product not found. | 🔴 Critical | Pending | | |
| F5.2.02 | `enableBarcodeScannerMode()` | Activates scanner input capture. Sets POS screen focus. Enables rapid-fire scanning mode. | 🔴 Critical | Pending | | |
| F5.2.03 | `disableBarcodeScannerMode()` | Deactivates scanner capture. Used when navigating away from POS. Prevents accidental scans. | 🟠 High | Pending | | |
| F5.2.04 | `handleScannerOfflineError()` | Displays warning when scanner disconnected mid-operation. Shows reconnection instructions. | 🟠 High | Pending | | |

**Phase 5 Total: 10 functions**

---

## Phase 6: Reports & Analytics
![Phase](https://img.shields.io/badge/Phase-6-blue) ![Functions](https://img.shields.io/badge/Functions-28-green) ![Priority](https://img.shields.io/badge/Priority-High-orange)

> Sales reports, inventory reports, and data export

### 6.1 Sales Reports
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F6.1.01 | `getDailySales(date)` | Returns sales summary for specific date: total revenue, transaction count, items sold, avg transaction value. | 🔴 Critical | Pending | | |
| F6.1.02 | `getMonthlySales(month, year)` | Returns monthly sales summary with daily breakdown. Includes totals, averages, and comparison to previous month. | 🟠 High | Pending | | |
| F6.1.03 | `getTransactionCount(range)` | Returns number of sales transactions within date range. Used for dashboard metrics. | 🟠 High | Pending | | |
| F6.1.04 | `getSalesTransactionLog(range)` | Returns detailed transaction list: ID, timestamp, items, total, cashier. Paginated. For sales history view. | 🟠 High | Pending | | |
| F6.1.05 | `getTopProducts(limit, range)` | Returns best-selling products by quantity sold. Default limit: 10. Includes rank, product name, units sold, revenue. | 🟡 Medium | Pending | | |
| F6.1.06 | `getSalesByCategory(range)` | Groups sales by product category. Returns category name, total sales, percentage of overall. For pie charts. | 🟡 Medium | Pending | | |
| F6.1.07 | `getAverageTransaction(range)` | Calculates mean transaction value: total revenue / transaction count. Returns `number`. | 🟡 Medium | Pending | | |
| F6.1.08 | `getSalesByTimeOfDay(range)` | Groups transactions by hour (0-23). Shows peak sales hours. For staffing optimization. | 🟢 Low | Pending | | |

### 6.2 Inventory Reports
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F6.2.01 | `getLowStockReport()` | Returns all products below minimum threshold. Columns: product, current stock, minimum, shortage. Sorted by urgency. | 🔴 Critical | Pending | | |
| F6.2.02 | `getExpiryReport(days)` | Returns products expiring within N days. Columns: product, batch, expiry date, quantity, days remaining. Default: 30 days. | 🔴 Critical | Pending | | |
| F6.2.03 | `getExpiredItemsReport()` | Returns all expired stock. Columns: product, expired date, quantity, value. For disposal documentation. | 🟠 High | Pending | | |
| F6.2.04 | `generateExpiredItemsReport()` | Creates formatted expiry report document. Includes summary and detail sections. Returns printable HTML or PDF. | 🟠 High | Pending | | |
| F6.2.05 | `getFullInventory()` | Complete stock snapshot: all products with current quantities, values, locations. For physical inventory preparation. | 🟠 High | Pending | | |
| F6.2.06 | `getInventoryValue()` | Calculates total inventory value: sum of (stock × cost price) for all products. Returns `{totalValue, itemCount}`. | 🟡 Medium | Pending | | |
| F6.2.07 | `getInventoryAdjustmentLog(range)` | Returns stock adjustment history: date, product, type, quantity, reason, user. For audit trail. | 🟡 Medium | Pending | | |
| F6.2.08 | `getSlowMovingItems()` | Identifies products with low sales velocity over 90 days. Helps identify dead stock. Returns list with last sale date. | 🟢 Low | Pending | | |
| F6.2.09 | `getStockAgeReport()` | Groups inventory by age since receipt. Buckets: 0-30, 31-60, 61-90, 90+ days. For FEFO compliance. | 🟢 Low | Pending | | |

### 6.3 Report Customization
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F6.3.01 | `selectDateRange()` | Opens date picker for report filtering. Presets: Today, Yesterday, This Week, This Month, Custom. Returns `{start, end}`. | 🟠 High | Pending | | |
| F6.3.02 | `filterReportByCategory()` | Adds category filter to report query. Multi-select dropdown. Returns filtered dataset. | 🟡 Medium | Pending | | |
| F6.3.03 | `filterReportByUser()` | Filters report by cashier (for sales) or admin (for adjustments). Dropdown selection. Admin sees all, cashier sees own. | 🟡 Medium | Pending | | |
| F6.3.04 | `sortReportResults()` | Applies column sorting to report data. Toggle asc/desc. Columns: date, amount, quantity, name. | 🟡 Medium | Pending | | |

### 6.4 Export
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F6.4.01 | `exportToCSV(data, filename)` | Exports report data to CSV file. Handles special characters, date formatting. Triggers download dialog. | 🔴 Critical | Pending | | |
| F6.4.02 | `exportToPDF(data, filename)` | Generates PDF report with formatting, headers, page numbers. Uses report template. Returns file path. | 🟠 High | Pending | | |
| F6.4.03 | `exportDailySalesAsCSV()` | Quick export of daily sales report to CSV. Predefined columns and format. One-click download. | 🟠 High | Pending | | |
| F6.4.04 | `exportInventoryAsCSV()` | Exports full inventory list to CSV. Includes all products, stock levels, values. For external analysis. | 🟠 High | Pending | | |
| F6.4.05 | `downloadExport(fileId)` | Triggers browser download for generated export file. Handles large files. Shows progress for big exports. | 🟠 High | Pending | | |
| F6.4.06 | `exportAuditLogsAsCSV()` | Exports audit trail to CSV for compliance documentation. Includes all fields with timestamps. | 🟡 Medium | Pending | | |
| F6.4.07 | `selectExportFormat(format)` | Opens format selection dialog: CSV, PDF, Excel. Sets format for next export operation. | 🟡 Medium | Pending | | |

**Phase 6 Total: 28 functions**

---

## Phase 7: Audit Logging
![Phase](https://img.shields.io/badge/Phase-7-blue) ![Functions](https://img.shields.io/badge/Functions-14-green) ![Priority](https://img.shields.io/badge/Priority-High-orange)

> Track all user actions for accountability

### 7.1 Audit CRUD
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F7.1.01 | `createAuditEntry(action, details)` | Creates audit log record: timestamp, user_id, action type, affected entity, old/new values, IP. Non-blocking write. | 🔴 Critical | Pending | | |
| F7.1.02 | `getAuditLogs(filters?)` | Retrieves audit log entries with optional filters: date range, user, action type. Paginated results. Admin only. | 🔴 Critical | Pending | | |
| F7.1.03 | `getLoginHistory(userId?)` | Returns login/logout events. Optional user filter. Columns: timestamp, user, action, IP, success/failure. | 🟠 High | Pending | | |
| F7.1.04 | `getStockAdjustments(range)` | Returns inventory adjustment audit entries. Columns: date, product, type, quantity, reason, user. For variance analysis. | 🟠 High | Pending | | |
| F7.1.05 | `getUserActivityLog(userId, range)` | Returns all actions by specific user within date range. For user activity review. Sorted by timestamp desc. | 🟠 High | Pending | | |
| F7.1.06 | `archiveOldAuditLogs()` | Moves audit logs older than retention period (default: 1 year) to archive table. Preserves data while improving query performance. | 🟡 Medium | Pending | | |

### 7.2 Audit Filtering
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F7.2.01 | `filterAuditLogsByDateRange(start, end)` | Applies date filter to audit log query. Returns entries within specified range inclusive. | 🟠 High | Pending | | |
| F7.2.02 | `filterAuditLogsByAction(type)` | Filters audit logs by action type: 'login', 'sale', 'stock_adjustment', 'user_change', 'settings_change'. | 🟡 Medium | Pending | | |
| F7.2.03 | `formatAuditLogDetails()` | Formats JSON details field for display. Converts technical data to human-readable format. Handles all entity types. | 🟡 Medium | Pending | | |

### 7.3 System Logging
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F7.3.01 | `enableAuditLogging()` | Activates audit logging system. Registers hooks on all auditable operations. Called on app initialization. | 🔴 Critical | Pending | | |
| F7.3.02 | `logSystemEvent(type, details)` | Records system-level events: startup, shutdown, backup, error. Not user-initiated. For diagnostics. | 🟠 High | Pending | | |
| F7.3.03 | `logApplicationStartup()` | Creates audit entry on app launch: version, timestamp, database state. Helps track usage patterns. | 🟠 High | Pending | | |
| F7.3.04 | `logApplicationShutdown()` | Creates audit entry on app close: clean exit or crash, session duration, unsaved data warnings. | 🟠 High | Pending | | |
| F7.3.05 | `rotateLogFiles()` | Archives old log files when size exceeds 10MB. Compresses archived files. Maintains last 5 archives. | 🟡 Medium | Pending | | |

**Phase 7 Total: 14 functions**

---

## Phase 8: System Settings & Configuration
![Phase](https://img.shields.io/badge/Phase-8-blue) ![Functions](https://img.shields.io/badge/Functions-15-green) ![Priority](https://img.shields.io/badge/Priority-High-orange)

> Store profile, app settings, and preferences

### 8.1 Settings Management
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F8.1.01 | `loadSettings()` | Reads all settings from database on app startup. Populates global settings store. Returns `Settings` object. | 🔴 Critical | Pending | | |
| F8.1.02 | `getSettings()` | Returns current settings object from memory. Includes all configuration values. Does not query database. | 🔴 Critical | Pending | | |
| F8.1.03 | `updateSetting(key, value)` | Updates single setting by key. Validates value type. Persists to database. Broadcasts change event. | 🔴 Critical | Pending | | |
| F8.1.04 | `getDefaultThreshold()` | Returns global default minimum stock threshold. Used when product has no specific threshold. Default: 10 units. | 🟠 High | Pending | | |
| F8.1.05 | `setLowStockThreshold(value)` | Updates global low stock threshold. Validates: positive integer, range 1-1000. Triggers low stock recalculation. | 🟠 High | Pending | | |
| F8.1.06 | `setSessionTimeout(minutes)` | Sets user session timeout duration. Valid range: 30-1440 minutes (24 hours). Default: 480 (8 hours). | 🟠 High | Pending | | |
| F8.1.07 | `enableDisableFeature(name, enabled)` | Toggles feature flags: tax_enabled, require_customer, auto_print. Saves to settings. Returns updated state. | 🟡 Medium | Pending | | |

### 8.2 Store Profile
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F8.2.01 | `getStoreProfile()` | Returns store information: name, address, phone, TIN, logo path. Used for receipt header. | 🔴 Critical | Pending | | |
| F8.2.02 | `updateStoreProfile(data)` | Updates store information. Fields: name (required), address, phone, email, TIN. Validates format. | 🔴 Critical | Pending | | |
| F8.2.03 | `validateStoreProfile()` | Checks required store fields are filled: name, address. Returns `{valid: boolean, missing: string[]}`. | 🟠 High | Pending | | |
| F8.2.04 | `setReceiptHeader(text)` | Sets custom receipt header text. Max 3 lines, 40 chars each. Appears below store name on receipts. | 🟠 High | Pending | | |
| F8.2.05 | `setReceiptFooter(text)` | Sets custom receipt footer: thank you message, return policy, promo text. Max 3 lines. | 🟠 High | Pending | | |

### 8.3 Printer Config
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F8.3.01 | `configurePrinterWidth(mm)` | Sets receipt paper width: 58mm or 80mm. Adjusts character count per line. Requires printer reconfiguration. | 🟠 High | Pending | | |
| F8.3.02 | `setPrinterPageWidth(mm)` | Alias for configurePrinterWidth. Sets printing width. Updates ESC/POS line width calculations. | 🟠 High | Pending | | |
| F8.3.03 | `setPrintTimeout(ms)` | Sets maximum wait time for print job completion. Range: 5000-30000ms. Default: 10000ms. Prevents hanging. | 🟡 Medium | Pending | | |

**Phase 8 Total: 15 functions**

---

## Phase 9: Backup & Recovery
![Phase](https://img.shields.io/badge/Phase-9-blue) ![Functions](https://img.shields.io/badge/Functions-18-green) ![Priority](https://img.shields.io/badge/Priority-Critical-red)

> Database backup, restore, and data protection

### 9.1 Backup Operations
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F9.1.01 | `createBackup(destination)` | Creates SQLite database backup to specified path. Copies .db file while maintaining locks. Returns backup file path. | 🔴 Critical | Pending | | |
| F9.1.02 | `backupDatabase(destination)` | Full backup with timestamp: pharmacy_backup_YYYYMMDD_HHMMSS.db. Verifies integrity after copy. Logs to audit. | 🔴 Critical | Pending | | |
| F9.1.03 | `exportDatabaseToUSB()` | Detects USB drives, prompts selection, copies backup to removable media. Shows progress. Safely ejects after. | 🔴 Critical | Pending | | |
| F9.1.04 | `selectBackupDestination()` | Opens folder picker dialog. Validates write permissions. Returns selected path or null if cancelled. | 🟠 High | Pending | | |
| F9.1.05 | `listBackups()` | Scans backup directory for existing backups. Returns array: filename, date, size. Sorted by date descending. | 🟠 High | Pending | | |
| F9.1.06 | `verifyBackupIntegrity(file)` | Validates backup file: SQLite format, correct schema version, no corruption. Returns `{valid: boolean, error?: string}`. | 🟠 High | Pending | | |
| F9.1.07 | `deleteBackup(backupId)` | Removes backup file from disk. Requires admin confirmation. Updates backup list. Cannot delete last backup. | 🟡 Medium | Pending | | |
| F9.1.08 | `deleteOldBackups(daysOld)` | Removes backups older than specified days. Keeps minimum 3 backups regardless of age. Runs automatically. | 🟡 Medium | Pending | | |

### 9.2 Restore Operations
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F9.2.01 | `restoreBackup(file)` | Restores database from backup file. Creates safety backup first. Closes connections, replaces file, reopens. Requires app restart. | 🔴 Critical | Pending | | |
| F9.2.02 | `importDatabaseFromUSB()` | Imports backup from USB drive. Scans for .db files, shows selection list, verifies before restore. | 🔴 Critical | Pending | | |

### 9.3 Auto Backup
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F9.3.01 | `scheduleAutoBackup(interval)` | Sets automatic backup schedule: 'daily', 'weekly', 'monthly', or 'disabled'. Saves to settings. | 🟠 High | Pending | | |
| F9.3.02 | `autoBackupOnSchedule()` | Background task that creates backup at scheduled time. Runs on app startup check. Non-blocking operation. | 🟠 High | Pending | | |

### 9.4 Security
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F9.4.01 | `encryptSensitiveData()` | Ensures passwords are hashed before storage. Never stores plaintext credentials. Uses Argon2id algorithm. | 🔴 Critical | Pending | | |
| F9.4.02 | `neverLogPasswords()` | Filters password fields from all logging. Applied globally. Prevents credential exposure in logs/audit. | 🔴 Critical | Pending | | |
| F9.4.03 | `validateInputData()` | Sanitizes all database inputs. Escapes SQL special characters. Prevents injection attacks. Applied to all queries. | 🔴 Critical | Pending | | |
| F9.4.04 | `validateUserInput(input)` | Strips HTML/script tags from user input. Prevents XSS attacks. Applied to all text fields. | 🔴 Critical | Pending | | |
| F9.4.05 | `securizeBackupFiles()` | Sets restrictive file permissions on backup files. Owner read/write only. Prevents unauthorized access. | 🟠 High | Pending | | |
| F9.4.06 | `setDatabaseFilePermissions()` | Restricts database file access to application only. Applied on database creation. OS-level security. | 🟠 High | Pending | | |

**Phase 9 Total: 18 functions**

---

## Phase 10: System Health & Maintenance
![Phase](https://img.shields.io/badge/Phase-10-blue) ![Functions](https://img.shields.io/badge/Functions-30-green) ![Priority](https://img.shields.io/badge/Priority-Medium-yellow)

> Monitoring, optimization, and cleanup

### 10.1 System Monitoring
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F10.1.01 | `getSystemStatus()` | Returns overall system health: database status, disk space, memory usage, last backup date. For dashboard widget. | 🟠 High | Pending | | |
| F10.1.02 | `getDatabaseStatus()` | Returns database connection state, file size, last modified, WAL size. Includes integrity check result. | 🟠 High | Pending | | |
| F10.1.03 | `getDatabaseFileSize()` | Returns SQLite database file size in bytes. Formatted for display: "45.2 MB". For storage monitoring. | 🟡 Medium | Pending | | |
| F10.1.04 | `getSystemEventLog()` | Returns recent system events: startup, shutdown, errors, backups. Last 100 entries. For diagnostics. | 🟡 Medium | Pending | | |
| F10.1.05 | `getMemoryUsage()` | Returns application memory consumption. Uses Tauri process API. Returns `{used: number, total: number}`. | 🟡 Medium | Pending | | |
| F10.1.06 | `checkDiskSpace()` | Returns available disk space on database drive. Warning if < 500MB. Returns `{free: number, warning: boolean}`. | 🟡 Medium | Pending | | |
| F10.1.07 | `monitorApplicationHealth()` | Background task tracking responsiveness, errors, slow queries. Logs anomalies. Runs every 5 minutes. | 🟡 Medium | Pending | | |
| F10.1.08 | `generateSystemReport()` | Creates comprehensive diagnostic report: system info, settings, recent errors, performance metrics. For support tickets. | 🟢 Low | Pending | | |

### 10.2 Database Maintenance
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F10.2.01 | `repairDatabase()` | Attempts to recover corrupted database. Exports valid data, recreates schema, reimports. Last resort recovery. | 🟠 High | Pending | | |
| F10.2.02 | `checkDatabaseIntegrity()` | Runs SQLite integrity_check pragma. Returns `{valid: boolean, errors: string[]}`. Called before backup. | 🟠 High | Pending | | |
| F10.2.03 | `checkForDataCorruption()` | Scans for data anomalies: orphan records, invalid foreign keys, impossible values. Returns issue list. | 🟠 High | Pending | | |
| F10.2.04 | `optimizeDatabase()` | Runs VACUUM and REINDEX commands. Reclaims space, rebuilds indices. Improves query performance. Run weekly. | 🟡 Medium | Pending | | |
| F10.2.05 | `rebuildIndexes()` | Drops and recreates all database indices. Fixes index corruption. Improves query performance. | 🟡 Medium | Pending | | |
| F10.2.06 | `compactDatabase()` | Runs VACUUM to reduce database file size. Removes deleted record space. May take minutes on large DB. | 🟡 Medium | Pending | | |
| F10.2.07 | `validateDataIntegrity()` | Checks all foreign key relationships are valid. Returns orphaned records. Used before major operations. | 🟡 Medium | Pending | | |
| F10.2.08 | `archiveOldData()` | Moves historical data (> 2 years) to archive tables. Keeps main tables performant. Preserves data integrity. | 🟢 Low | Pending | | |
| F10.2.09 | `monitorDatabasePerformance()` | Tracks query execution times. Logs slow queries (> 500ms). Identifies optimization opportunities. | 🟢 Low | Pending | | |

### 10.3 Cleanup
| ID | Function | Description | Priority | Status | Assignee | Target Date |
|:---|:---------|:------------|:--------:|:------:|:---------|:------------|
| F10.3.01 | `handleAuthenticationError()` | Centralizes auth error handling. Logs failure, shows appropriate message, redirects to login if session invalid. | 🟠 High | Pending | | |
| F10.3.02 | `handleAuthorizationError()` | Handles permission denied errors. Shows "Access Denied" message with required permission. Logs attempt. | 🟠 High | Pending | | |
| F10.3.03 | `cleanupAbandonedSessions()` | Removes expired session records from database. Runs daily. Prevents table bloat. Returns deleted count. | 🟡 Medium | Pending | | |
| F10.3.04 | `cleanupExpiredLogins()` | Removes login attempt records older than 30 days. Keeps database lean. Runs with session cleanup. | 🟡 Medium | Pending | | |
| F10.3.05 | `wipeTemporaryFiles()` | Deletes temp files created during exports, prints. Clears cache directory. Runs on app shutdown. | 🟡 Medium | Pending | | |
| F10.3.06 | `retryFailedOperation(op, max)` | Generic retry wrapper. Attempts operation up to max times with exponential backoff. For network/hardware operations. | 🟡 Medium | Pending | | |
| F10.3.07 | `handleNetworkError(error)` | Handles offline scenarios gracefully. Shows "Working offline" indicator. Queues sync operations. | 🟡 Medium | Pending | | |
| F10.3.08 | `queueNotification(message, priority)` | Queues multiple notifications to prevent overlap. Priority: 'high', 'normal', 'low'. Shows sequentially. | 🟡 Medium | Pending | | |
| F10.3.09 | `formatTimestamp(datetime)` | Formats datetime for log display. Uses locale settings. Format: "Dec 8, 2025 2:30:45 PM". | 🟡 Medium | Pending | | |
| F10.3.10 | `isValidCurrency(value)` | Validates currency value: positive, max 2 decimal places, within range. Returns `boolean`. | 🟡 Medium | Pending | | |
| F10.3.11 | `isRequiredFieldPresent(field)` | Checks if form field has value. Handles null, undefined, empty string, whitespace. Returns `boolean`. | 🟡 Medium | Pending | | |
| F10.3.12 | `isBoundaryValueValid(val, min, max)` | Range validation helper. Checks val >= min && val <= max. Used for quantity, price limits. Returns `boolean`. | 🟡 Medium | Pending | | |
| F10.3.13 | `formatPercentage(value)` | Formats decimal as percentage string: 0.125 → "12.5%". Used for reports and analytics display. | 🟢 Low | Pending | | |

**Phase 10 Total: 30 functions**

---

## 📊 Development Progress

| Phase | Focus | Total | ✅ Done | 🔄 Progress | ⏳ Pending | Priority |
|:-----:|:------|:-----:|:------:|:-----------:|:---------:|:--------:|
| **0** | Project Setup & Foundation | 30 | 0 | 0 | 30 | 🔴 Critical |
| **1** | Authentication & Users | 46 | 0 | 0 | 46 | 🔴 Critical |
| **2** | Product & Inventory | 33 | 0 | 0 | 33 | 🔴 Critical |
| **3** | POS & Sales | 29 | 0 | 0 | 29 | 🔴 Critical |
| **4** | Receipt & Printing | 19 | 0 | 0 | 19 | 🟠 High |
| **5** | Barcode Scanner | 10 | 0 | 0 | 10 | 🟠 High |
| **6** | Reports & Analytics | 28 | 0 | 0 | 28 | 🟠 High |
| **7** | Audit Logging | 14 | 0 | 0 | 14 | 🟠 High |
| **8** | Settings & Config | 15 | 0 | 0 | 15 | 🟠 High |
| **9** | Backup & Recovery | 18 | 0 | 0 | 18 | 🔴 Critical |
| **10** | Health & Maintenance | 30 | 0 | 0 | 30 | 🟡 Medium |
| | **TOTAL** | **272** | **0** | **0** | **272** | |

---

## Dependency Graph

```
Phase 0 (Foundation)
    │
    ├── Phase 1 (Auth) ──────────────────┐
    │       │                            │
    │       ├── Phase 2 (Inventory) ─────┤
    │       │       │                    │
    │       │       ├── Phase 3 (POS) ───┼── Phase 7 (Audit)
    │       │       │       │            │
    │       │       │       ├── Phase 4 (Printing)
    │       │       │       │
    │       │       │       ├── Phase 5 (Scanner)
    │       │       │       │
    │       │       └───────┴── Phase 6 (Reports)
    │       │
    │       └── Phase 8 (Settings)
    │
    └── Phase 9 (Backup)
            │
            └── Phase 10 (Maintenance) ← All phases complete
```

---

## Quick Start Checklist

- [ ] **Phase 0**: Database, utilities, notifications, error handling
- [ ] **Phase 1**: Login, sessions, users, roles, permissions
- [ ] **Phase 2**: Products, stock, alerts, expiry
- [ ] **Phase 3**: Cart, checkout, payment, session recovery
- [ ] **Phase 4**: Printer setup, receipt generation
- [ ] **Phase 5**: Barcode scanner integration
- [ ] **Phase 6**: Sales & inventory reports, export
- [ ] **Phase 7**: Audit logging
- [ ] **Phase 8**: Settings, store profile
- [ ] **Phase 9**: Backup, restore, security
- [ ] **Phase 10**: Monitoring, optimization, cleanup

---

## Function ID Quick Reference

Use function IDs to reference functions in other documents:

| Range | Phase | Module |
|:------|:------|:-------|
| F0.x.xx | Phase 0 | Foundation |
| F1.x.xx | Phase 1 | Authentication |
| F2.x.xx | Phase 2 | Inventory |
| F3.x.xx | Phase 3 | POS |
| F4.x.xx | Phase 4 | Printing |
| F5.x.xx | Phase 5 | Scanner |
| F6.x.xx | Phase 6 | Reports |
| F7.x.xx | Phase 7 | Audit |
| F8.x.xx | Phase 8 | Settings |
| F9.x.xx | Phase 9 | Backup |
| F10.x.xx | Phase 10 | Maintenance |

**Example references:**
- "See F1.2.01 for login implementation"
- "Stock deduction handled by F3.3.07"
- "Refer to F9.1.02 for backup procedure"

---

<div align="center">

[⬆ Back to Top](#function-catalog)

---

**Related Documentation**

[System Architecture](../system-architecture/SYSTEM-ARCHITECTURE.md) • [Test Plan](../test-plan/TEST-PLAN.md) • [Product Requirements](../../../02-planning-phase/product-requirements-document/PRODUCT-REQUIREMENTS-DOCUMENT.md)

---

*Pharmacy POS System • Function Catalog v1.1.0 • December 2025*

</div>
