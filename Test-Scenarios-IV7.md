# Test Scenarios — IV7 Monitoring (에이전트 설치)

> 생성: 2026-10-12 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV7_S01](#iv7_s01) | [TC-OBS-001](Test-Cases-OBS#tc-obs-001) | [Infra] Monitoring: Monitoring Agent 설치 | 정상 | ✅ AWS · ❌ KT · ⬜ 7건 | [IV7_S01](Test-Specs-IV7#iv7_s01) |
| [IV7_S02](#iv7_s02) | [TC-OBS-004](Test-Cases-OBS#tc-obs-004) | [K8s] Monitoring: Monitoring Agent 설치 | 정상 | ✅ AWS · ⬜ 8건 | [IV7_S02](Test-Specs-IV7#iv7_s02) |
| [IV7_S03](#iv7_s03) | [TC-OBS-002](Test-Cases-OBS#tc-obs-002) | [Infra] Monitoring: Log Agent 설치 | 정상 | ✅ AWS · ❌ KT · ⬜ 7건 | [IV7_S03](Test-Specs-IV7#iv7_s03) |
| [IV7_S04](#iv7_s04) | [TC-OBS-005](Test-Cases-OBS#tc-obs-005) | [K8s] Monitoring: Log Agent 설치 | 정상 | ✅ AWS · ⬜ 8건 | [IV7_S04](Test-Specs-IV7#iv7_s04) |
| [IV7_S05](#iv7_s05) | [TC-OBS-003](Test-Cases-OBS#tc-obs-003) | [Infra] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 | 정상 | ✅ AWS · ⬜ 8건 | [IV7_S05](Test-Specs-IV7#iv7_s05) |
| [IV7_S06](#iv7_s06) | [TC-OBS-006](Test-Cases-OBS#tc-obs-006) | [K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 | 정상 | ✅ AWS · ⬜ 8건 | [IV7_S06](Test-Specs-IV7#iv7_s06) |

## 상세

### IV7_S01

**[Infra] Monitoring: Monitoring Agent 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-001](Test-Cases-OBS#tc-obs-001) Infra node Monitoring Agent 설치 |
| 화면 | Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra Running |
| 자동화 | [IV7_S01](Test-Specs-IV7#iv7_s01) |

**절차**

[대상: Infra node] 1.Monitorings > Config 진입 2.Workload mc{n} 의 첫 node 에서 Monitoring Agent 열 Install 클릭 → 확인창 확인(Log Agent 는 누르지 않음) 3.요청 접수 및 Installing → Installed 확인

**기대결과**

설치 요청 접수

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — [Infra node mc1/g1-1] v07 PASS(27s): [target] Infra node (K8s 아님): infra=mc1 / [config-screen] Monitor Setting Namespace: default Refresh mc1 Running:4 (R:4/4) 4 Nodes Name Node ID Status Monitoring Agent Log Agent g1-1 g1-1 Running Not installed Install Not installed Install g1… · 녹화 `v07_IV7_S01_AWS.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(293s): [target] Infra node (K8s 아님): infra=mc9 node=g9-1 / [config-screen] Monitor Setting Namespace: default Refresh mc1 Suspended:4 (R:0/4) 4 Nodes Name Node ID Status Monitoring Agent Log Agent g1-1 g1-1 Suspended SERVICE_INACTIVE installed SERVICE_INACTIVE installed… · 녹화 `v07_IV7_S01_KT.webm`

### IV7_S02

**[K8s] Monitoring: Monitoring Agent 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-004](Test-Cases-OBS#tc-obs-004) K8s node Monitoring Agent 설치 |
| 화면 | Monitorings > Config(Monitor Setting, iframe) → K8s 클러스터 node 의 Monitoring Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=p1 선택 상태에서 시작. IV3 K8s Ready |
| 자동화 | [IV7_S02](Test-Specs-IV7#iv7_s02) |

**절차**

[대상: K8s cluster node] 1.Monitorings > Config 진입(Project p{n}) 2.K8s 대상 클러스터(AWS 는 k1d)의 node 에서 Monitoring Agent 열 Install 클릭 → 확인(Log Agent 는 누르지 않음) 3.요청 접수 및 Installing → Installed 확인

**기대결과**

설치 요청 접수

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) — [K8s k1d / K8s node] v07 PASS(27s): [target] K8s cluster/node (Infra 아님): cluster=k1d, project=p1 / [config-screen] Monitor Setting Namespace: p1 Refresh K8s k1-aws Active 0 Nodes Name Monitoring Agent Log Agent No nodes / status unavailable K8s k1d Active 1 Nodes Name Monitorin… · 녹화 `v07_IV7_S02_AWS.webm`

### IV7_S03

**[Infra] Monitoring: Log Agent 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-002](Test-Cases-OBS#tc-obs-002) Infra node Log Agent 설치 (Monitoring Agent 상태 변화 없음) |
| 화면 | Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent / Log Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra mc1 Running |
| 자동화 | [IV7_S03](Test-Specs-IV7#iv7_s03) |

**절차**

[대상: Infra node] 1.Monitorings > Config 진입 2.Workload mc1 의 node g1-1 에서 Log Agent 'Install' 클릭(Monitoring Agent 는 누르지 않음) → 확인창 'Install log agent on "g1-1"?' 확인 3.요청 접수 및 Log Agent 상태 Installing → Installed(SUCCESS) 확인(약 3분) 4.Monitoring Agent 상태는 시작 때와 같은지 확인

**기대결과**

Log Agent 설치 요청이 접수되고 Log Agent 만 설치된다(Monitoring Agent 상태 변화 없음)

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) — v07 PASS(70s): [target] Infra node (K8s 아님): infra=mc1 node=g1-1 / [config-screen] Monitor Setting Namespace: default Refresh mc1 Running:4 (R:4/4) 4 Nodes Name Node ID Status Monitoring Agent Log Agent g1-1 g1-1 Running SUCCESS Uninstall SUCCESS Uninstall g1-2 g1-2 Running Not … · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_AWS.webm`
- **KT** ❌ FAIL (2026-10-12) — v07 FAIL(293s): [target] Infra node (K8s 아님): infra=mc9 node=g9-1 / [config-screen] Monitor Setting Namespace: default Refresh mc1 Suspended:4 (R:0/4) 4 Nodes Name Node ID Status Monitoring Agent Log Agent g1-1 g1-1 Suspended SERVICE_INACTIVE installed SERVICE_INACTIVE installed… · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_KT.webm`

### IV7_S04

**[K8s] Monitoring: Log Agent 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-005](Test-Cases-OBS#tc-obs-005) K8s node Log Agent 설치 (Monitoring Agent 상태 변화 없음) |
| 화면 | Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent / Log Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=p1 선택 상태에서 시작. IV3 K8s Active (AWS 는 k1d) |
| 자동화 | [IV7_S04](Test-Specs-IV7#iv7_s04) |

**절차**

[대상: K8s cluster node] 1.Monitorings > Config 진입(Project p1) 2.K8s k1(AWS 는 k1d) 의 node 에서 Log Agent 'Install' 클릭(Monitoring Agent 는 누르지 않음) → 확인 3.Log Agent 상태 Installing → Installed 확인 4.Monitoring Agent 상태 변화 없음 확인

**기대결과**

Log Agent 설치 요청이 접수되고 Log Agent 만 설치된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) — v07 PASS(290s): [target] K8s cluster/node (Infra 아님): p1 / k1d / NodeGroup g1s / node i-0278686d21a73a6d2 / [config-screen] Monitor Setting Namespace: p1 Refresh K8s k1-aws Active 0 Nodes Name Monitoring Agent Log Agent No nodes / status unavailable K8s k1d Active 1 Nodes Name M… · 녹화 `v07_IV7_S04_MonitorConfig_InstallLogAgent_K8s_AWS.webm`

### IV7_S05

**[Infra] Monitoring: Monitoring Agent + Log Agent 둘 다 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-003](Test-Cases-OBS#tc-obs-003) Infra node Monitoring Agent + Log Agent 동시 설치 |
| 화면 | Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent / Log Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra mc1 Running, 두 에이전트가 모두 Not installed 인 node 필요 |
| 자동화 | [IV7_S05](Test-Specs-IV7#iv7_s05) |

**절차**

[대상: Infra node] 1.Monitorings > Config 진입 2.Workload mc1 의 두 에이전트가 모두 Not installed 인 node(AWS: g1-2) 확인 3.Monitoring Agent 'Install' → 확인 4.Log Agent 'Install' → 확인 5.두 에이전트 모두 Installing → Installed(SUCCESS) 확인(약 3분)

**기대결과**

두 에이전트 설치 요청이 각각 접수되고 모두 Installed 가 된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) — v07 PASS(110s): [target] Infra node (K8s 아님): infra=mc1 node=g1-2 / [config-screen] Monitor Setting Namespace: default Refresh mc1 Running:4 (R:4/4) 4 Nodes Name Node ID Status Monitoring Agent Log Agent g1-1 g1-1 Running SUCCESS Uninstall SUCCESS Uninstall g1-2 g1-2 Running Not… · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_AWS.webm`

### IV7_S06

**[K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-OBS-006](Test-Cases-OBS#tc-obs-006) K8s node Monitoring Agent + Log Agent 동시 설치 |
| 화면 | Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent / Log Agent 열 Install 버튼 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=p1 선택 상태에서 시작. IV3 K8s Active, 두 에이전트가 모두 Not installed 인 node 필요 |
| 자동화 | [IV7_S06](Test-Specs-IV7#iv7_s06) |

**절차**

[대상: K8s cluster node] 1.Monitorings > Config 진입(Project p1) 2.K8s k1 의 두 에이전트가 모두 Not installed 인 node 확인 3.Monitoring Agent 'Install' → 확인 4.Log Agent 'Install' → 확인 5.두 에이전트 모두 Installed 확인

**기대결과**

두 에이전트 설치 요청이 각각 접수되고 모두 Installed 가 된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) — v07 PASS(131s): [target] K8s cluster/node (Infra 아님): p1 / k1d / NodeGroup g1s / node i-0278686d21a73a6d2 / [config-screen] Monitor Setting Namespace: p1 Refresh K8s k1-aws Active 0 Nodes Name Monitoring Agent Log Agent No nodes / status unavailable K8s k1d Active 1 Nodes Name M… · 녹화 `v07_IV7_S06_MonitorConfig_InstallBothAgents_K8s_AWS.webm`
