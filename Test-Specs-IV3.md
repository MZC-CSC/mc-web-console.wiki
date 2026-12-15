# Test Specs — IV3 Infra / K8s 생성

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV3_S01](#iv3_s01) | → [TC-WF-007](Test-Specs-WF#tc-wf-007) | | |
| [IV3_S02](#iv3_s02) | → [TC-INFRA-018](Test-Specs-INFRA#tc-infra-018) | | |
| [IV3_S03](#iv3_s03) | → [TC-INFRA-030](Test-Specs-INFRA#tc-infra-030) | | |
| [IV3_S04](#iv3_s04) | → [TC-INFRA-039](Test-Specs-INFRA#tc-infra-039) | | |
| [IV3_S05](#iv3_s05) | → [TC-INFRA-040](Test-Specs-INFRA#tc-infra-040) | | |
| [IV3_S06](#iv3_s06) | → [TC-INFRA-047](Test-Specs-INFRA#tc-infra-047) | | |
| [IV3_S07](#iv3_s07) | → [TC-INFRA-045](Test-Specs-INFRA#tc-infra-045) | | |
| [IV3_S08](#iv3_s08) | → [TC-WF-009](Test-Specs-WF#tc-wf-009) | | |
| [IV3_S09](#iv3_s09) | → [TC-WF-010](Test-Specs-WF#tc-wf-010) | | |
| [IV3_S10](#iv3_s10) | → [TC-INFRA-019](Test-Specs-INFRA#tc-infra-019) | | |
| [IV3_S11](#iv3_s11) | → [TC-WF-008](Test-Specs-WF#tc-wf-008) | | |
| [IV3_S12](#iv3_s12) | → [TC-IAM-052](Test-Specs-IAM#tc-iam-052) | | |
| [IV3_S13](#iv3_s13) | → [TC-WF-011](Test-Specs-WF#tc-wf-011) | | |
| [IV3_S14](#iv3_s14) | → [TC-INFRA-011](Test-Specs-INFRA#tc-infra-011) | | |
| [IV3_S15](#iv3_s15) | → [TC-INFRA-041](Test-Specs-INFRA#tc-infra-041) | | |
| [IV3_S16](#iv3_s16) | → [TC-INFRA-043](Test-Specs-INFRA#tc-infra-043) | | |
| [IV3_S17](#iv3_s17) | → [TC-INFRA-022](Test-Specs-INFRA#tc-infra-022) | | |
| [IV3_S18](#iv3_s18) | → [TC-INFRA-023](Test-Specs-INFRA#tc-infra-023) | | |
| [IV3_S19](#iv3_s19) | → [TC-INFRA-024](Test-Specs-INFRA#tc-infra-024) | | |
| [IV3_S20](#iv3_s20) | → [TC-INFRA-034](Test-Specs-INFRA#tc-infra-034) | | |
| [IV3_S21](#iv3_s21) | → [TC-INFRA-033](Test-Specs-INFRA#tc-infra-033) | | |
| [IV3_S22](#iv3_s22) | → [TC-INFRA-025](Test-Specs-INFRA#tc-infra-025) | | |
| [IV3_S23](#iv3_s23) | → [TC-INFRA-016](Test-Specs-INFRA#tc-infra-016) | | |
| [IV3_S24](#iv3_s24) | → [TC-INFRA-017](Test-Specs-INFRA#tc-infra-017) | | |
| [IV3_S25](#iv3_s25) | → [TC-INFRA-042](Test-Specs-INFRA#tc-infra-042) | | |
| [IV3_S26](#iv3_s26) | → [TC-IAM-055](Test-Specs-IAM#tc-iam-055) | | |
| [IV3_S27](#iv3_s27) | → [TC-IAM-054](Test-Specs-IAM#tc-iam-054) | | |
| [IV3_S28](#iv3_s28) | → [TC-IAM-056](Test-Specs-IAM#tc-iam-056) | | |
| [IV3_S29](#iv3_s29) | → [TC-INFRA-046](Test-Specs-INFRA#tc-infra-046) | | |
| [IV3_S30](#iv3_s30) | → [TC-INFRA-044](Test-Specs-INFRA#tc-infra-044) | | |
| [IV3_S31](#iv3_s31) | → [TC-INFRA-060](Test-Specs-INFRA#tc-infra-060) | | |
| [IV3_S32](#iv3_s32) | → [TC-INFRA-061](Test-Specs-INFRA#tc-infra-061) | | |
| [IV3_S33](#iv3_s33) | → [TC-WF-004](Test-Specs-WF#tc-wf-004) | | |
| [IV3_S34](#iv3_s34) | → [TC-WF-001](Test-Specs-WF#tc-wf-001) | | |
| [IV3_S35](#iv3_s35) | → [TC-WF-002](Test-Specs-WF#tc-wf-002) | | |
| [IV3_S36](#iv3_s36) | → [TC-WF-003](Test-Specs-WF#tc-wf-003) | | |
| [IV3_S37](#iv3_s37) | → [TC-WF-005](Test-Specs-WF#tc-wf-005) | | |
| [IV3_S38](#iv3_s38) | → [TC-WF-006](Test-Specs-WF#tc-wf-006) | | |
| [IV3_S39](#iv3_s39) | → [TC-WF-014](Test-Specs-WF#tc-wf-014) | | |
| [IV3_S40](#iv3_s40) | → [TC-WF-015](Test-Specs-WF#tc-wf-015) | | |
| [IV3_S41](#iv3_s41) | → [TC-WF-016](Test-Specs-WF#tc-wf-016) | | |
| [IV3_S42](#iv3_s42) | → [TC-WF-012](Test-Specs-WF#tc-wf-012) | | |
| [IV3_S43](#iv3_s43) | → [TC-WF-013](Test-Specs-WF#tc-wf-013) | | |
| [IV3_S44](#iv3_s44) | → [TC-WF-017](Test-Specs-WF#tc-wf-017) | | |
| [IV3_S45](#iv3_s45) | → [TC-WF-018](Test-Specs-WF#tc-wf-018) | | |
| [IV3_S46](#iv3_s46) | → [TC-WF-019](Test-Specs-WF#tc-wf-019) | | |
| [IV3_S47](#iv3_s47) | → [TC-INFRA-062](Test-Specs-INFRA#tc-infra-062) | | |
| [IV3_S48](#iv3_s48) | → [TC-INFRA-020](Test-Specs-INFRA#tc-infra-020) | | |
| [IV3_S49](#iv3_s49) | → [TC-INFRA-021](Test-Specs-INFRA#tc-infra-021) | | |

## IV3_S01

→ [Test-Specs-WF#tc-wf-007](Test-Specs-WF#tc-wf-007) — spec 이 `tests/wf/TC-WF-007.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S02

→ [Test-Specs-INFRA#tc-infra-018](Test-Specs-INFRA#tc-infra-018) — spec 이 `tests/infra/TC-INFRA-018.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S03

→ [Test-Specs-INFRA#tc-infra-030](Test-Specs-INFRA#tc-infra-030) — spec 이 `tests/infra/TC-INFRA-030.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S04

→ [Test-Specs-INFRA#tc-infra-039](Test-Specs-INFRA#tc-infra-039) — spec 이 `tests/infra/TC-INFRA-039.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S05

→ [Test-Specs-INFRA#tc-infra-040](Test-Specs-INFRA#tc-infra-040) — spec 이 `tests/infra/TC-INFRA-040.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S06

→ [Test-Specs-INFRA#tc-infra-047](Test-Specs-INFRA#tc-infra-047) — spec 이 `tests/infra/TC-INFRA-047.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S07

→ [Test-Specs-INFRA#tc-infra-045](Test-Specs-INFRA#tc-infra-045) — spec 이 `tests/infra/TC-INFRA-045.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S08

→ [Test-Specs-WF#tc-wf-009](Test-Specs-WF#tc-wf-009) — spec 이 `tests/wf/TC-WF-009.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S09

→ [Test-Specs-WF#tc-wf-010](Test-Specs-WF#tc-wf-010) — spec 이 `tests/wf/TC-WF-010.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S10

→ [Test-Specs-INFRA#tc-infra-019](Test-Specs-INFRA#tc-infra-019) — spec 이 `tests/infra/TC-INFRA-019.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S11

→ [Test-Specs-WF#tc-wf-008](Test-Specs-WF#tc-wf-008) — spec 이 `tests/wf/TC-WF-008.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S12

→ [Test-Specs-IAM#tc-iam-052](Test-Specs-IAM#tc-iam-052) — spec 이 `tests/iam/TC-IAM-052.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S13

→ [Test-Specs-WF#tc-wf-011](Test-Specs-WF#tc-wf-011) — spec 이 `tests/wf/TC-WF-011.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S14

→ [Test-Specs-INFRA#tc-infra-011](Test-Specs-INFRA#tc-infra-011) — spec 이 `tests/infra/TC-INFRA-011.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S15

→ [Test-Specs-INFRA#tc-infra-041](Test-Specs-INFRA#tc-infra-041) — spec 이 `tests/infra/TC-INFRA-041.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S16

→ [Test-Specs-INFRA#tc-infra-043](Test-Specs-INFRA#tc-infra-043) — spec 이 `tests/infra/TC-INFRA-043.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S17

→ [Test-Specs-INFRA#tc-infra-022](Test-Specs-INFRA#tc-infra-022) — spec 이 `tests/infra/TC-INFRA-022.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S18

→ [Test-Specs-INFRA#tc-infra-023](Test-Specs-INFRA#tc-infra-023) — spec 이 `tests/infra/TC-INFRA-023.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S19

→ [Test-Specs-INFRA#tc-infra-024](Test-Specs-INFRA#tc-infra-024) — spec 이 `tests/infra/TC-INFRA-024.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S20

→ [Test-Specs-INFRA#tc-infra-034](Test-Specs-INFRA#tc-infra-034) — spec 이 `tests/infra/TC-INFRA-034.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S21

→ [Test-Specs-INFRA#tc-infra-033](Test-Specs-INFRA#tc-infra-033) — spec 이 `tests/infra/TC-INFRA-033.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S22

→ [Test-Specs-INFRA#tc-infra-025](Test-Specs-INFRA#tc-infra-025) — spec 이 `tests/infra/TC-INFRA-025.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S23

→ [Test-Specs-INFRA#tc-infra-016](Test-Specs-INFRA#tc-infra-016) — spec 이 `tests/infra/TC-INFRA-016.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S24

→ [Test-Specs-INFRA#tc-infra-017](Test-Specs-INFRA#tc-infra-017) — spec 이 `tests/infra/TC-INFRA-017.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S25

→ [Test-Specs-INFRA#tc-infra-042](Test-Specs-INFRA#tc-infra-042) — spec 이 `tests/infra/TC-INFRA-042.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S26

→ [Test-Specs-IAM#tc-iam-055](Test-Specs-IAM#tc-iam-055) — spec 이 `tests/iam/TC-IAM-055.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S27

→ [Test-Specs-IAM#tc-iam-054](Test-Specs-IAM#tc-iam-054) — spec 이 `tests/iam/TC-IAM-054.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S28

→ [Test-Specs-IAM#tc-iam-056](Test-Specs-IAM#tc-iam-056) — spec 이 `tests/iam/TC-IAM-056.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S29

→ [Test-Specs-INFRA#tc-infra-046](Test-Specs-INFRA#tc-infra-046) — spec 이 `tests/infra/TC-INFRA-046.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S30

→ [Test-Specs-INFRA#tc-infra-044](Test-Specs-INFRA#tc-infra-044) — spec 이 `tests/infra/TC-INFRA-044.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S31

→ [Test-Specs-INFRA#tc-infra-060](Test-Specs-INFRA#tc-infra-060) — spec 이 `tests/infra/TC-INFRA-060.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S32

→ [Test-Specs-INFRA#tc-infra-061](Test-Specs-INFRA#tc-infra-061) — spec 이 `tests/infra/TC-INFRA-061.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S33

→ [Test-Specs-WF#tc-wf-004](Test-Specs-WF#tc-wf-004) — spec 이 `tests/wf/TC-WF-004.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S34

→ [Test-Specs-WF#tc-wf-001](Test-Specs-WF#tc-wf-001) — spec 이 `tests/wf/TC-WF-001.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S35

→ [Test-Specs-WF#tc-wf-002](Test-Specs-WF#tc-wf-002) — spec 이 `tests/wf/TC-WF-002.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S36

→ [Test-Specs-WF#tc-wf-003](Test-Specs-WF#tc-wf-003) — spec 이 `tests/wf/TC-WF-003.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S37

→ [Test-Specs-WF#tc-wf-005](Test-Specs-WF#tc-wf-005) — spec 이 `tests/wf/TC-WF-005.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S38

→ [Test-Specs-WF#tc-wf-006](Test-Specs-WF#tc-wf-006) — spec 이 `tests/wf/TC-WF-006.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S39

→ [Test-Specs-WF#tc-wf-014](Test-Specs-WF#tc-wf-014) — spec 이 `tests/wf/TC-WF-014.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S40

→ [Test-Specs-WF#tc-wf-015](Test-Specs-WF#tc-wf-015) — spec 이 `tests/wf/TC-WF-015.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S41

→ [Test-Specs-WF#tc-wf-016](Test-Specs-WF#tc-wf-016) — spec 이 `tests/wf/TC-WF-016.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S42

→ [Test-Specs-WF#tc-wf-012](Test-Specs-WF#tc-wf-012) — spec 이 `tests/wf/TC-WF-012.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S43

→ [Test-Specs-WF#tc-wf-013](Test-Specs-WF#tc-wf-013) — spec 이 `tests/wf/TC-WF-013.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S44

→ [Test-Specs-WF#tc-wf-017](Test-Specs-WF#tc-wf-017) — spec 이 `tests/wf/TC-WF-017.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S45

→ [Test-Specs-WF#tc-wf-018](Test-Specs-WF#tc-wf-018) — spec 이 `tests/wf/TC-WF-018.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S46

→ [Test-Specs-WF#tc-wf-019](Test-Specs-WF#tc-wf-019) — spec 이 `tests/wf/TC-WF-019.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S47

→ [Test-Specs-INFRA#tc-infra-062](Test-Specs-INFRA#tc-infra-062) — spec 이 `tests/infra/TC-INFRA-062.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S48

→ [Test-Specs-INFRA#tc-infra-020](Test-Specs-INFRA#tc-infra-020) — spec 이 `tests/infra/TC-INFRA-020.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV3_S49

→ [Test-Specs-INFRA#tc-infra-021](Test-Specs-INFRA#tc-infra-021) — spec 이 `tests/infra/TC-INFRA-021.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).
