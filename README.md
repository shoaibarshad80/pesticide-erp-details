# ERP Desktop Application

A production-quality ERP (Enterprise Resource Planning) desktop application built with Electron, React, Vite, and SQLite. Designed for retail/wholesale businesses with comprehensive inventory, sales, purchase, and financial management.

## Tech Stack

- **Frontend**: React 18, Vite, TypeScript, Tailwind CSS, React Router, TanStack Query, React Hook Form, Zod, Recharts, Lucide Icons
- **Backend**: Electron Main Process, Node.js, Better-SQLite3
- **Database**: SQLite with WAL mode, foreign keys enabled, indexed tables, SQL transactions
- **Printing**: 80mm Thermal Printer, A4 Printing, PDF Export
- **Exports**: Excel (xlsx), CSV, PDF

## Architecture

The application uses **Clean Architecture** with strict separation of responsibilities:

```
React UI
   ↓
Electron IPC (preload bridge)
   ↓
Service Layer (Business Logic) ← Single source of truth for calculations
   ↓
Repository Layer (Data Access)
   ↓
SQLite Database
```

**Key Principle**: React never accesses SQLite directly. Every database operation goes through the Service Layer. All calculations (stock, party balance, profit, invoice totals, dashboard values, reports) are performed only in the Service Layer.

## Folder Structure

```
erp-desktop/
├── electron/                    # Electron main process
│   ├── main/                    # App entry, window creation
│   ├── preload/                 # IPC bridge (security boundary)
│   ├── database/                # Database management
│   │   ├── DatabaseManager.ts   # SQLite connection, WAL, transactions
│   │   ├── migrations/          # Schema migrations
│   │   └── repositories/        # Data access layer (one per entity)
│   ├── services/                # Business logic layer
│   ├── ipc/                     # IPC channel handlers (one per module)
│   ├── utils/                   # Helpers, error handling
│   └── shared/                  # IPC channel constants
│
├── src/                         # React renderer process
│   ├── assets/                  # Static assets
│   ├── components/
│   │   ├── ui/                  # Reusable UI primitives (Button, Input, Modal)
│   │   ├── common/              # Common components (SearchInput, ExportButtons)
│   │   ├── forms/               # Form components
│   │   ├── tables/              # DataTable component
│   │   └── charts/              # Chart components
│   ├── context/                 # React contexts (Theme, Settings, Toast)
│   ├── hooks/                   # Custom hooks
│   ├── layouts/                 # Page layouts (MainLayout with sidebar)
│   ├── pages/                   # Page components (one folder per module)
│   │   ├── dashboard/
│   │   ├── parties/
│   │   ├── companies/
│   │   ├── categories/
│   │   ├── products/
│   │   ├── batches/
│   │   ├── sales/
│   │   ├── purchases/
│   │   ├── payments/
│   │   ├── stock/
│   │   ├── ledger/
│   │   ├── reports/
│   │   ├── settings/
│   │   └── backup/
│   ├── shared/                  # Shared types (used by both Electron and React)
│   ├── constants/               # App constants
│   ├── utils/                   # Formatting utilities
│   ├── helpers/                 # Helper functions
│   ├── lib/                     # API client (wraps preload bridge)
│   └── styles/                  # Global CSS
│
└── package.json
```

## Modules

### 1. Dashboard
Real-time KPIs: Cash in Hand, Total Receivable, Total Payable, Sales Today, Purchases Today, Monthly Sales/Purchases, Profit, Stock Value, Low Stock, Expiry Alerts, Promise Due, Recent Products, Recent Transactions, Sales vs Purchases chart, Top Products chart.

### 2. Party Management
- Types: Farmer, Shopkeeper, Supplier, Dealer, Distributor, Company Representative, Other
- Full CRUD with soft delete
- Auto-calculated balance from transactions (never manually edited)
- Ledger view, transaction history, credit limit, promise date, opening balance

### 3. Company Module
- Manage manufacturing companies
- Each company page shows: details, products, purchases, sales, stock value, profit

### 4. Category Module
- Hierarchical tree structure (parent/child)
- Product count per category

### 5. Product Module
- Fields: name, code, barcode, company, category, unit, pack size, purchase/sale rates, min stock, priority, batch tracking, expiry tracking, image, notes
- Each product page shows calculated stats: stock, purchases, sales, profit, batches

### 6. Batch Management
- Multiple batches per product
- Batch number, purchase date, expiry date, rates, quantities
- **FIFO stock deduction** (oldest batches used first)
- Expiry tracking with alerts

### 7. Sales Module
- Create/Edit/Cancel/Return/Duplicate invoices
- Thermal print (80mm), A4 print, PDF export
- Payment modes: Cash, Credit, Online
- **Single SQL transaction** for: invoice → items → stock deduction (FIFO) → batch update → stock movement → party ledger → cash book → reports refresh

### 8. Purchase Module
Mirror of Sales. On save: increase stock → create batches (if tracked) → update supplier ledger → update reports.

### 9. Payment Module
- Receive Payment / Make Payment
- Partial payment, advance payment
- Updates: party ledger, cash book, dashboard

### 10. Stock Module
- Current Stock register
- Stock Movements history
- Stock Adjustment (in/out)
- Expiry tracking, minimum stock alerts
- **Stock is NEVER manually edited** - only business transactions change stock

### 11. Ledger Module
- Auto-generated running ledgers per party
- Running balance calculated automatically
- Manual editing forbidden

### 12. Reports
Sales, Purchases, Stock, Product, Company, Category, Party, Ledger, Cash Book, Day Book, Profit & Loss, Stock Movement, Batch History, Expiry, Minimum Stock. Each report supports: search, advanced filters, sorting, pagination, print, PDF, Excel, CSV.

### 13. Printing
One reusable Print Engine supporting:
- Thermal Invoice (80mm)
- Thermal Receipt
- Thermal Summary Reports
- A4 Reports
- Print Preview
- Reprint
- Configurable header/footer from System Settings

### 14. Backup Module
- Manual backup, automatic backup
- Restore (with restart)
- Backup history with size and status

### 15. System Settings
- Business information, logo
- Invoice header/footer, report header/footer
- Currency, theme, date format
- Printer selection, numbering
- Backup settings
- Low stock threshold, expiry alert days

## Database Transactions

Every critical operation uses SQL transactions. Example for a sale:

```sql
BEGIN TRANSACTION
  -- 1. Create invoice
  INSERT INTO invoices ...
  -- 2. Create invoice items
  INSERT INTO invoice_items ...
  -- 3. Update batch quantities (FIFO)
  UPDATE batches SET quantity_sold = ..., quantity_remaining = ...
  -- 4. Create stock movements
  INSERT INTO stock_movements ...
  -- 5. Update party ledger (running balance)
  INSERT INTO ledger_entries ...
  -- 6. Update cash book (if cash sale)
  INSERT INTO cash_entries ...
COMMIT
-- If any step fails: ROLLBACK (no partial data saved)
```

## Error Handling

Centralized error handling with standardized API responses:

```typescript
// Success
{ success: true, data: {...}, meta: { page, pageSize, total, totalPages } }

// Error
{ success: false, error: { code: 'VALIDATION_ERROR', message: '...', details: {} } }
```

Error types: `ValidationError`, `NotFoundError`, `BusinessLogicError`, `InsufficientStockError`, `DatabaseError`.

## Setup & Development

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
cd erp-desktop
npm install
```

### Development
Run Vite dev server and Electron together:
```bash
npm run dev:electron
```

Or separately:
```bash
# Terminal 1: Vite dev server
npm run dev

# Terminal 2: Compile and run Electron
npm run build:electron && npm start
```

### Production Build
```bash
npm run build           # Build React frontend
npm run build:electron  # Compile Electron TypeScript
npm start               # Launch Electron (loads from dist/)
```

## Database

- SQLite database stored in: `{userData}/erp-database.db`
- WAL mode enabled for concurrent read performance
- Foreign keys enforced
- Backups stored in: `{userData}/backups/`

## Key Business Rules

1. **Service Layer is the single source of truth** - React never calculates stock, balances, profit, totals, or dashboard values.
2. **Stock never manually edited** - Only business transactions (sales, purchases, returns, adjustments) change stock.
3. **Ledger balances auto-calculated** - Manual editing forbidden; balances derived from transaction history.
4. **All critical operations are atomic** - SQL transactions ensure no partial data.
5. **Soft deletes** - Parties, products, companies, categories are deactivated, never hard-deleted.
6. **FIFO stock deduction** - Oldest batches sold first.

## Design for Future Features

- Multi-branch support (party/invoice schemas branch-aware ready)
- Cloud synchronization (service layer abstracts data operations)
- Audit logging (all stock movements and ledger entries are immutable)
- Role-based access control (IPC layer can be extended with auth middleware)

## License

MIT
