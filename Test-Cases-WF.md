# Test Cases — mc-workflow-manager (TC-WF)

> 생성: 2026-12-15 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 19개 · 테스트 시나리오 있음 19 · ✅ PASS 19

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| [TC-WF-001](#tc-wf-001) | Workflow Engine(Jenkins) 수정 및 연동 확인 | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | [IV3_S34](Test-Scenarios-IV3#iv3_s34) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-002](#tc-wf-002) | 신규 Workflow 생성 | 정상 | C3 WF 등록 / Workflow | [IV3_S35](Test-Scenarios-IV3#iv3_s35) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-003](#tc-wf-003) | Workflow 삭제 | 정상 | C3 WF 등록 / Workflow | [IV3_S36](Test-Scenarios-IV3#iv3_s36) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-004](#tc-wf-004) | Workflow 목록 조회 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | [IV3_S33](Test-Scenarios-IV3#iv3_s33) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-005](#tc-wf-005) | Workflow 상세 수정 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | [IV3_S37](Test-Scenarios-IV3#iv3_s37) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-006](#tc-wf-006) | Workflow 로그 모달 표시 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | [IV3_S38](Test-Scenarios-IV3#iv3_s38) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-007](#tc-wf-007) | Workflow 로 단일 CSP Infra 생성 | 정상 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S01](Test-Scenarios-IV3#iv3_s01) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-WF-008](#tc-wf-008) | Workflow 로 멀티 CSP Infra 생성 (CSP별 nodegroup 1개) | 정상 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S11](Test-Scenarios-IV3#iv3_s11) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-009](#tc-wf-009) | Workflow 필수 파라미터 누락 RUN 거부 | 예외 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S08](Test-Scenarios-IV3#iv3_s08) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-010](#tc-wf-010) | Workflow Infra 이름 중복 RUN 거부 | 예외 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S09](Test-Scenarios-IV3#iv3_s09) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-WF-011](#tc-wf-011) | Workflow 로 K8s 클러스터 생성 (nodegroup 1개) | 정상 | C3 서비스 생성용 WF 실행 / K8s | [IV3_S13](Test-Scenarios-IV3#iv3_s13) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-WF-012](#tc-wf-012) | Event Listener 를 통한 Workflow 실행 (GET) | 정상 | C3 서비스 생성용 WF 실행 / Event Listener | [IV3_S42](Test-Scenarios-IV3#iv3_s42) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-WF-013](#tc-wf-013) | Event Listener 를 통한 Workflow 실행 (POST) | 정상 | C3 서비스 생성용 WF 실행 / Event Listener | [IV3_S43](Test-Scenarios-IV3#iv3_s43) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-WF-014](#tc-wf-014) | Event Listener 목록 조회 | 정상 | C3 Event Listener 관리 / Event Listener | [IV3_S39](Test-Scenarios-IV3#iv3_s39) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-015](#tc-wf-015) | 신규 Event Listener 생성 | 정상 | C3 Event Listener 관리 / Event Listener | [IV3_S40](Test-Scenarios-IV3#iv3_s40) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-016](#tc-wf-016) | Event Listener 이름 중복 검사 | 예외 | C3 Event Listener 관리 / Event Listener | [IV3_S41](Test-Scenarios-IV3#iv3_s41) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-017](#tc-wf-017) | Event Listener 상세 수정 | 정상 | C3 Event Listener 관리 / Event Listener | [IV3_S44](Test-Scenarios-IV3#iv3_s44) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-WF-018](#tc-wf-018) | Event Listener 삭제 | 정상 | C3 Event Listener 관리 / Event Listener | [IV3_S45](Test-Scenarios-IV3#iv3_s45) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-WF-019](#tc-wf-019) | Workflow 로 오브젝트 스토리지 활용 | 정상 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S46](Test-Scenarios-IV3#iv3_s46) | ✅ PASS | 1/1 | ✅ AWS |

## 상세 (테스트 시나리오가 있는 TC)

### TC-WF-001

**Workflow Engine(Jenkins) 수정 및 연동 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C1 환경구성 / 시스템 구동 및 환경 설정 / 초기화 (INIT) |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S34](Test-Scenarios-IV3#iv3_s34) Workflow Engine(Jenkins) 수정 및 연동 확인 (SampleOss EDIT → Connection Check → Edit) |
| spec | [IV3_S34](Test-Specs-IV3#iv3_s34) |
| v0.6 TC-ID | TC-WF-FLOW-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S34.webm`

### TC-WF-002

**신규 Workflow 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / WF 등록 / Workflow |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S35](Test-Scenarios-IV3#iv3_s35) 신규 Workflow 생성 (workflow-create-test: namespace-ensure → infra-create) |
| spec | [IV3_S35](Test-Specs-IV3#iv3_s35) |
| v0.6 TC-ID | TC-WF-FLOW-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S35.webm`

### TC-WF-003

**Workflow 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / WF 등록 / Workflow |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S36](Test-Scenarios-IV3#iv3_s36) Workflow 삭제 (workflow-delete-test) → 같은 이름 재등록 |
| spec | [IV3_S36](Test-Specs-IV3#iv3_s36) |
| v0.6 TC-ID | TC-WF-FLOW-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S36.webm`

### TC-WF-004

**Workflow 목록 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 등록된 WF 조회 및 수정 / Workflow |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S33](Test-Scenarios-IV3#iv3_s33) Workflow 목록 조회 (기본 Workflow 10종 · 컬럼 · Action 버튼) |
| spec | [IV3_S33](Test-Specs-IV3#iv3_s33) |
| v0.6 TC-ID | TC-WF-FLOW-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S33.webm`

### TC-WF-005

**Workflow 상세 수정**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 등록된 WF 조회 및 수정 / Workflow |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S37](Test-Scenarios-IV3#iv3_s37) Workflow 상세 수정 (DB_NAME 변경 + Stage 추가) → 원복 |
| spec | [IV3_S37](Test-Specs-IV3#iv3_s37) |
| v0.6 TC-ID | TC-WF-FLOW-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S37.webm`

### TC-WF-006

**Workflow 로그 모달 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 등록된 WF 조회 및 수정 / Workflow |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S38](Test-Scenarios-IV3#iv3_s38) Workflow 로그 모달 표시 (최신 Build Console Log) |
| spec | [IV3_S38](Test-Specs-IV3#iv3_s38) |
| v0.6 TC-ID | TC-WF-FLOW-07 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S38.webm`

### TC-WF-007

**Workflow 로 단일 CSP Infra 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S01](Test-Scenarios-IV3#iv3_s01) Workflow로 단일 CSP Infra 생성 |
| spec | [IV3_S01](Test-Specs-IV3#iv3_s01) |
| v0.6 TC-ID | TC-WF-FLOW-06, TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-30) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-30) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_IBM.webm`
- **KT** ✅ PASS (2026-10-30) · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_KT.webm`

### TC-WF-008

**Workflow 로 멀티 CSP Infra 생성 (CSP별 nodegroup 1개)**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S11](Test-Scenarios-IV3#iv3_s11) Workflow로 멀티 CSP Infra mc10 생성 (CSP별 nodegroup 1개, node 1개) |
| spec | [IV3_S11](Test-Specs-IV3#iv3_s11) |
| v0.6 TC-ID | TC-WF-FLOW-06, TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-30) · 녹화 `v07_IV3_S11_Workflows_RunMultiCspVmDeploy.webm`

### TC-WF-009

**Workflow 필수 파라미터 누락 RUN 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S08](Test-Scenarios-IV3#iv3_s08) Workflow 필수 파라미터 누락 RUN |
| spec | [IV3_S08](Test-Specs-IV3#iv3_s08) |
| v0.6 TC-ID | TC-WF-FLOW-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S08_Workflows_RunMissingParam_NG.webm`

### TC-WF-010

**Workflow Infra 이름 중복 RUN 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S09](Test-Scenarios-IV3#iv3_s09) Workflow Infra 이름 중복 RUN |
| spec | [IV3_S09](Test-Specs-IV3#iv3_s09) |
| v0.6 TC-ID | TC-WF-FLOW-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S09_Workflows_RunDuplicateName_AWS_NG.webm`

### TC-WF-011

**Workflow 로 K8s 클러스터 생성 (nodegroup 1개)**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S13](Test-Scenarios-IV3#iv3_s13) Workflow로 K8s 클러스터 생성 (nodegroup 1개) |
| spec | [IV3_S13](Test-Specs-IV3#iv3_s13) |
| v0.6 TC-ID | TC-WF-FLOW-06, TC-INFRA-K8S-04 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-29) · 녹화 `v07_IV3_S13_Workflows_RunK8sDeploy-ViewCluster_AWS.webm`
- **Azure** ✅ PASS (2026-10-29)
- **Alibaba** ✅ PASS (2026-10-29)
- **GCP** ✅ PASS (2026-10-29)
- **Tencent** ✅ PASS (2026-10-29)
- **NHN Cloud** ✅ PASS (2026-10-29)
- **NCP** ✅ PASS (2026-10-29)
- **IBM** ✅ PASS (2026-10-29)
- **KT** ⏭️ SKIP (2026-10-27)

### TC-WF-012

**Event Listener 를 통한 Workflow 실행 (GET)**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S42](Test-Scenarios-IV3#iv3_s42) Event Listener 를 통한 Workflow 실행 (GET) |
| spec | [IV3_S42](Test-Specs-IV3#iv3_s42) |
| v0.6 TC-ID | TC-WF-EL-06 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S42_AWS.webm`

### TC-WF-013

**Event Listener 를 통한 Workflow 실행 (POST)**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S43](Test-Scenarios-IV3#iv3_s43) Event Listener 를 통한 Workflow 실행 (POST) |
| spec | [IV3_S43](Test-Specs-IV3#iv3_s43) |
| v0.6 TC-ID | TC-WF-EL-07 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S43_AWS.webm`

### TC-WF-014

**Event Listener 목록 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / Event Listener 관리 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S39](Test-Scenarios-IV3#iv3_s39) Event Listener 목록 조회 |
| spec | [IV3_S39](Test-Specs-IV3#iv3_s39) |
| v0.6 TC-ID | TC-WF-EL-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S39.webm`

### TC-WF-015

**신규 Event Listener 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / Event Listener 관리 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S40](Test-Scenarios-IV3#iv3_s40) 신규 Event Listener 생성 (el-vm-mariadb-backup-import-data-init) |
| spec | [IV3_S40](Test-Specs-IV3#iv3_s40) |
| v0.6 TC-ID | TC-WF-EL-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S40.webm`

### TC-WF-016

**Event Listener 이름 중복 검사**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / Event Listener 관리 / Event Listener |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S41](Test-Scenarios-IV3#iv3_s41) Event Listener 이름 중복 검사 (기존 이름 거부 · 미검증 Create 차단) |
| spec | [IV3_S41](Test-Specs-IV3#iv3_s41) |
| v0.6 TC-ID | TC-WF-EL-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S41.webm`

### TC-WF-017

**Event Listener 상세 수정**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / Event Listener 관리 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S44](Test-Scenarios-IV3#iv3_s44) Event Listener 상세 수정 → 호출 Build 에 수정값 반영 |
| spec | [IV3_S44](Test-Specs-IV3#iv3_s44) |
| v0.6 TC-ID | TC-WF-EL-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S44_AWS.webm`

### TC-WF-018

**Event Listener 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / Event Listener 관리 / Event Listener |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S45](Test-Scenarios-IV3#iv3_s45) Event Listener 삭제 → 삭제 URL 호출 거부 |
| spec | [IV3_S45](Test-Specs-IV3#iv3_s45) |
| v0.6 TC-ID | TC-WF-EL-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S45.webm`

### TC-WF-019

**Workflow 로 오브젝트 스토리지 활용**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S46](Test-Scenarios-IV3#iv3_s46) Workflow 로 오브젝트 스토리지 활용 (VM · Bucket 생성, 화면 확인 범위) |
| spec | [IV3_S46](Test-Specs-IV3#iv3_s46) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S46_AWS.webm`
