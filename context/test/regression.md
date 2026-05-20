# 회귀·보안·반응형 테스트 하네스

## 보안 체크리스트

### 인증·토큰
- [ ] accessToken이 localStorage에 저장되지 않음
- [ ] refreshToken이 JS로 접근 불가 (httpOnly 쿠키)
- [ ] DB `refresh_tokens` 에 token_hash(SHA256)만 저장, 원문 없음
- [ ] 만료된 refresh_token 재사용 시 401 반환
- [ ] rotation 후 구 token으로 재요청 시 401 반환
- [ ] 로그아웃 후 쿠키 삭제 확인

### API 보안
- [ ] 인증 없는 `/api/*` 요청 → 401 반환 (refresh, callback 제외)
- [ ] 타 사용자의 Lot/주문/알림 조회 시 403 반환
- [ ] role=user가 `/admin/*` 접근 시 403 반환
- [ ] 프론트에서 토스 API 직접 호출 불가 (Network 탭 확인)

### 주문 안전장치
- [ ] 동일 idempotency_key 중복 요청 → 새 주문 미생성, 기존 결과 반환
- [ ] 매도 수량 > 보유 수량 → 백엔드 400 반환
- [ ] 미체결 중 동일 Lot 초과 매도 → 차단 (order_lot_allocations 선점 확인)
- [ ] 완전 체결 전 Lot 미생성 (부분 체결 상태에서 Lot 없음)

### Lot 독립성
- [ ] 같은 종목 재매수 시 기존 Lot remaining_quantity 변화 없음
- [ ] 신규 Lot 별도 생성 확인 (lots 테이블 레코드 수 증가)
- [ ] 종목별 뷰에서 합산 표시 / Lot별 뷰에서 분리 표시 확인

### SQL 인젝션
- [ ] 검색 입력에 `'; DROP TABLE lots; --` 입력 → 정상 검색 결과 또는 빈 결과
- [ ] 종목 symbol 파라미터에 특수문자 → 400 또는 안전한 처리

## 반응형 레이아웃

### 모바일 (~767px)
- [ ] 하단 탭 5개 표시 (홈·포트폴리오·검색·알림·설정)
- [ ] 탭 아이콘과 레이블이 겹치지 않음
- [ ] 알림 탭에 미읽음 배지 표시
- [ ] OrderModal이 화면 전체 또는 하단 시트로 표시
- [ ] 포트폴리오 카드가 세로 스크롤로 표시

### 태블릿 (768~1199px)
- [ ] 좌측 아이콘 사이드바 표시 (collapsed)
- [ ] 컨텐츠 영역이 사이드바 옆으로 배치

### 데스크톱 (1200px+)
- [ ] 좌측 전체 사이드바 (아이콘 + 레이블)
- [ ] 포트폴리오 카드 그리드 2열 이상

## 토스 API 미제공 처리 (graceful degradation)

- [ ] 호가창 데이터 없음 → 해당 영역만 숨김, 나머지 화면 정상 동작
- [ ] 종목 기본정보(PER·시총) 없음 → 해당 필드만 숨김
- [ ] 토스 API 500 오류 → 마지막 캐시 데이터 반환 (stale 표시)
- [ ] YAHOO_FINANCE_ENABLED=true 시 토스 미지원 종목 → Yahoo 폴백

## 외부 체결 동기화

- [ ] syncCron 실행 후 외부 체결 건 trade_history_cache에 is_processed=true
- [ ] 중복 체결 건 dedupe_key로 중복 무시 확인 (INSERT ON CONFLICT DO NOTHING)
- [ ] 외부 매수 체결 → lots.source='EXTERNAL' Lot 생성
- [ ] 불일치 감지 시 lots.needs_review=true + SYNC_DISCREPANCY 알림

## 수익률 계산 검증 케이스

| 케이스 | 검증 항목 |
|--------|---------|
| 일부 매도 후 Lot 수익률 | 잔여수량 기준으로 계산 (초기수량 기준 아님) |
| USD 종목 원화 환산 | 매수환율과 현재환율이 다를 때 원금·평가금액 각각 다른 환율 적용 |
| 완전 매도된 Lot | deleted_at 존재, Lot별 뷰에서 미표시 |
| 실현수익 합계 | sell_histories 전체 합산 = 홈 실현수익 표시 |

## 캐시 검증

- [ ] 동일 종목 5분 내 재요청 → DB price_snapshots 반환 (토스 API 재호출 없음)
- [ ] 5분 경과 후 요청 → 토스 API 재호출 후 캐시 갱신
- [ ] 클라이언트 Zustand 가격 캐시 30초 stale 처리 확인

## PWA

- [ ] `manifest.json` 로드 확인 (display: standalone)
- [ ] 홈 화면 추가 후 standalone 모드로 실행
- [ ] 오프라인 시 서비스 워커 캐시 페이지 표시 (네트워크 없음 안내)
