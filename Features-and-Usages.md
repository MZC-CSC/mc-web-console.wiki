### [MC-Web-Console 활용 개요]

MC-Web-Console은 여러 CSP의 자원을 하나의 Workspace/Project 단위로 묶어 생성하고 운영하는 웹 콘솔이다.
이 문서는 콘솔로 멀티 클라우드 서비스를 만드는 기본 흐름을 단계별로 설명한다.
각 단계 끝의 **검증 TC**는 그 기능을 자동화 테스트로 확인하는 케이스이고, 옆 기호는 최근 결과다
([Test Results](Test-Results) 참조).

> 생성: 2026-09-28 · 결과 기준: 최근 실행 2026-09-16 · 대상 배포 버전: `web:0.5.2 infra:0.12.9 conn:0.12.18 wf:0.5.1 app:0.5.2 data:0.5.3 cost:0.5.2 obs:0.5.0`

> [CSP Role 정책 관리 Guide](#csp-role-정책-관리-guide) 절은 **IAM-TECH-052(052b)·WEB-BUG-147 반영 예정 기준(미머지)**이다 (2026-11-24 추가).

### 콘솔 이용 흐름

```
Step 1. 로그인 · Workspace/Project 선택
  └─→ Step 2. 클라우드 연결 확인 (Credential · Connection)
        └─→ Step 3. Cloud Resources 준비 (VPC · Security Group · SSH Key)
              └─→ Step 4. Infra Workload 생성 · 운영
                    └─→ Step 5. K8s Workload 생성 · 운영
                          └─→ Step 6. 자원 삭제
```

- 모든 운영 화면은 상단의 **Workspace**와 **Project**를 먼저 선택해야 목록이 조회된다. 선택하지 않고 들어가면 선택 안내 모달이 뜬다.
- 화면에 보이는 메뉴는 로그인한 사용자의 역할(Role)에 따라 다르다. 메뉴가 보이지 않으면 관리자에게 역할 할당을 요청한다.

### 서비스 생성 Guide

#### Step 1. 로그인 · Workspace/Project 선택

(1) 로그인
1. 콘솔 주소로 접속해 ID와 Password를 입력하고 로그인한다.
2. 계정이 없으면 가입 신청 후 관리자 승인을 기다린다. 승인 전에는 로그인할 수 없다.

(2) Workspace/Project 선택
1. 화면 상단의 **Workspace** 선택 상자에서 작업할 Workspace를 고른다.
2. 이어서 **Select Project**에서 Project를 고른다. 이후 조회·생성하는 자원은 이 Project(네임스페이스)에 속한다.

(3) 관리자 — 사용자 승인과 권한 부여
1. **Settings › Account & Access › Organizations › Approvals**에서 가입 신청자를 확인하고 Approve 또는 Reject한다.
2. **Users** 화면에서 사용자에게 그룹을 배정하고, **Menus**/**Roles** 화면에서 역할별로 노출할 메뉴를 관리한다.

검증 TC: [TC-IAM-SIGNUP-01](Test-Scenarios-IAM#tc-iam-signup-01) 📝 · [TC-IAM-APPROVE-01](Test-Scenarios-IAM#tc-iam-approve-01) 📝 · [TC-IAM-APV-APPROVE-01](Test-Scenarios-IAM#tc-iam-apv-approve-01) ❌ · [TC-IAM-MENU-VIS-01](Test-Scenarios-IAM#tc-iam-menu-vis-01) ⬜

#### Step 2. 클라우드 연결 확인

(1) Credential 등록
1. **Settings › Environment › Cloud SPs › Credentials**로 이동한다.
2. Provider(AWS, Azure, GCP, Alibaba, Tencent, NCP, NHN Cloud, KT Cloud 등)를 선택하고 해당 CSP의 인증 키 값을 입력해 등록한다.

(2) Connection 확인
1. **Connections** 화면에서 Credential과 리전별로 만들어진 연결(Config Name, Region, Zone)을 확인한다.
2. 이후 단계에서 자원을 만들 때 이 Connection을 선택한다.

(3) 지원 CSP 확인
1. **Cloud Drivers**, **CSP Definitions** 화면에서 사용 가능한 드라이버와 CSP별 리전/존 정의를 확인한다.

검증 TC: [TC-CONSOLE-CLOUDDRIVER-LIST-01](Test-Scenarios-Cloud-SPs#tc-console-clouddriver-list-01) 📝 · [TC-CONSOLE-CSPDEF-LIST-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-list-01) 📝 · [TC-CONSOLE-CSPDEF-CREATE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-create-01) 📝

#### Step 3. Cloud Resources 준비

Infra Workload를 **Express** 모드로 만들면 네트워크 등 기본 자원을 자동으로 구성하므로 이 단계를 건너뛸 수 있다.
**Expert** 모드로 네트워크 구성을 직접 지정하려면 먼저 자원을 만든다.
위치는 모두 **Settings › Environment › Cloud Resources** 아래다.

(1) Network(VPC) 생성
1. **Networks** 화면에서 Create를 누른다.
2. Connection을 선택하고 VPC 이름, CIDR Block, Subnet을 입력한 뒤 실행한다.
3. 목록에 새 VPC가 나타나는지 확인한다.

(2) Security Group 생성
1. **Security Groups** 화면에서 Create를 누른다.
2. 대상 VPC와 이름을 선택하고, Add Rule로 인바운드 규칙(예: TCP 22, 80)을 추가한 뒤 실행한다.

(3) SSH Key 생성
1. **SSH Keys** 화면에서 Create를 누르고 Connection과 이름을 입력해 실행한다.
2. 생성 직후 한 번만 표시되는 개인키를 안전한 곳에 저장한다.

(4) 기존 CSP 자원 가져오기
1. CSP에 이미 있는 자원은 **Resource Sync** 화면에서 조회해 콘솔로 가져올 수 있다.

검증 TC: [TC-INFRA-VPC-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-create-01) ✅ · [TC-INFRA-SG-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-create-01) ✅ · [TC-INFRA-SSHKEY-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-create-01) ✅ · [TC-INFRA-DISK-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-create-01) ✅

#### Step 4. Infra Workload 생성 · 운영

(1) Infra 생성 — Express 모드
1. **Operations › Manage › Workloads › Infra Workloads**에서 Create Infra를 누른다.
2. Infra 이름과 설명을 입력한다.
3. Node Configuration에서 Provider/Region, Spec, Image, NodeGroup Size를 정하고 **Done**을 누른다. 콘솔이 조합 가능 여부를 사전 검토해 폼에 반영한다.
4. 필요한 만큼 NodeGroup을 추가한 뒤 **Deploy**를 누른다.
5. 목록에서 상태가 Creating → Running으로 바뀌고 node에 Public IP가 부여되는지 확인한다.

(2) Infra 생성 — Expert 모드 · 템플릿
1. **Expert** 모드에서는 Step 3에서 만든 VPC/Subnet, Security Group, SSH Key를 직접 선택한다.
2. 자주 쓰는 구성은 **Save as Template**로 저장해 두고 **Deploy from Infra Template**으로 다시 배포한다. JSON 파일로 가져오기(Import from JSON)도 지원한다.

(3) 운영
1. 목록에서 Infra를 선택하면 상세 패널에 NodeGroup과 node 목록이 표시된다.
2. Action 메뉴로 Infra 전체 또는 개별 node를 Suspend / Resume / Reboot 한다.
3. NodeGroup 크기를 늘리거나(Scale Out) NodeGroup을 추가한다.
4. 원격 명령(Command)과 파일 전송으로 전체·NodeGroup·단일 node에 작업을 실행한다.
5. 상세 탭에서 Label, Policy(autoscale), NLB 연결, 디스크 attach/detach를 관리한다.

검증 TC: [TC-INFRA-WORKLOAD-CREATE-03](Test-Scenarios-Infra-Workload#tc-infra-workload-create-03) 📝 · [TC-INFRA-WORKLOAD-CREATE-01](Test-Scenarios-Infra-Workload#tc-infra-workload-create-01) 📝 · [TC-INFRA-CREATE-EXPERT-01](Test-Scenarios-Infra-Workload#tc-infra-create-expert-01) 📝 · [TC-INFRA-TEMPLATE-DEPLOY-01](Test-Scenarios-Infra-Workload#tc-infra-template-deploy-01) 📝 · [TC-INFRA-LIFECYCLE-01](Test-Scenarios-Infra-Workload#tc-infra-lifecycle-01) 📝 · [TC-INFRA-NODE-REBOOT-01](Test-Scenarios-Infra-Workload#tc-infra-node-reboot-01) ⬜ · [TC-INFRA-NODEGROUP-SCALEOUT-01](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-scaleout-01) ⬜ · [TC-INFRA-CMD-02](Test-Scenarios-Infra-Workload#tc-infra-cmd-02) 📝 · [TC-INFRA-NLB-CREATE-01](Test-Scenarios-NLB#tc-infra-nlb-create-01) ⬜

#### Step 5. K8s Workload 생성 · 운영

(1) 클러스터 생성
1. **Operations › Manage › Workloads › K8s Workloads**에서 Create Cluster를 누른다.
2. Cloud Connection을 선택하면 Provider/Region이 정해진다. Cluster Name과 Cluster Version을 입력한다.
3. NodeGroup Configuration에서 Spec, Image, Desired/Min/Max Node Size를 정한다. 추천 패널로 Spec·Image를 고를 수 있다.
4. 생성 후 상태가 Creating → Active가 되는지 확인한다.
5. VPC·Subnet·Security Group을 직접 지정하려면 **Create Cluster (Expert Mode)**를 사용한다.

(2) 운영
1. 클러스터를 선택해 NodeGroup·node 수와 kubeconfig를 확인한다.
2. NodeGroup을 추가·삭제하고, AutoScaling On/Off와 Autoscale Size(desired/min/max)를 변경한다.

(3) Workflow로 생성
1. Infra/K8s 생성 폼에서 정의 방식을 workflow로 고르면 **Workflows**에 등록된 파이프라인대로 자원을 구성한다.

검증 TC: [TC-K8S-CREATE-DYN-01](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-01) 📝 · [TC-K8S-WORKLOAD-CREATE-01](Test-Scenarios-K8s-Workload#tc-k8s-workload-create-01) ⬜ · [TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 · [TC-K8S-DETAIL-02](Test-Scenarios-K8s-Workload#tc-k8s-detail-02) 📝 · [TC-K8S-NODEGROUP-ADD-03](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-add-03) 📝 · [TC-K8S-AUTOSCALESIZE-01](Test-Scenarios-K8s-Workload#tc-k8s-autoscalesize-01) 📝 · [TC-INFRA-CREATE-WF-01](Test-Scenarios-Workflow#tc-infra-create-wf-01) 📝

#### Step 6. 자원 삭제

자원은 만든 순서의 역순으로 삭제한다. 다른 자원이 사용 중인 VPC·Security Group·SSH Key는 삭제되지 않는다.

1. K8s Workloads에서 클러스터를 선택해 삭제한다.
2. Infra Workloads에서 Infra를 선택해 삭제한다. 확인 모달에서 승인하면 목록에서 사라진다.
3. Cloud Resources의 Disk, SSH Key, Security Group, Network 순으로 행 체크 → Delete selected로 삭제한다.

검증 TC: [TC-K8S-DELETE-01](Test-Scenarios-K8s-Workload#tc-k8s-delete-01) 📝 · [TC-INFRA-DELETE-01](Test-Scenarios-Infra-Workload#tc-infra-delete-01) 📝 · [TC-INFRA-DISK-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-delete-01) ✅ · [TC-INFRA-SG-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-delete-01) ✅ · [TC-INFRA-VPC-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-delete-01) ✅

### CSP Role 정책 관리 Guide

> **IAM-TECH-052(052b)·WEB-BUG-147 반영 예정 기준(미머지)** — mc-iam-manager IAM-TECH-052와 mc-web-console WEB-BUG-147이 develop에 머지되기 전 동작을 기준으로 쓴 절이다. 머지 때 화면 문구나 API 계약이 바뀌면 이 절을 함께 고친다.

CSP Role(예: AWS IAM Role)에 붙는 정책(Policy)을 콘솔에서 만들고, 연결하고, 해제한다.
화면은 **Operations › Manage › Workspaces › CSP Roles**이고, 정책은 CSP Role을 선택한 뒤 **Policies** 탭에서 다룬다.
현재 정책 반영은 AWS 기준이다.

#### Step 0. 준비

1. 상단에서 **Workspace**(예: ws01)와 **Project**를 선택한다.
2. 정책을 붙일 CSP Role을 만든다. 방법은 두 가지다. 어느 쪽이든 **CSP Role Name**은 필수다.
   - **CSP Roles** 화면 상단의 **Add CSP Role**을 누르고 **Add Role**로 등록한다.
   - **Roles** 화면에서 역할을 고르고 CSP Role Name을 입력한 뒤 **Allocate** → **Save Changes**를 누른다. **CSP Role mapping result** 결과 모달에 요약 `role updated successfully.`와 항목 `[AWS] <name>: created in CSP and mapped`가 나오면 CSP에 Role이 생기고 매핑된 것이다. `NOT mapped` 항목은 매핑만 빠지고 역할은 저장된 상태다.
3. CSP Role Name을 비워 두면 CSP Role이 만들어지지 않는다. Add CSP Role에서는 `CSP Type and CSP Role Name are required.` 경고 토스트가 뜬다. Roles 화면의 역할 이름(Role Name)을 비우면 `Role Name is required`로 저장이 막힌다.
4. CSP Roles 목록에서 Role을 클릭하고 **Policies** 탭을 연다. 정책 메뉴는 탭 오른쪽의 Action 메뉴(⌄)에 있다.

검증 TC: [TC-IAM-063](Test-Scenarios-IV1#iv1_s38) ✅

#### 정책 타입 고르기

| 화면 표시 | 의미 | 만들 때 입력 | 고르는 기준 |
|---|---|---|---|
| Inline | CSP Role 1개 전용 사본 | Policy Name + Policy Document | 한 Role에만 쓰는 권한. 다른 Role에는 연결할 수 없다 |
| AWS managed | AWS가 관리하는 정책(`arn:aws:iam::aws:policy/...`) | Policy ARN | AWS가 제공하는 표준 권한(예: ReadOnlyAccess)을 그대로 쓸 때. 문서는 고칠 수 없다 |
| Customer managed | 고객 관리형 정책, 여러 Role이 공유 | **Create new (document)**: 이름 + 문서 → IAM이 AWS에 `mciam-<name>`을 만든다<br>**Register existing policy (ARN)**: 이미 있는 정책 ARN | 같은 권한을 여러 Role에 함께 쓸 때. 생성·문서 수정·삭제는 `mciam-*` 정책만 콘솔에서 할 수 있다 |

#### Step 1. 정책 생성

1. Policies 탭 Action 메뉴에서 **Create Policy**를 누른다. **Create New Policy** 모달이 열린다.
2. **CSP Account**를 고른다. 목록은 IAM에 등록된 CSP 계정이다.
3. **Policy Type**을 고른다: `Inline (single CSP Role)`, `AWS managed`, `Customer managed`.
4. 타입에 맞게 입력한다.
   - Inline: **Policy Name**과 **Policy Document (JSON)**
   - AWS managed: **Policy ARN**(`arn:aws:iam::aws:policy/`로 시작). Policy Name을 비우면 ARN의 마지막 부분을 쓴다.
   - Customer managed: **Create new (document)**는 이름과 문서를 넣는다. 이름 앞에 `mciam-`가 붙는다. **Register existing policy (ARN)**는 기존 정책 ARN(`arn:aws:iam::<account-id>:policy/<policy-name>`)을 넣는다.
5. CSP Role을 선택한 상태라면 `Attach to the selected CSP Role (<name>) after creation`이 체크되어 있다. 그대로 두면 생성 직후 연결까지 한다.
6. **Create Policy**를 누른다. 성공하면 `Policy created: <name>` 토스트가 뜬다. 실패하면 모달 안에 `Failed to create policy: ...`가 나오고 입력값은 남는다.

검증 TC: [TC-IAM-064](Test-Scenarios-IV1#iv1_s39) ✅ · [TC-IAM-065](Test-Scenarios-IV1#iv1_s40) ✅ · [TC-IAM-066](Test-Scenarios-IV1#iv1_s41) ✅ · [TC-IAM-067](Test-Scenarios-IV1#iv1_s42) ✅

#### Step 2. 정책 연결

1. Action 메뉴에서 **Attach Policy**를 누른다. **Attach Policy to CSP Role** 모달이 열린다.
2. Policy Type과 Search(이름·ARN)로 목록을 좁힌다. 이미 이 Role에 붙은 정책에는 `attached to this role` 표시가 있다.
3. 정책을 하나 고르고 **Attach**를 누른다.
4. 결과를 확인한다.
   - 성공: `Policy attached and applied: <name>` 토스트
   - CSP 반영 실패: **Policy saved, but not applied to AWS** 결과 모달. 연결은 저장됐지만 AWS에는 붙지 않았다. Step 3·4로 처리한다.
   - 연결 거부: **Failed to attach policy** 결과 모달(아래 "화면 메시지와 대처" 참조)
5. Customer managed 정책은 같은 방법으로 여러 Role에 연결할 수 있다.

검증 TC: [TC-IAM-064](Test-Scenarios-IV1#iv1_s39) ✅ · [TC-IAM-065](Test-Scenarios-IV1#iv1_s40) ✅

#### Step 3. 상태 배지 보기

Policies 탭 목록의 **AWS Status** 열은 정책이 CSP에 실제로 반영됐는지 보여 준다.

| 배지 | 뜻 | Action 열 버튼 |
|---|---|---|
| `applied`(초록) | AWS에 붙어 있다 | 없음 |
| `failed`(빨강) | 연결은 저장됐지만 AWS 반영이 실패했다 | **Retry apply** |
| `detach_failed`(빨강) | 해제를 요청했지만 AWS에서 떼지 못했다 | **Retry detach** |
| `not applied`(회색) | 아직 반영 기록이 없다 | **Retry apply** |

1. 빨간 배지 위에 마우스를 올리면 실패 원인(`last_error`)이 툴팁으로 보인다. 예: 없는 ARN이면 `NoSuchEntity`.
2. 목록 행을 클릭하면 아래에 정책 상세 패널이 열린다.

검증 TC: [TC-IAM-066](Test-Scenarios-IV1#iv1_s41) ✅ · [TC-IAM-067](Test-Scenarios-IV1#iv1_s42) ✅

#### Step 4. Retry

1. 실패 원인이 정책 밖(AWS 쪽 권한, Role 상태 등)에 있었다면 원인을 고친 뒤 해당 행의 **Retry apply** 또는 **Retry detach**를 누른다.
2. 성공하면 `Policy applied: <name>` 또는 `Policy detached: <name>` 토스트가 뜨고 배지가 바뀐다. 다시 실패하면 **Retry apply failed** / **Retry detach failed** 결과 모달이 뜬다.
3. 원인이 정책 자체(잘못된 ARN 등)라면 정책을 고친 뒤 Retry한다. `failed` 연결은 변경을 막지 않으므로 연결된 채로 고칠 수 있다.
   1. 목록 행을 클릭해 상세 패널을 열고 **Edit Policy**를 누른다(Step 6).
   2. ARN을 고치고 **Save Changes**를 누른다. `Policy updated: <name>` 토스트가 뜬다.
   3. 해당 행의 **Retry apply**를 누르면 `applied`가 된다.
4. 같은 정책이 다른 Role에 `applied`·`detach_failed`·`not applied`로 연결돼 있으면 ARN·이름 변경은 409로 막힌다. 이때만 Step 5로 그 연결을 해제한 뒤 고치고 다시 **Attach**한다.

검증 TC: [TC-IAM-066](Test-Scenarios-IV1#iv1_s41) ✅ · [TC-IAM-067](Test-Scenarios-IV1#iv1_s42) ✅

#### Step 5. 여러 건 Unbind

1. Policies 탭 목록에서 해제할 행의 체크박스를 고른다. 여러 행을 함께 고를 수 있다.
2. Action 메뉴에서 **Unbind Selected Policies**를 누르고 확인 창에서 승인한다.
3. **Unbind Policies** 결과 모달에 항목별 결과(`detached` 또는 `detach_failed`)와 `N of N policies detached.` 요약이 나온다.
4. `detach_failed`가 남으면 Step 4의 **Retry detach**를 쓴다.

검증 TC: [TC-IAM-068](Test-Scenarios-IV1#iv1_s43) ✅

#### Step 6. 정책 문서 수정

1. 목록 행을 클릭해 상세 패널을 열고 **Edit Policy**를 누른다. Attach 모달에서는 **Edit Selected Policy**로도 연다. **Policy Information & Editor** 모달이 열린다.
2. 이름, 설명, ARN, 문서를 고치고 **Save Changes**를 누른다. 바뀐 항목만 저장된다. 바뀐 것이 없으면 `No changes to save.`가 뜬다.
3. 결과를 확인한다.
   - 성공: `Policy updated: <name>` 토스트. 연결된 Role에도 새 문서가 반영된다.
   - 저장은 됐지만 Role 반영 실패: **Policy saved with warnings** 결과 모달. 다시 시도해야 한다.
   - 저장 실패: 편집기 안에 `Failed to update policy: ...`가 나오고 모달은 열린 채로 남는다.
4. 문서를 고칠 수 있는 정책은 Inline과 `mciam-*` Customer managed뿐이다. 나머지는 문서가 읽기 전용이다.
   - AWS managed: `AWS managed policy: the document is read-only. You can change the name, ARN and description.`
   - IAM 밖 Customer managed: `Customer managed policy outside IAM (not mciam-*): the document is read-only.`
5. AWS managed 정책의 문서는 IAM이 AWS에서 읽어 와 편집기와 상세 패널에 읽기 전용으로 보여 준다. AWS에 없는 ARN이면 편집기 오류 박스에 `Failed to load policy document: ... (HTTP 404, not_found)`가, 상세 패널에 `Document not available: ...`가 뜬다. 이때 문서 영역은 비어 있고 저장해도 문서는 바뀌지 않는다. ARN을 고치면 된다(Step 4).

검증 TC: [TC-IAM-064](Test-Scenarios-IV1#iv1_s39) ✅ · [TC-IAM-065](Test-Scenarios-IV1#iv1_s40) ✅ · [TC-IAM-066](Test-Scenarios-IV1#iv1_s41) ✅

#### Step 7. CSP에서 정책 가져오기 (Import)

1. Action 메뉴에서 **Import Policies from CSP**를 누른다.
2. **CSP Account**와 **Scope**를 고른다.
   - `Local (customer managed mciam-* only)`: AWS에 있는 `mciam-*` 고객 관리형 정책만 가져온다.
   - `AWS (AWS managed policies)`: AWS 관리형 정책을 가져온다.
   - `All`: 둘 다 가져온다.
3. **Import**를 누른다. **Import Policies** 결과 모달에 가져온 정책 목록과 `N policies imported (scope: <scope>).`가 나온다.
4. 가져온 정책은 Attach 모달 목록에 나타나 바로 연결할 수 있다.

참고: 상세 패널의 **Import Policy**는 다른 기능이다. 로컬 JSON 파일의 Statement를 선택한 정책의 Context JSON에 붙인다.

검증 TC: [TC-IAM-070](Test-Scenarios-IV1#iv1_s45) ✅

#### Step 8. 삭제

(1) 정책 삭제
1. 상세 패널을 연 상태에서 Action 메뉴의 **Delete Policy**를 누르고 `Would you like to delete this policy ?`에 승인한다. Attach 모달에서는 정책을 고르고 **Delete Selected Policy**를 누른다.
2. `mciam-*` Customer managed 정책은 AWS의 정책도 함께 지워진다(확인 창: `A customer managed mciam-* policy is also deleted from AWS.`).
3. 성공하면 `Policy deleted: <name>` 토스트가 뜬다. Role에 연결된 정책은 지울 수 없다(409, **Failed to delete policy** 결과 모달). 먼저 Step 5로 해제한다.

(2) CSP Role 삭제
1. CSP Roles 목록에서 Role을 고르고 삭제 메뉴에서 `Would you like to delete this CSP role ?`에 승인한다.
2. `CSP Role deleted: <name>` 토스트가 뜨면 끝이다. 실패하면 **Failed to delete CSP Role** 결과 모달에 IAM 오류가 나온다.

검증 TC: [TC-IAM-064](Test-Scenarios-IV1#iv1_s39) ✅ · [TC-IAM-069](Test-Scenarios-IV1#iv1_s44) ✅ · [TC-IAM-071](Test-Scenarios-IV1#iv1_s46) ✅

#### 화면 메시지와 대처

정책 API 오류는 메시지 끝에 `(HTTP <상태>, <errorCode>)`가 붙는다. 아래 표는 그 상태·errorCode 기준이다.

| 상황 | 화면 메시지 | 대처 |
|---|---|---|
| 400 — Inline 정책을 두 번째 Role에 연결 | **Failed to attach policy** / `An inline policy can be attached to only one CSP Role. Use a customer managed policy to share it across roles.` | 여러 Role이 쓸 권한은 Customer managed로 만든다 |
| 403 `forbidden_policy` — 거부 대상 정책 | **Failed to attach policy** 또는 생성·저장 오류에 `(HTTP 403, forbidden_policy)` | `mciam-*`가 아닌 Role·정책, 거부 정책(예: AdministratorAccess), 문서의 Action `*`·`iam:*`·NotAction은 콘솔에서 쓸 수 없다. 권한을 좁힌다 |
| 409 `conflict` — 연결 중 변경·삭제 | `Failed to update policy: policy <name> is attached to N CSP role(s) in AWS; detach it before changing policy_arn (connections that failed to apply do not block the change; retry them after fixing) (HTTP 409, conflict)` 등 | `applied`·`detach_failed`·`not applied` 연결이 있는 정책의 이름·ARN 변경과 삭제는 막힌다. Step 5로 해제한 뒤 수정·삭제하고, 필요하면 다시 연결한다. `failed` 연결만 있으면 막히지 않으므로 연결된 채로 고치고 **Retry apply**한다 |
| 502 `csp_error` 또는 연결 후 `failed` | **Policy saved, but not applied to AWS**, 배지 `failed`, `last_error`(예: NoSuchEntity) | 툴팁의 원인을 확인한다. 원인이 정책 밖이면 고친 뒤 **Retry apply**, 정책 자체(ARN 등)면 연결된 채로 **Edit Policy**에서 고친 뒤 **Retry apply**(Step 4) |

#### 알려진 차이 (사용자 주의)

- 정책 이름 변경 규칙이 타입마다 다르다. AWS managed는 저장되고(200), Customer managed는 400, 연결된 Inline은 409로 막힌다(IAM-BUG-059, 정리 예정).

### 프레임워크 통합 화면

아래 메뉴는 각 프레임워크의 UI를 콘솔 안에 띄운다(iframe). 콘솔 로그인 정보와 선택한 Workspace/Project가 자동으로 전달된다.

| 메뉴 | 프레임워크 | 용도 |
|---|---|---|
| Workflows / Event Listeners | mc-workflow-manager | 프로비저닝 파이프라인 작성·실행 |
| SW Catalogs / App Status / Repository | mc-application-manager | 애플리케이션 카탈로그·배포 |
| Data Migrations (Generate / Migration / Back Up / Restore / Log Management) | mc-data-manager | 데이터 생성·이관·백업·복구 |
| Cost Analysis (Dash Board / Billing Report / Cost Alarm / Budget) | mc-cost-optimizer | 비용 분석·알림·예산 |
| Monitorings (Monitoring / Logs / Config / Insight / Alert / Tracing) | mc-observability | 모니터링·로그·트레이싱 |

각 화면의 목록은 [MC-Web-Console Features](MC-Web-Console-Features), 설치 후 연동 검증 흐름은 [Test Scenarios — 설치검증](Test-Scenarios-Journeys)을 참조한다.
