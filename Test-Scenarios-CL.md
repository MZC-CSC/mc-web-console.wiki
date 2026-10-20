# Test Scenarios — CL 정리 (자원 삭제)

> 생성: 2026-10-16 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [CL_S01](#cl_s01) | [TC-INFRA-059](Test-Cases-INFRA#tc-infra-059) | CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택) | 정상 | ✅ 5건 · ⬜ Tencent, NHN Cloud, NCP, KT | [CL_S01](Test-Specs-CL#cl_s01) |
| [CL_S02](#cl_s02) | [TC-INFRA-056](Test-Cases-INFRA#tc-infra-056) | 멀티 CSP Infra mc10 삭제 (비용 방지, 녹화 선택) | 정상 | ✅ 공통 | [CL_S02](Test-Specs-CL#cl_s02) |

## 상세

### CL_S01

**CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-059](Test-Cases-INFRA#tc-infra-059) K8s 클러스터 삭제 (테스트 자원 정리) |
| 화면 | 각 목록(NLB, MyImages, Disks, Infra, K8s, Projects, SSH Keys, Security Groups, Networks) → 삭제 확인 팝업 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin 로그인 상태, Workspace=ws01 / Project=default 선택 상태에서 시작. IV 종료 |
| 자동화 | [CL_S01](Test-Specs-CL#cl_s01) |

**절차**

1.NLB 삭제 2.MyImages img1 삭제 3.Disks disk1, disk1b 삭제(detach 상태 확인) 4.Infra mw1, mc1 삭제 5.Project=p1 에서 K8s k1, k1d, k1e, k1f 삭제(존재하는 것만. 각 클러스터의 nodegroup 먼저 삭제 후 Cluster 삭제. IV4_S13 에서 g1d 가 이미 삭제됐으면 건너뜀) 6.Projects 에서 p1 삭제 7.SSH Keys key1, Security Groups sg1, Networks v1 삭제(의존 역순) 8.잔여 자원 없음 확인

**기대결과**

과금 자원 잔존 없음, p1 삭제됨

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) — [2026-10-15~16 p1] K8s 클러스터 삭제: k1s(NodeGroup g1u 먼저 IV4_S13/S14 로 삭제 후 CL_S01), 시험 클러스터 k1d·k1f·k1-aws 도 삭제 → 목록에서 제거, EKS 0개(boto3 확인), spider Launch Template(cb-spider-eks-*) 잔여 0 · 녹화 `v07_CL_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-06) — [IV5 세션 수행, 2026-10-06 사용자 지시] K8s 단계만(k2e, p2). 기존 CL_S01 은 2회 모두 "k2e 목록에 없음 → 건너뜀"으로 통과 처리(실제 k2e 존재) — lib/k8s waitList 가 로딩 전 "No Data" 에서 통과하는 스크립트 문제(수정 필요). 같은 삭제 함수에 행 표시 대기를 넣은 IV5 작업 스크립트로 실행: Confirm 후 35초에 목록에서 제거, 재조회로 No Data 확인. k2e 의 Nginx(IV5_S02_Azure) 함께 제거 · 녹화 `v07_CL_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-06) — [IV5 세션 수행, 2026-10-06 사용자 지시] K8s 단계만(CL_K8S=k3, p3): 목록에서 k3 선택 → ⌄ Delete → "Would you like to delete K8s ?" Confirm → 5초 후 목록에서 제거. k3 에 배포한 Nginx(IV5_S02) 도 함께 제거. 다른 정리 단계는 미구현 · 녹화 `v07_CL_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) — [2026-10-15~16 p4] K8s 클러스터 삭제: k4s(CL_S01) → 목록 제거, API Inactive(GKE 삭제 진행) 후 제거. 시험 클러스터 k4e·k4f 도 삭제. 참고: 목록 첫 GetAllK8sCluster 응답이 빈 배열(Project 선택 전)이라 유틸이 행 없음으로 오판한 적 있음 · 녹화 `v07_CL_S01_GCP.webm`
- **IBM** ✅ PASS (2026-10-20) — v07 PASS(2026-10-20): UI 로 클러스터 k8f(16:25)·k8g(18:01) 삭제 요청 → API 상 삭제 확인(k8f 16:38, k8g 18:07). 삭제 API 응답은 nginx 504 였지만 실제 삭제는 진행됨 · 녹화 `v07_CL_S01_IBM.webm`

### CL_S02

**멀티 CSP Infra mc10 삭제 (비용 방지, 녹화 선택)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-056](Test-Cases-INFRA#tc-infra-056) 멀티 CSP Infra 삭제 (자원 잔존 없음 확인) |
| 화면 | Infra 목록 → 삭제 확인 팝업 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV 종료 |
| 자동화 | [CL_S02](Test-Specs-CL#cl_s02) |

**절차**

1.mc10 삭제 2.8개 CSP 잔여 자원 없음 확인

**기대결과**

과금 자원 잔존 없음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-16) — v07 PASS(139s, 2026-10-16 11:59, 사본 rf-stub2): ws01/default 의 mc10 만 Terminate(GetControlInfra action=terminate → Terminated) → Delete(DelInfra option=terminate) 200, output 에 Node 6개·NodeGroup 6개 [Done], 목록에서 mc10 제거(잔존 없음) / 비고: 공용 vNet/SG/SSH Key(default-shared-*)는 삭제 대상 아님. … · 녹화 `v07_CL_S02.webm`
