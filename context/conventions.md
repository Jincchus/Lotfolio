# Lotfolio — 공통 규칙

## 네이밍

| 대상 | 패턴 |
|------|------|
| 타입·클래스·컴포넌트 파일 | PascalCase |
| 함수·변수·훅 | camelCase |
| DB 테이블·컬럼 | snake_case |
| API 경로 | kebab-case, 복수형 |
| 환경변수 | UPPER_SNAKE_CASE |
| Next.js 컴포넌트 파일 | PascalCase `.tsx` |
| Fastify 라우트 파일 | camelCase `.ts` |
| Zustand store 파일 | camelCase `Store.ts` |

## TypeScript

- `any` 금지 — `unknown` + narrowing 사용
- 공개 경계(함수 인자·반환값)에 명시적 타입 필수
- DTO / API 요청·응답 타입은 `lotfolio_web/types/index.ts` 또는 `lotfolio_api/src/types/` 에서 관리

## API 응답 포맷

**성공**
```json
{ "success": true, "data": { ... } }
```

**페이지네이션**
```json
{ "success": true, "data": { "items": [...], "total": 100, "page": 1, "limit": 20 } }
```

**에러**
```json
{ "success": false, "error": { "code": "ERR_CODE", "message": "설명" } }
```

## DB 규칙

- ID: 전 테이블 `SERIAL PRIMARY KEY` (UUID 미사용)
- 수량: 전 테이블 `NUMERIC(18,8)` (미국주식 소수점 대응)
- 가격: `NUMERIC(18,4)`
- Soft delete: `deleted_at TIMESTAMPTZ` 컬럼 (물리 삭제 금지)
- SQL: Parameterized query 전용, 문자열 interpolation 금지
- PostgreSQL 포트: `127.0.0.1:5432`만 바인딩

## 보안

- access_token: Zustand 메모리 저장만 허용, localStorage/sessionStorage 금지
- refresh_token: DB에 SHA256 해시(`token_hash`)만 저장, 원문 저장 금지
- refresh_token rotation 필수: 재발급 시 구 토큰 `revoked_at` 세팅 후 신규 INSERT
- 토스 API: 프론트엔드 직접 호출 금지, 반드시 Fastify 백엔드 프록시 경유
- mTLS 인증서: 서버 파일시스템에만 보관, git에 절대 포함 금지 (`.gitignore`에 `certs/` 추가)
- 주문 수량: 백엔드에서 재검증 (클라이언트 값 불신)
- 매도 초과 방지: `order_lot_allocations` 선점 후 토스 API 호출
- Rate limit: Fastify rate-limit 플러그인 전 엔드포인트 적용

## Git

- 브랜치: `feat/<domain>`, `fix/<domain>-<issue>`, `chore/<domain>`
- 도메인 1개 = 브랜치 1개 (혼합 금지)
- 프론트·백엔드 같은 기능이면 동일 브랜치명
- PR 제목: `feat(<domain>): 짧은 설명`
- Squash merge to `main`

## 환경변수 관리

- 루트 `.env` 파일 하나를 Docker Compose, PM2 ecosystem.config.js 가 공유
- 프론트 공개 값만 `NEXT_PUBLIC_` 접두사
- 인증서 경로만 환경변수로 참조 (`MTLS_CERT_PATH` 등)

