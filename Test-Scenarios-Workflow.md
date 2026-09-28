## Test Scenarios — Workflow 기반 프로비저닝

> 생성: 2026-09-28 · 결과 기준: 최근 실행 2026-09-16 · 대상 배포 버전: `web:0.5.2 infra:0.12.9 conn:0.12.18 wf:0.5.1 app:0.5.2 data:0.5.3 cost:0.5.2 obs:0.5.0`

[← Test Scenarios](Test-Scenarios)

| 기능 | TC | 제목 | 구분 | 계층 | 최근 결과 |
|---|---|---|---|---|---|
| **infra-create-workflow** | [TC-INFRA-CREATE-WF-01](#tc-infra-create-wf-01) | Create Infra 정의방식=workflow → 목록 선택 → workflow대로 Infra 구성 | 정상 | csp | 📝 미구현 |
| **k8s-create-workflow** | [TC-K8S-CREATE-WF-01](#tc-k8s-create-wf-01) | Create Cluster with workflow — cluster-only 특성 CSP | 정상 | csp | 📝 미구현 |
|  | [TC-K8S-CREATE-WF-02](#tc-k8s-create-wf-02) | Create Cluster with workflow — cluster+nodegroup 특성 CSP | 정상 | csp | 📝 미구현 |
|  | [TC-K8S-CREATE-WF-03](#tc-k8s-create-wf-03) | workflow 목록 로딩 실패(연동 오류) 시 안내 표시 (mock) | 비정상 | ui | 📝 미구현 |
| **k8s-nodegroup-workflow** | [TC-K8S-NODEGROUP-WF-01](#tc-k8s-nodegroup-wf-01) | cluster 선택 > Add NodeGroup with workflow → nodegroup 추가 | 정상 | csp | 📝 미구현 |

#### TC-INFRA-CREATE-WF-01

**Create Infra 정의방식=workflow → 목록 선택 → workflow대로 Infra 구성**

| 항목 | 내용 |
|---|---|
| 기능 | `infra-create-workflow` |
| 구분 | 정상 |
| 계층 | L2 csp (실 CSP) |
| 통합 유형 | native |
| 사전 조건 | 로그인 + Workspace/Project 선택 |
| 대상 CSP | aws |
| CSP Tier / 수명주기 | B / ephemeral |
| 자동화 | 📝 미구현 (정의만 존재) |

절차:

1. 정의 방식 workflow 선택 → 목록 로딩 (mc-workflow-manager 조회)
2. workflow 선택·실행 → 생성 요청 수락
3. workflow 정의와 실제 구성 대조 (nodegroup/node 수·스펙) + Running
4. 삭제 → 잔존물 없음

결과: aws 📝 미구현

#### TC-K8S-CREATE-WF-01

**Create Cluster with workflow — cluster-only 특성 CSP**

| 항목 | 내용 |
|---|---|
| 기능 | `k8s-create-workflow` |
| 구분 | 정상 |
| 계층 | L2 csp (실 CSP) |
| 통합 유형 | native |
| 사전 조건 | 로그인 + Workspace/Project 선택 |
| 대상 CSP | aws |
| CSP Tier / 수명주기 | B / ephemeral |
| 자동화 | 📝 미구현 (정의만 존재) |

절차:

1. workflow 목록에서 cluster-only workflow 선택
2. cluster Creating → Active
3. nodegroup 0개 확인 (특성 일치)
4. 삭제

결과: aws 📝 미구현

#### TC-K8S-CREATE-WF-02

**Create Cluster with workflow — cluster+nodegroup 특성 CSP**

| 항목 | 내용 |
|---|---|
| 기능 | `k8s-create-workflow` |
| 구분 | 정상 |
| 계층 | L2 csp (실 CSP) |
| 통합 유형 | native |
| 사전 조건 | 로그인 + Workspace/Project 선택 |
| 대상 CSP | gcp, azure |
| CSP Tier / 수명주기 | B / ephemeral |
| 자동화 | 📝 미구현 (정의만 존재) |

절차:

1. workflow 목록에서 with-nodegroup workflow 선택
2. cluster Active + 정의된 nodegroup·node 수 일치
3. 삭제

결과: gcp 📝 미구현 · azure 📝 미구현

#### TC-K8S-NODEGROUP-WF-01

**cluster 선택 > Add NodeGroup with workflow → nodegroup 추가**

| 항목 | 내용 |
|---|---|
| 기능 | `k8s-nodegroup-workflow` |
| 구분 | 정상 |
| 계층 | L2 csp (실 CSP) |
| 통합 유형 | native |
| 사전 조건 | 로그인 + Workspace/Project 선택 |
| 대상 CSP | aws |
| CSP Tier / 수명주기 | B / ephemeral |
| 자동화 | 📝 미구현 (정의만 존재) |

절차:

1. Add NodeGroup → workflow 목록 표시·선택·실행
2. workflow 정의대로 nodegroup 추가 (이름·node 수 일치)
3. 기존 nodegroup 불변 확인

결과: aws 📝 미구현

#### TC-K8S-CREATE-WF-03

**workflow 목록 로딩 실패(연동 오류) 시 안내 표시 (mock)**

| 항목 | 내용 |
|---|---|
| 기능 | `k8s-create-workflow` |
| 구분 | 비정상 |
| 계층 | L1 ui |
| 통합 유형 | native |
| 사전 조건 | 로그인 + Workspace/Project 선택 |
| CSP Tier / 수명주기 | C |
| 자동화 | 📝 미구현 (정의만 존재) |

절차:

1. workflow 목록 API 500 mock
2. 정의 방식 workflow 선택 → 오류 안내 + 다른 정의 방식으로 진행 가능

결과: 📝 미구현

