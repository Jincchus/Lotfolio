# Lotfolio 하네스

토스증권 OAuth2 연동 주식 포트폴리오 PWA — Claude Code 컨텍스트 문서 모음.

---

## 하네스 동작 방식

| 파일 | 로드 시점 |
|------|----------|
| `CLAUDE.md` | Claude Code 시작 시 **자동** 읽힘 |
| `context/*.md` | Claude 판단 또는 "xxx.md 참고해서" 지시 시 읽힘 |
| `context/test/*.md` | 해당 기능 작업 시 명시적으로 참조 |

> `CLAUDE.md`는 매 대화마다 로드되므로 짧게 유지. 상세 내용은 `context/` 에 분리.

---

## 문서 목록

### 진입점
| 파일 | 내용 |
|------|------|
| `CLAUDE.md` | 핵심 원칙·수익률 계산·스택·작업별 참조 안내 |

### context/
| 파일 | 내용 |
|------|------|
| `conventions.md` | 네이밍·TypeScript·보안·Git·환경변수 규칙 |
| `branching.md` | 브랜치 전략 및 도메인별 개발 순서 |
| `frontend-spec.md` | lotfolio_web 스택·폴더구조·URL·규칙 |
| `backend-spec.md` | lotfolio_api 스택·폴더구조·환경변수 |
| `endpoints.md` | 전체 API 엔드포인트 목록 |
| `frontend-structure.md` | 화면별 스펙·컴포넌트·Zustand store |
| `db-schema.md` | 마이그레이션 순서 + 핵심 테이블 DDL |

### context/test/
| 파일 | 내용 |
|------|------|
| `auth.md` | 인증·토큰 흐름 체크리스트 |
| `portfolio-lot.md` | 포트폴리오·Lot·수익률 체크리스트 |
| `order.md` | 주문·체결·미체결 체크리스트 |
| `alerts.md` | 알림·관심종목 체크리스트 |
| `regression.md` | 보안·반응형·회귀 체크리스트 |

---

## 개발 Milestone

| 단계 | 작업 | 브랜치 |
|------|------|--------|
| 1 | 프로젝트 세팅 | `chore/init` |
| 2 | DB 마이그레이션 | `chore/db-migrations` |
| 3 | 토스 로그인 연동 | `feat/auth` |
| 4 | 토스증권 API 프록시·시세 | `feat/toss-proxy` |
| 5 | 매수·매도 주문·Lot 생성 | `feat/orders` |
| 6 | 포트폴리오 종목별 뷰 | `feat/portfolio-symbol` |
| 7 | Lot별 뷰 | `feat/portfolio-lot` |
| 8 | 종목 상세·차트 | `feat/stock-detail` |
| 9 | 종목 검색·관심종목 | `feat/search` |
| 10 | 알림 시스템 | `feat/alerts` |
| 11 | 카테고리·전략 규칙 | `feat/categories` |
| 12 | 외부 체결 동기화 | `feat/sync` |
