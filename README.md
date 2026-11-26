# DEUS HABITS & FINANCE: DUAL-RUNTIME TELEGRAM BOT & MINI APP ARCHITECTURE
> **Autonomous Habit Tracking, Hydration Telemetry, Personal Finance Mini App (TMA), and Real-Time Open Banking Integration**

[![Specification](https://img.shields.io/badge/Specification-IEEE%201016%20Conventions-purple.svg)]()
[![Bot](https://img.shields.io/badge/Telegram%20Bot-aiogram%203.x%20%2B%20APScheduler-blue.svg)]()
[![Mini App](https://img.shields.io/badge/Mini%20App-React%2018%20%2B%20TypeScript%20%2B%20Tailwind-blue.svg)]()
[![API](https://img.shields.io/badge/API-FastAPI%20%2B%20HMAC--SHA256%20initData-green.svg)]()
[![Storage](https://img.shields.io/badge/Storage-SQLite%20WAL%20(aiosqlite)-orange.svg)]()
[![CI/CD](https://img.shields.io/badge/CI%2FCD-ARM64%20Multi--Stage%20Docker-blue.svg)]()

---

> [!NOTE]
> **Repository Scope & Architectural Showcase**:
> This repository serves as a **System Architecture & Technical Specifications Showcase** presenting the dual-runtime async architecture, Open Banking webhook ledger invariants, split-transaction accounting model, cryptographic Telegram Mini App authentication, and ARM64 CI/CD pipeline of **Deus Habits & Finance**.
> Production code, bot tokens, banking webhook secrets, and personal databases are maintained in a private repository.

---

## 1. Executive Summary

**Deus Habits & Finance** is a personal operating suite combining a proactive Telegram bot (`aiogram 3.x` + `APScheduler 3.x`) with an embedded React 18 / TypeScript Telegram Mini App (`FastAPI` + `Vite` + `Tailwind CSS`) inside a single lightweight ARM64 container (`256 MiB` memory budget).

Key engineering highlights:
- **Dual-Runtime Async Co-Hosting:** Runs long-polling Telegram bot handlers, timezone-aware scheduled reminders, and an asynchronous FastAPI/Uvicorn web server concurrently via `asyncio.gather()` over a shared `SQLite WAL` database.
- **Real-Time Open Banking Sync (Open Banking API):** Processes real-time card and savings-jar webhooks with per-request `aiohttp` isolation, idempotent `external_id` deduplication, timezone-normalized midnight handling (`Configured IANA Timezone`), and interactive 1-tap Telegram triage.
- **Mathematically Sound Split-Transaction Ledger:** Splits single bank transactions into multiple categories without double-debiting account balances, supporting atomic `unsplit`, cascading delete balance restoration, and UI/backend immutability locks.
- **Cryptographic TMA Authentication:** Validates Telegram `initData` payloads via `HMAC-SHA256` (`WebAppData` key derivation) and `hmac.compare_digest` with zero trust in client headers.
- **Habit & Hydration Telemetry:** Binary and numeric habit tracking, custom weekday schedules, streak calculation, 7-day/30-day ASCII heatmaps, interval water reminders, and integrity-checked `.db` backup/restore via Telegram chat.

---

## 2. Dual-Runtime System Architecture

```mermaid
graph TD
    subgraph Telegram ["Telegram Client Surface"]
        Chat["Telegram Bot Chat (Inline Triage & Quick NLP Input)"]
        TMA["Telegram Mini App (React 18 + TypeScript + Tailwind)"]
    end

    subgraph Runtime ["Single-Container Async Runtime (asyncio.gather)"]
        Aiogram["aiogram 3.x Dispatcher (FSM & Priority Routers)"]
        Sched["APScheduler 3.x (Interval Water & 22:00 Push & Weekly Backup)"]
        FastAPI["FastAPI + Uvicorn (SPA Middleware & REST API)"]
        Auth["HMAC-SHA256 initData & Webhook Secret Guard"]
    end

    subgraph Integrations ["External Banking & Persistence"]
        Mono["Open Banking API (Webhook & Statement Sync)"]
        SQLite[("SQLite 3 WAL (Habits, Hydration & Finance Ledger)")]
    end

    Chat --> Aiogram
    TMA --> FastAPI
    Mono -->|POST /open-banking/webhook/secret| FastAPI
    FastAPI --> Auth
    Aiogram --> SQLite
    Sched --> SQLite
    Sched --> Aiogram
    Auth --> FastAPI
    FastAPI --> SQLite
```

---

## 3. Technical Stack

| Tier | Technology | Purpose |
|---|---|---|
| **Bot & Scheduler** | Python 3.12, `aiogram 3.x`, `APScheduler 3.x` | Async FSM handlers, inline keyboards, timezone-aware cron/interval jobs |
| **Backend Web API** | FastAPI, Uvicorn, `aiohttp` | TMA REST endpoints, Open Banking webhook receiver, SPA fallback serving |
| **Mini App Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Lucide | 1Money-inspired 2-tap numpad, interactive SVG Donut Chart, Telegram SDK theme/haptics |
| **Database** | SQLite 3 (`journal_mode=WAL`, `aiosqlite`) | Atomic multi-table transactions with `UNIQUE` idempotency constraints |
| **Container & CI/CD** | Multi-stage Docker (`node:22-alpine` -> `python:3.12-slim`), `ubuntu-24.04-arm` | `linux/arm64` native build, non-root `1000:1000`, pre-deploy hot SQLite backups |
| **Testing** | 52+ automated unit & integration tests | DB invariants, Open Banking webhooks, FSM routing isolation, API contracts |

---

## 4. Core Functional Subsystems

1. **Habit & Hydration Tracking Engine:**
   - Binary (checkbox) and numeric (counter) habits with custom weekday schedules, archiving, and streak analytics.
   - Quick hydration logging (`+150` to `+500 ml`), undo support, ASCII progress bars, and configurable interval reminders.
   - Automated 22:00 daily summary push with 1-click inline completion buttons directly inside the notification.
2. **Personal Finance Mini App (1Money UX):**
   - Multi-currency accounts (`USD`, `EUR`, `GBP`, `USDT`, configurable multi-currency), monthly category budgets, inter-account transfers, and interactive SVG Donut Chart breakdowns.
   - 2-tap calculator numpad modal (`NumpadModal`) plus parallel natural-language quick expense parsing in chat (e.g., `350 coffee`) protected by `StateFilter(default_state)`.
3. **Real-Time Open Banking & Split Ledger:**
   - Webhook-driven ingestion with interactive Telegram triage (`Accept`, `Exclude`, `Edit Category`, `Convert to Transfer`, `Split`), savings-jar recognition, and strict balance invariants.

---

## 5. Specifications & Documentation Index

- **[System Architecture Specification](ARCHITECTURE.md)** — Dual-runtime `asyncio.gather` topology, SQLite WAL ER model, FSM router isolation, and ARM64 multi-stage CI/CD.
- **[Personal Finance & Open Banking Ledger](FINANCE_AND_OPEN_BANKING.md)** — Open Banking webhook architecture, savings-jar detection, split-transaction balance invariants, and React TMA mobile UX.
- **[Security, Reliability & Backup Governance](SECURITY_AND_RELIABILITY.md)** — Cryptographic `initData` HMAC-SHA256 validation, constant-time webhook auth, idempotent ingestion, hot `.db` backup/restore, and 52-test verification suite.
