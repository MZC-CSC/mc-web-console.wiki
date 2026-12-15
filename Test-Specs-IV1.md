# Test Specs — IV1 조직·사용자·역할 (IAM)

> 생성: 2026-10-26 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV1_S01](#iv1_s01) | → [TC-IAM-021](Test-Specs-IAM#tc-iam-021) | | |
| [IV1_S02](#iv1_s02) | → [TC-IAM-013](Test-Specs-IAM#tc-iam-013) | | |
| [IV1_S03](#iv1_s03) | → [TC-IAM-005](Test-Specs-IAM#tc-iam-005) | | |
| [IV1_S04](#iv1_s04) | → [TC-IAM-006](Test-Specs-IAM#tc-iam-006) | | |
| [IV1_S05](#iv1_s05) | → [TC-IAM-039](Test-Specs-IAM#tc-iam-039) | | |
| [IV1_S06](#iv1_s06) | → [TC-IAM-040](Test-Specs-IAM#tc-iam-040) | | |
| [IV1_S07](#iv1_s07) | → [TC-IAM-041](Test-Specs-IAM#tc-iam-041) | | |
| [IV1_S08](#iv1_s08) | → [TC-IAM-042](Test-Specs-IAM#tc-iam-042) | | |
| [IV1_S09](#iv1_s09) | → [TC-IAM-043](Test-Specs-IAM#tc-iam-043) | | |
| [IV1_S10](#iv1_s10) | → [TC-IAM-008](Test-Specs-IAM#tc-iam-008) | | |
| [IV1_S11](#iv1_s11) | → [TC-IAM-009](Test-Specs-IAM#tc-iam-009) | | |
| [IV1_S12](#iv1_s12) | → [TC-IAM-023](Test-Specs-IAM#tc-iam-023) | | |
| [IV1_S13](#iv1_s13) | → [TC-IAM-044](Test-Specs-IAM#tc-iam-044) | | |
| [IV1_S14](#iv1_s14) | → [TC-IAM-045](Test-Specs-IAM#tc-iam-045) | | |
| [IV1_S15](#iv1_s15) | → [TC-IAM-046](Test-Specs-IAM#tc-iam-046) | | |
| [IV1_S16](#iv1_s16) | → [TC-IAM-047](Test-Specs-IAM#tc-iam-047) | | |
| [IV1_S17](#iv1_s17) | → [TC-IAM-029](Test-Specs-IAM#tc-iam-029) | | |
| [IV1_S18](#iv1_s18) | → [TC-IAM-030](Test-Specs-IAM#tc-iam-030) | | |
| [IV1_S19](#iv1_s19) | → [TC-IAM-031](Test-Specs-IAM#tc-iam-031) | | |
| [IV1_S20](#iv1_s20) | → [TC-IAM-026](Test-Specs-IAM#tc-iam-026) | | |
| [IV1_S21](#iv1_s21) | → [TC-IAM-027](Test-Specs-IAM#tc-iam-027) | | |
| [IV1_S22](#iv1_s22) | → [TC-IAM-017](Test-Specs-IAM#tc-iam-017) | | |
| [IV1_S23](#iv1_s23) | → [TC-IAM-037](Test-Specs-IAM#tc-iam-037) | | |
| [IV1_S24](#iv1_s24) | → [TC-IAM-016](Test-Specs-IAM#tc-iam-016) | | |
| [IV1_S25](#iv1_s25) | → [TC-IAM-022](Test-Specs-IAM#tc-iam-022) | | |
| [IV1_S26](#iv1_s26) | → [TC-IAM-025](Test-Specs-IAM#tc-iam-025) | | |
| [IV1_S27](#iv1_s27) | → [TC-IAM-032](Test-Specs-IAM#tc-iam-032) | | |
| [IV1_S28](#iv1_s28) | → [TC-IAM-036](Test-Specs-IAM#tc-iam-036) | | |
| [IV1_S29](#iv1_s29) | → [TC-IAM-024](Test-Specs-IAM#tc-iam-024) | | |
| [IV1_S30](#iv1_s30) | → [TC-IAM-028](Test-Specs-IAM#tc-iam-028) | | |
| [IV1_S31](#iv1_s31) | → [TC-IAM-007](Test-Specs-IAM#tc-iam-007) | | |
| [IV1_S32](#iv1_s32) | → [TC-INFRA-001](Test-Specs-INFRA#tc-infra-001) | | |
| [IV1_S33](#iv1_s33) | → [TC-INFRA-002](Test-Specs-INFRA#tc-infra-002) | | |
| [IV1_S34](#iv1_s34) | → [TC-INFRA-003](Test-Specs-INFRA#tc-infra-003) | | |
| [IV1_S35](#iv1_s35) | → [TC-INFRA-004](Test-Specs-INFRA#tc-infra-004) | | |
| [IV1_S36](#iv1_s36) | → [TC-INFRA-005](Test-Specs-INFRA#tc-infra-005) | | |
| [IV1_S37](#iv1_s37) | → [TC-INFRA-006](Test-Specs-INFRA#tc-infra-006) | | |
| [IV1_S38](#iv1_s38) | → [TC-IAM-063](Test-Specs-IAM#tc-iam-063) | | |
| [IV1_S39](#iv1_s39) | → [TC-IAM-064](Test-Specs-IAM#tc-iam-064) | | |
| [IV1_S40](#iv1_s40) | → [TC-IAM-065](Test-Specs-IAM#tc-iam-065) | | |
| [IV1_S41](#iv1_s41) | → [TC-IAM-066](Test-Specs-IAM#tc-iam-066) | | |
| [IV1_S42](#iv1_s42) | → [TC-IAM-067](Test-Specs-IAM#tc-iam-067) | | |
| [IV1_S43](#iv1_s43) | → [TC-IAM-068](Test-Specs-IAM#tc-iam-068) | | |
| [IV1_S44](#iv1_s44) | → [TC-IAM-069](Test-Specs-IAM#tc-iam-069) | | |
| [IV1_S45](#iv1_s45) | → [TC-IAM-070](Test-Specs-IAM#tc-iam-070) | | |
| [IV1_S46](#iv1_s46) | → [TC-IAM-071](Test-Specs-IAM#tc-iam-071) | | |
| [IV1_S47](#iv1_s47) | → [TC-IAM-072](Test-Specs-IAM#tc-iam-072) | | |
| [IV1_S48](#iv1_s48) | → [TC-IAM-073](Test-Specs-IAM#tc-iam-073) | | |
| [IV1_S49](#iv1_s49) | → [TC-IAM-074](Test-Specs-IAM#tc-iam-074) | | |
| [IV1_S50](#iv1_s50) | → [TC-IAM-075](Test-Specs-IAM#tc-iam-075) | | |

## IV1_S01

→ [Test-Specs-IAM#tc-iam-021](Test-Specs-IAM#tc-iam-021) — spec 이 `tests/iam/TC-IAM-021.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S02

→ [Test-Specs-IAM#tc-iam-013](Test-Specs-IAM#tc-iam-013) — spec 이 `tests/iam/TC-IAM-013.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S03

→ [Test-Specs-IAM#tc-iam-005](Test-Specs-IAM#tc-iam-005) — spec 이 `tests/iam/TC-IAM-005.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S04

→ [Test-Specs-IAM#tc-iam-006](Test-Specs-IAM#tc-iam-006) — spec 이 `tests/iam/TC-IAM-006.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S05

→ [Test-Specs-IAM#tc-iam-039](Test-Specs-IAM#tc-iam-039) — spec 이 `tests/iam/TC-IAM-039.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S06

→ [Test-Specs-IAM#tc-iam-040](Test-Specs-IAM#tc-iam-040) — spec 이 `tests/iam/TC-IAM-040.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S07

→ [Test-Specs-IAM#tc-iam-041](Test-Specs-IAM#tc-iam-041) — spec 이 `tests/iam/TC-IAM-041.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S08

→ [Test-Specs-IAM#tc-iam-042](Test-Specs-IAM#tc-iam-042) — spec 이 `tests/iam/TC-IAM-042.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S09

→ [Test-Specs-IAM#tc-iam-043](Test-Specs-IAM#tc-iam-043) — spec 이 `tests/iam/TC-IAM-043.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S10

→ [Test-Specs-IAM#tc-iam-008](Test-Specs-IAM#tc-iam-008) — spec 이 `tests/iam/TC-IAM-008.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S11

→ [Test-Specs-IAM#tc-iam-009](Test-Specs-IAM#tc-iam-009) — spec 이 `tests/iam/TC-IAM-009.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S12

→ [Test-Specs-IAM#tc-iam-023](Test-Specs-IAM#tc-iam-023) — spec 이 `tests/iam/TC-IAM-023.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S13

→ [Test-Specs-IAM#tc-iam-044](Test-Specs-IAM#tc-iam-044) — spec 이 `tests/iam/TC-IAM-044.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S14

→ [Test-Specs-IAM#tc-iam-045](Test-Specs-IAM#tc-iam-045) — spec 이 `tests/iam/TC-IAM-045.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S15

→ [Test-Specs-IAM#tc-iam-046](Test-Specs-IAM#tc-iam-046) — spec 이 `tests/iam/TC-IAM-046.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S16

→ [Test-Specs-IAM#tc-iam-047](Test-Specs-IAM#tc-iam-047) — spec 이 `tests/iam/TC-IAM-047.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S17

→ [Test-Specs-IAM#tc-iam-029](Test-Specs-IAM#tc-iam-029) — spec 이 `tests/iam/TC-IAM-029.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S18

→ [Test-Specs-IAM#tc-iam-030](Test-Specs-IAM#tc-iam-030) — spec 이 `tests/iam/TC-IAM-030.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S19

→ [Test-Specs-IAM#tc-iam-031](Test-Specs-IAM#tc-iam-031) — spec 이 `tests/iam/TC-IAM-031.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S20

→ [Test-Specs-IAM#tc-iam-026](Test-Specs-IAM#tc-iam-026) — spec 이 `tests/iam/TC-IAM-026.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S21

→ [Test-Specs-IAM#tc-iam-027](Test-Specs-IAM#tc-iam-027) — spec 이 `tests/iam/TC-IAM-027.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S22

→ [Test-Specs-IAM#tc-iam-017](Test-Specs-IAM#tc-iam-017) — spec 이 `tests/iam/TC-IAM-017.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S23

→ [Test-Specs-IAM#tc-iam-037](Test-Specs-IAM#tc-iam-037) — spec 이 `tests/iam/TC-IAM-037.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S24

→ [Test-Specs-IAM#tc-iam-016](Test-Specs-IAM#tc-iam-016) — spec 이 `tests/iam/TC-IAM-016.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S25

→ [Test-Specs-IAM#tc-iam-022](Test-Specs-IAM#tc-iam-022) — spec 이 `tests/iam/TC-IAM-022.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S26

→ [Test-Specs-IAM#tc-iam-025](Test-Specs-IAM#tc-iam-025) — spec 이 `tests/iam/TC-IAM-025.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S27

→ [Test-Specs-IAM#tc-iam-032](Test-Specs-IAM#tc-iam-032) — spec 이 `tests/iam/TC-IAM-032.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S28

→ [Test-Specs-IAM#tc-iam-036](Test-Specs-IAM#tc-iam-036) — spec 이 `tests/iam/TC-IAM-036.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S29

→ [Test-Specs-IAM#tc-iam-024](Test-Specs-IAM#tc-iam-024) — spec 이 `tests/iam/TC-IAM-024.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S30

→ [Test-Specs-IAM#tc-iam-028](Test-Specs-IAM#tc-iam-028) — spec 이 `tests/iam/TC-IAM-028.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S31

→ [Test-Specs-IAM#tc-iam-007](Test-Specs-IAM#tc-iam-007) — spec 이 `tests/iam/TC-IAM-007.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S32

→ [Test-Specs-INFRA#tc-infra-001](Test-Specs-INFRA#tc-infra-001) — spec 이 `tests/infra/TC-INFRA-001.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S33

→ [Test-Specs-INFRA#tc-infra-002](Test-Specs-INFRA#tc-infra-002) — spec 이 `tests/infra/TC-INFRA-002.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S34

→ [Test-Specs-INFRA#tc-infra-003](Test-Specs-INFRA#tc-infra-003) — spec 이 `tests/infra/TC-INFRA-003.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S35

→ [Test-Specs-INFRA#tc-infra-004](Test-Specs-INFRA#tc-infra-004) — spec 이 `tests/infra/TC-INFRA-004.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S36

→ [Test-Specs-INFRA#tc-infra-005](Test-Specs-INFRA#tc-infra-005) — spec 이 `tests/infra/TC-INFRA-005.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S37

→ [Test-Specs-INFRA#tc-infra-006](Test-Specs-INFRA#tc-infra-006) — spec 이 `tests/infra/TC-INFRA-006.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S38

→ [Test-Specs-IAM#tc-iam-063](Test-Specs-IAM#tc-iam-063) — spec 이 `tests/iam/TC-IAM-063.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S39

→ [Test-Specs-IAM#tc-iam-064](Test-Specs-IAM#tc-iam-064) — spec 이 `tests/iam/TC-IAM-064.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S40

→ [Test-Specs-IAM#tc-iam-065](Test-Specs-IAM#tc-iam-065) — spec 이 `tests/iam/TC-IAM-065.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S41

→ [Test-Specs-IAM#tc-iam-066](Test-Specs-IAM#tc-iam-066) — spec 이 `tests/iam/TC-IAM-066.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S42

→ [Test-Specs-IAM#tc-iam-067](Test-Specs-IAM#tc-iam-067) — spec 이 `tests/iam/TC-IAM-067.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S43

→ [Test-Specs-IAM#tc-iam-068](Test-Specs-IAM#tc-iam-068) — spec 이 `tests/iam/TC-IAM-068.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S44

→ [Test-Specs-IAM#tc-iam-069](Test-Specs-IAM#tc-iam-069) — spec 이 `tests/iam/TC-IAM-069.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S45

→ [Test-Specs-IAM#tc-iam-070](Test-Specs-IAM#tc-iam-070) — spec 이 `tests/iam/TC-IAM-070.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S46

→ [Test-Specs-IAM#tc-iam-071](Test-Specs-IAM#tc-iam-071) — spec 이 `tests/iam/TC-IAM-071.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S47

→ [Test-Specs-IAM#tc-iam-072](Test-Specs-IAM#tc-iam-072) — spec 이 `tests/iam/TC-IAM-072.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S48

→ [Test-Specs-IAM#tc-iam-073](Test-Specs-IAM#tc-iam-073) — spec 이 `tests/iam/TC-IAM-073.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S49

→ [Test-Specs-IAM#tc-iam-074](Test-Specs-IAM#tc-iam-074) — spec 이 `tests/iam/TC-IAM-074.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV1_S50

→ [Test-Specs-IAM#tc-iam-075](Test-Specs-IAM#tc-iam-075) — spec 이 `tests/iam/TC-IAM-075.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).
