# Prime — Restaurant Intelligence

**P&L dashboard and expense intelligence for independent restaurant owners.**

> Real financial visibility beyond what your POS system shows you.

![Status](https://img.shields.io/badge/status-live%20prototype-green)
![Stack](https://img.shields.io/badge/stack-React%20%2B%20Supabase-61dafb)

## The Problem

Toast and most POS systems give restaurant owners **sales data** but not **true P&L intelligence**. Owners end up manually tracking food cost, labor cost, and vendor spend across disconnected spreadsheets — no benchmarks, no alerts, no unified view. By the time they realize margins are slipping, it's already hit the bottom line.

Prime makes the financial picture clear without needing an accountant in the room.

## What It Does

- **KPI Dashboard** — Cards and gauge dials showing real-time financial health vs. industry benchmarks
- **Expense Hierarchy** — Three-level drill-down: Category → Subcategory → Vendor
- **Smart Import** — Excel/CSV ingestion with column mapping for major distributors (Sysco, US Foods, Southern Glazer's, RNDC, WineBow)
- **Intelligent Alerts** — Surfaces cost problems before they compound
- **PDF Export** — Clean reports for ownership, partners, or accountants

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React (JavaScript) |
| Backend & Database | Supabase (Postgres + Auth + Row Level Security) |
| Data Sources | Toast POS CSV exports, distributor invoices (Excel/CSV) |
| Hosting | Replit |

## Data Flow

```
Toast POS Export ──┐
                   ├──→ Smart Import (column mapping) ──→ Supabase ──→ Dashboard
Distributor CSV ───┘                                                      │
                                                                    Alert Engine
                                                                          │
                                                                   PDF Reports
```

## Target Market

Independent restaurants under $10M annual revenue — the operators who care deeply about margins but don't have a CFO or BI team.

## Why I Built This

A friend who owns a restaurant was drowning in spreadsheets trying to understand his true food and labor costs. His POS told him what he sold, but not whether he was making money. I built Prime to give independent operators the same financial intelligence that large restaurant groups have — without the overhead.

## Status

Live prototype deployed with Supabase auth, core dashboard, and import pipeline fully built.

## License

Private — proprietary software.
