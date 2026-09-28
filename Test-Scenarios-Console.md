## Test Scenarios — Console 공통 (인증·헬스)

> 생성: 2026-09-28 · 결과 기준: 최근 실행 2026-09-16 · 대상 배포 버전: `web:0.5.2 infra:0.12.9 conn:0.12.18 wf:0.5.1 app:0.5.2 data:0.5.3 cost:0.5.2 obs:0.5.0`

[← Test Scenarios](Test-Scenarios)

| 기능 | TC | 제목 | 구분 | 계층 | 최근 결과 |
|---|---|---|---|---|---|
| **console-health** | [TC-CONSOLE-HEALTH-01](#tc-console-health-01) | 콘솔 front 응답 (미로그인 → 303 리다이렉트 허용) | 정상 | contract | ✅ PASS(09-04) |
| **console-auth** | [TC-CONSOLE-AUTH-01](#tc-console-auth-01) | 로그인 API 계약 — 성공 시 access/refresh 토큰 필드 | 정상 | contract | ✅ PASS(09-04) |
|  | [TC-CONSOLE-AUTH-02](#tc-console-auth-02) | 잘못된 크리덴셜 로그인 → 4xx | 비정상 | contract | ✅ PASS(09-04) |

#### TC-CONSOLE-HEALTH-01

**콘솔 front 응답 (미로그인 → 303 리다이렉트 허용)**

| 항목 | 내용 |
|---|---|
| 기능 | `console-health` |
| 구분 | 정상 |
| 계층 | L0 contract |
| 통합 유형 | native |
| 사전 조건 | 없음 |
| CSP Tier / 수명주기 | C |
| 자동화 | 구현됨 |

절차:

1. GET / 첫 응답 < 500

결과: ✅ PASS(09-04)

#### TC-CONSOLE-AUTH-01

**로그인 API 계약 — 성공 시 access/refresh 토큰 필드**

| 항목 | 내용 |
|---|---|
| 기능 | `console-auth` |
| 구분 | 정상 |
| 계층 | L0 contract |
| 통합 유형 | native |
| 사전 조건 | 없음 |
| CSP Tier / 수명주기 | C |
| 자동화 | 구현됨 |

절차:

1. POST /api/auth/login 200
2. access_token·refresh_token 존재

결과: ✅ PASS(09-04)

#### TC-CONSOLE-AUTH-02

**잘못된 크리덴셜 로그인 → 4xx**

| 항목 | 내용 |
|---|---|
| 기능 | `console-auth` |
| 구분 | 비정상 |
| 계층 | L0 contract |
| 통합 유형 | native |
| 사전 조건 | 없음 |
| CSP Tier / 수명주기 | C |
| 자동화 | 구현됨 |

절차:

1. POST /api/auth/login 4xx (5xx 아님)

결과: ✅ PASS(09-04)

