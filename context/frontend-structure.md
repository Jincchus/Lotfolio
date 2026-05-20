# Lotfolio — 화면 구조 및 컴포넌트

## 네비게이션 5개 탭 (모바일 기준)

| 탭 | 경로 | 서브화면 |
|----|------|---------|
| 홈 | `/` | — |
| 포트폴리오 | `/portfolio` | `/portfolio?view=lot`, `/portfolio?view=analysis`, `/lots/[id]` |
| 검색 | `/search` | `/stocks/[market]/[symbol]` |
| 알림 | `/alerts` | — |
| 설정 | `/settings` | `/settings/categories` |

공통 플로팅: 어디서든 OrderModal 오픈 가능

---

## 화면별 핵심 스펙

### / — 홈 대시보드
- 상단: 총 평가금액, 오늘 손익(금액·%), 총 수익률
- 실현/미실현 수익 분리 표시
- 관심종목 상위 5개 실시간 시세
- 달성 임박 PositionRule 목록 (클릭 → 해당 종목 상세)
- 최근 체결 내역 3건

### /portfolio — 포트폴리오
**공통 상단**: 총 투자원금 / 총 평가금액 / 수익률 KPI

**종목별 뷰** (`?view=symbol`)
- 보유 종목 카드 목록 (합산 평균가·현재가·수익률·평가금액·보유수량)
- 정렬: 수익률·평가금액·매수일
- 카드 클릭 → `/stocks/[market]/[symbol]`

**Lot별 뷰** (`?view=lot`)
- 종목 그룹핑 (카테고리별 / 종목별)
- Lot 카드: 매수일·매수가·잔여수량·현재 수익률·목표 달성 뱃지
- 자동매수 Lot: 🔄 아이콘
- Lot 카드 클릭 → `/lots/[id]`

**분석 뷰** (`?view=analysis`, P2)
- 자산 배분 파이차트 (종목별·카테고리별)

### /stocks/[market]/[symbol] — 종목 상세
- 현재가·등락률 실시간
- TradingView 차트 (1D/1W/1M/3M/1Y)
- 호가창 (매수·매도 상위 5단계) — 토스 API 미제공 시 숨김
- 내 보유 현황: 현재 포트폴리오 뷰 기준 자동 표시
- [매수] [매도] 버튼 → OrderModal 오픈
- ♥ 관심종목 추가/제거

### /lots/[id] — Lot 상세
- 매수가·매수일·초기수량·잔여수량
- 투자원금·평가금액·미실현손익·실현손익
- PositionRule 목록 (단계별 목표 수익률 + 상태)
- 카테고리 태그, 메모 입력
- 이 Lot의 매도 내역
- [이 Lot 매도하기] → OrderModal(Lot 선택 고정)

### /orders/pending — 미체결 주문
- 10초 폴링 (마운트 시 시작, 언마운트 시 중지)
- PENDING·PARTIAL 상태 주문 목록
- 주문 취소 버튼

### /search — 종목 검색 + 관심종목
- 검색 입력 → 실시간 종목 검색
- 결과 클릭 → 종목 상세
- 관심종목 목록 (현재가·등락률)
- 관심종목에서 바로 OrderModal 오픈 버튼

### /alerts — 알림
- `?tab=action-required` : 조치 필요 알림 (달성 임박 PositionRule 등)
- `?tab=all` : 전체 알림 히스토리
- `?tab=settings` : 가격 알림 설정 목록·관리
- 알림 클릭 → 해당 종목 상세 이동

### /settings — 설정
- 포트폴리오 기본 뷰 선택 (종목별/Lot별)
- 기본 카테고리 지정
- 계정 정보 (토스 연결 상태)
- 로그아웃

### /settings/categories — 카테고리 관리
- 카테고리 CRUD
- 각 카테고리에 CategoryRule 추가·수정·삭제
- CategoryRule: 목표 수익률 + 참고 매도 비율 + 순서

---

## 공통 컴포넌트

| 컴포넌트 | 위치 | 역할 |
|----------|------|------|
| `OrderModal` | `components/order/` | 매수·매도 주문 폼 (어디서든 오픈) |
| `LotCard` | `components/lot/` | Lot 카드 (뷰별 변형) |
| `BottomTabNav` | `components/layout/` | 모바일 하단 탭 |
| `SidebarNav` | `components/layout/` | 데스크톱 사이드바 |
| `TradingViewChart` | `components/chart/` | TradingView 래퍼 |

## Zustand Store 구조

| Store | 주요 상태 |
|-------|---------|
| `authStore` | `accessToken`, `user`, `setTokens()`, `clear()` |
| `portfolioStore` | `viewMode` (symbol/lot/analysis), `holdings`, `lots` |
| `orderStore` | `pendingOrders`, `openModal(symbol, side, lotId?)` |
| `notificationStore` | `actionRequiredCount`, `unreadCount` |
