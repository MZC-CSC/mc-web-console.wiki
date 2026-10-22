# Test Specs — IV9 IAM 보완 (mc-iam-manager)
> 생성: 2026-10-13 · 기준: v07
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases) · [TC-IAM](Test-Cases-IAM)

Playwright(TypeScript) spec 소스입니다. 앵커는 `#<시나리오번호 소문자>` 입니다. IV 프로젝트(이미 설치된 Playwright)의 `tests/iv9/` 에 복사하고, 아래 IV9 전용 헬퍼 2개를 `lib/` 에 추가하면 실행됩니다. 나머지 공용 헬퍼(ui.ts, fixtures.ts, data.ts, projects.ts 등)는 [Test-Specs-Common](Test-Specs-Common).

## 실행 방법

```bash
npx playwright test tests/iam/TC-IAM-033.spec.ts          # 1건 (UI: 녹화 results/v07/recordings/v07_TC-IAM-033.webm)
npx playwright test tests/iam                           # IAM 전체
IAM_URL=https://<iam 주소> npx playwright test tests/iam/TC-IAM-011.spec.ts   # API 시나리오의 IAM 주소 지정
```

| 환경변수 | 설명 |
|---|---|
| `BASE_URL` | 웹 콘솔 주소(UI 시나리오, playwright.config 기본값) |
| `IAM_URL` | mc-iam-manager 외부 주소(API 시나리오, iam nginx 443) |
| `ADMIN_ID` / `ADMIN_PW` | 플랫폼 관리자 계정(lib/data.ts) |
| `RUN_TAG` | 결과·녹화 폴더 구분(기본 v07) |

| 파일 | 줄 | 해시 |
|---|---|---|
| [`lib/iv9.ts`](#iv9ts) | 236 | dc57737b |
| [`lib/iam-api.ts`](#iam-apits) | 39 | 03bb64c6 |
| [IV9_S01](#iv9_s01) `tests/iam/TC-IAM-001.spec.ts` | 46 | f240c994 |
| [IV9_S02](#iv9_s02) `tests/iam/TC-IAM-002.spec.ts` | 28 | 6a0b1399 |
| [IV9_S03](#iv9_s03) `tests/iam/TC-IAM-003.spec.ts` | 41 | 2c8b38a0 |
| [IV9_S04](#iv9_s04) `tests/iam/TC-IAM-004.spec.ts` | 32 | ab4f58aa |
| [IV9_S05](#iv9_s05) `tests/iam/TC-IAM-010.spec.ts` | 43 | e20d32ca |
| [IV9_S06](#iv9_s06) `tests/iam/TC-IAM-011.spec.ts` | 28 | 6338c449 |
| [IV9_S07](#iv9_s07) `tests/iam/TC-IAM-012.spec.ts` | 29 | 9eca8861 |
| [IV9_S08](#iv9_s08) `tests/iam/TC-IAM-014.spec.ts` | 26 | 897d2353 |
| [IV9_S09](#iv9_s09) `tests/iam/TC-IAM-015.spec.ts` | 28 | f8f709fe |
| [IV9_S10](#iv9_s10) `tests/iam/TC-IAM-018.spec.ts` | 35 | 9d6b4bf8 |
| [IV9_S11](#iv9_s11) `tests/iam/TC-IAM-019.spec.ts` | 30 | 35c03091 |
| [IV9_S12](#iv9_s12) `tests/iam/TC-IAM-020.spec.ts` | 44 | 84eaec86 |
| [IV9_S13](#iv9_s13) `tests/iam/TC-IAM-033.spec.ts` | 51 | 3679d729 |
| [IV9_S14](#iv9_s14) `tests/iam/TC-IAM-034.spec.ts` | 30 | f986b496 |
| [IV9_S15](#iv9_s15) `tests/iam/TC-IAM-035.spec.ts` | 28 | b70c5605 |
| [IV9_S16](#iv9_s16) `tests/iam/TC-IAM-038.spec.ts` | 75 | d615639a |
| [IV9_S17](#iv9_s17) `tests/iam/TC-IAM-048.spec.ts` | 29 | e0522bef |
| [IV9_S18](#iv9_s18) `tests/iam/TC-IAM-049.spec.ts` | 28 | a2527a2f |
| [IV9_S19](#iv9_s19) `tests/iam/TC-IAM-050.spec.ts` | 36 | 445db2d5 |
| [IV9_S20](#iv9_s20) `tests/iam/TC-IAM-051.spec.ts` | 72 | f5937c38 |
| [IV9_S21](#iv9_s21) `tests/iam/TC-IAM-053.spec.ts` | 76 | 7feaf7e8 |

## iv9.ts

→ [Test-Specs-Common#libiv9ts](Test-Specs-Common#libiv9ts) — `lib/iv9.ts` 로 옮겨졌습니다(2026-10-22).

## iam-api.ts

→ [Test-Specs-Common#libiam-apits](Test-Specs-Common#libiam-apits) — `lib/iam-api.ts` 로 옮겨졌습니다(2026-10-22).

## IV9_S01

→ [Test-Specs-IAM#tc-iam-001](Test-Specs-IAM#tc-iam-001) — spec 이 `tests/iam/TC-IAM-001.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S02

→ [Test-Specs-IAM#tc-iam-002](Test-Specs-IAM#tc-iam-002) — spec 이 `tests/iam/TC-IAM-002.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S03

→ [Test-Specs-IAM#tc-iam-003](Test-Specs-IAM#tc-iam-003) — spec 이 `tests/iam/TC-IAM-003.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S04

→ [Test-Specs-IAM#tc-iam-004](Test-Specs-IAM#tc-iam-004) — spec 이 `tests/iam/TC-IAM-004.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S05

→ [Test-Specs-IAM#tc-iam-010](Test-Specs-IAM#tc-iam-010) — spec 이 `tests/iam/TC-IAM-010.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S06

→ [Test-Specs-IAM#tc-iam-011](Test-Specs-IAM#tc-iam-011) — spec 이 `tests/iam/TC-IAM-011.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S07

→ [Test-Specs-IAM#tc-iam-012](Test-Specs-IAM#tc-iam-012) — spec 이 `tests/iam/TC-IAM-012.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S08

→ [Test-Specs-IAM#tc-iam-014](Test-Specs-IAM#tc-iam-014) — spec 이 `tests/iam/TC-IAM-014.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S09

→ [Test-Specs-IAM#tc-iam-015](Test-Specs-IAM#tc-iam-015) — spec 이 `tests/iam/TC-IAM-015.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S10

→ [Test-Specs-IAM#tc-iam-018](Test-Specs-IAM#tc-iam-018) — spec 이 `tests/iam/TC-IAM-018.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S11

→ [Test-Specs-IAM#tc-iam-019](Test-Specs-IAM#tc-iam-019) — spec 이 `tests/iam/TC-IAM-019.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S12

→ [Test-Specs-IAM#tc-iam-020](Test-Specs-IAM#tc-iam-020) — spec 이 `tests/iam/TC-IAM-020.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S13

→ [Test-Specs-IAM#tc-iam-033](Test-Specs-IAM#tc-iam-033) — spec 이 `tests/iam/TC-IAM-033.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S14

→ [Test-Specs-IAM#tc-iam-034](Test-Specs-IAM#tc-iam-034) — spec 이 `tests/iam/TC-IAM-034.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S15

→ [Test-Specs-IAM#tc-iam-035](Test-Specs-IAM#tc-iam-035) — spec 이 `tests/iam/TC-IAM-035.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S16

→ [Test-Specs-IAM#tc-iam-038](Test-Specs-IAM#tc-iam-038) — spec 이 `tests/iam/TC-IAM-038.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S17

→ [Test-Specs-IAM#tc-iam-048](Test-Specs-IAM#tc-iam-048) — spec 이 `tests/iam/TC-IAM-048.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S18

→ [Test-Specs-IAM#tc-iam-049](Test-Specs-IAM#tc-iam-049) — spec 이 `tests/iam/TC-IAM-049.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S19

→ [Test-Specs-IAM#tc-iam-050](Test-Specs-IAM#tc-iam-050) — spec 이 `tests/iam/TC-IAM-050.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S20

→ [Test-Specs-IAM#tc-iam-051](Test-Specs-IAM#tc-iam-051) — spec 이 `tests/iam/TC-IAM-051.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV9_S21

→ [Test-Specs-IAM#tc-iam-053](Test-Specs-IAM#tc-iam-053) — spec 이 `tests/iam/TC-IAM-053.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).
