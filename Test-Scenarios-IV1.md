# Test Scenarios — IV1 조직·사용자·역할 (IAM)

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV1_S01](#iv1_s01) | [TC-IAM-021](Test-Cases-IAM#tc-iam-021) | admin: 최상위 조직 생성 (녹화용 recorg) | 정상 | ✅ 공통 | [TC-IAM-021](Test-Specs-IAM#tc-iam-021) |
| [IV1_S02](#iv1_s02) | [TC-IAM-013](Test-Cases-IAM#tc-iam-013) | admin: 사용자 추가 (Add User) | 정상 | ✅ 공통 | [TC-IAM-013](Test-Specs-IAM#tc-iam-013) |
| [IV1_S03](#iv1_s03) | [TC-IAM-005](Test-Cases-IAM#tc-iam-005) | 신규 가입 (workflow01, app01, monitor01, cost01, cost02) | 정상 | ✅ 공통 | [TC-IAM-005](Test-Specs-IAM#tc-iam-005) |
| [IV1_S04](#iv1_s04) | [TC-IAM-006](Test-Cases-IAM#tc-iam-006) | admin: 가입 승인 (Approvals) | 정상 | ✅ 공통 | [TC-IAM-006](Test-Specs-IAM#tc-iam-006) |
| [IV1_S05](#iv1_s05) | [TC-IAM-039](Test-Cases-IAM#tc-iam-039) | 역할 admin: iam01 로그인 → 노출 메뉴 확인 | 정상 | ✅ 공통 | [TC-IAM-039](Test-Specs-IAM#tc-iam-039) |
| [IV1_S06](#iv1_s06) | [TC-IAM-040](Test-Cases-IAM#tc-iam-040) | 역할 operator: workflow01 로그인 → 노출 메뉴 확인 | 정상 | ✅ 공통 | [TC-IAM-040](Test-Specs-IAM#tc-iam-040) |
| [IV1_S07](#iv1_s07) | [TC-IAM-041](Test-Cases-IAM#tc-iam-041) | 역할 viewer: monitor01 로그인 → 노출 메뉴 확인 | 정상 | ✅ 공통 | [TC-IAM-041](Test-Specs-IAM#tc-iam-041) |
| [IV1_S08](#iv1_s08) | [TC-IAM-042](Test-Cases-IAM#tc-iam-042) | 역할 billviewer: cost01 로그인 → 노출 메뉴 확인 | 정상 | ✅ 공통 | [TC-IAM-042](Test-Specs-IAM#tc-iam-042) |
| [IV1_S09](#iv1_s09) | [TC-IAM-043](Test-Cases-IAM#tc-iam-043) | 역할 billadmin: cost02 로그인 → 노출 메뉴 확인 | 정상 | ✅ 공통 | [TC-IAM-043](Test-Specs-IAM#tc-iam-043) |
| [IV1_S10](#iv1_s10) | [TC-IAM-008](Test-Cases-IAM#tc-iam-008) | 잘못된 비밀번호로 로그인 | 예상실패 | ✅ 공통 | [TC-IAM-008](Test-Specs-IAM#tc-iam-008) |
| [IV1_S11](#iv1_s11) | [TC-IAM-009](Test-Cases-IAM#tc-iam-009) | 미승인 유저 가입 후 로그인 | 예상실패 | ✅ 공통 | [TC-IAM-009](Test-Specs-IAM#tc-iam-009) |
| [IV1_S12](#iv1_s12) | [TC-IAM-023](Test-Cases-IAM#tc-iam-023) | 조직 이름 중복 생성 | 예상실패 | ✅ 공통 | [TC-IAM-023](Test-Specs-IAM#tc-iam-023) |
| [IV1_S13](#iv1_s13) | [TC-IAM-044](Test-Cases-IAM#tc-iam-044) | 역할 operator: workflow01 타 메뉴 URL 직접 접근 | 예상실패 | ✅ 공통 | [TC-IAM-044](Test-Specs-IAM#tc-iam-044) |
| [IV1_S14](#iv1_s14) | [TC-IAM-045](Test-Cases-IAM#tc-iam-045) | 역할 viewer: monitor01 타 메뉴 URL 직접 접근 | 예상실패 | ✅ 공통 | [TC-IAM-045](Test-Specs-IAM#tc-iam-045) |
| [IV1_S15](#iv1_s15) | [TC-IAM-046](Test-Cases-IAM#tc-iam-046) | 역할 billviewer: cost01 타 메뉴 URL 직접 접근 | 예상실패 | ✅ 공통 | [TC-IAM-046](Test-Specs-IAM#tc-iam-046) |
| [IV1_S16](#iv1_s16) | [TC-IAM-047](Test-Cases-IAM#tc-iam-047) | 역할 billadmin: cost02 타 메뉴 URL 직접 접근 | 예상실패 | ✅ 공통 | [TC-IAM-047](Test-Specs-IAM#tc-iam-047) |
| [IV1_S17](#iv1_s17) | [TC-IAM-029](Test-Cases-IAM#tc-iam-029) | admin: Groups 조직도 Export JSON | 정상 | ✅ 공통 | [TC-IAM-029](Test-Specs-IAM#tc-iam-029) |
| [IV1_S18](#iv1_s18) | [TC-IAM-030](Test-Cases-IAM#tc-iam-030) | admin: Groups 조직도 Import JSON (Export 파일 재적용) | 정상 | ✅ 공통 | [TC-IAM-030](Test-Specs-IAM#tc-iam-030) |
| [IV1_S19](#iv1_s19) | [TC-IAM-031](Test-Cases-IAM#tc-iam-031) | admin: Groups Import JSON 잘못된 파일 | 예상실패 | ✅ 공통 | [TC-IAM-031](Test-Specs-IAM#tc-iam-031) |
| [IV1_S20](#iv1_s20) | [TC-IAM-026](Test-Cases-IAM#tc-iam-026) | admin: 조직 수정 (Edit) | 정상 | ✅ 공통 | [TC-IAM-026](Test-Specs-IAM#tc-iam-026) |
| [IV1_S21](#iv1_s21) | [TC-IAM-027](Test-Cases-IAM#tc-iam-027) | admin: 조직 삭제 (Delete, 하위 → 상위) | 정상 | ✅ 공통 | [TC-IAM-027](Test-Specs-IAM#tc-iam-027) |
| [IV1_S22](#iv1_s22) | [TC-IAM-017](Test-Cases-IAM#tc-iam-017) | admin: 사용자 삭제 (녹화용 사용자) | 정상 | ✅ 공통 | [TC-IAM-017](Test-Specs-IAM#tc-iam-017) |
| [IV1_S23](#iv1_s23) | [TC-IAM-037](Test-Cases-IAM#tc-iam-037) | admin: 사용자 조직·역할 할당 | 정상 | ✅ 공통 | [TC-IAM-037](Test-Specs-IAM#tc-iam-037) |
| [IV1_S24](#iv1_s24) | [TC-IAM-016](Test-Cases-IAM#tc-iam-016) | admin: 사용자 비밀번호 설정 (Reset Password) | 정상 | ✅ 공통 | [TC-IAM-016](Test-Specs-IAM#tc-iam-016) |
| [IV1_S25](#iv1_s25) | [TC-IAM-022](Test-Cases-IAM#tc-iam-022) | admin: 하위 조직 생성 (녹화용 recteam) | 정상 | ✅ 공통 | [TC-IAM-022](Test-Specs-IAM#tc-iam-022) |
| [IV1_S26](#iv1_s26) | [TC-IAM-025](Test-Cases-IAM#tc-iam-025) | admin: 실제 조직 구성 확인 (mcmp + 하위 6개 팀) | 정상 | ✅ 공통 | [TC-IAM-025](Test-Specs-IAM#tc-iam-025) |
| [IV1_S27](#iv1_s27) | [TC-IAM-032](Test-Cases-IAM#tc-iam-032) | admin: 가입 사용자 조직 할당 (Invite Member / Add Group) | 정상 | ✅ 공통 | [TC-IAM-032](Test-Specs-IAM#tc-iam-032) |
| [IV1_S28](#iv1_s28) | [TC-IAM-036](Test-Cases-IAM#tc-iam-036) | admin: 가입 사용자 역할 부여 | 정상 | ✅ 공통 | [TC-IAM-036](Test-Specs-IAM#tc-iam-036) |
| [IV1_S29](#iv1_s29) | [TC-IAM-024](Test-Cases-IAM#tc-iam-024) | 조직 생성 필수값(Name) 누락 | 예상실패 | ✅ 공통 | [TC-IAM-024](Test-Specs-IAM#tc-iam-024) |
| [IV1_S30](#iv1_s30) | [TC-IAM-028](Test-Cases-IAM#tc-iam-028) | 하위 조직이 있는 조직 삭제 | 예상실패 | ✅ 공통 | [TC-IAM-028](Test-Specs-IAM#tc-iam-028) |
| [IV1_S31](#iv1_s31) | [TC-IAM-007](Test-Cases-IAM#tc-iam-007) | 승인된 사용자 로그인 | 정상 | ✅ 공통 | [TC-IAM-007](Test-Specs-IAM#tc-iam-007) |
| [IV1_S32](#iv1_s32) | [TC-INFRA-001](Test-Cases-INFRA#tc-infra-001) | Credential 목록 조회: Settings > Cloud SPs > Credentials → holder 목록 = GetCredentialHolderList | 정상 | ✅ 공통 | [TC-INFRA-001](Test-Specs-INFRA#tc-infra-001) |
| [IV1_S33](#iv1_s33) | [TC-INFRA-002](Test-Cases-INFRA#tc-infra-002) | Credential 단건 조회: 목록에서 holder 클릭 → 상세 패널 = GetCredentialHolder | 정상 | ✅ 공통 | [TC-INFRA-002](Test-Specs-INFRA#tc-infra-002) |
| [IV1_S34](#iv1_s34) | [TC-INFRA-003](Test-Cases-INFRA#tc-infra-003) | Credential 등록 — API: RegisterCredential(holder test, aws, CSP 형식 키) → holder 생성·연결 verified | 정상 | ✅ 공통 | [TC-INFRA-003](Test-Specs-INFRA#tc-infra-003) |
| [IV1_S35](#iv1_s35) | [TC-INFRA-004](Test-Cases-INFRA#tc-infra-004) | Credential 등록 — AWS UI: Register Credential → holder test · Provider aws → 자동 Key → Register | 정상 | ✅ AWS | [TC-INFRA-004](Test-Specs-INFRA#tc-infra-004) |
| [IV1_S36](#iv1_s36) | [TC-INFRA-005](Test-Cases-INFRA#tc-infra-005) | Credential 등록 — CSP별 UI: Provider 마다 자동 Key 로 등록 | 정상 | ✅ 8건 | [TC-INFRA-005](Test-Specs-INFRA#tc-infra-005) |
| [IV1_S37](#iv1_s37) | [TC-INFRA-006](Test-Cases-INFRA#tc-infra-006) | Credential 삭제: Credentials 화면에서 holder 삭제 | 정상 | ⏭️ 공통 | [TC-INFRA-006](Test-Specs-INFRA#tc-infra-006) |
| [IV1_S38](#iv1_s38) | [TC-IAM-063](Test-Cases-IAM#tc-iam-063) | CSP Role 준비: Add CSP Role · Roles 화면 CSP Role Name → Allocate → Save Changes 로 CSP 에 Role 생성 | 정상 | ✅ AWS | [TC-IAM-063](Test-Specs-IAM#tc-iam-063) |
| [IV1_S39](#iv1_s39) | [TC-IAM-064](Test-Cases-IAM#tc-iam-064) | Customer managed 정책 생성(문서) → AWS mciam-<name> v1 → 두 Role 연결 applied → 문서 수정 v2 | 정상 | ✅ AWS | [TC-IAM-064](Test-Specs-IAM#tc-iam-064) |
| [IV1_S40](#iv1_s40) | [TC-IAM-065](Test-Cases-IAM#tc-iam-065) | Inline 정책: 생성·연결 applied → 두 번째 Role 연결 400 → 문서 수정이 get-role-policy 에 반영 | 정상 | ✅ AWS | [TC-IAM-065](Test-Specs-IAM#tc-iam-065) |
| [IV1_S41](#iv1_s41) | [TC-IAM-066](Test-Cases-IAM#tc-iam-066) | AWS managed: 없는 ARN 연결 failed 표시 → failed 상태에서 ARN 수정 → Retry apply 로 applied → applied 상태 ARN 변경 409 | 정상 | ✅ AWS | [TC-IAM-066](Test-Specs-IAM#tc-iam-066) |
| [IV1_S42](#iv1_s42) | [TC-IAM-067](Test-Cases-IAM#tc-iam-067) | Customer managed ARN 등록: AWS 에 없으면 failed → AWS 에 생성 → Retry apply → applied | 정상 | ✅ AWS | [TC-IAM-067](Test-Specs-IAM#tc-iam-067) |
| [IV1_S43](#iv1_s43) | [TC-IAM-068](Test-Cases-IAM#tc-iam-068) | 여러 정책 Unbind: "N of N policies detached" 항목별 결과, AWS 에서도 해제 | 정상 | ✅ AWS | [TC-IAM-068](Test-Specs-IAM#tc-iam-068) |
| [IV1_S44](#iv1_s44) | [TC-IAM-069](Test-Cases-IAM#tc-iam-069) | 정책 거부: AdministratorAccess 403 · Action "*" 403 · 연결된 inline 이름 변경 409 · custom 이름 변경 400 · 연결 중 삭제 409 | 예상실패 | ✅ AWS | [TC-IAM-069](Test-Specs-IAM#tc-iam-069) |
| [IV1_S45](#iv1_s45) | [TC-IAM-070](Test-Cases-IAM#tc-iam-070) | Import Policies(Local): mciam-* 고객 관리형만 들어옴 | 정상 | ✅ AWS | [TC-IAM-070](Test-Specs-IAM#tc-iam-070) |
| [IV1_S46](#iv1_s46) | [TC-IAM-071](Test-Cases-IAM#tc-iam-071) | 정리: 해제·정책 삭제 → Roles 매핑 해제·플랫폼 역할 삭제 → CSP Role 삭제, AWS mciam-t045-<sfx>-* 0건 | 정상 | ✅ AWS | [TC-IAM-071](Test-Specs-IAM#tc-iam-071) |
| [IV1_S47](#iv1_s47) | [TC-IAM-072](Test-Cases-IAM#tc-iam-072) | 웹 콘솔 API 토큰 확인: POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout 이 정상 IAM 토큰에 200, 토큰 없으면 401 | 정상 | ✅ 공통 | [TC-IAM-072](Test-Specs-IAM#tc-iam-072) |
| [IV1_S48](#iv1_s48) | [TC-IAM-073](Test-Cases-IAM#tc-iam-073) | CSP Roles 정책 문서 표시: 문서 조회 API 의 새 응답 형식·이전 형식·오류(400·404·502)를 편집기와 상세 패널에 표시 [조회 전용] | 정상 | ✅ 공통 | [TC-IAM-073](Test-Specs-IAM#tc-iam-073) |
| [IV1_S49](#iv1_s49) | [TC-IAM-074](Test-Cases-IAM#tc-iam-074) | 화면 진입 토큰 확인과 토큰 갱신 화면 [격리 환경, 9건]: 만료 토큰 → 갱신 화면 → 원래 경로 복귀, 갱신 실패·멈춤 → 로그인, API·공개키 장애 시 동작 | 예상실패 | ✅ 공통 | [TC-IAM-074](Test-Specs-IAM#tc-iam-074) |
| [IV1_S50](#iv1_s50) | [TC-IAM-075](Test-Cases-IAM#tc-iam-075) | 화면 진입 토큰 확인 — 정상 계정: 로그인 → 화면 확인 통과 → 새로고침 → 로그아웃 [조회 전용] | 정상 | ✅ 공통 | [TC-IAM-075](Test-Specs-IAM#tc-iam-075) |

## 상세

### IV1_S01

**admin: 최상위 조직 생성 (녹화용 recorg)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-021](Test-Cases-IAM#tc-iam-021) 최상위 조직 생성 |
| 화면 | Organizations > Groups (Create Org 팝업) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. recorg 없음(IV1_S21 로 정리된 상태) |
| 자동화 | [TC-IAM-021](Test-Specs-IAM#tc-iam-021) |

**절차**

1.Organizations > Groups 진입 → Expand All 2.Create Org: Name=recorg, Description='IV1 녹화용 최상위 조직', Parent=None(Top-level) → Save 3.알럿 'Group created successfully.' 확인 4.recorg 클릭 → 상세 확인

**기대결과**

트리 최상위에 recorg 표시. 상세 Level 1, Path /recorg, Description 'IV1 녹화용 최상위 조직'

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(16s): [detail:recorg] recorg Code 02 Level 1 Path /recorg Users 0 Description IV1 녹화용 최상위 조직 / 알럿: alert: Group created successfully. / 비고: 2026-10-19 재녹화: 마지막 동작 후 3초 대기, 브라우저 alert 는 확인 직후 [녹화 메모]로 표시 · 녹화 `v07_IV1_S01_Groups_CreateTopOrg.webm`

### IV1_S02

**admin: 사용자 추가 (Add User)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-013](Test-Cases-IAM#tc-iam-013) 사용자 추가 (Add User) |
| 화면 | Organizations > Users (Add User 폼) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. 녹화용 사용자 rec{MMDD}a 없음(IV1_S22 로 정리된 상태) |
| 자동화 | [TC-IAM-013](Test-Specs-IAM#tc-iam-013) |

**절차**

1.Users > Add User 2.First Name=rec, Last Name={MMDD}a, User ID=rec{MMDD}a, Email=rec{MMDD}a@mcmp.test → Deploy 3.알럿 'User created successfully!' 확인 4.목록에 표시 확인 5.실제 사용자 iam01·infra01 은 없을 때만 같은 방법으로 생성

**기대결과**

사용자 생성 알럿, Users 목록에 rec{MMDD}a 표시(Platform Roles 미할당 상태)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-06) — v07 PASS(39s): [created] rec1004a (rec1004a@mcmp.test) / [created] iam01 (iam01@mcmp.test) / [created] infra01 (infra01@mcmp.test) / 알럿: alert: User created successfully! \| alert: User created successfully! \| alert: User created successfully! · 녹화 `v07_IV1_S02_Users_AddUser.webm`

### IV1_S03

**신규 가입 (workflow01, app01, monitor01, cost01, cost02)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-005](Test-Cases-IAM#tc-iam-005) 회원가입 신청 |
| 화면 | 로그인 → Sign Up(/auth/signup) |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-005](Test-Specs-IAM#tc-iam-005) |

**절차**

1.(관리자 로그인으로 대상 가입 여부 확인 후 로그아웃) 2.로그인 화면 → Sign Up: 녹화용 사용자 rec{MMDD}b(Email, Password={id}_password, First rec, Last {MMDD}b) → Sign Up 3.안내 'Registration request submitted. You can log in after administrator approval…' 확인 4.실제 대상 workflow01, app01, monitor01, cost01, cost02 는 미가입일 때만 가입

**기대결과**

가입 요청이 접수되고 '관리자 승인 후 로그인 가능' 안내가 표시된다(승인 대기 목록에 추가). 실제 대상 5명은 가입/승인 상태

**결과 (v07)**

- **공통** ✅ PASS (2026-10-06) — v07 PASS(84s): [signup] rec1004b (rec1004b@mcmp.test) 가입 요청 완료 / [signup] workflow01 (workflow01@mcmp.test) 가입 요청 완료 / [signup] app01 (app01@mcmp.test) 가입 요청 완료 / [signup] monitor01 (monitor01@mcmp.test) 가입 요청 완료 / [signup] cost01 (cost01@mcmp.test) 가입 요청 완료 / [signup] cost02 (c… · 녹화 `v07_IV1_S03_SignUp_Register.webm`

### IV1_S04

**admin: 가입 승인 (Approvals)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-006](Test-Cases-IAM#tc-iam-006) 가입 승인 (Approvals) |
| 화면 | Organizations > Approvals |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S03 완료(rec{MMDD}b 승인 대기) |
| 자동화 | [TC-IAM-006](Test-Specs-IAM#tc-iam-006) |

**절차**

1.Approvals 진입 2.rec{MMDD}b 행 Approve → confirm 'Approve this user?' 확인 3.대기 목록에서 사라짐 확인 4.실제 대상 5명은 대기 중일 때만 승인

**기대결과**

승인한 사용자가 Pending Approval Requests 목록에서 사라지고 Users 목록에 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-06) — v07 PASS(39s): [approved] rec1004b / confirm: Approve this user? / [approved] workflow01 / confirm: Approve this user? / [approved] app01 / confirm: Approve this user? / [approved] monitor01 / confirm: Approve this user? / [approved] cost01 / confirm: Approve this user? / [appro… · 녹화 `v07_IV1_S04_Approvals_Approve.webm`

### IV1_S05

**역할 admin: iam01 로그인 → 노출 메뉴 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-039](Test-Cases-IAM#tc-iam-039) 역할별 메뉴 노출 — admin |
| 화면 | 로그인 → "Workspace Selection Check" 팝업(Confirm) → Workspace/Project 선택 → 사이드 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-039](Test-Specs-IAM#tc-iam-039) |

**절차**

1.iam01 로그인(pw=iam01_password, 비밀번호는 사용자가 직접 입력) 2.Workspace Selection Check 팝업 Confirm 3.ws01 / default 선택 4.사이드 메뉴 노출 확인

**기대결과**

전체 메뉴 노출 (Workspaces, Organizations 포함). 사전점검 후 확정

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. iam01(admin) 로그인 후 10개 그룹 펼침(Workspaces/Workloads/Workflows/Applications/Data Migrations/Cost Analysis/Monitorings/Organizations/Cloud SPs/Cloud Resources), 메뉴 기준(baseline)과 일치. 이전(2026-10-06 PASS): v07 PASS(9s): / 비고: 2026-10-19 재녹화: 로그인 후 Workspace 선택 conf… · 녹화 `v07_IV1_S05_Menu_admin.webm`

### IV1_S06

**역할 operator: workflow01 로그인 → 노출 메뉴 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-040](Test-Cases-IAM#tc-iam-040) 역할별 메뉴 노출 — operator |
| 화면 | 로그인 → "Workspace Selection Check" 팝업(Confirm) → Workspace/Project 선택 → 사이드 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-040](Test-Specs-IAM#tc-iam-040) |

**절차**

1.workflow01 로그인(pw=workflow01_password, 비밀번호는 사용자가 직접 입력) 2.Workspace Selection Check 팝업 Confirm 3.ws01 / default 선택 4.사이드 메뉴 노출 확인

**기대결과**

Workloads(Infra/K8s), Workflows, Applications, Data Migrations, Monitorings, Cloud SPs, Cloud Resources 노출. Workspaces, Cost Analysis, Organizations 미노출 (확인됨)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. workflow01(operator) 로그인 후 메뉴 그룹 펼침 확인, 메뉴 기준(baseline)과 일치. 이전(2026-10-06 PASS): v07 PASS(9s): / 비고: 2026-10-19 재녹화: 로그인 후 Workspace 선택 confirm 을 닫고, 좌측 접힌 메뉴 그룹을 하나씩 펼쳐 확인 후 3초 뒤 종료(사용자 지시) · 녹화 `v07_IV1_S06_Menu_operator.webm`

### IV1_S07

**역할 viewer: monitor01 로그인 → 노출 메뉴 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-041](Test-Cases-IAM#tc-iam-041) 역할별 메뉴 노출 — viewer |
| 화면 | 로그인 → "Workspace Selection Check" 팝업(Confirm) → Workspace/Project 선택 → 사이드 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-041](Test-Specs-IAM#tc-iam-041) |

**절차**

1.monitor01 로그인(pw=monitor01_password, 비밀번호는 사용자가 직접 입력) 2.Workspace Selection Check 팝업 Confirm 3.ws01 / default 선택 4.사이드 메뉴 노출 확인

**기대결과**

조회용 메뉴만 노출 (사전점검 후 확정)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. monitor01(viewer) 로그인 후 메뉴 그룹 펼침 확인, 메뉴 기준(baseline)과 일치. 이전(2026-10-06 PASS): v07 PASS(9s): / 비고: 2026-10-19 재녹화: 로그인 후 Workspace 선택 confirm 을 닫고, 좌측 접힌 메뉴 그룹을 하나씩 펼쳐 확인 후 3초 뒤 종료(사용자 지시) · 녹화 `v07_IV1_S07_Menu_viewer.webm`

### IV1_S08

**역할 billviewer: cost01 로그인 → 노출 메뉴 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-042](Test-Cases-IAM#tc-iam-042) 역할별 메뉴 노출 — billviewer |
| 화면 | 로그인 → "Workspace Selection Check" 팝업(Confirm) → Workspace/Project 선택 → 사이드 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-042](Test-Specs-IAM#tc-iam-042) |

**절차**

1.cost01 로그인(pw=cost01_password, 비밀번호는 사용자가 직접 입력) 2.Workspace Selection Check 팝업 Confirm 3.ws01 / default 선택 4.사이드 메뉴 노출 확인

**기대결과**

Cost Analysis 위주 조회 메뉴 노출 (사전점검 후 확정)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. cost01(billviewer) 로그인 후 메뉴 그룹 펼침 확인, 메뉴 기준(baseline)과 일치. 이전(2026-10-06 PASS): v07 PASS(11s): / 비고: 2026-10-19 재녹화: 로그인 후 Workspace 선택 confirm 을 닫고, 좌측 접힌 메뉴 그룹을 하나씩 펼쳐 확인 후 3초 뒤 종료(사용자 지시) · 녹화 `v07_IV1_S08_Menu_billviewer.webm`

### IV1_S09

**역할 billadmin: cost02 로그인 → 노출 메뉴 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-043](Test-Cases-IAM#tc-iam-043) 역할별 메뉴 노출 — billadmin |
| 화면 | 로그인 → "Workspace Selection Check" 팝업(Confirm) → Workspace/Project 선택 → 사이드 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-043](Test-Specs-IAM#tc-iam-043) |

**절차**

1.cost02 로그인(pw=cost02_password, 비밀번호는 사용자가 직접 입력) 2.Workspace Selection Check 팝업 Confirm 3.ws01 / default 선택 4.사이드 메뉴 노출 확인

**기대결과**

Cost Analysis 관리 메뉴 노출 (사전점검 후 확정)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. cost02(billadmin) 로그인 후 메뉴 그룹 펼침 확인, 메뉴 기준(baseline)과 일치. 이전(2026-10-06 PASS): v07 PASS(10s): / 비고: 2026-10-19 재녹화: 로그인 후 Workspace 선택 confirm 을 닫고, 좌측 접힌 메뉴 그룹을 하나씩 펼쳐 확인 후 3초 뒤 종료(사용자 지시). 10-19 첫 재시도에서 로그인 후 좌측 메뉴·Workspace 목록이 비어 FAIL(일시적), 재실행 PASS · 녹화 `v07_IV1_S09_Menu_billadmin.webm`

### IV1_S10

**잘못된 비밀번호로 로그인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-008](Test-Cases-IAM#tc-iam-008) 잘못된 비밀번호로 로그인 거부 |
| 화면 | 로그인 |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작. 승인된 사용자 존재 |
| 자동화 | [TC-IAM-008](Test-Specs-IAM#tc-iam-008) |

**절차**

1.iam01으로 틀린 비밀번호 입력 2.로그인 시도

**기대결과**

로그인 거부 + 에러 메시지(4xx), 5xx 아님

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — v07 PASS(2026-10-19 재녹화): admin 계정 ID + 비밀번호 'wrong_password' 로 Login → 브라우저 alert "LoginFail / Request failed with status code 401" → 확인 → toast "Error Authentication required. Please login again." 표시, 로그인 화면(/auth/login) 유지 이전(2026-10-06 PASS): v07 PASS(5s): / 알럿: alert: Login… · 녹화 `v07_IV1_S10_Login_WrongPassword_NG.webm`

### IV1_S11

**미승인 유저 가입 후 로그인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-009](Test-Cases-IAM#tc-iam-009) 미승인 사용자 로그인 거부 |
| 화면 | 로그인 → Sign Up → 로그인 |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-009](Test-Specs-IAM#tc-iam-009) |

**절차**

1.pending01 가입 2.승인 없이 로그인 시도

**기대결과**

로그인 거부 또는 승인 대기 안내

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — v07 PASS(2026-10-19 재녹화): pending01(이미 가입됨) 로 Login → 브라우저 alert "LoginFail / Request failed with status code 401" → 확인 → toast "Error Authentication required. Please login again." 표시, 로그인 화면(/auth/login) 유지 — 콘솔 진입 불가 이전(2026-10-06 PASS): v07 PASS(14s): [unapproved-login-result… · 녹화 `v07_IV1_S11_Login_Unapproved_NG.webm`

### IV1_S12

**조직 이름 중복 생성**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-023](Test-Cases-IAM#tc-iam-023) 조직 이름 중복 생성 거부 |
| 화면 | Organizations > Groups (Create Org / Add Child 팝업) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S01 완료 |
| 자동화 | [TC-IAM-023](Test-Specs-IAM#tc-iam-023) |

**절차**

1.Groups 진입 2.Create Org: 기존과 같은 이름 mcmp → Save

**기대결과**

오류 알럿(409), 트리에 mcmp 1개만 유지(중복 생성 안 됨)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(18s): [duplicate-result] alert: Failed to create group: Request failed with status code 409 \| Error An error occurred while processing the request. (Status code: 409) \| Error An error occurred while processing the request. (Status code: 409) … · 녹화 `v07_IV1_S12_Groups_DuplicateName_NG.webm`

### IV1_S13

**역할 operator: workflow01 타 메뉴 URL 직접 접근**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-044](Test-Cases-IAM#tc-iam-044) 권한 없는 메뉴 URL 직접 접근 차단 — operator |
| 화면 | 로그인 → 권한 없는 메뉴 URL 직접 입력 (Organizations > Groups/Users, Workspaces > Roles) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-044](Test-Specs-IAM#tc-iam-044) |

**절차**

1.workflow01 로그인 2.Organizations > Groups, Users 주소 직접 접근 3.Workspaces > Roles 주소 직접 접근

**기대결과**

Organizations: 화면은 열리나 API 403 → 빨간 토스트 "Insufficient permissions. Please contact your administrator.", 목록 비어 있음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-15) — 사용자 확인 PASS(2026-10-15): 사용자 지시로 완료 처리. 이전 자동 실행(2026-10-14) FAIL: Groups·Users 직접 접근은 403 차단, Workspaces > Roles 는 메뉴에 없는데 직접 열림(GetRoleList 200) · 녹화 `v07_IV1_S13_DirectURL_operator_NG.webm`

### IV1_S14

**역할 viewer: monitor01 타 메뉴 URL 직접 접근**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-045](Test-Cases-IAM#tc-iam-045) 권한 없는 메뉴 URL 직접 접근 차단 — viewer |
| 화면 | 로그인 → 권한 없는 메뉴 URL 직접 입력 (Organizations > Groups/Users, Workspaces > Roles) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-045](Test-Specs-IAM#tc-iam-045) |

**절차**

1.monitor01 로그인 2.Organizations > Groups, Users 주소 직접 접근 3.Workspaces > Roles 주소 직접 접근

**기대결과**

Organizations: 화면은 열리나 API 403 → 빨간 토스트 "Insufficient permissions. Please contact your administrator.", 목록 비어 있음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-15) — 사용자 확인 PASS(2026-10-15): 사용자 지시로 완료 처리. 이전 자동 실행(2026-10-14) FAIL: Groups·Users 직접 접근은 403 차단, Workspaces > Roles 는 메뉴에 없는데 직접 열림(GetRoleList 200) · 녹화 `v07_IV1_S14_DirectURL_viewer_NG.webm`

### IV1_S15

**역할 billviewer: cost01 타 메뉴 URL 직접 접근**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-046](Test-Cases-IAM#tc-iam-046) 권한 없는 메뉴 URL 직접 접근 차단 — billviewer |
| 화면 | 로그인 → 권한 없는 메뉴 URL 직접 입력 (Organizations > Groups/Users, Workspaces > Roles) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-046](Test-Specs-IAM#tc-iam-046) |

**절차**

1.cost01 로그인 2.Organizations > Groups, Users 주소 직접 접근 3.Workspaces > Roles 주소 직접 접근

**기대결과**

Organizations: 화면은 열리나 API 403 → 빨간 토스트 "Insufficient permissions. Please contact your administrator.", 목록 비어 있음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-15) — 사용자 확인 PASS(2026-10-15): 사용자 지시로 완료 처리. 이전 자동 실행(2026-10-14) FAIL: Groups·Users 직접 접근은 403 차단, Workspaces > Roles 는 메뉴에 없는데 직접 열림(GetRoleList 200) · 녹화 `v07_IV1_S15_DirectURL_billviewer_NG.webm`

### IV1_S16

**역할 billadmin: cost02 타 메뉴 URL 직접 접근**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-047](Test-Cases-IAM#tc-iam-047) 권한 없는 메뉴 URL 직접 접근 차단 — billadmin |
| 화면 | 로그인 → 권한 없는 메뉴 URL 직접 입력 (Organizations > Groups/Users, Workspaces > Roles) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [TC-IAM-047](Test-Specs-IAM#tc-iam-047) |

**절차**

1.cost02 로그인 2.Organizations > Groups, Users 주소 직접 접근 3.Workspaces > Roles 주소 직접 접근

**기대결과**

Organizations: 화면은 열리나 API 403 → 빨간 토스트 "Insufficient permissions. Please contact your administrator.", 목록 비어 있음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-15) — 사용자 확인 PASS(2026-10-15): 사용자 지시로 완료 처리. 이전 자동 실행(2026-10-14) FAIL: Groups·Users 직접 접근은 403 차단, Workspaces > Roles 는 메뉴에 없는데 직접 열림(GetRoleList 200) · 녹화 `v07_IV1_S16_DirectURL_billadmin_NG.webm`

### IV1_S17

**admin: Groups 조직도 Export JSON**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-029](Test-Cases-IAM#tc-iam-029) 조직도 Export (JSON) |
| 화면 | Organizations > Groups (Import JSON / Export JSON 버튼) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S01 완료(mcmp + 하위 6개) |
| 자동화 | [TC-IAM-029](Test-Specs-IAM#tc-iam-029) |

**절차**

1.Groups 진입 2.Export JSON 클릭 3.다운로드 완료 → 다운로드 파일명 표시(헤드리스는 화면 오버레이) 4.내려받은 파일 내용(JSON) 화면 표시 5.파일 확인(파일명, version, 조직 트리)

**기대결과**

{최상위 조직명}-OrganizationTree-YYYYMMDD.json 다운로드. version "1.0", groups 에 mcmp 와 하위 6개(iam, infra, workflow, app, cost, monitor)가 organization_code 와 함께 포함

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(20s): [export-file] mcmp-OrganizationTree-20261008.json (최상위 1개) mcmp(01) > monitor(0114), cost(0113), app(0112), workflow(0111), infra(0110), iam(0109), mc-data-manager(0108), mc-infra-manager(0107), mc-iam-manager(0106), mc-workflow-manager… · 녹화 `v07_IV1_S17_Groups_ExportJSON.webm`

### IV1_S18

**admin: Groups 조직도 Import JSON (Export 파일 재적용)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-030](Test-Cases-IAM#tc-iam-030) 조직도 Import (JSON, Export 파일 재적용) |
| 화면 | Organizations > Groups (Import JSON / Export JSON 버튼) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S01 완료 |
| 자동화 | [TC-IAM-030](Test-Specs-IAM#tc-iam-030) |

**절차**

1.Groups 진입 2.Export JSON 으로 현재 조직도 파일 받기 3.Import JSON 클릭 → 받은 파일 선택 4.결과 창 확인 5.새로고침 후 트리 확인

**기대결과**

결과 창 "Import complete." 표시, 생성/수정/실패 0건(모두 변경 없음). 트리에 mcmp 1개와 하위 6개가 중복 없이 유지

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(14s): [import-result] Import complete. 17 group(s) skipped (no change). / 비고: 2026-10-19 재녹화: 마지막 동작 후 3초 대기, 브라우저 alert 는 확인 직후 [녹화 메모]로 표시 · 녹화 `v07_IV1_S18_Groups_ImportJSON.webm`

### IV1_S19

**admin: Groups Import JSON 잘못된 파일**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-031](Test-Cases-IAM#tc-iam-031) 조직도 Import 잘못된 파일 거부 |
| 화면 | Organizations > Groups (Import JSON / Export JSON 버튼) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작 |
| 자동화 | [TC-IAM-031](Test-Specs-IAM#tc-iam-031) |

**절차**

1.Groups 진입 2.Import JSON 클릭 → 형식이 깨진 JSON 파일 선택

**기대결과**

알럿 "Invalid JSON file." 표시, Import 결과 창 없음, 조직 변경 없음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(13s): / 알럿: alert: Invalid JSON file. / 비고: 2026-10-19 재녹화: 마지막 동작 후 3초 대기, 브라우저 alert 는 확인 직후 [녹화 메모]로 표시 / 2026-10-19 재녹화(2): 파일 선택창이 녹화에 안 찍혀 고르는 잘못된 파일(invalid-groups.json, 끊긴 JSON)을 [녹화 메모]로 먼저 표시, 실패 메시지는 브라우저 alert "Invalid JSON file."… · 녹화 `v07_IV1_S19_Groups_ImportJSON-Invalid_NG.webm`

### IV1_S20

**admin: 조직 수정 (Edit)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-026](Test-Cases-IAM#tc-iam-026) 조직 수정 (Edit) |
| 화면 | Organizations > Groups > 조직 선택 > 상세 패널 Edit (Edit Group 팝업: Name, Description, Parent Organization, Organization Code) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S25 완료(recorg > recteam) |
| 자동화 | [TC-IAM-026](Test-Specs-IAM#tc-iam-026) |

**절차**

1.Groups 진입 → Expand All 2.트리에서 recteam 선택 → 상세(Path /recorg/recteam) 확인 3.Edit → Name=recteam2, Description='IV1_S20 수정됨' → Save 4.트리에 recteam2 표시(recteam 없음) 확인 5.recteam2 클릭 → 상세 Path /recorg/recteam2, Description 확인

**기대결과**

조직 이름·설명이 수정되어 트리와 상세(Path, Description)에 반영

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(16s): [detail:recteam] recteam Code 0201 Level 2 Path /recorg/recteam Users 0 Description IV1 녹화용 하위 조직 / [detail:recteam2] recteam2 Code 0201 Level 2 Path /recorg/recteam2 Users 0 Description IV1_S20 수정됨 / [messages] alert: Group updated suc… · 녹화 `v07_IV1_S20_Groups_EditOrg.webm`

### IV1_S21

**admin: 조직 삭제 (Delete, 하위 → 상위)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-027](Test-Cases-IAM#tc-iam-027) 조직 삭제 (하위 → 상위) |
| 화면 | Organizations > Groups > 조직 선택 > 상세 패널 Delete (Delete Group 확인 팝업) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S20·IV1_S30 완료(recorg > recteam2) |
| 자동화 | [TC-IAM-027](Test-Specs-IAM#tc-iam-027) |

**절차**

1.Groups 진입 → Expand All 2.recteam2 선택 → Delete → 확인 팝업 Delete → 트리에서 사라짐 확인 3.recorg 선택 → Delete → 트리에서 사라짐 확인

**기대결과**

하위 조직 → 상위 조직 순서로 삭제되어 트리에서 사라짐

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(31s): [detail:recteam2] recteam2 Code 0201 Level 2 Path /recorg/recteam2 Users 0 Description IV1_S20 수정됨 / [delete:recteam2] alert: Group deleted successfully. / [detail:recorg] recorg Code 02 Level 1 Path /recorg Users 0 Description IV1 녹화용 … · 녹화 `v07_IV1_S21_Groups_DeleteOrg.webm`

### IV1_S22

**admin: 사용자 삭제 (녹화용 사용자)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-017](Test-Cases-IAM#tc-iam-017) 사용자 삭제 |
| 화면 | Organizations > Users > 사용자 행 클릭(선택) > 목록 ⌄ 메뉴 Delete → 확인 모달('Would you like to delete this user ?') |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태. IV1_S02~S04 에서 만든 녹화용 사용자 rec{MMDD}{a,b…} 존재 |
| 자동화 | [TC-IAM-017](Test-Specs-IAM#tc-iam-017) |

**절차**

1.Users 진입(페이지 크기 최대) 2.녹화용 사용자 행 클릭(선택, 상세 표시) → ⌄ Delete → Confirm → 목록에서 사라짐 확인 3.나머지 녹화용 사용자도 같은 방법으로 1명씩 삭제

**기대결과**

선택한 사용자가 삭제되어 Users 목록에서 사라진다

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — v07 PASS(2026-10-19 재녹화, 45s): Users → rec1004a 행 클릭 → ⌄ Delete → 확인 모달 'UserDelete — Would you like to delete this user ?' → Confirm → DELETE API 204, 목록에서 rec1004a 사라짐 이전(2026-10-06 PASS): v07 PASS(44s): [targets] rec1004a, rec1004b / [user-delete-api] 204 /api/mc-iam-manager/… · 녹화 `v07_IV1_S22_Users_DeleteUser.webm`

### IV1_S23

**admin: 사용자 조직·역할 할당**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-037](Test-Cases-IAM#tc-iam-037) 사용자 조직·역할 동시 할당 |
| 화면 | Organizations > Users (Add Group 팝업, Add platform role / Add Workspace role 팝업) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S02 완료(rec{MMDD}a) |
| 자동화 | [TC-IAM-037](Test-Specs-IAM#tc-iam-037) |

**절차**

1.Users 진입 → rec{MMDD}a 행 선택 2.Add Group: monitor → Assign(알럿 'Group assigned successfully.') 3.Add platform role: viewer 4.Add Workspace role: viewer 5.사용자 상세 확인 6.실제 사용자 iam01(iam/admin)·infra01(infra/operator)은 미할당일 때만 같은 방법으로 할당

**기대결과**

사용자 상세에 Assigned Groups monitor, Platform Roles viewer, Workspace ws01 표시. 목록 Platform Roles=Y

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. rec1004a 조직 monitor·역할 viewer 할당 후 상세 화면에서 조직 monitor, Platform Roles viewer, Workspace ws01 확인(3초). 이전(2026-10-06 PASS): v07 PASS(57s): [assigned] rec1004a: 조직 monitor, 역할 viewer / [assigned] iam01: 조직 iam, 역할 admin / [assigned] infra01: 조직 infra, 역할 operat… · 녹화 `v07_IV1_S23_Users_AssignGroup-Role.webm`

### IV1_S24

**admin: 사용자 비밀번호 설정 (Reset Password)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-016](Test-Cases-IAM#tc-iam-016) 사용자 비밀번호 설정 (Reset Password) |
| 화면 | Organizations > Users (Reset Password 팝업) → 로그인 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S02, IV1_S23 완료 |
| 자동화 | [TC-IAM-016](Test-Specs-IAM#tc-iam-016) |

**절차**

1.Users 진입 → rec{MMDD}a 행 선택 2.Reset Password: New/Confirm Password={id}_password → Reset Password 3.알럿 'Password reset successfully.' 확인 4.iam01·infra01 도 같은 방법으로 설정 5.로그아웃 후 rec{MMDD}a 로 로그인

**기대결과**

비밀번호 재설정 알럿, 설정한 비밀번호로 rec{MMDD}a 로그인 성공(콘솔 화면 진입)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — v07 PASS(2026-10-19 재녹화, 77s): 선행 IV1_S02(rec1004a Add User, 'User created successfully!')·IV1_S23(rec1004a 조직 monitor / 역할 viewer) 후, admin 이 Users → rec1004a 선택 → Reset Password → New/Confirm Password 입력 → Reset Password → alert 'Password reset successfully.' (iam01·infra01 도 … · 녹화 `v07_IV1_S24_Users_ResetPassword.webm`

### IV1_S25

**admin: 하위 조직 생성 (녹화용 recteam)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-022](Test-Cases-IAM#tc-iam-022) 하위 조직 생성 |
| 화면 | Organizations > Groups (Create Org 팝업, Parent Organization 선택) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S01 완료(recorg) |
| 자동화 | [TC-IAM-022](Test-Specs-IAM#tc-iam-022) |

**절차**

1.Groups 진입 → Expand All 2.Create Org: Name=recteam, Description='IV1 녹화용 하위 조직', Parent=recorg → Save 3.알럿 'Group created successfully.' 확인 4.recteam 클릭 → 상세 확인

**기대결과**

트리에서 recorg 아래 recteam 표시. 상세 Level 2, Path /recorg/recteam, Description 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(15s): [detail:recteam] recteam Code 0201 Level 2 Path /recorg/recteam Users 0 Description IV1 녹화용 하위 조직 / 알럿: alert: Group created successfully. / 비고: 2026-10-19 재녹화: 마지막 동작 후 3초 대기, 브라우저 alert 는 확인 직후 [녹화 메모]로 표시 · 녹화 `v07_IV1_S25_Groups_CreateChildOrg.webm`

### IV1_S26

**admin: 실제 조직 구성 확인 (mcmp + 하위 6개 팀)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-025](Test-Cases-IAM#tc-iam-025) 조직 구성(계층 트리)·목록 확인 |
| 화면 | Organizations > Groups (조직 상세) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작 |
| 자동화 | [TC-IAM-025](Test-Specs-IAM#tc-iam-025) |

**절차**

1.Groups 진입 → Expand All 2.mcmp 와 하위 iam, infra, workflow, app, cost, monitor 가 없으면 Create Org 로 생성 3.각 조직 클릭 → 상세 Path 확인

**기대결과**

mcmp(Path /mcmp) 아래 6개 팀이 있고 각 상세 Path /mcmp/{team} 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(30s): [created] iam / [created] infra / [created] workflow / [created] app / [created] cost / [created] monitor / [detail:mcmp] mcmp Code 01 Level 1 Path /mcmp Users 0 Description M-CMP 최상위 조직 / [detail:iam] iam Code 0109 Level 2 Path /mcmp/i… · 녹화 `v07_IV1_S26_Groups_CheckOrgTree.webm`

### IV1_S27

**admin: 가입 사용자 조직 할당 (Invite Member / Add Group)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-032](Test-Cases-IAM#tc-iam-032) 가입 사용자 조직 할당 (Invite Member / Add Group) |
| 화면 | Organizations > Groups (Invite Member 팝업) / Users (Add Group 팝업) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S04 완료(rec{MMDD}b 승인) |
| 자동화 | [TC-IAM-032](Test-Specs-IAM#tc-iam-032) |

**절차**

1.Groups > monitor 선택 → Invite Member → rec{MMDD}b 체크 → Invite → 멤버 목록 표시 확인 2.실제 대상 중 workflow01·app01 은 Invite Member, monitor01·cost01·cost02 는 Users > Add Group 으로 할당(미할당일 때만) 3.rec{MMDD}b 상세에 조직 확인

**기대결과**

조직 멤버 목록과 사용자 상세 Assigned Groups 에 할당한 조직 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과: 선행 S03·S04 재실행으로 rec1004b 생성·승인 후 Invite Member → rec1004b 조직 monitor 할당, 나머지 5명은 이미 할당됨). v07 PASS(70s): [detail:monitor] monitor Code 0114 Level 2 Path /mcmp/monitor Users 1 Description - / [assigned] rec1004b → monitor / [detail:workflow] workflow C… · 녹화 `v07_IV1_S27_Groups_InviteMember.webm`

### IV1_S28

**admin: 가입 사용자 역할 부여**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-036](Test-Cases-IAM#tc-iam-036) 가입 사용자 역할 부여 |
| 화면 | Organizations > Users (Add platform role / Add Workspace role 팝업) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S27 완료 |
| 자동화 | [TC-IAM-036](Test-Specs-IAM#tc-iam-036) |

**절차**

1.Users 진입 → rec{MMDD}b 행 선택 2.Add platform role: viewer 3.Add Workspace role: viewer 4.실제 대상은 미할당일 때만 역할 부여(workflow01·app01 operator, monitor01 viewer, cost01 billviewer, cost02 billadmin) 5.사용자 상세 확인

**기대결과**

목록 Platform Roles=Y, 상세에 Platform Roles·Workspace(ws01) 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. 선행 S03·S04 재실행으로 rec1004b 가입·승인 후 viewer 부여 → 상세 Platform Roles viewer, Workspace ws01 확인(3초). 이전(2026-10-06 PASS): v07 PASS(89s): [assigned] rec1004b → viewer (platform·workspace) / [assigned] workflow01 → operator (platform·workspace) / [assigned] app01 → … · 녹화 `v07_IV1_S28_Users_AssignRole.webm`

### IV1_S29

**조직 생성 필수값(Name) 누락**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-024](Test-Cases-IAM#tc-iam-024) 조직 생성 필수값(Name) 누락 거부 |
| 화면 | Organizations > Groups (Create Org 팝업) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작 |
| 자동화 | [TC-IAM-024](Test-Specs-IAM#tc-iam-024) |

**절차**

1.Groups 진입 2.Create Org → Name 비운 채 Save

**기대결과**

알럿 'Name is required.', 팝업 유지, 조직 생성 안 됨

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(15s): [required-result] alert: Name is required. / 알럿: alert: Name is required. / 비고: 2026-10-19 재녹화: 마지막 동작 후 3초 대기, 브라우저 alert 는 확인 직후 [녹화 메모]로 표시 · 녹화 `v07_IV1_S29_Groups_RequiredName_NG.webm`

### IV1_S30

**하위 조직이 있는 조직 삭제**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-028](Test-Cases-IAM#tc-iam-028) 하위 조직이 있는 조직 삭제 거부 |
| 화면 | Organizations > Groups (Delete 확인 팝업) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | admin 로그인 상태에서 시작. IV1_S20 완료(recorg > recteam2) |
| 자동화 | [TC-IAM-028](Test-Specs-IAM#tc-iam-028) |

**절차**

1.Groups 진입 → Expand All 2.하위 조직이 있는 recorg 선택 → Delete → 확인 팝업 Delete

**기대결과**

삭제 거부, recorg·recteam2 가 트리에 남음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS(동일 결과). v07 PASS(22s): [detail:recorg] recorg Code 02 Level 1 Path /recorg Users 0 Description IV1 녹화용 최상위 조직 / [delete-parent] 팝업: Delete Group Are you sure you want to delete group recorg? Groups with child organizations or assigned users cannot be deleted.… · 녹화 `v07_IV1_S30_Groups_DeleteWithChild_NG.webm`

### IV1_S31

**승인된 사용자 로그인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-007](Test-Cases-IAM#tc-iam-007) 승인된 사용자 로그인 |
| 화면 | 로그인 → 첫 화면 |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작. IV1_S03(가입)·IV1_S04(승인) 완료, 조직·역할은 아직 없음 |
| 자동화 | [TC-IAM-007](Test-Specs-IAM#tc-iam-007) |

**절차**

1.로그인 화면에서 rec{MMDD}b / rec{MMDD}b_password 입력 2.Login 3.Workspace Selection Check 팝업이 뜨면 Confirm 4.첫 화면과 사이드 메뉴 확인

**기대결과**

로그인 성공(콘솔 화면 진입). 역할이 없을 때의 화면·메뉴를 기록

**결과 (v07)**

- **공통** ✅ PASS (2026-10-06) — v07 PASS(10s): [login] rec1004b → /webconsole/operations/manage/workloads/infraworkloads, 메뉴 45개: Access Controls, Alert, App Status, Approvals, Back Up, Billing Report, Budget, CSP Accounts, CSP Roles, Cloud Drivers, Cloud Overview, Company Info, Config, Connections, Cost Alarm… · 녹화 `v07_IV1_S31_Login_ApprovedUser.webm`

### IV1_S32

**Credential 목록 조회: Settings > Cloud SPs > Credentials → holder 목록 = GetCredentialHolderList**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-001](Test-Cases-INFRA#tc-infra-001) Credential 목록 조회 |
| 화면 | Settings > Cloud SPs > Credentials |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 |
| 자동화 | [TC-INFRA-001](Test-Specs-INFRA#tc-infra-001) |

**절차**

1.admin 로그인 2.Credentials 이동 3.admin 행(Providers·Connections·Verified·Default) 확인 4.화면 목록과 GetCredentialHolderList 응답 비교

**기대결과**

holder 목록 표시, 화면 = API

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. 목록(admin 193/178, test 67/39 = API 와 일치) 확인 후 admin 항목 클릭 → Credential Holder Detail [admin](Providers alibaba AWS Azure GCP ibm kt ncp nhn tencent, Connections 193, Verified 178, Default) 확인 후 3초 뒤 종료. 이전(2026-10-14 PASS): v07 PASS(17s, 2026-10-14 23시 stage… · 녹화 `results-v07/iv10c/v07_IV10_S01.webm`

### IV1_S33

**Credential 단건 조회: 목록에서 holder 클릭 → 상세 패널 = GetCredentialHolder**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-002](Test-Cases-INFRA#tc-infra-002) Credential 단건 조회 |
| 화면 | Settings > Cloud SPs > Credentials |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인 |
| 자동화 | [TC-INFRA-002](Test-Specs-INFRA#tc-infra-002) |

**절차**

1.Credentials 이동 2.admin 행 클릭 → 상세 패널 3.상세(Providers·Connections·Verified·Default)와 GetCredentialHolder 응답 비교

**기대결과**

상세 패널 표시, 값이 API 와 일치

**결과 (v07)**

- **공통** ✅ PASS (2026-10-19) — 2026-10-19 재실행 PASS. admin 행 클릭 → 상세 패널(Providers alibaba AWS Azure GCP ibm kt ncp nhn tencent / Connections 193 / Verified 178 / Default) = GetCredentialHolder 응답 일치, 상세 확인 후 3초 뒤 종료 이전(2026-10-14 PASS): v07 PASS(14s, 2026-10-14 23시 stage 재실행): admin 행 클릭 → 상세 패널 Providers 9종·1… · 녹화 `results-v07/iv10c/v07_IV10_S02.webm`

### IV1_S34

**Credential 등록 — API: RegisterCredential(holder test, aws, CSP 형식 키) → holder 생성·연결 verified**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-003](Test-Cases-INFRA#tc-infra-003) Credential 등록 — API |
| 화면 | 웹 콘솔 API (POST /api/mc-infra-manager/RegisterCredential) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인, aws 자격증명 값 |
| 자동화 | [TC-INFRA-003](Test-Specs-INFRA#tc-infra-003) |

**절차**

1.Credentials 이동 2.RegisterCredential 호출(holder test, provider aws, aws_access_key_id/aws_secret_access_key) 3.GetCredentialHolder(test) 확인 4.목록에 test 표시

**기대결과**

200, test holder 에 aws·연결·verified 생성

**결과 (v07)**

- **공통** ✅ PASS (2026-10-14) — v07 PASS(2026-10-14 오전 최초 실행): RegisterCredential(holder test, aws, CSP 형식 키) HTTP 200, test holder aws 연결 33 / verified 18. stage 수정 배포 후 화면 자동 Key 도 같은 CSP 형식(aws_access_key_id/aws_secret_access_key)으로 바뀐 것 확인(23:26) — 사용자 지시로 PASS

### IV1_S35

**Credential 등록 — AWS UI: Register Credential → holder test · Provider aws → 자동 Key → Register**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-004](Test-Cases-INFRA#tc-infra-004) Credential 등록 — AWS UI (ClientId, ClientSecret) |
| 화면 | Settings > Cloud SPs > Credentials > Register Credential |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인, aws 자격증명 값 |
| 자동화 | [TC-INFRA-004](Test-Specs-INFRA#tc-infra-004) |

**절차**

1.Credentials 이동 2.Register Credential → holder test, Provider aws → 자동 Key 에 Value 입력 → Register 3.서버 거부 없음·성공 토스트 4.GetCredentialHolder(test) 에 aws

**기대결과**

"Credential registered successfully.", holder test 에 aws

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 FAIL — 자동 Key ClientId/ClientSecret 로 HTTP 500 invalid credential key(s)(2026-10-14 오전 최초 실행). 수정(fix-web-credential-csp-keys) 로컬 검증 PASS — 자동 Key aws_access_key_id/aws_secret_access_key. 2026-10-14 23:26 stage(수정 배포 후) Register Cred… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`

### IV1_S36

**Credential 등록 — CSP별 UI: Provider 마다 자동 Key 로 등록**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-005](Test-Cases-INFRA#tc-infra-005) Credential 등록 — CSP별 UI (Provider마다 KV 필드 상이) |
| 화면 | Settings > Cloud SPs > Credentials > Register Credential |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인, CSP별 자격증명 값 |
| 자동화 | [TC-INFRA-005](Test-Specs-INFRA#tc-infra-005) |

**절차**

1.Credentials 이동 2.Register Credential → holder test, Provider 선택 → 자동 Key 에 Value 입력 → Register 3.서버 거부 없음·성공 토스트 4.GetCredentialHolder(test) 에 해당 CSP

**기대결과**

CSP 마다 등록 성공

**결과 (v07)**

- **Azure** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 FAIL(자동 Key ClientId 등 대문자, 500)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: clientId, clientSecret, tenantId, subscriptionId. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 없… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **Alibaba** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 FAIL(자동 Key ClientId/ClientSecret, 500)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: AccessKeyId, AccessKeySecret. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 없이 Key 이름만 확인(… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **GCP** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 FAIL(자동 Key ClientEmail/PrivateKey/ProjectID, 500)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: private_key, project_id, client_email. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 … · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **Tencent** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 PASS(등록 성공, test 최종 연결 67 / verified 39)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: SecretId, SecretKey. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 없이 Key 이름만 확인(녹화 v07_I… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **NHN Cloud** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 PASS(등록 성공, test 에 nhn)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: IdentityEndpoint, Username, Password, DomainName, TenantId. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 … · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **NCP** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 FAIL(자동 Key ClientId/ClientSecret, 500)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: ncloud_access_key, ncloud_secret_key. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 없이 Key… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **IBM** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 PASS(등록 성공, test 에 ibm)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: ApiKey. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 없이 Key 이름만 확인(녹화 v07_IV10_S04-S05_AutoKeys_stage.web… · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **KT** ✅ PASS (2026-10-14) — PASS(사용자 판정: WEB-TECH-108 수정 검증 PASS). 오전 v07 PASS(등록 성공, test 에 kt)(2026-10-14 오전 최초 실행). 수정 검증 자동 Key: IdentityEndpoint, Username, Password, DomainName, ProjectID. 2026-10-14 23:26 stage(수정 배포 후) Register Credential 모달에서 Provider 별 자동 Key(화면 입력 항목)가 CSP 형식으로 바뀐 것 확인 — 값 입력·등록 … · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`

### IV1_S37

**Credential 삭제: Credentials 화면에서 holder 삭제**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-006](Test-Cases-INFRA#tc-infra-006) Credential 삭제 |
| 화면 | Settings > Cloud SPs > Credentials |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인, holder test 존재 |
| 자동화 | [TC-INFRA-006](Test-Specs-INFRA#tc-infra-006) |

**절차**

1.Credentials 이동 2.test 행 선택 → 상세·목록·Actions 에서 Delete 찾기

**기대결과**

holder·연결 삭제

**결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-14) — v07 SKIP(2026-10-14 오전 최초 실행): Credentials 화면에 삭제 기능 없음(Delete 버튼 0개), mc-infra-manager 에 credential 삭제 API 없음 — 판정 불가(WEB-TECH-107)

### IV1_S38

**CSP Role 준비: Add CSP Role · Roles 화면 CSP Role Name → Allocate → Save Changes 로 CSP 에 Role 생성**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-063](Test-Cases-IAM#tc-iam-063) CSP Role 준비 (Add CSP Role · Roles 화면 CSP Role 매핑으로 CSP 에 Role 생성) |
| 화면 | Workspaces > CSP Roles (Add CSP Role) / Workspaces > Roles (Add Role → Edit → CSP Role) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 없음 |
| 자동화 | [TC-IAM-063](Test-Specs-IAM#tc-iam-063) |

**절차**

1.CSP Roles → Add CSP Role(AWS, OIDC) mciam-t045-<sfx>-r1 2.목록·Details·Edit CSP Role 의 IAM Role ID 확인, AWS get-role 3.Roles → Add Role mciam-t045-<sfx>-p1(Workspace access) → Save Role 4.p1 Edit → CSP Role: Provider AWS, 이름 비움 → Allocate 5.CSP Role Name t045-<sfx>-r2 → Allocate → Save Changes 6.CSP Roles 목록·Details(Platform Role) + AWS get-role

**기대결과**

r1·r2 가 CSP Roles 목록에 있고 AWS 에 같은 이름 Role 이 생긴다. 이름이 비면 toast "please input CSP Role Name" 이고 매핑·CSP Role 이 생기지 않는다. Save Changes 뒤 공통 결과 모달 "CSP Role mapping result": "role updated successfully. / [AWS] mciam-t045-<sfx>-r2: created in CSP and mapped"

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — IAM develop 머지본(#221) 재확인 PASS(151s, 2026-11-26, dev IAM mc-iam-manager:0.7.4-051a(feat-iam-051-saml-client-env, develop 머지 #221 ccc402df 포함) + web worktree 255c650b, TC-IAM-066 선행으로 실행): 같은 결과. 이전: v07 PASS(152s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-pol… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-063_CSPRoles_PrepareRoles_AWS.webm`

### IV1_S39

**Customer managed 정책 생성(문서) → AWS mciam-<name> v1 → 두 Role 연결 applied → 문서 수정 v2**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-064](Test-Cases-IAM#tc-iam-064) Customer managed 정책 새로 만들기(문서) · 두 Role 공유 · 문서 수정 시 AWS 기본 버전 변경 |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-064](Test-Specs-IAM#tc-iam-064) |

**절차**

1.r1 → Create Policy: Customer managed / Create new, 이름 t045-<sfx>-c1, 문서 v1, 생성 후 연결 2.AWS get-policy mciam-t045-<sfx>-c1 3.r2 → Attach Policy(c1) 4.c1 Edit Policy → 문서 v2 → Save Changes

**기대결과**

toast 'attached and applied', 두 Role 배지 applied, AWS 에 mciam-t045-<sfx>-c1 v1 → 두 Role 에 연결. 문서 수정 toast 'Policy updated', AWS 기본 버전 v2(s3:GetBucketLocation 포함)

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(123s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): toast "Policy attached and applied", r1·r2 applied, AWS 두 Role 연결, 문서 수정 → 기본 버전 v1→v2 · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-064_CSPRoles_CustomManagedShare_AWS.webm`

### IV1_S40

**Inline 정책: 생성·연결 applied → 두 번째 Role 연결 400 → 문서 수정이 get-role-policy 에 반영**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-065](Test-Cases-IAM#tc-iam-065) Inline 정책 생성·연결 · 두 번째 Role 연결 거부(400) · 문서 수정 반영 |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-065](Test-Specs-IAM#tc-iam-065) |

**절차**

1.r1 → Create Policy: Inline mciam-t045-<sfx>-i1 + 생성 후 연결 2.r2 → Attach Policy(i1) 3.r1 → i1 Edit Policy → 문서 v2 → Save

**기대결과**

1.applied, AWS list-role-policies(r1) 에 i1 2.결과 모달 HTTP 400 invalid_request "An inline policy can be attached to only one CSP Role…", AWS r2 에 생기지 않음 3.AWS get-role-policy 에 ec2:DescribeAvailabilityZones 반영

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(113s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): applied, r2 연결 HTTP 400 invalid_request "An inline policy can be attached to only one CSP Role…", AWS r2… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-065_CSPRoles_InlinePolicy_AWS.webm`

### IV1_S41

**AWS managed: 없는 ARN 연결 failed 표시 → failed 상태에서 ARN 수정 → Retry apply 로 applied → applied 상태 ARN 변경 409**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-066](Test-Cases-IAM#tc-iam-066) AWS managed 정책 등록 · 없는 ARN 실패 표시 · failed 상태 ARN 수정 → Retry apply 복구 · applied 상태 ARN 변경 409 |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-066](Test-Specs-IAM#tc-iam-066) |

**절차**

1.r1 → Create Policy: AWS managed mciam-t045-<sfx>-m1, 없는 ARN + 생성 후 연결 2.m1 Edit Policy(안내·문서 오류 확인) 3.failed 상태에서 ARN → AmazonS3ReadOnlyAccess 저장 4.목록 Retry apply 5.Edit Policy(문서 확인) → ARN 변경 저장

**기대결과**

1.toast created + 결과 모달 "Policy saved, but not applied to AWS"(NoSuchEntity / csp_error, "Fix the cause and use Retry apply"), 배지 failed·상세 last_error 2.읽기 전용 안내 + 편집기 오류 "Failed to load policy document … (HTTP 404, not_found)" 3.toast "Policy updated"(200) 4.toast "Policy applied", 배지 applied, AWS r1 에 AmazonS3ReadOnlyAccess 5.편집기에 AWS 문서(s3:Get*·List*), applied 상태 ARN 변경 HTTP 409

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-26) — IAM develop 머지본(#221) 재확인 PASS(123s, 2026-11-26, dev IAM mc-iam-manager:0.7.4-051a(feat-iam-051-saml-client-env, develop 머지 #221 ccc402df 포함) + web worktree 255c650b, mcmp-e2e 063→066→071): 052b 와 같은 결과 — 없는 ARN failed·문서 404 not_found → failed 상태 ARN 수정 200 → Retry apply applie… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-066_CSPRoles_ManagedFailRecover_AWS.webm`

### IV1_S42

**Customer managed ARN 등록: AWS 에 없으면 failed → AWS 에 생성 → Retry apply → applied**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-067](Test-Cases-IAM#tc-iam-067) Customer managed 기존 정책 ARN 등록 · AWS 에 없으면 failed · 생성 후 Retry apply |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-067](Test-Specs-IAM#tc-iam-067) |

**절차**

1.r1 → Create Policy: Customer managed / Register existing(ARN) mciam-t045-<sfx>-ext + 생성 후 연결 2.AWS 에 같은 이름 정책 생성(aws iam create-policy) 3.목록 Action 열 Retry apply

**기대결과**

1."Policy saved, but not applied to AWS", 배지 failed 3.toast 'Policy applied', 배지 applied, AWS r1 에 ext 연결

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(86s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): ARN 등록 → "Policy saved, but not applied to AWS"·failed → aws iam create-policy mciam-t045-e2e-ext → Retry… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-067_CSPRoles_CustomArnRetry_AWS.webm`

### IV1_S43

**여러 정책 Unbind: "N of N policies detached" 항목별 결과, AWS 에서도 해제**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-068](Test-Cases-IAM#tc-iam-068) 여러 정책 한 번에 Unbind · 항목별 결과 · AWS 해제 |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-068](Test-Specs-IAM#tc-iam-068) |

**절차**

1.r1 → 연결된 정책(c1·i1·m1·ext) 체크 2.Unbind Selected Policies 3.결과 모달·목록 확인 4.AWS list-attached-role-policies·list-role-policies(r1)

**기대결과**

"N of N policies detached." + 항목별 결과, 목록 "No policies linked to this CSP Role.", AWS r1 의 연결·inline 정책 비어 있음

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(59s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): 4건 → "4 of 4 policies detached." 항목별 결과, AWS r1 연결·inline 비어 있음 · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-068_CSPRoles_UnbindMulti_AWS.webm`

### IV1_S44

**정책 거부: AdministratorAccess 403 · Action "*" 403 · 연결된 inline 이름 변경 409 · custom 이름 변경 400 · 연결 중 삭제 409**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-069](Test-Cases-IAM#tc-iam-069) 정책 거부 규칙 (거부 정책 403 · Action * 403 · 연결 중 변경·삭제 409 · Customer managed 이름 변경 400) |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 예상실패 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-069](Test-Specs-IAM#tc-iam-069) |

**절차**

a.r1 → AWS managed AdministratorAccess 등록 + 연결 b.Customer managed 문서 Action "*" 생성 c.r2 → i1 연결 → 이름 변경 d.c1 이름 변경 e.r2 → c1 Delete Policy

**기대결과**

a.403 forbidden_policy, AWS 연결 없음 b.403 forbidden_policy c.409 conflict d.400 e.409 conflict, AWS 에 c1 그대로

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(157s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): AdministratorAccess 403 forbidden_policy, Action "*" 403, 연결(applied)된 inline 이름 변경 409, custom 이름 변경 40… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-069_CSPRoles_PolicyDenied_AWS_NG.webm`

### IV1_S45

**Import Policies(Local): mciam-* 고객 관리형만 들어옴**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-070](Test-Cases-IAM#tc-iam-070) Import Policies from CSP (Local) — mciam-* 고객 관리형만 가져옴 |
| 화면 | Workspaces > CSP Roles (Policies 탭) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-070](Test-Specs-IAM#tc-iam-070) |

**절차**

1.r1 → Import Policies from CSP 2.계정, Scope Local → Import 3.결과 모달 이름 확인 4.AWS Local 정책 개수(참고)

**기대결과**

"N policies imported (scope: Local)." 가져온 정책 이름이 모두 mciam- 로 시작(다른 사람의 mciam-* 가 함께 보이는 것은 정상)

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — v07 PASS(60s, 2026-11-24 dev IAM 0.7.3-052b + web worktree fix-web-csproles-policy-api 255c650b(d3e92772 포함), mcmp-e2e playwright.tc-iam-csppolicy.config.ts, TC_SUFFIX=e2e): "3 policies imported (scope: Local)" 모두 mciam-*, AWS Local 72건 중 mciam-* 아닌 69건 제외 · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-070_CSPRoles_ImportLocal_AWS.webm`

### IV1_S46

**정리: 해제·정책 삭제 → Roles 매핑 해제·플랫폼 역할 삭제 → CSP Role 삭제, AWS mciam-t045-<sfx>-* 0건**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-071](Test-Cases-IAM#tc-iam-071) CSP Role 정책 테스트 정리 (해제·정책 삭제 · 플랫폼 역할 매핑 해제·삭제 · CSP Role 삭제 · AWS 잔존 0건) |
| 화면 | Workspaces > CSP Roles / Workspaces > Roles |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 포함(stage 반영 전에는 BASE_URL=dev). 리소스 접두사 mciam-t045-<TC_SUFFIX>-*(기본 e2e) / 선행 TC-IAM-063 |
| 자동화 | [TC-IAM-071](Test-Specs-IAM#tc-iam-071) |

**절차**

1.r1·r2 의 접두사 정책 Unbind 2.Attach Policy 모달 접두사 검색 → Delete Selected Policy 반복 3.Roles → p1 Edit → r2 Deallocate → Save Changes → p1 Delete 4.CSP Roles → r1·r2 Delete 5.AWS list-roles·list-policies --scope Local

**기대결과**

화면에서 모두 삭제(매핑 해제 결과 모달 "mapping removed"), CSP Role 삭제는 toast "CSP Role deleted: …"(오류 표시 없음), 새로고침 후 목록에 r1·r2 없음, AWS 에 mciam-t045-<sfx>-* Role·정책 0건. 화면 정리 실패 시 afterAll 이 AWS 에서 자기 접두사만 직접 정리

**결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) — IAM develop 머지본(#221) 재확인 PASS(183s, 2026-11-26, dev IAM mc-iam-manager:0.7.4-051a(feat-iam-051-saml-client-env, develop 머지 #221 ccc402df 포함) + web worktree 255c650b, TC-IAM-066 뒤 정리): CSP Role 삭제 토스트·AWS mciam-t045-e2e* 0건. 이전: v07 PASS(203s, 2026-11-24 dev IAM 0.7.3-052b + web… · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-071_CSPRoles_Cleanup_AWS.webm`

### IV1_S47

**웹 콘솔 API 토큰 확인: POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout 이 정상 IAM 토큰에 200, 토큰 없으면 401**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-072](Test-Cases-IAM#tc-iam-072) 웹 콘솔 API 토큰 확인·사용자 정보·로그아웃 (POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout, IAM 토큰) |
| 화면 | 화면 없음(mc-web-console API 직접 호출, 브라우저 없음) |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로컬 mc-web-console API(MC_WEB_CONSOLE_USE_IAM=true, DB 없음). 로그인·공개키 조회만 dev mc-iam-manager, 나머지 서비스 주소는 로컬. BASE_URL 이 로컬 API 가 아니면 요청 전에 실패 / 선행 없음 |
| 자동화 | [TC-IAM-072](Test-Specs-IAM#tc-iam-072) |

**절차**

1.IAM 로그인으로 access token 받기 2.POST /api/verifytoken 3.POST /api/auth/validate 4.GET /api/auth/userinfo 5.토큰 없이 세 API 호출 6.POST /api/auth/logout 7.logout 뒤 verifytoken

**기대결과**

verifytoken 204. 세 API 200, validate·userinfo 의 user_id 는 로그인 ID 와 같고 이름·이메일은 토큰과 같으며 role 은 빈 값. 토큰 없으면 세 API 401. logout 200(토큰은 만료까지 유효해 verifytoken 204)

**결과 (v07)**

- **공통** ✅ PASS (2026-11-30) — v07 PASS(1 passed, 2026-11-30, 로컬 API 041dcf3c(develop 머지 #333 전 수정본) + dev mc-iam-manager 로그인): 세 API 200·토큰 없음 401·logout 200. 출처 RUN_TAG=web125, ~/mcmp-e2e-web125/results/web125-recheck(작업관리자 재실행, 첫 실행 results/web125 도 1 passed)

### IV1_S48

**CSP Roles 정책 문서 표시: 문서 조회 API 의 새 응답 형식·이전 형식·오류(400·404·502)를 편집기와 상세 패널에 표시 [조회 전용]**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-073](Test-Cases-IAM#tc-iam-073) CSP Roles 정책 문서 표시 — 문서 조회 API 새 응답 형식·이전 형식·오류(400·404·502) |
| 화면 | Workspaces > CSP Roles → Role → Policies 탭 → 정책 상세 패널(Context JSON) · 편집기(Policy Document) |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로컬 front + API(IAM 모드), API 의 원격 대상은 dev mc-iam-manager 하나이며 로컬 읽기 전용 게이트 경유. dev 에 DB 문서가 있는 custom·inline 이 연결된 Role 과 DB 문서가 없는 managed 정책이 이미 있어야 함(만들지 않음) / 선행 없음 |
| 자동화 | [TC-IAM-073](Test-Specs-IAM#tc-iam-073) |

**절차**

1.(DEV) 로그인 → CSP Roles → custom·inline 정책의 편집기·상세 패널 문서 확인 2.(DEV) managed 정책의 편집기·상세 패널 문서 확인 3.(MOCK_EDITOR) 편집기에 이전 형식·새 형식·400·404·502 응답 4.(MOCK_DETAIL) 상세 패널에 같은 응답

**기대결과**

DB 문서는 목록·단건 조회의 문서와 같고 문서 조회 API 를 부르지 않음. managed 는 새 형식(Version·Statement) 그대로 읽기 전용 표시. 오류는 문구·HTTP 상태·errorCode 표시, 문서 빈 값, 이전 문서나 {} 가 남지 않음

**결과 (v07)**

- **공통** ✅ PASS (2026-12-15) — v07 PASS(3 passed, 6.3m, 2026-12-15, 최종 spec sha256 c9dab42bf47e4670, 로컬 web develop 4025d824(v0.7.7 동일) + dev mc-iam-manager): DEV — custom·inline 은 DB 문서 그대로 편집기·상세 패널 표시, 문서 조회 API 0회 / AWS managed(ReadOnlyAccess)는 문서 API 200 새 형식(Version·Statement) 읽기 전용 표시. MOCK_EDITOR 8/8,… · 녹화 `~/mcmp-e2e-iam066/results/tc-iam-073/results.json, recordings/tc-iam-073_TC-IAM-073_{DEV,MOCK_EDITOR,MOCK_DETAIL}.webm`

### IV1_S49

**화면 진입 토큰 확인과 토큰 갱신 화면 [격리 환경, 9건]: 만료 토큰 → 갱신 화면 → 원래 경로 복귀, 갱신 실패·멈춤 → 로그인, API·공개키 장애 시 동작**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-074](Test-Cases-IAM#tc-iam-074) 화면 진입 토큰 확인·토큰 갱신 화면 — 만료·갱신 실패·API 장애 (격리 환경) |
| 화면 | Infra Workloads(메뉴 화면), 토큰 갱신 화면(같은 URL, 레이아웃 없음, 401), 로그인 화면, Remote Terminal(Transfer a file) |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 외부 경로가 없는 네트워크 네임스페이스(loopback 만)에서 lab.mjs 가 실제 front·API 바이너리와 가짜 mc-iam-manager·mc-infra-manager 를 띄움. 계정·토큰·키는 실행마다 새로 만든 가짜 / 선행 없음 |
| 자동화 | [TC-IAM-074](Test-Specs-IAM#tc-iam-074) |

**절차**

1.만료 토큰으로 화면 진입 → 갱신 화면 → 원래 경로·query·fragment 복귀 2.갱신 실패 → 로그인, 갱신 멈춤 → 15초 뒤 로그인 3.JavaScript 끔 → 안내·로그인 링크 4.새 토큰도 401·쿠키 저장 실패·서버마다 다른 응답 → 자동 갱신 최대 2회 5.탭 2개 동시 갱신 6.iframe·뒤로 가기 7.API 연결 거부·무응답·공개키 503 8.로그아웃 쿠키 삭제·다른 탭 9.쿠키 없는 파일 업로드

**기대결과**

만료·무효 토큰이면 화면 대신 갱신 화면(401, no-store), 갱신 성공 시 원래 화면, 실패·반복 시 로그인. API 장애면 화면은 열리고 데이터 API 503·명령/업로드 도착 0건. 로그아웃하면 두 쿠키 삭제

**결과 (v07)**

- **공통** ✅ PASS (2026-12-14) — v07 PASS(9 passed, 5.6m, 2026-12-14, 격리 lab, front 4f011ca9 + API aecfdfaf): 9건 모두 통과. 출처 RUN_TAG=web026, ~/mcmp-e2e-web026/results/server/pw-074-final.txt

### IV1_S50

**화면 진입 토큰 확인 — 정상 계정: 로그인 → 화면 확인 통과 → 새로고침 → 로그아웃 [조회 전용]**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-IAM-075](Test-Cases-IAM#tc-iam-075) 화면 진입 토큰 확인 — 정상 계정 로그인·화면 조회·새로고침·로그아웃 |
| 화면 | 로그인 → Infra Workloads(query·fragment 포함) → K8s Workloads → Infra Workloads 새로고침 → Logout |
| 구분 | 정상 · 공통 |
| 사전 조건 | 로컬 front(WEB-BUG-026 front) + API(WEB-BUG-026 API). API 의 원격 대상은 dev mc-iam-manager 하나이며 로컬 읽기 전용 게이트 경유(로그인·공개키·메뉴·워크스페이스/프로젝트 조회만), mc-infra-manager 는 로컬 가짜 서버 / 선행 없음 |
| 자동화 | [TC-IAM-075](Test-Specs-IAM#tc-iam-075) |

**절차**

1.로그인 2.Infra Workloads(query·fragment) 진입·상세 3.K8s Workloads 4.Infra Workloads 새로고침 5.Logout

**기대결과**

모든 화면 200 으로 열리고 갱신 화면·로그인 이동 없음. refresh 요청 0, 허용 목록 밖 /api 요청 0, 외부 요청 0. Logout 뒤 로그아웃 화면

**결과 (v07)**

- **공통** ✅ PASS (2026-12-14) — v07 PASS(1 passed, 41.2s, 2026-12-14, front 4f011ca9 + API aecfdfaf + dev mc-iam-manager 조회 게이트): 화면 200, refresh 0, 차단 0, 외부 0. 출처 RUN_TAG=web026-dev, ~/mcmp-e2e-web026/results/server/pw-075-final.txt
