# Pesticide Business ERP

A desktop program for pesticide dealers and distributors. It works without internet. This repository holds the project details only. The source code is private.

## What it does

- **Sales and purchases:** create, edit, cancel, return and duplicate invoices, with thermal, A4 and PDF printing.
- **Batches and expiry:** the oldest batch is sold first, and the program warns before stock expires.
- **Packings:** sell one product as a packet, a box or a carton.
- **Farmers, shopkeepers, dealers and suppliers:** ledger, credit limit and promise date.
- **Payments:** part payments, advances, and part cash with part online on one bill.
- **Cash book and day closing.**
- **Buying list:** what to order, how much and from whom.
- **Barcodes:** print labels, scan products and check prices.
- **Reports** in Excel, CSV and PDF.
- **Urdu or English**, with bigger text for anyone who needs it.
- **Backup** every day on the computer and in Google Drive.

## How it is built

The screens never touch the database. Every action goes through one service layer, so stock, balances and profit are always worked out in one place. A sale is saved in a single database transaction: either all of it is stored or none of it.

## Work done in December 2026

| Date | Work |
|---|---|
| 15 Dec | Cloud sync that keeps working offline |
| 23 Dec | Packings, barcode labels, Google Drive backup, day closing, buying list, split payment, Urdu and English, new invoice design |

## Built with

Electron, React, TypeScript, Vite, Tailwind CSS, SQLite and Supabase.
