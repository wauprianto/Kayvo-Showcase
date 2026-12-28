# Kayvo | Personal Finance Analytics

**Understand spending, plan cash flow, and make informed financial decisions.**

Portfolio case study of Kayvo (formerly NexaFinance), a personal finance analytics and budgeting application combining financial data visualization, planning tools, interactive Liquid Glass design and full-stack engineering.

> **Public showcase · Private implementation.** This repository contains product documentation and fictional examples only. No source code, real transactions, account details, or production configuration is included.

## Problem & approach

Transaction lists alone rarely explain where money goes or how current spending relates to planned obligations. Kayvo brings categorized activity, budgets, planned cash flows, and reports into a coherent personal finance workspace.

## Capabilities

| Area | What the project demonstrates |
| --- | --- |
| Dashboard | Compact Home, cash-flow summaries, categories and expandable analytical panels |\n| Wallet Vault | Interactive stacked wallet cards based on recorded balances; not payment cards |\n| Market ticker | Animated latest-available market observations, labeled sample values in demo mode |
| Transactions | Categorization, history and import workflows |
| Budgeting | Spending progress, planned amounts and remaining balances |
| Planning | Savings goals, scheduled obligations and scenario exploration |
| Reporting | Period-based summaries and charts |
| AI assistance | Natural-language exploration and explanations with user review |
| Product engineering | Mobile-oriented interface and offline-aware workflow design |

## Conceptual workflow

```mermaid
flowchart LR
    A[Transactions] --> B[Categorize and validate]
    B --> C[Budget and cash-flow calculations]
    C --> D[Dashboard]
    C --> E[Planning and reporting]
```

*Illustrative product workflow; internal implementation is intentionally omitted.*

## Example monthly summary

Fictional amounts for a demonstration month (IDR).

| Metric | Amount |
| --- | ---: |
| Income | 5,000,000 |
| Expenses | 3,200,000 |
| **Net cash flow** | **1,800,000** |
| Food budget | 1,500,000 |
| Food spending | 1,050,000 |
| Food budget remaining | 450,000 |

The fictional food budget is **70% utilized**. Net cash flow summarizes the difference between income and expenses in this scenario, not total account balances. This is an educational product example, not individualized financial advice.

## Technology & skills

- React, TypeScript, Vite, Node.js and Express
- PostgreSQL / Supabase and application data modeling
- Interactive financial visualizations, budgeting calculations, offline-aware design
- Capacitor mobile integration, Docker and automated testing

## Project status

Active development. The public showcase does not expose the private implementation or claim production readiness. The separate [interactive demo](https://nexa-finance-project2.vercel.app/?demo=1) uses local synthetic bookkeeping data; it does not expose private accounts.

[Additional illustrative case study](CASE_STUDY.md) · [Developer portfolio](https://github.com/wauprianto)
