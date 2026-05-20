# Lotfolio — 브랜치 전략

## 브랜치 네이밍

```
<type>/<domain>[-detail]
```

| 타입 | 사용 시점 |
|------|---------|
| `feat` | 신규 기능 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변경 없는 구조 개선 |
| `chore` | 설정·의존성·CI·문서 |

## 도메인별 브랜치 목록

### 프론트엔드 (`lotfolio_web`)

| 도메인 | 브랜치 | 주요 화면·컴포넌트 |
|--------|--------|-----------------|
| 프로젝트 세팅 | `chore/init` | Next.js 세팅, PWA, Tailwind |
| 인증 | `feat/auth` | `/login`, `/callback`, 인증 가드 |
| 홈 대시보드 | `feat/home` | `/`, 포트폴리오 요약 카드 |
| 포트폴리오 종목별 뷰 | `feat/portfolio-symbol` | `/portfolio?view=symbol` |
| 포트폴리오 Lot별 뷰 | `feat/portfolio-lot` | `/portfolio?view=lot` |
| 포트폴리오 분석 뷰 | `feat/portfolio-analysis` | `/portfolio?view=analysis` |
| 종목 상세 | `feat/stock-detail` | `/stocks/[market]/[symbol]`, TradingView 차트 |
| Lot 상세 | `feat/lot-detail` | `/lots/[id]`, PositionRule 목록 |
| 주문 모달 | `feat/order-modal` | OrderModal (매수·매도 공통) |
| 미체결 주문 | `feat/pending-orders` | `/orders/pending`, 10초 폴링 |
| 종목 검색·관심종목 | `feat/search` | `/search`, watchlist |
| 알림 | `feat/alerts` | `/alerts`, 알림 히스토리 |
| 카테고리 관리 | `feat/categories` | `/settings/categories` |
| 설정 | `feat/settings` | `/settings` |

### 백엔드 (`lotfolio_api`)

| 도메인 | 브랜치 | 모듈·파일 |
|--------|--------|---------|
| 프로젝트 세팅 | `chore/init` | Fastify 앱, PM2, Docker Compose, Nginx |
| DB 마이그레이션 | `chore/db-migrations` | `db/migrations/001~023` |
| 인증 | `feat/auth` | `routes/auth/`, `services/authService.ts` |
| 토스 API 프록시 | `feat/toss-proxy` | `services/tossApi.ts`, `plugins/mtls.ts` |
| 주문·Lot 생성 | `feat/orders` | `routes/orders/`, `services/orderService.ts`, `services/lotService.ts` |
| 주문 폴링 | `feat/order-polling` | `jobs/orderPoller.ts` |
| 외부 체결 동기화 | `feat/sync` | `jobs/syncCron.ts`, `services/syncService.ts` |
| 포트폴리오 조회 | `feat/portfolio` | `routes/portfolio/` |
| 종목 시세 | `feat/stocks` | `routes/stocks/`, 캐시 전략 |
| 관심종목 | `feat/watchlist` | `routes/watchlist/` |
| 알림 시스템 | `feat/notifications` | `services/notificationService.ts`, Web Push |
| 가격 알림 크론 | `feat/price-alerts` | `jobs/priceAlertCron.ts` |
| 카테고리 | `feat/categories` | `routes/categories/` |

## 개발 순서 (의존성 기준)

```
1. chore/init              ← 프로젝트 뼈대 (프론트·백엔드 공통)
2. chore/db-migrations     ← DB 테이블 생성
3. feat/auth               ← 로그인 없으면 나머지 불가
4. feat/toss-proxy         ← 토스 API mTLS 연결
5. feat/orders             ← 주문·Lot 생성 (핵심 비즈니스 로직)
6. feat/order-polling      ← 체결 상태 추적
7. feat/portfolio-symbol   ← 기본 포트폴리오 화면
8. feat/portfolio-lot      ← Lot별 뷰 (orders 완료 후)
9. feat/stock-detail       ← 종목 상세·차트
10. feat/search            ← 종목 검색·관심종목
11. feat/alerts            ← 알림 시스템
12. feat/categories        ← 카테고리·전략 규칙
13. feat/sync              ← 외부 체결 동기화
14. feat/portfolio-analysis ← 분석 뷰 (P2)
15. feat/settings          ← 설정 (P2)
```

## 워크플로우

```
main
 └── feat/auth             ← main에서 생성
      ├── commit: 토스 OAuth2 콜백 라우트
      ├── commit: JWT 발급·갱신·로그아웃
      └── PR → main        ← squash merge
```

## 동일 기능 프론트·백엔드 병행

```
lotfolio_api:  feat/orders   ← 백엔드 먼저
lotfolio_web:  feat/orders   ← API 완료 후 프론트 연결
```
