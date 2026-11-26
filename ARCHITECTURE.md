# System Architecture Specification (Deus Habits & Finance)
> **Structured following IEEE 1016 SDD conventions**

---

## 1. Dual-Runtime Async Co-Hosting Topology

Rather than deploying separate containers for the Telegram bot, cron scheduler, and Mini App API—which would duplicate SQLite WAL lock management and inflate memory footprint—**Deus Habits & Finance** co-hosts all three subsystems inside a single Python `asyncio` event loop (`bot/main.py`):

```mermaid
sequenceDiagram
    autonumber
    participant Main as bot/main.py (asyncio.gather)
    participant Bot as aiogram Dispatcher
    participant Sched as APScheduler (AsyncIOScheduler)
    participant Web as Uvicorn (FastAPI app)
    participant DB as SQLite 3 WAL

    Main->>DB: Initialize schema & idempotent column migrations
    Main->>Bot: Register chat menu WebApp button & priority routers
    Main->>Sched: Schedule interval hydration & 22:00 / Sunday jobs
    par Concurrent Tasks
        Main->>Bot: dp.start_polling(bot)
        Main->>Web: uvicorn.Server(config).serve()
    end
```

### Router Priority & FSM State Isolation
A subtle bug in multi-feature Telegram bots occurs when a free-text regex parser (e.g., `350 coffee`) intercepts numeric input intended for an active FSM step (such as entering a split-transaction breakdown).
- **Architectural Fix:** `build_dispatcher()` registers `open_banking_router` ahead of `finance_router`, and the quick-expense text handler is explicitly constrained with `StateFilter(default_state)` so active FSM states are never shadowed.

---

## 2. Relational Schema & Entity-Relationship Model

The SQLite 3 database operates in `WAL` mode and manages both habit/hydration state and the multi-currency financial ledger:

```mermaid
erDiagram
    finance_accounts ||--o{ finance_transactions : "account_id"
    finance_categories ||--o{ finance_transactions : "category_id"
    finance_transactions ||--o{ finance_transactions : "parent_id (split children)"

    habits ||--o{ habit_logs : "habit_id"

    finance_accounts {
        int id PK
        int user_id
        string name
        string currency "USD, EUR, GBP, USDT"
        decimal initial_balance
        decimal current_balance
        string bank_account_id
        string bank_account_kind
        int is_archived
    }

    finance_categories {
        int id PK
        int user_id
        string name
        string category_type "expense, income"
        string icon_name
        string color
        decimal monthly_budget
        int is_archived
    }

    finance_transactions {
        int id PK
        int user_id
        int account_id FK
        int category_id FK
        string tx_type "expense, income, transfer"
        decimal amount
        string description
        string transaction_date
        string external_id UK "Idempotent webhook key"
        int parent_id FK "Split parent reference"
        int is_split
        int is_ignored
    }

    habits {
        int id PK
        int user_id
        string title
        string habit_type "binary, numeric"
        decimal target_value
        string schedule_days
        int is_archived
    }

    habit_logs {
        int id PK
        int habit_id FK
        string log_date
        decimal value
        int completed
    }
```

### Covering Indexes
- `idx_finance_accounts_user` on `(user_id, is_archived)`
- `idx_finance_categories_user` on `(user_id, category_type, is_archived)`
- `idx_finance_transactions_user_date` on `(user_id, transaction_date)`
- `ux_fin_tx_external` (UNIQUE) on `(external_id)` preventing duplicate webhook processing
- `ux_fin_acc_bank` (UNIQUE) on `(bank_account_id)`

---

## 3. Multi-Stage ARM64 Containerization & CI/CD

```mermaid
graph LR
    Stage1["Stage 1: node:22-alpine (Build React/TS TMA -> frontend/dist)"] --> Stage2["Stage 2: python:3.12-slim (Non-Root appuser 1000:1000)"]
    Stage2 --> GHCR["Push linux/arm64 Image to GHCR"]
    GHCR --> Backup["Root Container Hot SQLite Pre-Deploy Backup"]
    Backup --> Deploy["docker compose up -d (Port <APP_PORT>, 256 MiB Limit)"]
    Deploy --> Health["Adaptive /health Poll (2s interval, 15 attempts)"]
```

- **Native ARM64 Pipeline:** Built on `ubuntu-24.04-arm` runners targeting `linux/arm64` cloud instances with strict `256 MiB` container memory ceilings.
- **SPA Fallback Middleware (`bot/api/app.py`):** Serves `frontend/dist` directly from FastAPI while bypassing `/api/*`, `/docs`, `/openapi.json`, and `/health`.

---

## 4. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [Personal Finance & Open Banking Ledger](FINANCE_AND_OPEN_BANKING.md)
- [Security, Reliability & Backup Governance](SECURITY_AND_RELIABILITY.md)
