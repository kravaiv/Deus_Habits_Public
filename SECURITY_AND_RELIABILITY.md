# Security, Reliability & Backup Governance (Deus Habits & Finance)

---

## 1. Cryptographic Authentication Architecture

### 1.1. Telegram Mini App `initData` Verification (`bot/api/auth.py`)
The Mini App API never trusts raw user IDs or unverified client headers. Every API request must supply the signed `Telegram.WebApp.initData` payload, verified server-side using `HMAC-SHA256` with the bot's secret token:

```python
def validate_telegram_init_data(init_data: str, bot_token: str) -> dict | None:
    parsed = dict(urllib.parse.parse_qsl(init_data, keep_blank_values=True))
    received_hash = parsed.pop("hash", None)
    if not received_hash:
        return None

    data_check_string = "\n".join(
        f"{k}={v}" for k, v in sorted(parsed.items())
    ).encode("utf-8")

    secret_key = hmac.new(b"WebAppData", bot_token.encode("utf-8"), hashlib.sha256).digest()
    calculated_hash = hmac.new(secret_key, data_check_string, hashlib.sha256).hexdigest()

    if hmac.compare_digest(calculated_hash, received_hash):
        user_json = parsed.get("user")
        return json.loads(user_json) if user_json else None
    return None
```

### 1.2. Admin Allowlist & Constant-Time Webhook Validation
- **User Allowlist:** Verified `user.id` values are checked against `settings.ADMIN_IDS` loaded exclusively from `.env`.
- **Webhook Secret Guard:** Inbound Open Banking webhooks verify the path secret using `hmac.compare_digest` to prevent timing side-channel attacks.
- **HTML Injection Protection:** Dynamic Telegram notifications sanitize descriptions via `html.escape` with automatic plain-text fallback on entity parse errors.

---

## 2. Idempotency & Data Integrity

| Failure / Attack Vector | Architectural Safeguard |
|---|---|
| **Duplicate Webhook Delivery** | `UNIQUE` index `ux_fin_tx_external` on `external_id` guarantees idempotent ingestion under bank retries or network timeouts. |
| **Savings-Jar Double Counting** | Direct jar-side webhook events are suppressed while card-side transfers are matched via strict word-boundary regexes. |
| **Split Balance Corruption** | Single-debit parent model + atomic transaction boundaries + backend/UI immutability locks on split amounts and accounts. |
| **FSM Handler Shadowing** | Priority router ordering + `StateFilter(default_state)` on quick-text expense parsing. |

---

## 3. SQLite WAL Hot Backups & Integrity-Checked Restore

1. **Automated Weekly Chat Backup:** `APScheduler` exports a consistent SQLite `.db` snapshot directly to the administrator's Telegram chat every Sunday at 23:00.
2. **On-Demand Export & Integrity-Checked Restore:** Users can export `.db` snapshots on demand or upload a `.db` file to restore state after automated integrity verification.
3. **CI/CD Pre-Deploy Root-Container Backup:** Before every container restart, the GitHub Actions deployment pipeline runs an isolated root utility container (`docker run --rm -u 0 ...`) to snapshot the live SQLite volume (`predeploy_YYYYMMDD_HHMMSS.db`) with 5-snapshot rolling rotation, followed by non-root `1000:1000` permission normalization.

---

## 4. Automated Verification Suite (`52+` Tests)

- `test_open_banking_integration.py` (12 tests): Webhook idempotency, `Configured IANA Timezone` midnight transitions, savings-jar detection, split/unsplit/cascade-delete balance invariants, and legacy DB migration.
- `test_open_banking_routing.py` (2 tests): FSM state isolation and router priority verification.
- `test_finance_api.py` (12 tests): Multi-currency accounts, atomic transfers, donut aggregations, and text parsing.
- `test_database.py`, `test_habit_history.py`, `test_water_hours.py`, `test_stats_dashboard.py` (26 tests): Habit scheduling, streaks, hydration intervals, and dashboard metrics.

---

## 5. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Personal Finance & Open Banking Ledger](FINANCE_AND_OPEN_BANKING.md)
