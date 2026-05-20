# Lotfolio — API 엔드포인트 전체 목록

Base URL: `https://[domain]/api`
인증: `Authorization: Bearer <access_token>` (★ 표시 엔드포인트 제외)

## 인증 (Auth) — ★ 인증 불필요

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/auth/toss` | 토스 OAuth 리다이렉트 |
| GET | `/auth/toss/callback` | 콜백 → JWT 발급, refreshToken 쿠키 저장 |
| POST | `/auth/refresh` | ★ access_token 재발급 (httpOnly 쿠키 사용) |
| GET | `/auth/me` | 내 사용자 정보 |
| DELETE | `/auth/logout` | 로그아웃 (refresh_token 폐기) |

## 계좌 (Account) — 토스증권 API 프록시

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/account/balance` | 계좌 잔고·증거금·매수가능금액 |
| GET | `/account/holdings` | 보유 종목 목록 (현재가 포함) |
| GET | `/account/trades` | 체결 내역 (?from=&to=&type=BUY|SELL) |

## 주문 (Orders)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/orders/buy` | 매수 주문 (idempotency_key 필수) |
| POST | `/orders/sell` | 매도 주문 (lotId 지정 또는 FIFO 자동) |
| GET | `/orders/pending` | 미체결 주문 목록 |
| GET | `/orders/status/:id` | 주문 체결 상태 |
| DELETE | `/orders/:id` | 주문 취소 (미체결만) |

**매수 요청 바디**
```json
{
  "symbol": "005930",
  "market": "KR",
  "orderType": "LIMIT",
  "quantity": 10,
  "price": 78500,
  "idempotency_key": "<uuid>"
}
```

**매도 요청 바디** (Lot별 직접 선택)
```json
{
  "symbol": "005930",
  "market": "KR",
  "orderType": "LIMIT",
  "quantity": 5,
  "price": 78500,
  "lotId": 123,
  "idempotency_key": "<uuid>"
}
```

## 주식 시세 (Stocks)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/stocks/search?q=` | 종목 검색 |
| GET | `/stocks/:market/:symbol/quote` | 현재가·호가 (5분 캐시) |
| GET | `/stocks/:market/:symbol/chart` | 차트 데이터 (?period=1D|1W|1M|3M|1Y) |

## Lot

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/lots` | Lot 목록 (?stockId=&categoryId=&sort=profit|date) |
| GET | `/lots/:id` | Lot 상세 (수익률·PositionRule 포함) |
| PATCH | `/lots/:id` | Lot 수정 (categoryId, memo) |
| DELETE | `/lots/:id` | Lot 소프트 삭제 |

## PositionRule (Lot 목표 알림)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/lots/:id/position-rules` | Lot의 PositionRule 목록 |
| POST | `/lots/:id/position-rules` | PositionRule 추가 |
| PATCH | `/position-rules/:id` | 수정 |
| DELETE | `/position-rules/:id` | 삭제 |

## 카테고리 (Categories)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/categories` | 카테고리 목록 |
| POST | `/categories` | 생성 |
| PATCH | `/categories/:id` | 수정 (이름 등) |
| DELETE | `/categories/:id` | 삭제 |
| GET | `/categories/:id/rules` | CategoryRule 목록 |
| POST | `/categories/:id/rules` | CategoryRule 추가 |
| PATCH | `/category-rules/:id` | CategoryRule 수정 |
| DELETE | `/category-rules/:id` | CategoryRule 삭제 |

## 포트폴리오 분석

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/portfolio/summary` | 총 평가금액·수익률·오늘손익 |
| GET | `/portfolio/holdings` | 종목별 뷰 데이터 (합산 평균가·수익률) |
| GET | `/portfolio/lots` | Lot별 뷰 데이터 |
| GET | `/portfolio/analysis` | 분석 뷰 (자산 배분 파이차트 데이터) [P2] |

## 관심종목 (Watchlist)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/watchlist` | 관심종목 목록 (현재가 포함) |
| POST | `/watchlist` | 추가 ({ symbol, market }) |
| DELETE | `/watchlist/:id` | 삭제 |

## 가격 알림 (Alerts)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/alerts` | 알림 설정 목록 |
| POST | `/alerts` | 등록 (ABOVE | BELOW | PROFIT_RATE) |
| PATCH | `/alerts/:id` | 수정·비활성화 |
| DELETE | `/alerts/:id` | 삭제 |

## 알림 히스토리 (Notifications)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/notifications` | 알림 목록 (?unread=true&page=) |
| PATCH | `/notifications/:id/read` | 단건 읽음 |
| PATCH | `/notifications/read-all` | 전체 읽음 |
| POST | `/notifications/subscribe` | Web Push 구독 등록 (VAPID) |

## 동기화 (Sync)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/sync/trades` | 외부 체결 수동 동기화 (크론 또는 수동) |

## 환율 (Exchange Rates)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/exchange-rates/current` | 현재 환율 |
| GET | `/exchange-rates?date=` | 날짜별 환율 |

## 관리자 (Admin) — role=admin 전용

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/admin/users` | 사용자 목록 |
| PATCH | `/admin/users/:id/role` | role 변경 |
| GET | `/admin/error-logs` | 에러 로그 |
| GET | `/admin/audit-logs` | 감사 로그 |
| POST | `/admin/exchange-rates` | 환율 수동 등록 |
| GET | `/admin/notices` | 공지 목록 |
| POST | `/admin/notices` | 공지 작성 |
| PATCH | `/admin/notices/:id` | 공지 수정 |
| DELETE | `/admin/notices/:id` | 공지 삭제 |
