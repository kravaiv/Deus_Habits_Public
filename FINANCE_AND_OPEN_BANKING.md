# Personal Finance & Open Banking Ledger Specification (Deus Habits & Finance)

---

## 1. Real-Time Open Banking Architecture (Partner Bank Open API)

The financial subsystem integrates directly with the **Partner Bank Open API** (`bot/services/open_banking.py`, `bot/handlers/open_banking.py`, `bot/api/finance.py`) to ingest card transactions in real time without manual data entry:

```mermaid
sequenceDiagram
    autonumber
    participant Bank as Partner Bank Open API
    participant API as FastAPI Webhook (/api/finance/open-banking/webhook/{secret})
    participant DB as SQLite 3 WAL
    participant Bot as Telegram Bot

    Bank->>API: POST StatementItem (account, amount, mcc, description, time)
    API->>API: Constant-time secret check (hmac.compare_digest)
    API->>API: Check if account is a Savings Jar (suppress duplicate balance event)
    API->>DB: Idempotent insert by external_id + atomic balance update
    alt Savings-Jar Transfer Detected
        API->>DB: Classify as inter-account transfer
    else Standard Expense / Income
        API->>Bot: Push interactive triage card (Accept / Exclude / Edit / Transfer / Split)
    end
```

### Key Engineering Details:
- **Per-Request `aiohttp` Session Isolation:** Outbound API calls (`/bank_link`, `/bank_webhook`) instantiate scoped `aiohttp` client sessions cleanly per request to prevent cross-loop session leaks.
- **Timezone Normalization (`Configured IANA Timezone`):** UTC webhook timestamps are converted to `Configured IANA Timezone` local dates so late-night transactions map to the correct local calendar day.
- **Savings-Jar Transfer Detection:** Uses strict word-boundary regular expressions (`(?<!\w)...(?!\w)`) and MCC/keyword heuristics to detect transfers to personal savings jars without false-positive substring matches, while ignoring direct jar-side webhooks to avoid double-counting.

---

## 2. Interactive Telegram Transaction Triage

Incoming bank events arrive in Telegram with an inline action keyboard:
- **Accept:** Confirms auto-assigned category.
- **Exclude (`is_ignored = 1`):** Marks service/pass-through transactions so they are excluded from spending analytics while **preserving the exact bank account balance**.
- **Edit Category:** Re-assigns any user-defined expense/income category.
- **Convert to Transfer:** Links the transaction as an inter-account transfer filtered by matching currency.
- **Split:** Launches an FSM flow allowing arbitrary multi-category allocation (e.g., `200 groceries, 150 household`).

---

## 3. Split-Transaction Ledger Invariants

Splitting a single bank transaction into $k$ sub-categories introduces severe accounting risks (double-debiting, orphaned balances on deletion, or partial edits desynchronizing parent/child totals). The ledger enforces strict mathematical invariants inside atomic SQLite transactions:

1. **Single-Debit Invariant:**
   When a transaction $T_p$ of amount $A$ is split into $k$ child rows $\{T_1, \dots, T_k\}$ with $\sum_{i=1}^k a_i = A$:
   - Parent $T_p$ is marked `is_split = 1` and retains the **sole** account balance impact ($-A$).
   - Child rows reference `parent_id = T_p.id` and carry **zero** direct balance mutation.
2. **Atomic Unsplit (`unsplit_finance_transaction`):**
   Deletes all child rows where `parent_id = T_p.id` and resets `T_p.is_split = 0` with zero net balance change.
3. **Cascading Delete Restoration (`delete_finance_transaction`):**
   - Deleting **any child slice** triggers an atomic unsplit: all sibling slices are removed and the parent returns to unsplit state, preserving the original $-A$ bank balance.
   - Deleting **the parent** removes all child slices without touching the balance, then reverses $-A$ **once** on the linked account.
4. **Backend & UI Immutability Locks:**
   Attempting to mutate the amount or account of a split parent or child slice is rejected by `update_finance_transaction` (`ValueError` -> `HTTP 400`) and locked in the frontend `NumpadModal`.

---

## 4. Telegram Mini App (React 18 + TypeScript) UX

- **1Money-Inspired 2-Tap Workflow:** Circular category grid with monthly budget progress rings, interactive SVG Donut Chart, period selector (Day / Week / Month / Year), and calculator numpad modal.
- **Native Telegram SDK Integration:** Synchronizes `Telegram.WebApp.colorScheme` and `themeChanged` events (with `prefers-color-scheme` browser fallback), `expand()`, and `HapticFeedback.impactOccurred()`.
- **WebKit OOM Protection:** All modals (`NumpadModal`, `AccountsModal`, `CategoriesModal`) return `null` when closed, and all interactive touch targets enforce $\ge 44 \times 44\text{ px}$ dimensions.

---

## 5. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Security, Reliability & Backup Governance](SECURITY_AND_RELIABILITY.md)
