# Test Scenarios — CL 정리 (자원 삭제)

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [CL_S01](#cl_s01) | [TC-INFRA-059](Test-Cases-INFRA#tc-infra-059) | CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택) | 정상 | ✅ 8건 · ⏭️ KT | [TC-INFRA-059](Test-Specs-INFRA#tc-infra-059) |
| [CL_S02](#cl_s02) | [TC-INFRA-056](Test-Cases-INFRA#tc-infra-056) | 멀티 CSP Infra mc10 삭제 (비용 방지, 녹화 선택) | 정상 | ✅ 공통 | [TC-INFRA-056](Test-Specs-INFRA#tc-infra-056) |
| [CL_S03](#cl_s03) | — | v07 테스트 자원 정리 ① NLB 삭제 | 정상 | ✅ 5건 · ❌ 공통, 공통, 공통 | [CL_S03](Test-Specs-CL#cl_s03) |
| [CL_S04](#cl_s04) | — | 콘솔 밖 고아 CSP 서버 등록(Resource Sync) | 정상 | ✅ NCP, NCP · ❌ NCP | [CL_S04](Test-Specs-CL#cl_s04) |

## 상세

### CL_S01

**CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-059](Test-Cases-INFRA#tc-infra-059) K8s 클러스터 삭제 (테스트 자원 정리) |
| 화면 | 각 목록(NLB, MyImages, Disks, Infra, K8s, Projects, SSH Keys, Security Groups, Networks) → 삭제 확인 팝업 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=default 선택 상태에서 시작. IV 종료 |
| 자동화 | [TC-INFRA-059](Test-Specs-INFRA#tc-infra-059) |

**절차**

1.NLB 삭제 2.MyImages img1 삭제 3.Disks disk1, disk1b 삭제(detach 상태 확인) 4.Infra mw1, mc1 삭제 5.Project=p1 에서 K8s k1, k1d, k1e, k1f 삭제(존재하는 것만. 각 클러스터의 nodegroup 먼저 삭제 후 Cluster 삭제. IV4_S13 에서 g1d 가 이미 삭제됐으면 건너뜀) 6.Projects 에서 p1 삭제 7.SSH Keys key1, Security Groups sg1, Networks v1 삭제(의존 역순) 8.잔여 자원 없음 확인

**기대결과**

과금 자원 잔존 없음, p1 삭제됨

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) — [2026-10-15~16 p1] K8s 클러스터 삭제: k1s(NodeGroup g1u 먼저 IV4_S13/S14 로 삭제 후 CL_S01), 시험 클러스터 k1d·k1f·k1-aws 도 삭제 → 목록에서 제거, EKS 0개(boto3 확인), spider Launch Template(cb-spider-eks-*) 잔여 0 · 녹화 `v07_CL_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) — v07 PASS(2026-10-27 12:19, default ns, CL_K8S=k2s, 38s, 사본 iv4k8s): 목록 action → Delete → 'PmkDelete Would you like to delete K8s ?' Confirm → 3s 뒤 목록에서 행 사라짐(실제 삭제는 진행 중). API 확인: 12:22 GetK8sCluster 504 → 12:24:47 목록 k2s:Inactive·단건 504 → 12:25 404 "not exist", k8s-all default … · 녹화 `v07_CL_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-06) — [IV5 세션 수행, 2026-10-06 사용자 지시] K8s 단계만(CL_K8S=k3, p3): 목록에서 k3 선택 → ⌄ Delete → "Would you like to delete K8s ?" Confirm → 5초 후 목록에서 제거. k3 에 배포한 Nginx(IV5_S02) 도 함께 제거. 다른 정리 단계는 미구현 · 녹화 `v07_CL_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) — [2026-10-15~16 p4] K8s 클러스터 삭제: k4s(CL_S01) → 목록 제거, API Inactive(GKE 삭제 진행) 후 제거. 시험 클러스터 k4e·k4f 도 삭제. 참고: 목록 첫 GetAllK8sCluster 응답이 빈 배열(Project 선택 전)이라 유틸이 행 없음으로 오판한 적 있음 · 녹화 `v07_CL_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) — v07 PASS(2026-10-13 14:43, IV5 세션 사본 iv5b, p5, K8s 단계만): k5(Active, NodeGroup 0 — g5 는 IV4_S13 으로 먼저 삭제, Tencent 는 node 가 있으면 클러스터 삭제 거부) 목록 action → Delete → Confirm → 'K8s delete: k5 — in progress' → '— completed', 목록 No Data. 10-13 IV5 K8s 확장 후 정리 단계 실행분으로 판정 미기록이었음 → 2026-10… · 녹화 `v07_CL_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) — v07 PASS(2026-10-13 16:35, IV5 세션 사본 iv5b, default Project, K8s 단계만): k6(Active, NodeGroup 1) 목록 action → Delete → Confirm → 'K8s delete: k6 — in progress' → 목록에서 제거(약 11초). NHN 은 마지막 NodeGroup 삭제 거부라 클러스터 삭제로 정리. 10-13 정리 단계 실행분으로 판정 미기록이었음 → 2026-10-28 녹화 재검토로 기록 · 녹화 `v07_CL_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-27) — v07 PASS(2026-10-27 10:13, default ns, CL_K8S=k7e, 27s): 목록 action → Delete → 확인 Confirm → 3s 뒤 목록에서 행 사라짐(실제 삭제는 진행 중). API 확인: GetK8sCluster 10:15·10:19 504(삭제 진행 중) → 10:20:40 404 "not exist". InspectResources ncp-kr node 0건, 클러스터 SG 411195 삭제. 남은 공유 자원(삭제 안 함): vNet default-… · 녹화 `v07_CL_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) — v07 PASS(2026-10-20): UI 로 클러스터 k8f(16:25)·k8g(18:01) 삭제 요청 → API 상 삭제 확인(k8f 16:38, k8g 18:07). 삭제 API 응답은 nginx 504 였지만 실제 삭제는 진행됨 · 녹화 `v07_CL_S01_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-27) — SKIP(2026-10-27): KT 는 K8s API 부재로 비대상(사용자 결정). stage tumblebug 0.13.6 assets/k8sclusterinfo.yaml 에 kt 없음

### CL_S02

**멀티 CSP Infra mc10 삭제 (비용 방지, 녹화 선택)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-056](Test-Cases-INFRA#tc-infra-056) 멀티 CSP Infra 삭제 (자원 잔존 없음 확인) |
| 화면 | Infra 목록 → 삭제 확인 팝업 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV 종료 |
| 자동화 | [TC-INFRA-056](Test-Specs-INFRA#tc-infra-056) |

**절차**

1.mc10 삭제 2.8개 CSP 잔여 자원 없음 확인

**기대결과**

과금 자원 잔존 없음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-16) — v07 PASS(139s, 2026-10-16 11:59, 사본 rf-stub2): ws01/default 의 mc10 만 Terminate(GetControlInfra action=terminate → Terminated) → Delete(DelInfra option=terminate) 200, output 에 Node 6개·NodeGroup 6개 [Done], 목록에서 mc10 제거(잔존 없음) / 비고: 공용 vNet/SG/SSH Key(default-shared-*)는 삭제 대상 아님. … · 녹화 `v07_CL_S02.webm`

### CL_S03

**v07 테스트 자원 정리 ① NLB 삭제**

| 항목 | 내용 |
|---|---|
| 기능 TC | — |
| 화면 | Settings > Cloud Resources > NLB (Project default) → 행 체크 → Delete selected → Confirm |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin 로그인, ws01/default. 대상은 실행 시 콘솔 API 로 다시 조회(KT 연결 자원 제외) |
| 자동화 | [CL_S03](Test-Specs-CL#cl_s03) |

**절차**

1.대상 NLB 체크 2.Delete selected 3.Confirm 4.목록에서 사라질 때까지 재조회(최대 5분)

**기대결과**

대상 NLB 가 목록에서 사라짐

**결과 (v07)**

- **공통** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): g1 1건 삭제, 목록 제거 확인(99초) · 녹화 `v07_CL_S03_01_NLB.webm`
- **공통** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): 15/15 삭제. 응답 모두 [Done] Node/NodeGroup/Infra (mw2 는 Policy 포함), 경고 없음. 소요 113~365초
- **공통** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): 5/5 삭제(77초) · 녹화 `v07_CL_S03_03_Disk.webm`
- **공통** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): 8/8 삭제(77초) · 녹화 `v07_CL_S03_04_MyImage.webm`
- **공통** ❌ FAIL (2026-10-21) — v07 FAIL(2026-10-21): p1~p4·p6~p8 PASS, default 44/47 삭제. 남음: ① p5 p5-shared-tencent-ap-seoul-sg-k8s — Tencent ResourceInUse(sg-3bkwzyib, 원인 미확인) ② default ncp-kr-365868·400804 — NCP Default ACG(정상) ③ default ncp-kr-400806 — 콘솔 밖 고아 NCP 서버 NIC 연결 → CL_S04 로 해소. default 의 다른 세션 고… · 녹화 `results-v07/iv5c/v07_CL_S03_05_SG_*.webm`
- **공통** ❌ FAIL (2026-10-21) — v07 FAIL(2026-10-21): default 32/32·p1~p4·p6~p8 PASS. 남음: p5 p5-shared-tencent-ap-seoul — Tencent 409(원인 미확인). NCP 키 15개 추가 삭제 PASS · 녹화 `results-v07/iv5d/v07_CL_S03_06_SSHKey_*.webm, NCP 15개: results-v07/iv5c/v07_CL_S03_06_SSHKey_default.webm`
- **공통** ❌ FAIL (2026-10-21) — v07 FAIL(2026-10-21): default 17/18·p1~p4·p6~p8 PASS(p2·p7·p8 재실행). 남음: p5 p5-shared-tencent-ap-seoul — Tencent subnet ResourceInUse(subnet-fu943lzp, 원인 미확인). default-shared-aws-ap-northeast-2-ap-northeast-2a 는 AWS DependencyViolation(다른 세션 고아 SG wf-object-storage-test-g1, AWS C…
- **AWS** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): SG 1건(68초)·vNet 1건(103초) 삭제 · 녹화 `results-v07/iv5c/v07_CL_S03_08_1_sg_default.webm, v07_CL_S03_08_2_vnet_default.webm`

### CL_S04

**콘솔 밖 고아 CSP 서버 등록(Resource Sync)**

| 항목 | 내용 |
|---|---|
| 기능 TC | — |
| 화면 | Settings > Cloud Resources > Resource Sync (Sync Status Run Sync / Schedule) · Workloads > Infra Workloads 'Import Node' |
| 구분 | 정상 · CSP별 |
| 사전 조건 | NCP 서버 tb6q66k8mrs0uv9ttoh1(145750788, 09-28 생성·정지)가 tumblebug·spider 미등록이라 콘솔에 안 보이고 ACG 400806 을 점유 |
| 자동화 | [CL_S04](Test-Specs-CL#cl_s04) |

**절차**

1.Run Sync(ncp-kr, vNet·SG·SSH Key·Node) 2.Infra 'Import Node' 3.Schedule '+ Add Schedule'(Infra Name Prefix clncp, Interval 60) → 첫 실행 등록 확인 → Schedule 삭제

**기대결과**

대상 서버가 Infra 로 등록되어 목록에 표시

**결과 (v07)**

- **NCP** ❌ FAIL (2026-10-21) — v07 FAIL(2026-10-21): Run Sync·Import Node 경로는 위 결함으로 등록 불가. Schedule 경로로는 등록 성공(Infra clncp, 첫 실행 Node:1 Failed:0)했으나 Schedule 목록에 표시되지 않아 테스트 FAIL, Schedule 은 tumblebug API 로 삭제 · 녹화 `v07_CL_S04_01_NCP_ScheduleRegister.webm`
- **NCP** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): [Done] Node ncp-kr-145750788 / NodeGroup reg-group / Infra clncp (137초) · 녹화 `v07_CL_S04_02_NCP_InfraDelete.webm`
- **NCP** ✅ PASS (2026-10-21) — v07 PASS(2026-10-21): SG 1·Key 1 삭제(137초) · 녹화 `v07_CL_S04_03_NCP_SG_Key.webm`
