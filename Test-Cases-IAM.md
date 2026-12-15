# Test Cases — mc-iam-manager (TC-IAM)

> 생성: 2026-12-15 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 69개 · 테스트 시나리오 있음 48 · ✅ PASS 44 · 📝 미작성 21 (판정 집계는 기능목록 제외 4개 제외)

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| TC-IAM-001 | 서비스 헬스체크 (GET /api/health) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-IAM-002 | 초기 관리자 계정 설정 (POST /api/init) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-IAM-003 | 역할·메뉴·API 권한 일괄 초기화 (POST /api/init/platform) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-IAM-004 | 프로젝트 동기화 (POST /api/sync/projects) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-005](#tc-iam-005) | 회원가입 신청 | 정상 | C2 플랫폼 온보딩 / 인증 | [IV1_S03](Test-Scenarios-IV1#iv1_s03) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-006](#tc-iam-006) | 가입 승인 (Approvals) | 정상 | C2 플랫폼 온보딩 / 인증 | [IV1_S04](Test-Scenarios-IV1#iv1_s04) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-007](#tc-iam-007) | 승인된 사용자 로그인 | 정상 | C2 플랫폼 온보딩 / 인증 | [IV1_S31](Test-Scenarios-IV1#iv1_s31) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-008](#tc-iam-008) | 잘못된 비밀번호로 로그인 거부 | 예외 | C2 플랫폼 온보딩 / 인증 | [IV1_S10](Test-Scenarios-IV1#iv1_s10) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-009](#tc-iam-009) | 미승인 사용자 로그인 거부 | 예외 | C2 플랫폼 온보딩 / 인증 | [IV1_S11](Test-Scenarios-IV1#iv1_s11) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-010 | 로그아웃 (POST /api/logout) | 정상 | C2 플랫폼 온보딩 / 인증 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-011 | 토큰 갱신 (POST /api/refresh) | 정상 | C2 플랫폼 온보딩 / 인증 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-012 | 토큰 검증 및 만료 임박 자동 갱신 (POST /api/validate) | 정상 | C2 플랫폼 온보딩 / 인증 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-013](#tc-iam-013) | 사용자 추가 (Add User) | 정상 | C2 플랫폼 온보딩 / 사용자 | [IV1_S02](Test-Scenarios-IV1#iv1_s02) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-014 | 사용자 목록 조회 | 정상 | C2 플랫폼 온보딩 / 사용자 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-015 | 사용자 상세 조회 | 정상 | C2 플랫폼 온보딩 / 사용자 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-016](#tc-iam-016) | 사용자 비밀번호 설정 (Reset Password) | 정상 | C2 플랫폼 온보딩 / 사용자 | [IV1_S24](Test-Scenarios-IV1#iv1_s24) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-017](#tc-iam-017) | 사용자 삭제 | 정상 | C2 플랫폼 온보딩 / 사용자 | [IV1_S22](Test-Scenarios-IV1#iv1_s22) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-018 | 사용자 동기화 | 정상 | C2 플랫폼 온보딩 / 사용자 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-019 | 회사(법인) 등록 (POST /api/company) | 정상 | C2 플랫폼 온보딩 / 회사(법인) | 미작성 | 📝 미작성 | — |  |
| TC-IAM-020 | 회사 정보 수정·비활성화·활성화 | 정상 | C2 플랫폼 온보딩 / 회사(법인) | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-021](#tc-iam-021) | 최상위 조직 생성 | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S01](Test-Scenarios-IV1#iv1_s01) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-022](#tc-iam-022) | 하위 조직 생성 | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S25](Test-Scenarios-IV1#iv1_s25) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-023](#tc-iam-023) | 조직 이름 중복 생성 거부 | 예외 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S12](Test-Scenarios-IV1#iv1_s12) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-024](#tc-iam-024) | 조직 생성 필수값(Name) 누락 거부 | 예외 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S29](Test-Scenarios-IV1#iv1_s29) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-025](#tc-iam-025) | 조직 구성(계층 트리)·목록 확인 | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S26](Test-Scenarios-IV1#iv1_s26) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-026](#tc-iam-026) | 조직 수정 (Edit) | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S20](Test-Scenarios-IV1#iv1_s20) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-027](#tc-iam-027) | 조직 삭제 (하위 → 상위) | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S21](Test-Scenarios-IV1#iv1_s21) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-028](#tc-iam-028) | 하위 조직이 있는 조직 삭제 거부 | 예외 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S30](Test-Scenarios-IV1#iv1_s30) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-029](#tc-iam-029) | 조직도 Export (JSON) | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S17](Test-Scenarios-IV1#iv1_s17) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-030](#tc-iam-030) | 조직도 Import (JSON, Export 파일 재적용) | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S18](Test-Scenarios-IV1#iv1_s18) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-031](#tc-iam-031) | 조직도 Import 잘못된 파일 거부 | 예외 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S19](Test-Scenarios-IV1#iv1_s19) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-032](#tc-iam-032) | 가입 사용자 조직 할당 (Invite Member / Add Group) | 정상 | C2 플랫폼 온보딩 / 조직(그룹) | [IV1_S27](Test-Scenarios-IV1#iv1_s27) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-033 | 역할 생성 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-034 | 역할 목록 조회 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-035 | 역할 상세 조회 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-036](#tc-iam-036) | 가입 사용자 역할 부여 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S28](Test-Scenarios-IV1#iv1_s28) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-037](#tc-iam-037) | 사용자 조직·역할 동시 할당 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S23](Test-Scenarios-IV1#iv1_s23) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-038 | 워크스페이스 역할에 사용자 할당 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-039](#tc-iam-039) | 역할별 메뉴 노출 — admin | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S05](Test-Scenarios-IV1#iv1_s05) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-040](#tc-iam-040) | 역할별 메뉴 노출 — operator | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S06](Test-Scenarios-IV1#iv1_s06) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-041](#tc-iam-041) | 역할별 메뉴 노출 — viewer | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S07](Test-Scenarios-IV1#iv1_s07) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-042](#tc-iam-042) | 역할별 메뉴 노출 — billviewer | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S08](Test-Scenarios-IV1#iv1_s08) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-043](#tc-iam-043) | 역할별 메뉴 노출 — billadmin | 정상 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S09](Test-Scenarios-IV1#iv1_s09) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-044](#tc-iam-044) (기능목록 제외) | 권한 없는 메뉴 URL 직접 접근 차단 — operator | 예외 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S13](Test-Scenarios-IV1#iv1_s13) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-045](#tc-iam-045) (기능목록 제외) | 권한 없는 메뉴 URL 직접 접근 차단 — viewer | 예외 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S14](Test-Scenarios-IV1#iv1_s14) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-046](#tc-iam-046) (기능목록 제외) | 권한 없는 메뉴 URL 직접 접근 차단 — billviewer | 예외 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S15](Test-Scenarios-IV1#iv1_s15) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-047](#tc-iam-047) (기능목록 제외) | 권한 없는 메뉴 URL 직접 접근 차단 — billadmin | 예외 | C2 플랫폼 온보딩 / 역할·권한 | [IV1_S16](Test-Scenarios-IV1#iv1_s16) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-048 | MCMP API 동기화 | 정상 | C2 플랫폼 온보딩 / 역할·권한 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-049 | 워크스페이스 목록 조회 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-050 | 워크스페이스 생성 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | 미작성 | 📝 미작성 | — |  |
| TC-IAM-051 | 워크스페이스 사용자 추가 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-052](#tc-iam-052) | 프로젝트 생성 → 워크스페이스 할당 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | [IV3_S12](Test-Scenarios-IV3#iv3_s12) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-IAM-053 | 프로젝트 수정 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | 미작성 | 📝 미작성 | — |  |
| [TC-IAM-054](#tc-iam-054) | 프로젝트 할당 해제 (Unassign) | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | [IV3_S27](Test-Scenarios-IV3#iv3_s27) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-055](#tc-iam-055) | 워크스페이스에 할당된 프로젝트 삭제 거부 | 예외 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | [IV3_S26](Test-Scenarios-IV3#iv3_s26) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-056](#tc-iam-056) | 할당 해제된 프로젝트 삭제 | 정상 | C2 플랫폼 온보딩 / 워크스페이스·프로젝트 | [IV3_S28](Test-Scenarios-IV3#iv3_s28) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-063](#tc-iam-063) | CSP Role 준비 (Add CSP Role · Roles 화면 CSP Role 매핑으로 CSP 에 Role 생성) | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S38](Test-Scenarios-IV1#iv1_s38) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-064](#tc-iam-064) | Customer managed 정책 새로 만들기(문서) · 두 Role 공유 · 문서 수정 시 AWS 기본 버전 변경 | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S39](Test-Scenarios-IV1#iv1_s39) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-065](#tc-iam-065) | Inline 정책 생성·연결 · 두 번째 Role 연결 거부(400) · 문서 수정 반영 | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S40](Test-Scenarios-IV1#iv1_s40) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-066](#tc-iam-066) | AWS managed 정책 등록 · 없는 ARN 실패 표시 · failed 상태 ARN 수정 → Retry apply 복구 · applied 상태 ARN 변경 409 | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S41](Test-Scenarios-IV1#iv1_s41) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-067](#tc-iam-067) | Customer managed 기존 정책 ARN 등록 · AWS 에 없으면 failed · 생성 후 Retry apply | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S42](Test-Scenarios-IV1#iv1_s42) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-068](#tc-iam-068) | 여러 정책 한 번에 Unbind · 항목별 결과 · AWS 해제 | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S43](Test-Scenarios-IV1#iv1_s43) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-069](#tc-iam-069) | 정책 거부 규칙 (거부 정책 403 · Action * 403 · 연결 중 변경·삭제 409 · Customer managed 이름 변경 400) | 예외 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S44](Test-Scenarios-IV1#iv1_s44) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-070](#tc-iam-070) | Import Policies from CSP (Local) — mciam-* 고객 관리형만 가져옴 | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S45](Test-Scenarios-IV1#iv1_s45) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-071](#tc-iam-071) | CSP Role 정책 테스트 정리 (해제·정책 삭제 · 플랫폼 역할 매핑 해제·삭제 · CSP Role 삭제 · AWS 잔존 0건) | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S46](Test-Scenarios-IV1#iv1_s46) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-IAM-072](#tc-iam-072) | 웹 콘솔 API 토큰 확인·사용자 정보·로그아웃 (POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout, IAM 토큰) | 정상 | C2 플랫폼 온보딩 / 인증 | [IV1_S47](Test-Scenarios-IV1#iv1_s47) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-073](#tc-iam-073) | CSP Roles 정책 문서 표시 — 문서 조회 API 새 응답 형식·이전 형식·오류(400·404·502) | 정상 | C2 플랫폼 온보딩 / CSP Role·정책 | [IV1_S48](Test-Scenarios-IV1#iv1_s48) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-074](#tc-iam-074) | 화면 진입 토큰 확인·토큰 갱신 화면 — 만료·갱신 실패·API 장애 (격리 환경) | 예외 | C2 플랫폼 온보딩 / 인증 | [IV1_S49](Test-Scenarios-IV1#iv1_s49) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-IAM-075](#tc-iam-075) | 화면 진입 토큰 확인 — 정상 계정 로그인·화면 조회·새로고침·로그아웃 | 정상 | C2 플랫폼 온보딩 / 인증 | [IV1_S50](Test-Scenarios-IV1#iv1_s50) | ✅ PASS | 1/1 | ✅ 공통 |

## 상세 (테스트 시나리오가 있는 TC)

### TC-IAM-005

**회원가입 신청**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S03](Test-Scenarios-IV1#iv1_s03) 신규 가입 (workflow01, app01, monitor01, cost01, cost02) |
| spec | [IV1_S03](Test-Specs-IV1#iv1_s03) |
| v0.6 TC-ID | TC-IAM-AUTH-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-06) · 녹화 `v07_IV1_S03_SignUp_Register.webm`

### TC-IAM-006

**가입 승인 (Approvals)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S04](Test-Scenarios-IV1#iv1_s04) admin: 가입 승인 (Approvals) |
| spec | [IV1_S04](Test-Specs-IV1#iv1_s04) |
| v0.6 TC-ID | TC-IAM-UG-07 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-06) · 녹화 `v07_IV1_S04_Approvals_Approve.webm`

### TC-IAM-007

**승인된 사용자 로그인**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S31](Test-Scenarios-IV1#iv1_s31) 승인된 사용자 로그인 |
| spec | [IV1_S31](Test-Specs-IV1#iv1_s31) |
| v0.6 TC-ID | TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-06) · 녹화 `v07_IV1_S31_Login_ApprovedUser.webm`

### TC-IAM-008

**잘못된 비밀번호로 로그인 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S10](Test-Scenarios-IV1#iv1_s10) 잘못된 비밀번호로 로그인 |
| spec | [IV1_S10](Test-Specs-IV1#iv1_s10) |
| v0.6 TC-ID | TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S10_Login_WrongPassword_NG.webm`

### TC-IAM-009

**미승인 사용자 로그인 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S11](Test-Scenarios-IV1#iv1_s11) 미승인 유저 가입 후 로그인 |
| spec | [IV1_S11](Test-Specs-IV1#iv1_s11) |
| v0.6 TC-ID | TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S11_Login_Unapproved_NG.webm`

### TC-IAM-013

**사용자 추가 (Add User)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 사용자 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S02](Test-Scenarios-IV1#iv1_s02) admin: 사용자 추가 (Add User) |
| spec | [IV1_S02](Test-Specs-IV1#iv1_s02) |
| v0.6 TC-ID | TC-IAM-UG-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-06) · 녹화 `v07_IV1_S02_Users_AddUser.webm`

### TC-IAM-016

**사용자 비밀번호 설정 (Reset Password)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 사용자 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S24](Test-Scenarios-IV1#iv1_s24) admin: 사용자 비밀번호 설정 (Reset Password) |
| spec | [IV1_S24](Test-Specs-IV1#iv1_s24) |
| v0.6 TC-ID | TC-IAM-UG-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S24_Users_ResetPassword.webm`

### TC-IAM-017

**사용자 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 사용자 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S22](Test-Scenarios-IV1#iv1_s22) admin: 사용자 삭제 (녹화용 사용자) |
| spec | [IV1_S22](Test-Specs-IV1#iv1_s22) |
| v0.6 TC-ID | TC-IAM-UG-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S22_Users_DeleteUser.webm`

### TC-IAM-021

**최상위 조직 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S01](Test-Scenarios-IV1#iv1_s01) admin: 최상위 조직 생성 (녹화용 recorg) |
| spec | [IV1_S01](Test-Specs-IV1#iv1_s01) |
| v0.6 TC-ID | TC-IAM-UG-08 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S01_Groups_CreateTopOrg.webm`

### TC-IAM-022

**하위 조직 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S25](Test-Scenarios-IV1#iv1_s25) admin: 하위 조직 생성 (녹화용 recteam) |
| spec | [IV1_S25](Test-Specs-IV1#iv1_s25) |
| v0.6 TC-ID | TC-IAM-UG-08 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S25_Groups_CreateChildOrg.webm`

### TC-IAM-023

**조직 이름 중복 생성 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S12](Test-Scenarios-IV1#iv1_s12) 조직 이름 중복 생성 |
| spec | [IV1_S12](Test-Specs-IV1#iv1_s12) |
| v0.6 TC-ID | TC-IAM-UG-08 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S12_Groups_DuplicateName_NG.webm`

### TC-IAM-024

**조직 생성 필수값(Name) 누락 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S29](Test-Scenarios-IV1#iv1_s29) 조직 생성 필수값(Name) 누락 |
| spec | [IV1_S29](Test-Specs-IV1#iv1_s29) |
| v0.6 TC-ID | TC-IAM-UG-08 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S29_Groups_RequiredName_NG.webm`

### TC-IAM-025

**조직 구성(계층 트리)·목록 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S26](Test-Scenarios-IV1#iv1_s26) admin: 실제 조직 구성 확인 (mcmp + 하위 6개 팀) |
| spec | [IV1_S26](Test-Specs-IV1#iv1_s26) |
| v0.6 TC-ID | TC-IAM-UG-12, TC-IAM-UG-09 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S26_Groups_CheckOrgTree.webm`

### TC-IAM-026

**조직 수정 (Edit)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S20](Test-Scenarios-IV1#iv1_s20) admin: 조직 수정 (Edit) |
| spec | [IV1_S20](Test-Specs-IV1#iv1_s20) |
| v0.6 TC-ID | TC-IAM-UG-10 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S20_Groups_EditOrg.webm`

### TC-IAM-027

**조직 삭제 (하위 → 상위)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S21](Test-Scenarios-IV1#iv1_s21) admin: 조직 삭제 (Delete, 하위 → 상위) |
| spec | [IV1_S21](Test-Specs-IV1#iv1_s21) |
| v0.6 TC-ID | TC-IAM-UG-11 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S21_Groups_DeleteOrg.webm`

### TC-IAM-028

**하위 조직이 있는 조직 삭제 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S30](Test-Scenarios-IV1#iv1_s30) 하위 조직이 있는 조직 삭제 |
| spec | [IV1_S30](Test-Specs-IV1#iv1_s30) |
| v0.6 TC-ID | TC-IAM-UG-11 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S30_Groups_DeleteWithChild_NG.webm`

### TC-IAM-029

**조직도 Export (JSON)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S17](Test-Scenarios-IV1#iv1_s17) admin: Groups 조직도 Export JSON |
| spec | [IV1_S17](Test-Specs-IV1#iv1_s17) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S17_Groups_ExportJSON.webm`

### TC-IAM-030

**조직도 Import (JSON, Export 파일 재적용)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S18](Test-Scenarios-IV1#iv1_s18) admin: Groups 조직도 Import JSON (Export 파일 재적용) |
| spec | [IV1_S18](Test-Specs-IV1#iv1_s18) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S18_Groups_ImportJSON.webm`

### TC-IAM-031

**조직도 Import 잘못된 파일 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S19](Test-Scenarios-IV1#iv1_s19) admin: Groups Import JSON 잘못된 파일 |
| spec | [IV1_S19](Test-Specs-IV1#iv1_s19) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S19_Groups_ImportJSON-Invalid_NG.webm`

### TC-IAM-032

**가입 사용자 조직 할당 (Invite Member / Add Group)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 조직(그룹) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S27](Test-Scenarios-IV1#iv1_s27) admin: 가입 사용자 조직 할당 (Invite Member / Add Group) |
| spec | [IV1_S27](Test-Specs-IV1#iv1_s27) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S27_Groups_InviteMember.webm`

### TC-IAM-036

**가입 사용자 역할 부여**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S28](Test-Scenarios-IV1#iv1_s28) admin: 가입 사용자 역할 부여 |
| spec | [IV1_S28](Test-Specs-IV1#iv1_s28) |
| v0.6 TC-ID | TC-IAM-RBAC-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S28_Users_AssignRole.webm`

### TC-IAM-037

**사용자 조직·역할 동시 할당**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S23](Test-Scenarios-IV1#iv1_s23) admin: 사용자 조직·역할 할당 |
| spec | [IV1_S23](Test-Specs-IV1#iv1_s23) |
| v0.6 TC-ID | TC-IAM-RBAC-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S23_Users_AssignGroup-Role.webm`

### TC-IAM-039

**역할별 메뉴 노출 — admin**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S05](Test-Scenarios-IV1#iv1_s05) 역할 admin: iam01 로그인 → 노출 메뉴 확인 |
| spec | [IV1_S05](Test-Specs-IV1#iv1_s05) |
| v0.6 TC-ID | TC-IAM-RBAC-06, TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S05_Menu_admin.webm`

### TC-IAM-040

**역할별 메뉴 노출 — operator**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S06](Test-Scenarios-IV1#iv1_s06) 역할 operator: workflow01 로그인 → 노출 메뉴 확인 |
| spec | [IV1_S06](Test-Specs-IV1#iv1_s06) |
| v0.6 TC-ID | TC-IAM-RBAC-06, TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S06_Menu_operator.webm`

### TC-IAM-041

**역할별 메뉴 노출 — viewer**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S07](Test-Scenarios-IV1#iv1_s07) 역할 viewer: monitor01 로그인 → 노출 메뉴 확인 |
| spec | [IV1_S07](Test-Specs-IV1#iv1_s07) |
| v0.6 TC-ID | TC-IAM-RBAC-06, TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S07_Menu_viewer.webm`

### TC-IAM-042

**역할별 메뉴 노출 — billviewer**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S08](Test-Scenarios-IV1#iv1_s08) 역할 billviewer: cost01 로그인 → 노출 메뉴 확인 |
| spec | [IV1_S08](Test-Specs-IV1#iv1_s08) |
| v0.6 TC-ID | TC-IAM-RBAC-06, TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S08_Menu_billviewer.webm`

### TC-IAM-043

**역할별 메뉴 노출 — billadmin**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S09](Test-Scenarios-IV1#iv1_s09) 역할 billadmin: cost02 로그인 → 노출 메뉴 확인 |
| spec | [IV1_S09](Test-Specs-IV1#iv1_s09) |
| v0.6 TC-ID | TC-IAM-RBAC-06, TC-IAM-AUTH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV1_S09_Menu_billadmin.webm`

### TC-IAM-044

**권한 없는 메뉴 URL 직접 접근 차단 — operator** (기능목록 제외)

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S13](Test-Scenarios-IV1#iv1_s13) 역할 operator: workflow01 타 메뉴 URL 직접 접근 |
| spec | [IV1_S13](Test-Specs-IV1#iv1_s13) |
| v0.6 TC-ID | TC-IAM-RBAC-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV1_S13_DirectURL_operator_NG.webm`

### TC-IAM-045

**권한 없는 메뉴 URL 직접 접근 차단 — viewer** (기능목록 제외)

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S14](Test-Scenarios-IV1#iv1_s14) 역할 viewer: monitor01 타 메뉴 URL 직접 접근 |
| spec | [IV1_S14](Test-Specs-IV1#iv1_s14) |
| v0.6 TC-ID | TC-IAM-RBAC-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV1_S14_DirectURL_viewer_NG.webm`

### TC-IAM-046

**권한 없는 메뉴 URL 직접 접근 차단 — billviewer** (기능목록 제외)

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S15](Test-Scenarios-IV1#iv1_s15) 역할 billviewer: cost01 타 메뉴 URL 직접 접근 |
| spec | [IV1_S15](Test-Specs-IV1#iv1_s15) |
| v0.6 TC-ID | TC-IAM-RBAC-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV1_S15_DirectURL_billviewer_NG.webm`

### TC-IAM-047

**권한 없는 메뉴 URL 직접 접근 차단 — billadmin** (기능목록 제외)

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 역할·권한 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S16](Test-Scenarios-IV1#iv1_s16) 역할 billadmin: cost02 타 메뉴 URL 직접 접근 |
| spec | [IV1_S16](Test-Specs-IV1#iv1_s16) |
| v0.6 TC-ID | TC-IAM-RBAC-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV1_S16_DirectURL_billadmin_NG.webm`

### TC-IAM-052

**프로젝트 생성 → 워크스페이스 할당**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 워크스페이스·프로젝트 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S12](Test-Scenarios-IV3#iv3_s12) Project 생성 → Workspace(ws01) 할당 |
| spec | [IV3_S12](Test-Specs-IV3#iv3_s12) |
| v0.6 TC-ID | TC-IAM-PRJ-01, TC-IAM-WS-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S12_Projects_ViewProject-CheckWorkspace.webm`

### TC-IAM-054

**프로젝트 할당 해제 (Unassign)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 워크스페이스·프로젝트 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S27](Test-Scenarios-IV3#iv3_s27) Project 할당 해제: Workspace 에서 Project 를 Unassign |
| spec | [IV3_S27](Test-Specs-IV3#iv3_s27) |
| v0.6 TC-ID | TC-IAM-WS-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S27_Projects_UnassignWorkspace.webm`

### TC-IAM-055

**워크스페이스에 할당된 프로젝트 삭제 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 워크스페이스·프로젝트 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S26](Test-Scenarios-IV3#iv3_s26) Project 삭제 거부: Workspace 에 할당된 Project 는 삭제할 수 없다 (예상실패) |
| spec | [IV3_S26](Test-Specs-IV3#iv3_s26) |
| v0.6 TC-ID | TC-IAM-PRJ-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S26_Projects_DeleteAssigned_NG.webm`

### TC-IAM-056

**할당 해제된 프로젝트 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 워크스페이스·프로젝트 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S28](Test-Scenarios-IV3#iv3_s28) Project 삭제: 할당 해제된 Project 삭제 |
| spec | [IV3_S28](Test-Specs-IV3#iv3_s28) |
| v0.6 TC-ID | TC-IAM-PRJ-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S28_Projects_DeleteUnassigned.webm`

### TC-IAM-063

**CSP Role 준비 (Add CSP Role · Roles 화면 CSP Role 매핑으로 CSP 에 Role 생성)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S38](Test-Scenarios-IV1#iv1_s38) CSP Role 준비: Add CSP Role · Roles 화면 CSP Role Name → Allocate → Save Changes 로 CSP 에 Role 생성 |
| spec | [IV1_S38](Test-Specs-IV1#iv1_s38) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-063_CSPRoles_PrepareRoles_AWS.webm`

### TC-IAM-064

**Customer managed 정책 새로 만들기(문서) · 두 Role 공유 · 문서 수정 시 AWS 기본 버전 변경**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S39](Test-Scenarios-IV1#iv1_s39) Customer managed 정책 생성(문서) → AWS mciam-<name> v1 → 두 Role 연결 applied → 문서 수정 v2 |
| spec | [IV1_S39](Test-Specs-IV1#iv1_s39) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-064_CSPRoles_CustomManagedShare_AWS.webm`

### TC-IAM-065

**Inline 정책 생성·연결 · 두 번째 Role 연결 거부(400) · 문서 수정 반영**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S40](Test-Scenarios-IV1#iv1_s40) Inline 정책: 생성·연결 applied → 두 번째 Role 연결 400 → 문서 수정이 get-role-policy 에 반영 |
| spec | [IV1_S40](Test-Specs-IV1#iv1_s40) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-065_CSPRoles_InlinePolicy_AWS.webm`

### TC-IAM-066

**AWS managed 정책 등록 · 없는 ARN 실패 표시 · failed 상태 ARN 수정 → Retry apply 복구 · applied 상태 ARN 변경 409**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S41](Test-Scenarios-IV1#iv1_s41) AWS managed: 없는 ARN 연결 failed 표시 → failed 상태에서 ARN 수정 → Retry apply 로 applied → applied 상태 ARN 변경 409 |
| spec | [IV1_S41](Test-Specs-IV1#iv1_s41) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-26) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-066_CSPRoles_ManagedFailRecover_AWS.webm`

### TC-IAM-067

**Customer managed 기존 정책 ARN 등록 · AWS 에 없으면 failed · 생성 후 Retry apply**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S42](Test-Scenarios-IV1#iv1_s42) Customer managed ARN 등록: AWS 에 없으면 failed → AWS 에 생성 → Retry apply → applied |
| spec | [IV1_S42](Test-Specs-IV1#iv1_s42) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-067_CSPRoles_CustomArnRetry_AWS.webm`

### TC-IAM-068

**여러 정책 한 번에 Unbind · 항목별 결과 · AWS 해제**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S43](Test-Scenarios-IV1#iv1_s43) 여러 정책 Unbind: "N of N policies detached" 항목별 결과, AWS 에서도 해제 |
| spec | [IV1_S43](Test-Specs-IV1#iv1_s43) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-068_CSPRoles_UnbindMulti_AWS.webm`

### TC-IAM-069

**정책 거부 규칙 (거부 정책 403 · Action * 403 · 연결 중 변경·삭제 409 · Customer managed 이름 변경 400)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S44](Test-Scenarios-IV1#iv1_s44) 정책 거부: AdministratorAccess 403 · Action "*" 403 · 연결된 inline 이름 변경 409 · custom 이름 변경 400 · 연결 중 삭제 409 |
| spec | [IV1_S44](Test-Specs-IV1#iv1_s44) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-069_CSPRoles_PolicyDenied_AWS_NG.webm`

### TC-IAM-070

**Import Policies from CSP (Local) — mciam-* 고객 관리형만 가져옴**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S45](Test-Scenarios-IV1#iv1_s45) Import Policies(Local): mciam-* 고객 관리형만 들어옴 |
| spec | [IV1_S45](Test-Specs-IV1#iv1_s45) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-070_CSPRoles_ImportLocal_AWS.webm`

### TC-IAM-071

**CSP Role 정책 테스트 정리 (해제·정책 삭제 · 플랫폼 역할 매핑 해제·삭제 · CSP Role 삭제 · AWS 잔존 0건)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S46](Test-Scenarios-IV1#iv1_s46) 정리: 해제·정책 삭제 → Roles 매핑 해제·플랫폼 역할 삭제 → CSP Role 삭제, AWS mciam-t045-<sfx>-* 0건 |
| spec | [IV1_S46](Test-Specs-IV1#iv1_s46) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-11-24) · 녹화 `results-v07/tc-iam-csppolicy/v07_TC-IAM-071_CSPRoles_Cleanup_AWS.webm`

### TC-IAM-072

**웹 콘솔 API 토큰 확인·사용자 정보·로그아웃 (POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout, IAM 토큰)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S47](Test-Scenarios-IV1#iv1_s47) 웹 콘솔 API 토큰 확인: POST /api/auth/validate · GET /api/auth/userinfo · POST /api/auth/logout 이 정상 IAM 토큰에 200, 토큰 없으면 401 |
| spec | [IV1_S47](Test-Specs-IV1#iv1_s47) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-11-30)

### TC-IAM-073

**CSP Roles 정책 문서 표시 — 문서 조회 API 새 응답 형식·이전 형식·오류(400·404·502)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Role·정책 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S48](Test-Scenarios-IV1#iv1_s48) CSP Roles 정책 문서 표시: 문서 조회 API 의 새 응답 형식·이전 형식·오류(400·404·502)를 편집기와 상세 패널에 표시 [조회 전용] |
| spec | [IV1_S48](Test-Specs-IV1#iv1_s48) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-12-15) · 녹화 `~/mcmp-e2e-iam066/results/tc-iam-073/results.json, recordings/tc-iam-073_TC-IAM-073_{DEV,MOCK_EDITOR,MOCK_DETAIL}.webm`

### TC-IAM-074

**화면 진입 토큰 확인·토큰 갱신 화면 — 만료·갱신 실패·API 장애 (격리 환경)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV1_S49](Test-Scenarios-IV1#iv1_s49) 화면 진입 토큰 확인과 토큰 갱신 화면 [격리 환경, 9건]: 만료 토큰 → 갱신 화면 → 원래 경로 복귀, 갱신 실패·멈춤 → 로그인, API·공개키 장애 시 동작 |
| spec | [IV1_S49](Test-Specs-IV1#iv1_s49) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-12-14)

### TC-IAM-075

**화면 진입 토큰 확인 — 정상 계정 로그인·화면 조회·새로고침·로그아웃**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / 인증 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S50](Test-Scenarios-IV1#iv1_s50) 화면 진입 토큰 확인 — 정상 계정: 로그인 → 화면 확인 통과 → 새로고침 → 로그아웃 [조회 전용] |
| spec | [IV1_S50](Test-Specs-IV1#iv1_s50) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-12-14)
