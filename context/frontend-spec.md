# lotfolio_web — 프론트엔드 스펙

## 기술 스택

| 항목 | 값 |
|------|-----|
| 프레임워크 | Next.js 15 (App Router) |
| 언어 | TypeScript |
| 스타일 | Tailwind CSS |
| 상태관리 | Zustand |
| 차트 | TradingView Lightweight Charts |
| 플랫폼 | 모바일 우선 PWA (반응형) |
| 포트 | 3000 |
| 백엔드 API | `NEXT_PUBLIC_API_BASE_URL` (기본: `https://<domain>/api`) |

## 폴더 구조

```
lotfolio_web/
├── app/
│   ├── layout.tsx                # HTML shell, PWA 메타태그, Sentry
│   ├── (auth)/
│   │   ├── login/page.tsx        # 토스 로그인 버튼
│   │   └── callback/page.tsx     # 백엔드 redirect 수신 → /api/auth/refresh → /
│   └── (app)/
│       ├── layout.tsx            # 인증 가드 + 네비게이션 (모바일:하단탭 / 데스크톱:사이드바)
│       ├── page.tsx              # / 홈 대시보드
│       ├── portfolio/page.tsx    # ?view=symbol|lot|analysis
│       ├── portfolio/[lotId]/page.tsx
│       ├── stocks/[market]/[symbol]/page.tsx
│       ├── lots/[id]/page.tsx
│       ├── orders/pending/page.tsx   # 10초 폴링 (마운트 시 시작)
│       ├── search/page.tsx
│       ├── alerts/page.tsx       # ?tab=action-required|all|settings
│       ├── settings/page.tsx
│       └── settings/categories/page.tsx
├── components/
│   ├── ui/                       # 공통 UI
│   ├── chart/                    # TradingView 래퍼
│   ├── lot/                      # LotCard, LotList
│   ├── order/                    # OrderModal, OrderForm
│   └── layout/                   # BottomTabNav, SidebarNav, Header
├── lib/
│   ├── api.ts                    # fetch 클라이언트 (토큰 인터셉터, 401 → refresh 재시도)
│   └── utils.ts
├── store/
│   ├── authStore.ts              # { accessToken, user, setTokens, clear }
│   ├── portfolioStore.ts
│   ├── orderStore.ts
│   └── notificationStore.ts     # { actionRequiredCount }
└── types/index.ts
```

## URL 구조

| URL | 화면 | 인증 |
|-----|------|------|
| `/login` | 토스 로그인 | 불필요 |
| `/callback` | OAuth 콜백 처리 | 불필요 |
| `/` | 홈 대시보드 | 필요 |
| `/portfolio` | 종목별 뷰 (기본) | 필요 |
| `/portfolio?view=lot` | Lot별 뷰 | 필요 |
| `/portfolio?view=analysis` | 분석 뷰 (P2) | 필요 |
| `/portfolio/[lotId]` | Lot 상세 | 필요 |
| `/stocks/[market]/[symbol]` | 종목 차트 + Lot 목록 | 필요 |
| `/orders/pending` | 미체결 주문 | 필요 |
| `/search` | 종목 검색 + 관심종목 | 필요 |
| `/alerts` | 알림 목록 | 필요 |
| `/settings` | 설정 | 필요 |
| `/settings/categories` | 카테고리 관리 | 필요 |
| `/admin` | 관리자 (role=admin만) | 필요 |

## 반응형 레이아웃

| 구분 | 범위 | 네비게이션 |
|------|------|-----------|
| 모바일 | ~767px | 하단 탭 5개 |
| 태블릿 | 768~1199px | 좌측 아이콘 사이드바 |
| 데스크톱 | 1200px+ | 좌측 전체 사이드바 |

하단 탭: 홈 / 포트폴리오 / 검색 / 알림 / 설정

## 인증 흐름 (프론트 기준)

1. `(app)/layout.tsx` — accessToken 없으면 `POST /api/auth/refresh` 시도
2. 성공 → accessToken을 Zustand 메모리에 저장, 정상 진입
3. 실패(401) → `/login` redirect
4. 모든 API 요청: `lib/api.ts`에서 Authorization 헤더 자동 주입
5. 응답 401 → refresh 재시도 → 실패 시 `/login` redirect

## 주요 규칙

- Server Component 기본, `"use client"` 필요한 경우만 사용
- 모든 API 호출은 `lib/api.ts` 경유
- 토스 API 직접 호출 절대 금지
- 포트폴리오 뷰 선택은 `?view=` 쿼리 파라미터로 관리
- 주문 모달: 어느 화면에서든 진입 가능 (페이지 이동 없음)
- `/orders/pending` 마운트 시 10초 폴링 시작, 언마운트 시 중지

## 스크립트

| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 개발 서버 (포트 3000) |
| `npm run build` | 프로덕션 빌드 |
| `npm run start` | 프로덕션 실행 |
| `npm run lint` | ESLint |
