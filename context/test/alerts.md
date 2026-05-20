# 알림 테스트 하네스

## Prerequisites

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:3001`
- Web Push: VAPID 키 설정
- 브라우저 알림 권한 허용

## 알림 화면 (/alerts)

- `?tab=action-required`: 달성 임박 PositionRule 등 조치 필요 알림
- `?tab=all`: 전체 알림 히스토리 (페이지네이션)
- `?tab=settings`: 가격 알림(price_alerts) 목록·관리
- 알림 항목 클릭 → 해당 종목 상세 이동
- 읽지 않은 알림 개수 → 탭 네비게이션 배지에 표시

## 가격 알림 (PriceAlert) 설정

- 종목 상세·관심종목에서 🔔 버튼으로 등록
- 유형: ABOVE (이 가격 이상), BELOW (이 가격 이하)
- 조건 충족 시 is_triggered = true + 알림 발송
- 한 번 트리거된 알림은 비활성 처리 (is_active = false)
- /alerts?tab=settings 에서 알림 수정·삭제 가능

## PositionRule 달성 알림

- Lot 수익률이 target_profit_rate에 도달 시 알림 발송
- 알림 히스토리에 PRICE_ALERT 유형으로 기록
- Lot 상세의 PositionRule에 🔔 달성 뱃지 표시
- 달성 후 주문은 사용자가 직접 OrderModal에서 실행 (자동매도 없음)

## 체결 완료 알림

- 매수 완전 체결 → TRADE_BUY 알림 히스토리 + Web Push
- 매도 완전 체결 → TRADE_SELL 알림 히스토리 + Web Push
- 앱 내 표시: 하단 탭 알림 배지 갱신

## Web Push (PWA)

- `/notifications/subscribe` POST → 브라우저 Push 구독 등록
- 브라우저 알림 권한 미허용 시 인앱 배너만 표시
- 푸시 알림 클릭 → 앱 열림 + 해당 종목 상세 이동

## 동기화 불일치 알림

- syncCron에서 외부 체결과 내부 데이터 불일치 감지
- lots.needs_review = true 세팅
- 알림 히스토리에 SYNC_DISCREPANCY 기록
- /alerts?tab=action-required 에 표시

## 알림 읽음 처리

- 단건 읽음: `PATCH /notifications/:id/read`
- 전체 읽음: `PATCH /notifications/read-all`
- 읽음 처리 후 배지 카운트 즉시 감소
- 읽지 않은 알림 폴링: `GET /notifications?unread=true` (30초 인터벌)

## 관심종목

- `/search` 또는 종목 상세에서 ♥ 클릭 → 관심종목 추가
- 현재가·등락률 표시 (5분 캐시)
- 관심종목 목록에서 직접 OrderModal 오픈 버튼
- ♥ 재클릭 → 관심종목 삭제 확인 후 제거
- 정렬: 등락률 / 추가일 순
