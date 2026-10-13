# Test Cases — mc-workflow-manager (TC-WF)

> 생성: 2026-10-13 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 18개 · 테스트 시나리오 있음 5 · ✅ PASS 2 · ⬜ 미실행 3 · 📝 미작성 13

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| TC-WF-001 | Workflow Engine(Jenkins) 등록 및 연동 확인 | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-WF-002 | 신규 Workflow 생성 | 정상 | C3 WF 등록 / Workflow | 미작성 | 📝 미작성 | — |  |
| TC-WF-003 | Workflow 삭제 | 정상 | C3 WF 등록 / Workflow | 미작성 | 📝 미작성 | — |  |
| TC-WF-004 | Workflow 목록 조회 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | 미작성 | 📝 미작성 | — |  |
| TC-WF-005 | Workflow 상세 수정 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | 미작성 | 📝 미작성 | — |  |
| TC-WF-006 | Workflow 로그 모달 표시 | 정상 | C3 등록된 WF 조회 및 수정 / Workflow | 미작성 | 📝 미작성 | — |  |
| [TC-WF-007](#tc-wf-007) | Workflow 로 단일 CSP Infra 생성 | 정상 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S01](Test-Scenarios-IV3#iv3_s01) | ⬜ 미실행 | 0/9 | ⬜ 9건 |
| [TC-WF-008](#tc-wf-008) | Workflow 로 멀티 CSP Infra 생성 (CSP별 nodegroup 1개) | 정상 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S11](Test-Scenarios-IV3#iv3_s11) | ⬜ 미실행 | 0/1 | ⬜ 공통 |
| [TC-WF-009](#tc-wf-009) | Workflow 필수 파라미터 누락 RUN 거부 | 예외 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S08](Test-Scenarios-IV3#iv3_s08) | ⬜ 미실행 | 0/1 | ⬜ 공통 |
| [TC-WF-010](#tc-wf-010) | Workflow Infra 이름 중복 RUN 거부 | 예외 | C3 서비스 생성용 WF 실행 / Infra | [IV3_S09](Test-Scenarios-IV3#iv3_s09) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-WF-011](#tc-wf-011) | Workflow 로 K8s 클러스터 생성 (nodegroup 1개) | 정상 | C3 서비스 생성용 WF 실행 / K8s | [IV3_S13](Test-Scenarios-IV3#iv3_s13) | ✅ PASS | 1/9 | ✅ AWS · ⬜ 8건 |
| TC-WF-012 | Event Listener 를 통한 Workflow 실행 (GET) | 정상 | C3 서비스 생성용 WF 실행 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-013 | Event Listener 를 통한 Workflow 실행 (POST) | 정상 | C3 서비스 생성용 WF 실행 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-014 | Event Listener 목록 조회 | 정상 | C3 Event Listener 관리 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-015 | 신규 Event Listener 생성 | 정상 | C3 Event Listener 관리 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-016 | Event Listener 이름 중복 검사 | 예외 | C3 Event Listener 관리 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-017 | Event Listener 상세 수정 | 정상 | C3 Event Listener 관리 / Event Listener | 미작성 | 📝 미작성 | — |  |
| TC-WF-018 | Event Listener 삭제 | 정상 | C3 Event Listener 관리 / Event Listener | 미작성 | 📝 미작성 | — |  |

## 상세 (테스트 시나리오가 있는 TC)

### TC-WF-007

**Workflow 로 단일 CSP Infra 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S01](Test-Scenarios-IV3#iv3_s01) Workflow로 단일 CSP Infra 생성 |
| spec | [IV3_S01](Test-Specs-IV3#iv3_s01) |
| v0.6 TC-ID | TC-WF-FLOW-06, TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ⬜ 미실행 · 0/9 |

**Provider 결과 (v07)**

- **AWS** ⬜ 미실행 · 녹화 `v07_IV3_S01_Workflows_RunVmDeploy_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행

### TC-WF-008

**Workflow 로 멀티 CSP Infra 생성 (CSP별 nodegroup 1개)**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S11](Test-Scenarios-IV3#iv3_s11) Workflow로 멀티 CSP Infra mc10 생성 (CSP별 nodegroup 1개, node 1개) |
| spec | [IV3_S11](Test-Specs-IV3#iv3_s11) (stub) |
| v0.6 TC-ID | TC-WF-FLOW-06, TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ⬜ 미실행 · 0/1 |

**Provider 결과 (v07)**

- **공통** ⬜ 미실행

### TC-WF-009

**Workflow 필수 파라미터 누락 RUN 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C3 [사용자]서비스 생성 및 활용 (WF 활용) / 서비스 생성용 WF 실행 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S08](Test-Scenarios-IV3#iv3_s08) Workflow 필수 파라미터 누락 RUN |
| spec | [IV3_S08](Test-Specs-IV3#iv3_s08) (stub) |
| v0.6 TC-ID | TC-WF-FLOW-06 |
| 판정 · 커버리지 | ⬜ 미실행 · 0/1 |

**Provider 결과 (v07)**

- **공통** ⬜ 미실행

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
| 판정 · 커버리지 | ✅ PASS · 1/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S13_Workflows_RunK8sDeploy-ViewCluster_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행
