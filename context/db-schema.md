# Lotfolio — DB 스키마

PostgreSQL. 전 테이블 `SERIAL PRIMARY KEY`. 수량 `NUMERIC(18,8)`. 가격 `NUMERIC(18,4)`.

## 마이그레이션 순서

```
001 users                        (default_category_id 컬럼 없이 생성)
002 stocks
003 categories                   (user_id → users)
004 alter_users_add_category_fk  (ALTER TABLE — 순환참조 해결)
005 lots                         (user_id, stock_id, category_id)
006 position_rules               (lot_id → lots)
007 category_rules               (category_id → categories)
008 watchlist
009 price_alerts
010 exchange_rates
011 price_snapshots              (symbol+market UNIQUE, expires_at TTL 5분)
012 orders                       (lot_id → lots nullable, 완전체결 후 연결)
013 order_fills                  (order_id → orders)
014 order_lot_allocations        (order_id, lot_id — 매도 수량 선점)
015 sell_histories               (lot_id, order_id)
016 trade_history_cache          (dedupe_key UNIQUE)
017 notification_history
018 api_sync_jobs
019 audit_logs
020 refresh_tokens               (token_hash SHA256만 저장)
021 notices
022 error_logs
023 indexes                      (복합 인덱스 일괄)
```

## 핵심 테이블

```sql
CREATE TABLE users (
  id                   SERIAL PRIMARY KEY,
  toss_user_key        BIGINT UNIQUE NOT NULL,
  name                 TEXT,
  phone                TEXT,
  role                 VARCHAR(10) NOT NULL DEFAULT 'user',  -- 'user' | 'admin' (소문자 고정)
  default_category_id  INT,                                  -- FK는 004에서 추가
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE stocks (
  id       SERIAL PRIMARY KEY,
  symbol   VARCHAR(20) NOT NULL,
  market   VARCHAR(5) NOT NULL,      -- 'KR' | 'US'
  name     TEXT NOT NULL,
  currency VARCHAR(5) NOT NULL,      -- 'KRW' | 'USD'
  UNIQUE(symbol, market)
);

CREATE TABLE categories (
  id         SERIAL PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name       VARCHAR(100) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(user_id, name)
);

CREATE TABLE lots (
  id                        SERIAL PRIMARY KEY,
  user_id                   INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  stock_id                  INT NOT NULL REFERENCES stocks(id),
  initial_quantity          NUMERIC(18,8) NOT NULL,
  remaining_quantity        NUMERIC(18,8) NOT NULL,
  purchase_price            NUMERIC(18,4) NOT NULL,      -- avg_fill_price 기준
  purchased_at              TIMESTAMPTZ NOT NULL,
  exchange_rate_at_purchase NUMERIC(18,4),               -- USD 종목만
  category_id               INT REFERENCES categories(id) ON DELETE SET NULL,
  source                    VARCHAR(10) NOT NULL DEFAULT 'APP',  -- APP | EXTERNAL | AUTO_BUY
  memo                      TEXT,
  needs_review              BOOLEAN NOT NULL DEFAULT false,
  deleted_at                TIMESTAMPTZ,                 -- soft delete (완전 매도)
  created_at                TIMESTAMPTZ NOT NULL DEFAULT now()
  -- order_id 컬럼 없음: orders.lot_id 가 역방향 참조
);

CREATE TABLE orders (
  id                SERIAL PRIMARY KEY,
  user_id           INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  stock_id          INT NOT NULL REFERENCES stocks(id),
  toss_order_id     VARCHAR(100) UNIQUE,
  order_type        VARCHAR(10) NOT NULL,  -- 'LIMIT' | 'MARKET'
  side              VARCHAR(5) NOT NULL,   -- 'BUY' | 'SELL'
  quantity          NUMERIC(18,8) NOT NULL,
  price             NUMERIC(18,4),         -- 지정가만
  status            VARCHAR(20) NOT NULL DEFAULT 'REQUESTING',
  filled_quantity   NUMERIC(18,8) NOT NULL DEFAULT 0,
  avg_fill_price    NUMERIC(18,4),
  lot_id            INT REFERENCES lots(id) ON DELETE SET NULL,  -- 완전체결 후 연결
  idempotency_key   VARCHAR(100) NOT NULL UNIQUE,
  source            VARCHAR(10) NOT NULL DEFAULT 'APP',
  error_message     TEXT,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
  -- status: REQUESTING → PENDING → PARTIAL → FILLED | FAILED | CANCELLED
);

CREATE TABLE order_lot_allocations (
  id                 SERIAL PRIMARY KEY,
  order_id           INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  lot_id             INT NOT NULL REFERENCES lots(id),
  requested_quantity NUMERIC(18,8) NOT NULL,
  filled_quantity    NUMERIC(18,8) NOT NULL DEFAULT 0,
  created_at         TIMESTAMPTZ NOT NULL DEFAULT now()
  -- 가용수량 = remaining_quantity - SUM(requested_quantity - filled_quantity) WHERE status IN (PENDING, PARTIAL)
);

CREATE TABLE position_rules (
  id                 SERIAL PRIMARY KEY,
  lot_id             INT NOT NULL REFERENCES lots(id) ON DELETE CASCADE,
  source_category_rule_id INT REFERENCES category_rules(id) ON DELETE SET NULL,
  target_profit_rate NUMERIC(8,2) NOT NULL,
  sell_ratio         NUMERIC(8,2) NOT NULL,
  order_index        INT NOT NULL,
  is_executed        BOOLEAN NOT NULL DEFAULT false,
  executed_at        TIMESTAMPTZ
);

CREATE TABLE category_rules (
  id                 SERIAL PRIMARY KEY,
  category_id        INT NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
  target_profit_rate NUMERIC(8,2) NOT NULL,
  sell_ratio         NUMERIC(8,2) NOT NULL,
  order_index        INT NOT NULL
);

CREATE TABLE sell_histories (
  id                    SERIAL PRIMARY KEY,
  lot_id                INT NOT NULL REFERENCES lots(id),
  order_id              INT REFERENCES orders(id) ON DELETE SET NULL,
  user_id               INT NOT NULL REFERENCES users(id),
  sell_price            NUMERIC(18,4) NOT NULL,
  sell_quantity         NUMERIC(18,8) NOT NULL,
  sell_date             DATE NOT NULL,
  realized_profit       NUMERIC(18,4) NOT NULL,
  exchange_rate_at_sell NUMERIC(18,4),
  created_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE watchlist (
  id         SERIAL PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  stock_id   INT NOT NULL REFERENCES stocks(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(user_id, stock_id)
);

CREATE TABLE price_alerts (
  id           SERIAL PRIMARY KEY,
  user_id      INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  stock_id     INT NOT NULL REFERENCES stocks(id),
  alert_type   VARCHAR(20) NOT NULL,   -- 'ABOVE' | 'BELOW' | 'PROFIT_RATE'
  target_value NUMERIC(18,4) NOT NULL,
  is_triggered BOOLEAN NOT NULL DEFAULT false,
  is_active    BOOLEAN NOT NULL DEFAULT true,
  triggered_at TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE trade_history_cache (
  id                SERIAL PRIMARY KEY,
  user_id           INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  symbol            VARCHAR(20) NOT NULL,
  market            VARCHAR(5) NOT NULL,
  trade_type        VARCHAR(10) NOT NULL,   -- 'BUY' | 'SELL'
  price             NUMERIC(18,4) NOT NULL,
  quantity          NUMERIC(18,8) NOT NULL,
  traded_at         TIMESTAMPTZ NOT NULL,
  external_trade_id VARCHAR(100),
  external_order_id VARCHAR(100),
  dedupe_key        VARCHAR(200) NOT NULL UNIQUE,
  lot_id            INT REFERENCES lots(id) ON DELETE SET NULL,
  is_processed      BOOLEAN NOT NULL DEFAULT false,
  raw_data          JSONB,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE refresh_tokens (
  id         SERIAL PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(64) NOT NULL UNIQUE,  -- SHA-256 해시만, 원문 저장 금지
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notification_history (
  id         SERIAL PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type       VARCHAR(30) NOT NULL,  -- TRADE_BUY | TRADE_SELL | PRICE_ALERT | SYNC_DISCREPANCY
  title      TEXT NOT NULL,
  body       TEXT,
  metadata   JSONB,
  is_read    BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE price_snapshots (
  id          SERIAL PRIMARY KEY,
  symbol      VARCHAR(20) NOT NULL,
  market      VARCHAR(5) NOT NULL,
  price       NUMERIC(18,4) NOT NULL,
  change_rate NUMERIC(8,4),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at  TIMESTAMPTZ NOT NULL,
  UNIQUE(symbol, market)
);

CREATE TABLE exchange_rates (
  id         SERIAL PRIMARY KEY,
  date       DATE UNIQUE NOT NULL,
  usd_to_krw NUMERIC(18,4) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
