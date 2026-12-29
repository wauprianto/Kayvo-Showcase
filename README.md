<div align="center">

# Kayvo
### Personal Finance Analytics

**Understand cash flow. Organize budgets. Explore financial scenarios.**  
*Kelola dompet, anggaran dan arus kas dalam satu ruang kerja.*

[Open interactive demo](https://nexa-finance-project2.vercel.app/?demo=1) · [Synthetic case study](CASE_STUDY.md) · [Developer portfolio](https://github.com/wauprianto)

**Portfolio case study · Documentation only · Private application source**  
Updated 29 December 2026 · Formerly NexaFinance

</div>

---

## Overview

Kayvo is a mobile-oriented personal finance application that brings recorded wallet balances, categorized transactions, budgeting, financial planning, portfolio tracking and shared expenses together. It connects analytical summaries to practical workflows rather than presenting disconnected charts.

The public demo uses synthetic local bookkeeping data. It does not access real accounts, initiate bank transactions or process payments.

## What's new · December 2026

| Product development | User experience |
| --- | --- |
| **Kayvo identity** | Sapphire Liquid Glass branding and Pearl Glass appearance, with a prominent balance panel. |
| **Compact Home** | Expandable financial panels and a responsive dashboard across phone, tablet and desktop. |
| **Wallet Vault** | Compact stacked wallet cards with unified accessible vector icons. Cards represent recorded accounts, not payment cards. |
| **Market ticker** | Animated market observations; demo values are illustrative and not guaranteed real-time prices. |
| **Navigation** | Searchable feature menu with keyboard shortcuts and responsive navigation. |
| **Transaction UX** | Smart category suggestions and animated success feedback after recording a transaction. |
| **Reminders** | Daily expense and scheduled-obligation reminders; availability depends on environment, configuration and device permission. |

The latest production build recorded on Vercel on 29 December includes the transaction success animation and the preceding visual updates. This refresh checked deployment metadata rather than repeating a full device acceptance test.

## Product capabilities

| Area | Scope |
| --- | --- |
| Wallets & transactions | Multi-wallet bookkeeping, categorize and search transactions, history, undo and reports. |
| Budgeting & safe-to-spend | Category budgets, progress and remaining amounts, planned obligations and configurable daily spending calculation. |
| Cash-flow planning | Calendar, savings goals, debts and receivables, scheduled income and expense scenarios, and projected balances. |
| Import & reconciliation | CSV/XLSX and supported text-based PDF imports, column mapping, merchant rules, duplicate review and reconciliation. |
| Wealth overview | Manually entered asset values, acquisition prices, allocation, liabilities and unrealized gains/losses; avoid double-counting. |
| Shared expenses | Separate group wallets, roles, bill splitting and recording settlements outside the application. |
| Analytics & Kayvo AI | Period reports and scenario exploration, local keyword-based summaries and optional AI assistance with user confirmation. |
| Offline/mobile | Local transaction queue and synchronization; shared and certain account actions require connectivity. Capacitor support for Android and iOS development builds. |

## Conceptual workflow

```mermaid
flowchart LR
    A[Recorded transactions] --> B[Categorize and reconcile]
    B --> C[Wallet and cash-flow summaries]
    C --> D[Budgets and reports]
    C --> E[Goals and scenario planning]
    D --> F[Review]
    E --> F
```

*Product-level workflow; no internal endpoints or account architecture are exposed.*

## Try the public demo

1. Open the [Kayvo synthetic demo](https://nexa-finance-project2.vercel.app/?demo=1).
2. Explore Compact Home, the wallet stack and the expense categories.
3. Review budget progress and calendar; open **Lainnya → Simulasi** to explore a hypothetical purchase.
4. Explore **Dompet bersama** with the sample members, or review the import and reconciliation workflow using non-sensitive fictional data.

The demo is separate from real accounts. Optional AI, authentic account sync, attachments, shared membership and native features may require additional configuration or permissions.

## Worked example

| Monthly synthetic metric | Amount (IDR) |
| --- | ---: |
| Income | 5,000,000 |
| Expenses | 3,200,000 |
| **Net cash flow** | **1,800,000** |
| Food budget | 1,500,000 |
| Food spent | 1,050,000 |
| Food budget remaining | 450,000 |

The food budget is **70% utilized**. Net cash flow is not the same as total wallet balance or evidence that a new expense is affordable.

[See the full example, formulas and planning scenario](CASE_STUDY.md).

## Technology & engineering

**React · TypeScript · Vite · Node.js · Express · PostgreSQL / Supabase · Capacitor · optional Gemini · Vercel**

- Financial calculations, categorized ledgers, data visualization and reconciliation.
- Responsive interface, accessible navigation, theme system and offline-aware workflows.
- Automated TypeScript, numerical, database and browser checks in the private application. This documentation refresh is not a security audit or native device certification.

## Access, privacy & limitations

- [Public demo](https://nexa-finance-project2.vercel.app/?demo=1) uses synthetic data and browser-local state.
- Transactions and shared balances are bookkeeping records, not bank balances independently verified by an institution. Settlement records do not transfer funds.
- Projections depend on recorded transactions and assumptions; ticker observations are not investment advice. AI suggestions require review.
- The source, production configuration, credentials, private account data and internal identifiers remain private. This repository is not an installable app or a guarantee of production readiness.

---

## Bahasa Indonesia

Kayvo (sebelumnya NexaFinance) memadukan pencatatan dompet, transaksi, anggaran, kalender kewajiban, simulasi arus kas, portofolio aset, patungan dan bantuan AI. Pembaruan terbaru mencakup identitas Sapphire/Pearl Glass, Compact Home, Wallet Vault, ikon yang seragam serta animasi sukses transaksi.

[Coba demo sintetis tanpa akun nyata](https://nexa-finance-project2.vercel.app/?demo=1) · [Studi kasus dan perhitungan](CASE_STUDY.md). Fitur sinkronisasi akun dan AI bergantung pada konfigurasi; tidak ada transaksi bank atau pembayaran yang diproses dalam demo.

---

**Portfolio by Prian** · [GitHub profile](https://github.com/wauprianto)  
© 2026 Kayvo. All rights reserved. This showcase does not grant a license to the private application.
