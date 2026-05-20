# lotfolio_api — 백엔드 스펙

## 기술 스택

| 항목 | 값 |
|------|-----|
| 프레임워크 | Fastify (Node.js) |
| 언어 | TypeScript |
| DB | PostgreSQL (Docker 컨테이너) — `pg` 드라이버 |
| 인증 | 토스 OAuth2 + mTLS, JWT (httpOnly 쿠키) |
| 유효성 검사 | Zod |
| 모니터링 | Sentry |
| 프로세스 관리 | PM2 |
| 포트 | 3001 |
| API prefix | `/api` |

## 폴더 구조

```
lotfolio_api/
├── src/
│   ├── app.ts                    # Fastify 앱 초기화
│   ├── server.ts                 # 진입점
│   ├── config/
│   │   ├── env.ts                # 환경변수 파싱 (zod)
│   │   └── db.ts                 # PostgreSQL 연결 풀
│   ├── plugins/
│   │   ├── auth.ts               # JWT 검증 플러그인
│   │   ├── mtls.ts               # mTLS HTTPS Agent
│   │   ├── rateLimit.ts
│   │   └── sentry.ts
│   ├── routes/
│   │   ├── auth/                 # toss.ts, callback.ts, refresh.ts
│   │   ├── orders/               # buy.ts, sell.ts, status.ts
│   │   ├── lots/                 # index.ts, [id].ts
│   │   ├── portfolio/            # index.ts
│   │   ├── stocks/               # [symbol].ts
│   │   ├── notifications/        # index.ts
│   │   ├── watchlist/            # index.ts
│   │   ├── alerts/               # index.ts
│   │   ├── categories/           # index.ts
│   │   └── sync/                 # index.ts
│   ├── services/
│   │   ├── tossApi.ts            # 토스증권 API 클라이언트 (mTLS)
│   │   ├── authService.ts
│   │   ├── orderService.ts
│   │   ├── lotService.ts
│   │   ├── syncService.ts
│   │   └── notificationService.ts
│   ├── jobs/
│   │   ├── orderPoller.ts        # 미체결 폴링 (10초/30초)
│   │   ├── syncCron.ts           # 외부 체결 동기화 (5분)
│   │   └── priceAlertCron.ts     # 가격 알림 체크
│   ├── db/
│   │   ├── migrations/           # SQL 파일 (001~023)
│   │   └── queries/              # 도메인별 쿼리 함수
│   └── utils/
│       ├── crypto.ts             # AES-256-GCM 복호화
│       ├── idempotency.ts        # Idempotency key 체크
│       └── dedupe.ts             # SHA256 dedupe key
├── package.json
└── tsconfig.json
```

## 환경변수

```env
# PostgreSQL
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=lotfolio
POSTGRES_USER=lotfolio_user
POSTGRES_PASSWORD=<strong_password>

# Fastify
API_PORT=3001
NODE_ENV=production

# JWT
JWT_SECRET=<256bit_random>
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=30d

# 토스 OAuth2
TOSS_CLIENT_ID=<id>
TOSS_CLIENT_SECRET=<secret>
TOSS_REDIRECT_URI=https://<domain>/api/auth/toss/callback
TOSS_OAUTH_BASE_URL=https://oauth2.toss.com
TOSS_API_BASE_URL=https://openapi.toss.im

# mTLS 인증서 (git 포함 절대 금지)
MTLS_CERT_PATH=/app/certs/client.crt
MTLS_KEY_PATH=/app/certs/client.key
MTLS_CA_PATH=/app/certs/ca.crt

# 사용자 정보 복호화
TOSS_USER_ENCRYPTION_KEY=<AES256_key>

# 쿠키
COOKIE_SECRET=<random>
COOKIE_DOMAIN=<domain>

# Web Push (VAPID)
VAPID_PUBLIC_KEY=<key>
VAPID_PRIVATE_KEY=<key>
VAPID_SUBJECT=mailto:<admin@domain>

# 외부 시세 API (토스 미지원 종목 폴백)
YAHOO_FINANCE_ENABLED=true

# Sentry
SENTRY_DSN=<dsn>
```

## 아키텍처 원칙

- 컨트롤러(라우트)는 얇게 유지, 비즈니스 로직은 서비스 레이어
- SQL은 `db/queries/` 에서만 작성 (라우트에서 직접 쿼리 금지)
- 토스 API 호출은 반드시 `services/tossApi.ts` 경유
- 주문 처리 순서: idempotency 확인 → DB INSERT(REQUESTING) → 토스 API → DB UPDATE
- 완전 체결 시 lots INSERT와 orders.lot_id UPDATE는 단일 트랜잭션

## 스크립트

| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 개발 서버 (ts-node-dev) |
| `npm run build` | TypeScript 빌드 |
| `npm run start` | 프로덕션 실행 |
| `npm run migrate` | DB 마이그레이션 실행 |
| `npm run lint` | ESLint |
