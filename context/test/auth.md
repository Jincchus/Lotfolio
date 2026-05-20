# 인증 테스트 하네스

## Prerequisites

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:3001`
- DB: PostgreSQL `lotfolio` DB
- 토스 OAuth2 sandbox 또는 실제 연동

## 로그인 흐름

- `/login` 진입 시 토스 로그인 버튼만 표시
- 버튼 클릭 → `GET /api/auth/toss` → 토스 OAuth 페이지 리다이렉트
- 토스 인증 완료 → `/api/auth/toss/callback` 처리 → `/callback` 페이지로 redirect
- `/callback` 도착 시 자동으로 `POST /api/auth/refresh` 호출
- refresh 성공 → accessToken Zustand 저장 → `/` 이동
- refresh 실패 → `/login` 재이동

## 토큰 보안

- accessToken이 localStorage/sessionStorage에 저장되지 않음 (메모리만)
- refreshToken이 httpOnly 쿠키로 전달됨 (JS로 접근 불가)
- DB의 `refresh_tokens`에 token_hash(SHA256)만 저장, 원문 없음

## 토큰 갱신 (자동)

- 만료된 accessToken으로 API 요청 → 401 응답
- `lib/api.ts` 인터셉터가 자동으로 `POST /api/auth/refresh` 호출
- 갱신 성공 → 원래 요청 자동 재시도
- 갱신 실패(쿠키 만료) → `/login` redirect

## 앱 재진입 시 인증 복구

- 브라우저 새로고침 → Zustand 초기화로 accessToken 없어짐
- `(app)/layout.tsx` 에서 자동으로 `/api/auth/refresh` 시도
- 쿠키 유효 → accessToken 재발급, 정상 진입
- 쿠키 없음/만료 → `/login` redirect

## Refresh Token Rotation

- `POST /api/auth/refresh` 호출 시 기존 token `revoked_at` 세팅 후 신규 INSERT
- 폐기된 token으로 재요청 시 401 반환
- 동일 token 두 번 사용 불가

## 로그아웃

- `DELETE /api/logout` → DB refresh_token `revoked_at` 세팅
- Zustand accessToken 초기화
- httpOnly 쿠키 삭제
- `/login` redirect

## 인증 가드

- `(app)/layout.tsx` 하위 모든 페이지: 미인증 시 `/login` redirect
- `/admin` 페이지: role='admin' 아닌 경우 403 또는 redirect

## 알려진 제약

- 토스증권 OpenAPI 미발급 상태에서는 실제 계좌 연동 불가
- 개발 단계에서는 mock 응답으로 흐름 검증
