# Test Scenarios — IV5 SW 설치 (SW Catalog / App Status)

> 생성: 2026-10-14 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV5_S01](#iv5_s01) | [TC-APP-013](Test-Cases-APP#tc-app-013) | SW Catalogs: Infra에 SW 설치 | 정상 | ✅ 8건 · ❌ KT | [IV5_S01](Test-Specs-IV5#iv5_s01) |
| [IV5_S02](#iv5_s02) | [TC-APP-016](Test-Cases-APP#tc-app-016) | SW Catalogs: K8s에 SW/workload 배포 | 정상 | ✅ 7건 · ❌ Tencent · ⬜ KT | [IV5_S02](Test-Specs-IV5#iv5_s02) |
| [IV5_S03](#iv5_s03) | [TC-APP-014](Test-Cases-APP#tc-app-014) | Infra 상세 Install SW 버튼으로 SW 설치 | 정상 | ✅ 8건 · ❌ KT | [IV5_S03](Test-Specs-IV5#iv5_s03) |
| [IV5_S04](#iv5_s04) | [TC-APP-019](Test-Cases-APP#tc-app-019) | Terminal 로 VM 접속·Docker 확인 (SW 설치 후) | 정상 | ✅ 8건 · ❌ KT | [IV5_S04](Test-Specs-IV5#iv5_s04) |
| [IV5_S05](#iv5_s05) | [TC-APP-020](Test-Cases-APP#tc-app-020) | [Infra] 설치된 SW 호출 확인: Apache(8081)·Nginx(8082) HTTP 응답 | 정상 | ✅ 8건 · ❌ KT | [IV5_S05](Test-Specs-IV5#iv5_s05) |
| [IV5_S06](#iv5_s06) | [TC-APP-022](Test-Cases-APP#tc-app-022) | [K8s] 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod | 정상 | ✅ 7건 · 🚧 Tencent · ⬜ KT | [IV5_S06](Test-Specs-IV5#iv5_s06) |
| [IV5_S07](#iv5_s07) | [TC-APP-021](Test-Cases-APP#tc-app-021) | [Infra] 설치 SW Uninstall → 삭제 확인: Apache·Nginx | 정상 | ✅ 8건 · 🚧 KT | [IV5_S07](Test-Specs-IV5#iv5_s07) |
| [IV5_S08](#iv5_s08) | [TC-APP-023](Test-Cases-APP#tc-app-023) | [K8s] Nginx(Helm) Uninstall → 삭제 확인 | 정상 | ✅ 7건 · 🚧 Tencent · ⬜ KT | [IV5_S08](Test-Specs-IV5#iv5_s08) |

## 상세

### IV5_S01

**SW Catalogs: Infra에 SW 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-013](Test-Cases-APP#tc-app-013) SW Catalogs 에서 Infra 에 SW 설치 |
| 화면 | Applications > SW Catalogs(iframe: Software Catalog 목록, Register/Deploy 버튼) → SW 선택 → Deploy → 설치 대상 선택 팝업 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra Running |
| 자동화 | [IV5_S01](Test-Specs-IV5#iv5_s01) |

**절차**

1.SW Catalogs 진입(iframe) 2.mc1 대상 SW 설치

**기대결과**

설치 요청 접수

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — [2026-10-12 14:31 iv5b 재녹화] App Status Apache HTTP Server Running(05:31:57 UTC), 다른 세션과 겹치지 않는 전용 사본 ~/mcmp-e2e-iv5b 에서 실행 \|\| [2026-10-12 재실행] 선행: g1-1 Suspended 였다가 사용자가 Running 으로 변경(Public IP <PUBLIC_IP>, Tumblebug 반영 확인). 1차(05:08 UTC) 는 App Status Running 이었으나 같은 사본 동시 실행… · 녹화 `v07_IV5_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [mc2 Resume → 실행 → Suspend] mc2/g2-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc2 / g2-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락, Standard_B1ms) → App S… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [mc3 Resume → 실행 → Suspend] mc3/g3-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc3 / g3-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy → App Status "VM (default / mc3 / g3-1) Apache HTTP Server Running"(2026-10-13 01:09:33 UTC).… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [mc4 Resume → 실행 → Suspend] mc4/g4-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc4 / g4-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락, n1-standard-1) → App Sta… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — [mc5 Resume → 실행 → Suspend] mc5/g5-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc5 / g5-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy → App Status "VM (default / mc5 / g5-1) Apache HTTP Server Running"(2026-10-13 01:46:32 UTC)… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [mc6 Resume → 실행 → Suspend] mc6/g6-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc6 / g6-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락, m2.c1m2) → App Status… · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) — [mc7 Resume → 실행 → Suspend] mc7/g7-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc7 / g7-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy → App Status "VM (default / mc7 / g7-1) Apache HTTP Server Running"(2026-10-13 02:10:43 UT… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) — [mc8 Resume → 실행 → Suspend] mc8/g8-1(Running, Public IP <PUBLIC_IP>, Tumblebug 반영 확인) SW Catalogs Deploy → VM / mc8 / g8-1, [Apache HTTP Server] latest, Port 8081 → Spec Check → Deploy → App Status "VM (default / mc8 / g8-1) Apache HTTP Server Running"(2026-10-13 02:24:49 UT… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(154s): [node-status] mc9/g9-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [deploy-target] Infra=mc9 VM=g9-1 (Catalog Deploy 모달에서 선택) / [deploy-input] App=[Apache HTTP Server] latest Port=8081 / [spec-check] (변화 없음) / [deploy-result] modalClosed=false msgs=Deployment tar… · 녹화 `v07_IV5_S01_KT.webm`

### IV5_S02

**SW Catalogs: K8s에 SW/workload 배포**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-016](Test-Cases-APP#tc-app-016) SW Catalogs 에서 K8s 에 SW/workload 배포 (Helm) |
| 화면 | Applications > SW Catalogs(iframe) → SW 선택 → 배포 대상 선택 팝업 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=p1 선택 상태에서 시작. IV3 K8s Ready |
| 자동화 | [IV5_S02](Test-Specs-IV5#iv5_s02) |

**절차**

1.SW Catalogs 진입 2.k1 대상 SW 배포

**기대결과**

배포 요청 접수

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — [K8s k1d] v07 PASS(137s): [cluster] p1/k1d: status=Active version=1.35 nodegroup=1 / [deploy-target] K8S namespace=p1 cluster=k1d (Catalog Deploy 모달에서 선택) / [deploy-input] App=[Nginx] 0.16.8 Port=80 / [spec-check] (변화 없음) / [deploy-result] modalClosed=false msgs=Deployment compl… · 녹화 `v07_IV5_S02_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [p2 생성 → k2e 타입 B(Cluster+NodeGroup g2e 동시 생성, Standard_E4as_v6 4 vCPU/32GB, node 1, 1.36.4, 약 6분 Active) → 실행 → k2e 삭제] SW Catalogs Deploy → K8S, namespace p2(고정), Cluster k2e, [Nginx] 0.16.8, Port 80 → Spec Check → Deploy → "Deployment completed" → App Status "K8S (p2 / k2e) N… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [p3 생성 → k3(1.35.7-aliyun.1, 타입 A, 약 4분 Active) + NodeGroup g3(ecs.e-c1m4.xlarge, cloud_essd 40GB, node 1, 약 2분 Active) → 실행 → k3 삭제] SW Catalogs Deploy → K8S, namespace p3(고정), Cluster k3, [Nginx] 0.16.8, Port 80 → Spec Check → Deploy → "Deployment completed" → App Status "K8S … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [p4 생성 → k4 타입 B(Cluster+NodeGroup g4 동시 생성, e2-highmem-4 4 vCPU/32GB, node 1, 1.35.6-gke, NodeGroup 약 3분·Cluster 약 11분 Active) → 실행 → k4 삭제] SW Catalogs Deploy → K8S, namespace p4(고정), Cluster k4, [Nginx] 0.16.8, Port 80 → Spec Check → Deploy → "Deployment completed" → App Stat… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_GCP.webm`
- **Tencent** ❌ FAIL (2026-10-13) — [p5 생성 → k5 타입 A(1.34.1, 약 5분 Active) → NodeGroup g5(S8.LARGE16 4 vCPU/16GB, CLOUD_BSSD 50GB, node 1 — 노드풀 Active 후 약 1분 뒤 node 연결) → 실행 → 정리(g5 삭제 → k5 삭제)] SW Catalogs Deploy → K8S, namespace p5, Cluster k5, [Nginx] 0.16.8, Port 80 → Spec Check → Deploy 후 모달에 성공/오류 문구 없이 남고(Az… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [사용자 지시로 default 프로젝트에서 재시도] p6 기본 폼은 OverQuota 로 BLOCKED 였음 → default 프로젝트 Expert Creation 으로 k6 생성(기존 vNet nhn-kr1-22c68100…/subnet-0, sg6, v1.33.4, NodeGroup g6 r2.c4m16 key6 node1, 약 17분 후 Active). SW Catalogs → Nginx Helm chart(Port 80) → Spec Check → Deploy → App Status Ru…
- **NCP** ✅ PASS (2026-10-13) — [사용자 지시로 default 프로젝트에서 재시도] p7 기본 폼은 VPC 한도(1015009)로 BLOCKED 였음 → default 프로젝트 Expert Creation 으로 k7 생성(기존 VPC ncp-kr-142413 / subnet tbr0u59a2lnobtpbef14-subnet-3(10.156.0.0/18) / SG ncp-kr-365868 / 1.34.3-nks.2 / NodeGroup g7a s4-g3 key7 node1, 약 11분 후 Active). NodeGroup 이름 …
- **IBM** ✅ PASS (2026-10-13) — [p8 생성 → p8 에 vNet v8k(ibm-jp-tok 10.18.0.0/16, subnet s8k-1)·SG sg8k(TCP 22/80)·SSH Key key8k 생성 → Expert Creation k8(1.35.9, VPC v8k/Subnet s8k-1/SG sg8k) + NodeGroup g8(bx2-4x16, key8k, node 1), 요청 후 약 21분 Active(Creating→Inactive→Creating→Active) → 실행 → k8 삭제] SW Catalogs De… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_IBM.webm`

### IV5_S03

**Infra 상세 Install SW 버튼으로 SW 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-014](Test-Cases-APP#tc-app-014) Infra 상세 Install SW 버튼으로 SW 설치 |
| 화면 | Workloads > Infra Workloads > Infra 선택 > Default 탭 Node List 에서 node 선택 > Node Info 상단 Install SW → 'Install SW — Node [g / node]' 모달(대상 고정 설치 폼) → Application 선택 → Spec Check → Deploy → Applications > App Status |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra Running |
| 자동화 | [IV5_S03](Test-Specs-IV5#iv5_s03) |

**절차**

1.Infra 목록에서 mc1 선택 2.Node List 에서 node g1-1 선택 3.Node Info 상단 'Install SW' 클릭 4.설치할 SW 선택(예: Nginx) 5.설치 대상(해당 node/Infra) 확인 후 설치 실행 6.설치 요청 접수 및 진행 상태 확인

**기대결과**

설치 요청 접수, 진행/완료 상태 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — [2026-10-12 14:33 iv5b 재녹화] App Status Nginx Running(05:33:55 UTC), 사양 경고 확인창 동일 \|\| [2026-10-12 재실행] mc1/g1-1(Running, Public IP <PUBLIC_IP>) Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check("Please click Deploy") → Deploy 시 신규 확인창 "Your selected VM has lower spec… · 녹화 `v07_IV5_S03_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [mc2 Resume → 실행 → Suspend] Infra 상세 mc2 > g2-1 > Install SW 모달(대상 고정 mc2/g2/g2-1) → [Nginx] latest, Port 8082 → Spec Check → Deploy(사양 경고 확인창 수락) → "Software deployment request succeeded" → App Status "VM (default / mc2 / g2-1) Nginx Running"(00:54:22 UTC) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [mc3 Resume → 실행 → Suspend] Infra 상세 mc3 > g3-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락) → "Software deployment request succeeded" → App Status "VM (default / mc3 / g3-1) Nginx … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [mc4 Resume → 실행 → Suspend] Infra 상세 mc4 > g4-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(사양 경고 확인창 수락) → "Software deployment request succeeded" → App Status "VM (default / mc4 / g4-1) Nginx Running"(01:25:15 UTC) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — [mc5 Resume → 실행 → Suspend] Infra 상세 mc5 > g5-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락) → "Software deployment request succeeded" → App Status "VM (default / mc5 / g5-1) Nginx … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [mc6 Resume → 실행 → Suspend] Infra 상세 mc6 > g6-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(사양 경고 확인창 수락) → "Software deployment request succeeded" → App Status "VM (default / mc6 / g6-1) Nginx Running"(02:02:57 UTC) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S03_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) — [mc7 Resume → 실행 → Suspend] Infra 상세 mc7 > g7-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락) → "Software deployment request succeeded" → App Status "VM (default / mc7 / g7-1) Nginx … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) — [mc8 Resume → 실행 → Suspend] Infra 상세 mc8 > g8-1 > Install SW 모달(대상 고정) → [Nginx] latest, Port 8082 → Spec Check → Deploy(확인창 "Your selected VM has lower specifications than recommended…" 수락) → "Software deployment request succeeded" → App Status "VM (default / mc8 / g8-1) Nginx … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(150s): [node-status] mc9/g9-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [deploy-target] Install SW 모달: ?targetType=VM&mciId=mc9&nodeGroupId=g9&vmId=g9-1&requestId=mcwc-20261012130634-f0278dfe (대상 고정: Infra=mc9 VM=g9-1) / [deploy-input] App=[Nginx] latest Port=8082 / [… · 녹화 `v07_IV5_S03_KT.webm`

### IV5_S04

**Terminal 로 VM 접속·Docker 확인 (SW 설치 후)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-019](Test-Cases-APP#tc-app-019) Terminal 로 VM 접속·Docker 확인 (SW 설치 후) |
| 화면 | Workloads > Infra Workloads > Infra 선택 > Default 탭 Node List 에서 node 선택 > Node Info Public IP 옆 Terminal → Would you like to connect? Confirm → Remote Terminal(Command, xterm) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default. IV3 Infra mc1 의 node g1-1 Running(Public IP 있음), IV5_S03 SW 설치 완료(App Status Running) |
| 자동화 | [IV5_S04](Test-Specs-IV5#iv5_s04) |

**절차**

1.Infra 목록에서 mc1 선택 2.Node List 에서 node g1-1 선택 3.Public IP 옆 'Terminal' → Confirm 4.접속 확인: echo hello / whoami / hostname 5.Docker 확인: which docker / docker version 2>&1 / sudo docker version 2>&1

**기대결과**

4) hello, 사용자(cb-user), 호스트명이 출력됨(출력이 비어 있으면 원격 명령 경로·Public IP 문제) 5) docker 경로(/usr/bin/docker) 표시, sudo docker version 에 Server(Docker Engine) 버전 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — [Infra node mc1/g1-1, Terminal] v07 PASS(33s): [node-status] mc1/g1-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [terminal-button] 위치: <PUBLIC_IP> Terminal / [confirm-modal] Terminal Would you like to connect? Cancel Confirm / [terminal-first-screen] SSH Private IP is: 10.35.50… · 녹화 `v07_IV5_S04_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [mc2 Resume → 실행 → Suspend] Public IP 옆 Terminal → Confirm → echo hello→hello, whoami→cb-user, hostname→tbtof1ueo7ung3q1sl3a / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Server: Docker Engine - Community 29.9.0, containerd v2.4.1. 터미널 첫 화면 "SSH … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [mc3 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→iZmj78vnkdsw3hdkn3thyqZ / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [mc4 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→tb5b3pcaarfh43oqcgao / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — [mc5 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→VM-0-17-ubuntu / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [mc6 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→tb4d31t4gko9l8tevvuo / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1 · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S04_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) — [mc7 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→tbamol34vi3ruikn0bmq / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) — [mc8 Resume → 실행 → Suspend] Terminal: echo hello→hello, whoami→cb-user, hostname→tbibd43hd8d4r4fv053h / which docker→/usr/bin/docker, docker version(sudo 없이도)·sudo docker version → Docker Engine 29.9.0, containerd v2.4.1. 1차 실행은 sudo docker version 명령에 터미널이 "Error: Network Error… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(45s): [node-status] mc9/g9-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [terminal-button] 위치: <PUBLIC_IP> Terminal / [confirm-modal] Terminal Would you like to connect? Cancel Confirm / ERROR: Error: expect(locator).toBeVisible() failed / [원인 조사 2026-10-12] KT VM g… · 녹화 `v07_IV5_S04_KT.webm`

### IV5_S05

**[Infra] 설치된 SW 호출 확인: Apache(8081)·Nginx(8082) HTTP 응답**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-020](Test-Cases-APP#tc-app-020) 설치된 SW 호출 확인: Apache·Nginx HTTP 응답 |
| 화면 | Infra Workloads > mc 선택 > node > Node Info Terminal(Remote Terminal) + Applications > App Status |
| 구분 | 정상 · CSP별 |
| 사전 조건 | IV5_S01(Apache 8081)·IV5_S03(Nginx 8082) 설치 완료, Infra mc1 node g1-1 Running(Suspend 상태면 Resume 후) |
| 자동화 | [IV5_S05](Test-Specs-IV5#iv5_s05) |

**절차**

[대상: Infra node] 1.mc1 node g1-1 Running 확인(Node Info) 2.App Status 에서 Apache HTTP Server·Nginx 상태 확인(Suspend/Resume 후 Error 일 수 있어 기록) 3.Node Info Terminal 접속 → curl http://localhost:8081/, http://localhost:8082/ 호출: HTTP 200 + 본문('It works!', 'Welcome to nginx!') 확인 4.공인 IP:8081/8082 외부 호출 결과 기록(보안그룹에 따라 차단될 수 있음)

**기대결과**

Apache(8081)·Nginx(8082) 가 HTTP 200 과 기본 페이지 본문으로 응답한다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — v07 PASS(83s): [target] Infra node (K8s 아님): mc/g-1 의 Docker 컨테이너 SW / [node-status] mc1/g1-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [app-status] Apache HTTP Server@/ mc1 / g1-1): Running :: VM (default / mc1 / g1-1) Apache HTTP Server Running 2026-10-07 05:58:55 Restart Sto… · 녹화 `v07_IV5_S05_InfraWorkloads_CallInstalledSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [mc2 Resume → 실행 → Suspend] App Status Apache·Nginx Running, docker ps: nginx 0.0.0.0:8082->80, apache-http-server 0.0.0.0:8081->80. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 I… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [mc3 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG 미개방 — 설치 시 "Do not change S… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [mc4 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG 미개방 — 설치 시 "Do not change Se… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — [mc5 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG 미개방 — 설치 시 "Do not change … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [mc6 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG sg6 미개방 — 설치 시 "Do not ch… · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) — [mc7 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG ncp-kr-365868 미개방 — 설치 시… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) — [mc8 Resume → 실행 → Suspend] App Status Apache·Nginx Running. Terminal curl localhost:8081 → HTTP_200, Server: Apache/2.4.69 (Unix) / localhost:8082 → HTTP_200, Server: nginx/1.31.6, "Welcome to nginx!". 공인 IP <PUBLIC_IP>:8081/8082 외부 호출은 10초 시간 초과(SG 미개방 — 설치 시 "Do not chang… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(66s): [target] Infra node (K8s 아님): mc/g-1 의 Docker 컨테이너 SW / [node-status] mc9/g9-1: Running, Public IP(IPv4)=<PUBLIC_IP> / [app-status] Apache HTTP Server@/ mc9 / g9-1): Failed :: VM (default / mc9 / g9-1) Apache HTTP Server Failed 2026-10-12 04:05:47 Restart Stop… · 녹화 `v07_IV5_S05_InfraWorkloads_CallInstalledSw_KT.webm`

### IV5_S06

**[K8s] 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-022](Test-Cases-APP#tc-app-022) 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod |
| 화면 | Applications > App Status(Project p) > K8S 행 선택 > Application Detail(Status, Health Check, Network & Service Information) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | IV5_S02(Nginx Helm 배포) 완료, K8s k1d Active (Project p1) |
| 자동화 | [IV5_S06](Test-Specs-IV5#iv5_s06) |

**절차**

[대상: K8s cluster] 1.App Status(Project p1)에서 K8S (p1 / k1d) Nginx for Kubernetes 상태 Running 확인 2.행 선택 → Application Detail: Status Running, Health Check Healthy, Network & Service: Pod 1/1 running, Service Port 80 확인 3.PUBLIC IP 가 있으면 호출 확인(없으면 기록)

**기대결과**

Nginx(Helm)가 Running / Health Check Healthy 이고 Pod 가 모두 running 이다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — [K8s k1d] v07 PASS(23s): [target] K8s cluster (Infra 아님): p1 / k1d / [app-status] Nginx for Kubernetes@k1d: Running :: K8S (p1 / k1d) Nginx for Kubernetes Running 2026-10-07 05:42:52 Restart Stop Uninstall Rating / [app-detail] Application Detail Application Overview Nginx for K… · 녹화 `v07_IV5_S06_AppStatus_CheckK8sSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [p2 생성 → k2e 타입 B(Cluster+NodeGroup g2e 동시 생성, Standard_E4as_v6 4 vCPU/32GB, node 1, 1.36.4, 약 6분 Active) → 실행 → k2e 삭제] App Status K8S 행 선택 → Application Detail: Status Running, Health Check Healthy, Pod 1/1 running. 서비스 PUBLIC IP 없음 → 외부 호출 없이 상태·Health 로 확인 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [p3 생성 → k3(1.35.7-aliyun.1, 타입 A, 약 4분 Active) + NodeGroup g3(ecs.e-c1m4.xlarge, cloud_essd 40GB, node 1, 약 2분 Active) → 실행 → k3 삭제] App Status K8S 행 선택 → Application Detail: Status Running, Health Check Healthy, Pod 1/1 running, 성능 지표 CPU 0% / Memory 0.02%. 서비스 PUBLIC IP 없음 → … · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [p4 생성 → k4 타입 B(Cluster+NodeGroup g4 동시 생성, e2-highmem-4 4 vCPU/32GB, node 1, 1.35.6-gke, NodeGroup 약 3분·Cluster 약 11분 Active) → 실행 → k4 삭제] Application Detail: Status Running, Health Check Healthy, Pod 1/1 running. 서비스 PUBLIC IP 없음 → 외부 호출 없이 상태·Health 로 확인 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_GCP.webm`
- **Tencent** 🚧 BLOCKED (2026-10-13) — [p5 생성 → k5 타입 A(1.34.1, 약 5분 Active) → NodeGroup g5(S8.LARGE16 4 vCPU/16GB, CLOUD_BSSD 50GB, node 1 — 노드풀 Active 후 약 1분 뒤 node 연결) → 실행 → 정리(g5 삭제 → k5 삭제)] 선행 IV5_S02 배포가 Failed → 확인할 Running 앱 없음(App Status Nginx for Kubernetes Failed) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [default 프로젝트 k6] App Status 에서 Nginx 워크로드 Healthy, Pod 1/1 확인
- **NCP** ✅ PASS (2026-10-13) — [default 프로젝트 k7] Application Detail: Status Running, Health Check Healthy, Pod 1/1. 서비스 PUBLIC IP 없음 → 상태/Health Check 로 확인
- **IBM** ✅ PASS (2026-10-13) — [p8 생성 → p8 에 vNet v8k(ibm-jp-tok 10.18.0.0/16, subnet s8k-1)·SG sg8k(TCP 22/80)·SSH Key key8k 생성 → Expert Creation k8(1.35.9, VPC v8k/Subnet s8k-1/SG sg8k) + NodeGroup g8(bx2-4x16, key8k, node 1), 요청 후 약 21분 Active(Creating→Inactive→Creating→Active) → 실행 → k8 삭제] Application De… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_IBM.webm`

### IV5_S07

**[Infra] 설치 SW Uninstall → 삭제 확인: Apache·Nginx**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-021](Test-Cases-APP#tc-app-021) 설치 SW Uninstall → 삭제 확인 (Apache·Nginx) |
| 화면 | Applications > App Status > VM 행 Uninstall → 확인 / Infra Terminal 로 삭제 확인 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | IV5_S05 완료(설치된 SW 동작 확인 후). 대상 node Running |
| 자동화 | [IV5_S07](Test-Specs-IV5#iv5_s07) |

**절차**

[대상: Infra node] 1.App Status 에서 mc1/g1-1 의 Apache HTTP Server 행 Uninstall → 확인 2.App Status 에서 행이 제거(또는 Uninstalled)되는지 확인 3.Terminal: curl http://localhost:8081/ 실패(연결 거부), sudo docker ps 에 Apache 컨테이너 없음 확인 4.Nginx(8082)도 동일하게 Uninstall 후 확인

**기대결과**

Uninstall 후 App Status 에서 제거되고, 해당 SW 호출이 되지 않으며 컨테이너/포트가 정리된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — [2026-10-12 iv5b 재녹화 PASS] 전용 사본 ~/mcmp-e2e-iv5b 에서 IV5_S01(Apache 8081)·IV5_S03(Nginx 8082) 재설치 후 실행: 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 05:34:56, Nginx 05:35:18 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000. 앞선 … · 녹화 `v07_IV5_S07_AppStatus_UninstallSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [mc2 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 00:57:21, Nginx 00:57:45 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [mc3 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 01:14:51, Nginx 01:15:12 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [mc4 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 01:28:16, Nginx 01:28:37 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — [mc5 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 01:50:49, Nginx 01:51:11 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [mc6 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 02:07:40, Nginx 02:08:02 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) — [mc7 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 02:14:46, Nginx 02:15:07 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) — [mc8 Resume → 실행 → Suspend] 두 SW Running → 각 행 Uninstall(확인창 UNINSTALL (VM)) → Uninstalled(Apache 02:31:00, Nginx 02:31:21 UTC). Terminal: sudo docker ps -a 결과 없음, curl localhost:8081/8082 → HTTP_000 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_IBM.webm`
- **KT** 🚧 BLOCKED (2026-10-12) — BLOCKED: 선행 IV5_S01·S03 (KT mc9 / g9-1) 의 SW 설치가 SSH 접속 불가로 Failed → 정상 설치된 SW 가 없어 Uninstall 확인 불가. 설치 가능해진 뒤 진행

### IV5_S08

**[K8s] Nginx(Helm) Uninstall → 삭제 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-APP-023](Test-Cases-APP#tc-app-023) Nginx(Helm) Uninstall → 삭제 확인 |
| 화면 | Applications > App Status(Project p) > K8S 행 Uninstall → 확인 / K8s 에서 삭제 확인 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | IV5_S06 완료. K8s k1d Active |
| 자동화 | [IV5_S08](Test-Specs-IV5#iv5_s08) |

**절차**

[대상: K8s cluster] 1.App Status(Project p1)에서 K8S (p1 / k1d) Nginx for Kubernetes 행 Uninstall → 확인 2.App Status 에서 행이 제거(또는 Uninstalled) 확인 3.Helm release/Pod 가 삭제되었는지 확인(확인 방법은 사전점검)

**기대결과**

Uninstall 후 App Status 에서 제거되고 Nginx Pod/서비스가 정리된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — v07 PASS(40s): [target] K8s cluster (Infra 아님): p1 / k1d / [app-status] Nginx for Kubernetes@k1d: Running :: K8S (p1 / k1d) Nginx for Kubernetes Running 2026-10-07 06:21:52 Restart Stop Uninstall Rating / [app-action] Nginx for Kubernetes: Uninstall 클릭 (확인창: Nginx for Kubernetes… · 녹화 `v07_IV5_S08_AppStatus_UninstallK8sSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) — [p2 생성 → k2e 타입 B(Cluster+NodeGroup g2e 동시 생성, Standard_E4as_v6 4 vCPU/32GB, node 1, 1.36.4, 약 6분 Active) → 실행 → k2e 삭제] Nginx for Kubernetes Running → Uninstall(확인창 UNINSTALL (K8S)) → Uninstalled(04:36:05 UTC). 이후 k2e 삭제("Would you like to delete K8s ?" → 11초 후 목록에서 제거, 재조회로 p2… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) — [p3 생성 → k3(1.35.7-aliyun.1, 타입 A, 약 4분 Active) + NodeGroup g3(ecs.e-c1m4.xlarge, cloud_essd 40GB, node 1, 약 2분 Active) → 실행 → k3 삭제] Nginx for Kubernetes Running → Uninstall(확인창 UNINSTALL (K8S)) → Uninstalled(02:54:13 UTC). 이후 클러스터 k3 삭제("Would you like to delete K8s ?" → 11초 후… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) — [p4 생성 → k4 타입 B(Cluster+NodeGroup g4 동시 생성, e2-highmem-4 4 vCPU/32GB, node 1, 1.35.6-gke, NodeGroup 약 3분·Cluster 약 11분 Active) → 실행 → k4 삭제] Nginx for Kubernetes Running → Uninstall(확인창 UNINSTALL (K8S)) → Uninstalled(05:00:15 UTC). 이후 k4 삭제(11초 후 목록에서 제거, 재조회로 p4 클러스터 없음 확인) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_GCP.webm`
- **Tencent** 🚧 BLOCKED (2026-10-13) — [p5 생성 → k5 타입 A(1.34.1, 약 5분 Active) → NodeGroup g5(S8.LARGE16 4 vCPU/16GB, CLOUD_BSSD 50GB, node 1 — 노드풀 Active 후 약 1분 뒤 node 연결) → 실행 → 정리(g5 삭제 → k5 삭제)] 선행 IV5_S02 배포가 Failed → Uninstall 대상 Running 앱 없음 · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — [default 프로젝트 k6] Nginx Uninstall → App Status Uninstalled(07:33:06 UTC)
- **NCP** ✅ PASS (2026-10-13) — [default 프로젝트 k7] Nginx for Kubernetes Uninstall → App Status Uninstalled(07:57:02)
- **IBM** ✅ PASS (2026-10-13) — [p8 생성 → p8 에 vNet v8k(ibm-jp-tok 10.18.0.0/16, subnet s8k-1)·SG sg8k(TCP 22/80)·SSH Key key8k 생성 → Expert Creation k8(1.35.9, VPC v8k/Subnet s8k-1/SG sg8k) + NodeGroup g8(bx2-4x16, key8k, node 1), 요청 후 약 21분 Active(Creating→Inactive→Creating→Active) → 실행 → k8 삭제] Nginx for Kube… · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_IBM.webm`
