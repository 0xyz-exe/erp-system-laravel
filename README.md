# ERP System (Laravel)

[![Laravel CI](https://github.com/0xyz-exe/erp-system-laravel/actions/workflows/laravel-ci.yml/badge.svg?branch=main)](https://github.com/0xyz-exe/erp-system-laravel/actions/workflows/laravel-ci.yml)

Modular Enterprise Resource Planning system built with Laravel 13 (composer constraint ^13.17), Blade, Tailwind CSS, and transactional integrity across inventory, purchasing, sales, finance, and human resources.

[Testing and verification](docs/ENGINEERING-STATUS.md)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

Project verification and limitations: [Engineering status](docs/ENGINEERING-STATUS.md) · [Security policy](SECURITY.md).

## 1. Project Overview

The **ERP System** provides enterprises with end-to-end operational traceability:
- **Inventory & Warehouses**: Product SKUs, real-time stock balances, min-threshold alerts, and logged stock movements.
- **Purchasing**: Supplier directories, Purchase Orders (PO), and transactional Goods Receipt updating on-hand stock.
- **Sales**: Customer directory, Sales Orders (SO), pre-fulfillment inventory checks, and automatic stock deduction.
- **Finance**: Chart of accounts, multi-type ledger transactions (income/expense), and dynamic balance calculation.
- **Human Resources (HR)**: Department hierarchy, job positions, employee records, and salary administration.
- **Audit Logs**: System-wide trail recording operational events (module, action, user, timestamp).

---

## Screenshots

| Tampilan | Preview |
|---|---|
| **Dashboard Operasional ERP**<br>Ringkasan KPI katalog produk, peringatan batas minimum stok, status PO/SO aktif, saldo kas likuid, dan audit trail | ![Dashboard Operasional ERP](docs/screenshots/01-dashboard-overview.png) |
| **Katalog Inventaris & Pergudangan**<br>Manajemen SKU produk, pemantauan stok live, badge status ambang batas, dan form penyesuaian cepat | ![Katalog Inventaris & Pergudangan](docs/screenshots/02-inventory-catalog.png) |
| **Manajemen Pengadaan & Purchase Orders**<br>Penerbitan PO vendor, rincian biaya per item, tracking status pesanan, dan penerimaan barang (Goods Receipt) | ![Manajemen Pengadaan & Purchase Orders](docs/screenshots/03-purchasing-transactions.png) |
| **Akuntansi Keuangan & Buku Besar**<br>Bagan akun (COA) multi-kategori, pencatatan transaksi kredit/debit, dan mutasi saldo buku besar | ![Akuntansi Keuangan & Buku Besar](docs/screenshots/04-finance-ledger.png) |

---

## 2. Key Modules & Workflows

1. **Purchasing & Goods Receipt**:
   - Issue Purchase Order &rarr; mark goods received &rarr; atomic DB transaction increments product stock and logs incoming movement.
2. **Sales & Order Fulfillment**:
   - Create Sales Order &rarr; verify item availability &rarr; fulfill order &rarr; atomic DB transaction deducts inventory and logs dispatch.
3. **Financial Accounting**:
   - Chart of accounts (Assets, Liabilities, Equity, Revenue, Expense) tracked in minor integer units (cents) preventing floating-point discrepancies.
4. **Audit Trail**:
   - Every stock adjustment, PO generation, goods receipt, SO fulfillment, and financial entry writes an auditable event.

---

## 3. Technology Stack

- **Backend**: Laravel 13 (composer constraint ^13.17), Eloquent ORM, DB Transactions
- **Auth**: Laravel Breeze
- **Database**: SQLite (default local) / PostgreSQL compatible
- **Frontend**: Blade + Tailwind CSS + Vite
- **Testing**: PHPUnit / Pest; earlier README reported 31 tests and 92 assertions, not re-run in this review

---

## 4. Quickstart

```bash
# Clone repository
git clone https://github.com/0xyz-exe/erp-system-laravel.git
cd erp-system-laravel

# Setup environment & dependencies
cp .env.example .env
composer install
php artisan key:generate

# Run migrations & seeders
touch database/database.sqlite
php artisan migrate

# Build frontend assets
npm install
npm run build

# Start dev server
php artisan serve
```

---

## 5. Verification

```bash
# Run test suite
php artisan test

# Validate Composer
composer validate

# Audit production npm packages
npm audit --omit=dev
```

---

## 6. License

MIT License. Developed as part of the Laravel Projects Factory.
