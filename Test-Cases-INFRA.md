# Test Cases — mc-infra-manager (TC-INFRA)

> 생성: 2026-12-15 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 64개 · 테스트 시나리오 있음 64 · ✅ PASS 59 · ❌ FAIL 3 · ⏭️ SKIP 1 (판정 집계는 기능목록 제외 1개 제외)

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| [TC-INFRA-001](#tc-infra-001) | Credential 목록 조회 | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S32](Test-Scenarios-IV1#iv1_s32) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-002](#tc-infra-002) | Credential 단건 조회 | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S33](Test-Scenarios-IV1#iv1_s33) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-003](#tc-infra-003) | Credential 등록 — API | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S34](Test-Scenarios-IV1#iv1_s34) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-004](#tc-infra-004) | Credential 등록 — AWS UI (ClientId, ClientSecret) | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S35](Test-Scenarios-IV1#iv1_s35) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-005](#tc-infra-005) | Credential 등록 — CSP별 UI (Provider마다 KV 필드 상이) | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S36](Test-Scenarios-IV1#iv1_s36) | ✅ PASS | 8/8 | ✅ 8건 |
| [TC-INFRA-006](#tc-infra-006) | Credential 삭제 | 정상 | C2 플랫폼 온보딩 / CSP Credential | [IV1_S37](Test-Scenarios-IV1#iv1_s37) | ⏭️ SKIP | 0/1 | ⏭️ 공통 |
| [TC-INFRA-007](#tc-infra-007) | vNet 생성 → 목록 표시 → CSP 필터 | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S01](Test-Scenarios-IV2#iv2_s01) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-008](#tc-infra-008) | Security Group 생성 → 목록 표시 → CSP 필터 | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S02](Test-Scenarios-IV2#iv2_s02) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-009](#tc-infra-009) | SSH Key 생성 → 목록 표시 → CSP 필터 | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S03](Test-Scenarios-IV2#iv2_s03) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-010](#tc-infra-010) | Data Disk 생성 → 목록 표시 → CSP 필터 | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S04](Test-Scenarios-IV2#iv2_s04) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-011](#tc-infra-011) | Data Disk 생성 (Infra 연결용, CreateDisk) | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV3_S14](Test-Scenarios-IV3#iv3_s14) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-012](#tc-infra-012) | 자원 8종 통합 목록 조회 (멀티클라우드) → CSP 필터 | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S05](Test-Scenarios-IV2#iv2_s05) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-013](#tc-infra-013) | Resource Sync: vNet 동기화 → Networks 목록 표시 (NHN) | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S06](Test-Scenarios-IV2#iv2_s06) | ✅ PASS | 1/1 | ✅ NHN Cloud |
| [TC-INFRA-014](#tc-infra-014) | Resource Sync: vNet·Security Group 동기화 → 목록 표시 (NCP) | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S07](Test-Scenarios-IV2#iv2_s07) | ✅ PASS | 1/1 | ✅ NCP |
| [TC-INFRA-015](#tc-infra-015) | Resource Sync Status 등록 수 확인 (목록과 일치) | 정상 | C4 Infra/K8s 생성 / 인프라 자원 | [IV2_S08](Test-Scenarios-IV2#iv2_s08) | ✅ PASS | 2/2 | ✅ NHN Cloud, NCP |
| [TC-INFRA-016](#tc-infra-016) | Infra Node(Spec) Recommendation (Provider 별) | 정상 | C4 Infra/K8s 생성 / Infra | [IV3_S23](Test-Scenarios-IV3#iv3_s23) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-017](#tc-infra-017) | Infra Image Recommendation (Spec 조회 선행) | 정상 | C4 Infra/K8s 생성 / Infra | [IV3_S24](Test-Scenarios-IV3#iv3_s24) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-018](#tc-infra-018) | 직접 Infra 생성 (Add Infra) | 정상 | C4 Infra/K8s 생성 / Infra | [IV3_S02](Test-Scenarios-IV3#iv3_s02) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-019](#tc-infra-019) | 직접 Infra 생성 이름 중복 거부 | 예외 | C4 Infra/K8s 생성 / Infra | [IV3_S10](Test-Scenarios-IV3#iv3_s10) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-020](#tc-infra-020) (기능목록 제외) | CSP별 K8s 지원 현황 확인 | 정상 | C4 Infra/K8s 생성 / K8s | [IV3_S48](Test-Scenarios-IV3#iv3_s48) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-021](#tc-infra-021) | K8s 이미지 선택 (이미지 지정 필요 CSP) | 정상 | C4 Infra/K8s 생성 / K8s | [IV3_S49](Test-Scenarios-IV3#iv3_s49) | ✅ PASS | 1/1 | ✅ NHN Cloud |
| [TC-INFRA-022](#tc-infra-022) | K8s 직접 생성 타입 A: Cluster 생성 → Creating 확인 | 정상 | C4 Infra/K8s 생성 / K8s | [IV3_S17](Test-Scenarios-IV3#iv3_s17) | ✅ PASS | 3/9 | ✅ AWS, Alibaba, Tencent · ⏭️ 6건 |
| [TC-INFRA-023](#tc-infra-023) | K8s 직접 생성 타입 B: Cluster + NodeGroup 한 번에 생성 | 정상 | C4 Infra/K8s 생성 / K8s | [IV3_S18](Test-Scenarios-IV3#iv3_s18) | ✅ PASS | 5/9 | ✅ 5건 · ⏭️ AWS, Alibaba, Tencent, KT |
| [TC-INFRA-024](#tc-infra-024) | K8s 직접 생성 Expert 모드: VPC/Subnet/Security Group 선택 | 정상 | C4 Infra/K8s 생성 / K8s | [IV3_S19](Test-Scenarios-IV3#iv3_s19) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-025](#tc-infra-025) | K8s Expert 생성 Subnet 1개(단일 AZ) 선택 시 오류 | 예외 | C4 Infra/K8s 생성 / K8s | [IV3_S22](Test-Scenarios-IV3#iv3_s22) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-026](#tc-infra-026) | SSH 접속 정보 확인 | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S17](Test-Scenarios-IV4#iv4_s17) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-027](#tc-infra-027) | SSH 클라이언트로 노드 접속 | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S18](Test-Scenarios-IV4#iv4_s18) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-028](#tc-infra-028) | Infra Terminal 접속·원격 커맨드 (Infra/Node) | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S06](Test-Scenarios-IV4#iv4_s06) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-029](#tc-infra-029) | Terminal 파일 전송 (Public IP Terminal) | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S12](Test-Scenarios-IV4#iv4_s12) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-030](#tc-infra-030) | 생성된 Infra 에 NodeGroup 추가 | 정상 | C5 서비스 확인 및 확장 / Infra | [IV3_S03](Test-Scenarios-IV3#iv3_s03) | ✅ PASS | 10/10 | ✅ 10건 |
| [TC-INFRA-031](#tc-infra-031) | Infra NodeGroup Scale out (Scale Group Size) | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S07](Test-Scenarios-IV4#iv4_s07) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-032](#tc-infra-032) | Scale Policy 등록 → 확인 | 정상 | C5 서비스 확인 및 확장 / Infra | [IV4_S08](Test-Scenarios-IV4#iv4_s08) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-033](#tc-infra-033) | K8s Cluster → NodeGroup → node 조회 | 정상 | C5 서비스 확인 및 확장 / K8s | [IV3_S21](Test-Scenarios-IV3#iv3_s21) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-034](#tc-infra-034) | K8s NodeGroup 추가 (Cluster Active 상태) | 정상 | C5 서비스 확인 및 확장 / K8s | [IV3_S20](Test-Scenarios-IV3#iv3_s20) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-035](#tc-infra-035) | K8s NodeGroup Scale out (1→2) | 정상 | C5 서비스 확인 및 확장 / K8s | [IV4_S02](Test-Scenarios-IV4#iv4_s02) | ❌ FAIL | 8/9 | ✅ 7건 · ❌ IBM · ⏭️ KT |
| [TC-INFRA-036](#tc-infra-036) | K8s NodeGroup Scale in (2→1) | 정상 | C5 서비스 확인 및 확장 / K8s | [IV4_S16](Test-Scenarios-IV4#iv4_s16) | ❌ FAIL | 8/9 | ✅ 7건 · ❌ IBM · ⏭️ KT |
| [TC-INFRA-037](#tc-infra-037) | kubectl 접속 정보 획득 (kubeconfig / token) | 정상 | C5 서비스 확인 및 확장 / K8s | [IV4_S19](Test-Scenarios-IV4#iv4_s19) | ✅ PASS | 2/2 | ✅ AWS, GCP |
| [TC-INFRA-038](#tc-infra-038) | kubectl 로 앱 배포 | 정상 | C5 서비스 확인 및 확장 / K8s | [IV4_S20](Test-Scenarios-IV4#iv4_s20) | ✅ PASS | 2/2 | ✅ AWS, GCP |
| [TC-INFRA-039](#tc-infra-039) | Infra 상세에서 Data Disk attach / detach | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S04](Test-Scenarios-IV3#iv3_s04) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-040](#tc-infra-040) | Disks 화면 action item 에서 Data Disk attach | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S05](Test-Scenarios-IV3#iv3_s05) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-041](#tc-infra-041) | Data Disk attach (AttachDisk) | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S15](Test-Scenarios-IV3#iv3_s15) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-042](#tc-infra-042) | Data Disk attach — Create New (node 와 같은 AZ 에 새 disk) | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S25](Test-Scenarios-IV3#iv3_s25) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-043](#tc-infra-043) | Data Disk detach (DetachDisk) | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S16](Test-Scenarios-IV3#iv3_s16) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-044](#tc-infra-044) | Disks 상세에서 Data Disk Detach | 정상 | C5 인프라 자원 운용 / Data Disk | [IV3_S30](Test-Scenarios-IV3#iv3_s30) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-045](#tc-infra-045) | NLB 생성 → 실행 중인 여러 Infra 할당 | 정상 | C5 인프라 자원 운용 / NLB | [IV3_S07](Test-Scenarios-IV3#iv3_s07) | ❌ FAIL | 9/9 | ✅ 7건 · ❌ NHN Cloud, NCP |
| [TC-INFRA-046](#tc-infra-046) | NLB Edit: 대상 node 할당 해제 / 재할당 | 정상 | C5 인프라 자원 운용 / NLB | [IV3_S29](Test-Scenarios-IV3#iv3_s29) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-047](#tc-infra-047) | Infra 에서 Custom Image 생성 → MyImages 목록 표시 | 정상 | C5 인프라 자원 운용 / Custom Image | [IV3_S06](Test-Scenarios-IV3#iv3_s06) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-048](#tc-infra-048) | Infra 상세(nodegroup·node) 확인 → Node Reboot | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S01](Test-Scenarios-IV4#iv4_s01) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-049](#tc-infra-049) | 멀티 CSP Infra: nodegroup별 CSP 확인 → Node Reboot | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S03](Test-Scenarios-IV4#iv4_s03) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-050](#tc-infra-050) | Infra Node Suspend → Suspended 확인 | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S04](Test-Scenarios-IV4#iv4_s04) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-051](#tc-infra-051) | Infra Node Resume → Running 확인 | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S15](Test-Scenarios-IV4#iv4_s15) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-052](#tc-infra-052) | Infra 전체 중지 (테스트 종료·비용 방지) | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S05](Test-Scenarios-IV4#iv4_s05) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-053](#tc-infra-053) | Infra Node Terminate | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S09](Test-Scenarios-IV4#iv4_s09) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-054](#tc-infra-054) | Terminated Node Delete | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S10](Test-Scenarios-IV4#iv4_s10) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-055](#tc-infra-055) | NodeGroup 삭제 (nodegroup 내 node 전체 삭제) | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [IV4_S11](Test-Scenarios-IV4#iv4_s11) | ✅ PASS | 9/9 | ✅ 9건 |
| [TC-INFRA-056](#tc-infra-056) | 멀티 CSP Infra 삭제 (자원 잔존 없음 확인) | 정상 | C7 VM/K8s 인프라 라이프 사이클 / Infra | [CL_S02](Test-Scenarios-CL#cl_s02) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-057](#tc-infra-057) | K8s NodeGroup 삭제 요청 → Deleting 확인 | 정상 | C7 VM/K8s 인프라 라이프 사이클 / K8s | [IV4_S13](Test-Scenarios-IV4#iv4_s13) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-058](#tc-infra-058) | K8s NodeGroup 삭제 완료 확인 (목록/상세에서 제거) | 정상 | C7 VM/K8s 인프라 라이프 사이클 / K8s | [IV4_S14](Test-Scenarios-IV4#iv4_s14) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-059](#tc-infra-059) | K8s 클러스터 삭제 (테스트 자원 정리) | 정상 | C7 VM/K8s 인프라 라이프 사이클 / K8s | [CL_S01](Test-Scenarios-CL#cl_s01) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ KT |
| [TC-INFRA-060](#tc-infra-060) | Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부 | 예외 | C5 인프라 자원 운용 / Data Disk | [IV3_S31](Test-Scenarios-IV3#iv3_s31) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-061](#tc-infra-061) | NLB 삭제 | 정상 | C5 인프라 자원 운용 / NLB | [IV3_S32](Test-Scenarios-IV3#iv3_s32) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-062](#tc-infra-062) | Disks 화면 action item 에서 Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부 | 예외 | C5 인프라 자원 운용 / Data Disk | [IV3_S47](Test-Scenarios-IV3#iv3_s47) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-INFRA-065](#tc-infra-065) | 원격 명령 실행 — 사용자 토큰 확인 결과에 따른 화면 표시 (정상·401 재시도·401 계속·503·갱신 실패) | 예외 | C5 서비스 확인 및 확장 / Infra | [IV4_S21](Test-Scenarios-IV4#iv4_s21) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-INFRA-066](#tc-infra-066) | 파일 업로드 — 사용자 토큰 확인 결과에 따른 화면 표시 (정상·401 재시도·401 계속·503·갱신 실패) | 예외 | C5 서비스 확인 및 확장 / Infra | [IV4_S22](Test-Scenarios-IV4#iv4_s22) | ✅ PASS | 1/1 | ✅ 공통 |

## 상세 (테스트 시나리오가 있는 TC)

### TC-INFRA-001

**Credential 목록 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S32](Test-Scenarios-IV1#iv1_s32) Credential 목록 조회: Settings > Cloud SPs > Credentials → holder 목록 = GetCredentialHolderList |
| spec | [IV1_S32](Test-Specs-IV1#iv1_s32) |
| v0.6 TC-ID | TC-INFRA-CSP-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `results-v07/iv10c/v07_IV10_S01.webm`

### TC-INFRA-002

**Credential 단건 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S33](Test-Scenarios-IV1#iv1_s33) Credential 단건 조회: 목록에서 holder 클릭 → 상세 패널 = GetCredentialHolder |
| spec | [IV1_S33](Test-Specs-IV1#iv1_s33) |
| v0.6 TC-ID | TC-INFRA-CSP-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-19) · 녹화 `results-v07/iv10c/v07_IV10_S02.webm`

### TC-INFRA-003

**Credential 등록 — API**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S34](Test-Scenarios-IV1#iv1_s34) Credential 등록 — API: RegisterCredential(holder test, aws, CSP 형식 키) → holder 생성·연결 verified |
| spec | [IV1_S34](Test-Specs-IV1#iv1_s34) |
| v0.6 TC-ID | TC-INFRA-CSP-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14)

### TC-INFRA-004

**Credential 등록 — AWS UI (ClientId, ClientSecret)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S35](Test-Scenarios-IV1#iv1_s35) Credential 등록 — AWS UI: Register Credential → holder test · Provider aws → 자동 Key → Register |
| spec | [IV1_S35](Test-Specs-IV1#iv1_s35) |
| v0.6 TC-ID | TC-INFRA-CSP-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`

### TC-INFRA-005

**Credential 등록 — CSP별 UI (Provider마다 KV 필드 상이)**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S36](Test-Scenarios-IV1#iv1_s36) Credential 등록 — CSP별 UI: Provider 마다 자동 Key 로 등록 |
| spec | [IV1_S36](Test-Specs-IV1#iv1_s36) |
| v0.6 TC-ID | TC-INFRA-CSP-03 |
| 판정 · 커버리지 | ✅ PASS · 8/8 |

**Provider 결과 (v07)**

- **Azure** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **Alibaba** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **GCP** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **Tencent** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **NHN Cloud** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **NCP** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **IBM** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `results-v07/iv10c/v07_IV10_S04-S05_AutoKeys_stage.webm`

### TC-INFRA-006

**Credential 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C2 [운영자]환경구성 / 플랫폼 온보딩 / CSP Credential |
| 유형 | 정상 |
| 테스트 시나리오 | [IV1_S37](Test-Scenarios-IV1#iv1_s37) Credential 삭제: Credentials 화면에서 holder 삭제 |
| spec | [IV1_S37](Test-Specs-IV1#iv1_s37) |
| v0.6 TC-ID | TC-INFRA-CSP-04 |
| 판정 · 커버리지 | ⏭️ SKIP · 0/1 |

**Provider 결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-14)

### TC-INFRA-007

**vNet 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S01](Test-Scenarios-IV2#iv2_s01) vNet 생성 → 목록 표시 → CSP 필터 |
| spec | [IV2_S01](Test-Specs-IV2#iv2_s01) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV2_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_IBM.webm`
- **KT** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S01_KT.webm`

### TC-INFRA-008

**Security Group 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S02](Test-Scenarios-IV2#iv2_s02) Security Group 생성 → 목록 표시 → CSP 필터 |
| spec | [IV2_S02](Test-Specs-IV2#iv2_s02) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV2_S02_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_IBM.webm`
- **KT** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S02_KT.webm`

### TC-INFRA-009

**SSH Key 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S03](Test-Scenarios-IV2#iv2_s03) SSH Key 생성 → 목록 표시 → CSP 필터 |
| spec | [IV2_S03](Test-Specs-IV2#iv2_s03) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV2_S03_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_IBM.webm`
- **KT** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S03_KT.webm`

### TC-INFRA-010

**Data Disk 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S04](Test-Scenarios-IV2#iv2_s04) Data Disk 생성 → 목록 표시 → CSP 필터 |
| spec | [IV2_S04](Test-Specs-IV2#iv2_s04) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV2_S04_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_IBM.webm`
- **KT** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S04_KT.webm`

### TC-INFRA-011

**Data Disk 생성 (Infra 연결용, CreateDisk)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S14](Test-Scenarios-IV3#iv3_s14) Data Disk 생성 (CreateDisk) |
| spec | [IV3_S14](Test-Specs-IV3#iv3_s14) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV3_S14_Disks_CreateDisk_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S14_Disks_CreateDisk_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S14_Disks_CreateDisk_KT.webm`

### TC-INFRA-012

**자원 8종 통합 목록 조회 (멀티클라우드) → CSP 필터**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S05](Test-Scenarios-IV2#iv2_s05) 8종 목록 통합 조회 (멀티클라우드) → CSP 필터 |
| spec | [IV2_S05](Test-Specs-IV2#iv2_s05) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S05.webm`

### TC-INFRA-013

**Resource Sync: vNet 동기화 → Networks 목록 표시 (NHN)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S06](Test-Scenarios-IV2#iv2_s06) Resource Sync: NHN vNet 동기화 → Networks 목록에 NHN vNet 표시 |
| spec | [IV2_S06](Test-Specs-IV2#iv2_s06) |
| v0.6 TC-ID | TC-INFRA-SCH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S06_ResourceSync_NHN_vNet.webm`

### TC-INFRA-014

**Resource Sync: vNet·Security Group 동기화 → 목록 표시 (NCP)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S07](Test-Scenarios-IV2#iv2_s07) Resource Sync: NCP vNet·Security Group 동기화 → Networks / Security Groups 목록에 NCP 표시 |
| spec | [IV2_S07](Test-Specs-IV2#iv2_s07) |
| v0.6 TC-ID | TC-INFRA-SCH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S07_ResourceSync_NCP_vNet-SG.webm`

### TC-INFRA-015

**Resource Sync Status 등록 수 확인 (목록과 일치)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / 인프라 자원 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV2_S08](Test-Scenarios-IV2#iv2_s08) Resource Sync 후 CSP Resource Sync Status 등록수 확인 (목록과 일치) |
| spec | [IV2_S08](Test-Specs-IV2#iv2_s08) |
| v0.6 TC-ID | TC-INFRA-SCH-01 |
| 판정 · 커버리지 | ✅ PASS · 2/2 |

**Provider 결과 (v07)**

- **NHN Cloud** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S08_ResourceSync_StatusCheck_NHN.webm`
- **NCP** ✅ PASS (2026-10-08) · 녹화 `v07_IV2_S08_ResourceSync_StatusCheck_NCP.webm`

### TC-INFRA-016

**Infra Node(Spec) Recommendation (Provider 별)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S23](Test-Scenarios-IV3#iv3_s23) Infra Node Recommendation 확인 (Provider 별) |
| spec | [IV3_S23](Test-Specs-IV3#iv3_s23) |
| v0.6 TC-ID | TC-INFRA-DEPLOY-01 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S23_InfraWorkloads_NodeRecommendation_KT.webm`

### TC-INFRA-017

**Infra Image Recommendation (Spec 조회 선행)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S24](Test-Scenarios-IV3#iv3_s24) Infra Image Recommendation 확인 (Spec 조회 선행) |
| spec | [IV3_S24](Test-Specs-IV3#iv3_s24) |
| v0.6 TC-ID | TC-INFRA-DEPLOY-02 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S24_InfraWorkloads_ImageRecommendation_KT.webm`

### TC-INFRA-018

**직접 Infra 생성 (Add Infra)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S02](Test-Scenarios-IV3#iv3_s02) 직접 Infra 생성 (Add Infra) |
| spec | [IV3_S02](Test-Specs-IV3#iv3_s02) |
| v0.6 TC-ID | TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_AWS.webm`
- **Azure** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_NCP.webm`
- **IBM** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S02_InfraWorkloads_Create_KT.webm`

### TC-INFRA-019

**직접 Infra 생성 이름 중복 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S10](Test-Scenarios-IV3#iv3_s10) 직접 Infra 생성 이름 중복 (예상실패) |
| spec | [IV3_S10](Test-Specs-IV3#iv3_s10) |
| v0.6 TC-ID | TC-INFRA-DEPLOY-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S10_InfraWorkloads_CreateDuplicateName_AWS_NG.webm`

### TC-INFRA-020

**CSP별 K8s 지원 현황 확인** (기능목록 제외)

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S48](Test-Scenarios-IV3#iv3_s48) CSP별 K8s 지원 현황 확인 (지원 버전 · 이미지 지정 방식) |
| spec | [IV3_S48](Test-Specs-IV3#iv3_s48) |
| v0.6 TC-ID | TC-INFRA-K8S-00 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S48.webm`

### TC-INFRA-021

**K8s 이미지 선택 (이미지 지정 필요 CSP)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S49](Test-Scenarios-IV3#iv3_s49) K8s 이미지 선택 (이미지 지정 필요 CSP, NHN) |
| spec | [IV3_S49](Test-Specs-IV3#iv3_s49) |
| v0.6 TC-ID | TC-INFRA-K8S-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **NHN Cloud** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S49_NHNCloud.webm`

### TC-INFRA-022

**K8s 직접 생성 타입 A: Cluster 생성 → Creating 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S17](Test-Scenarios-IV3#iv3_s17) K8s 직접 생성 타입 A: Cluster 생성 요청 → 목록에서 Creating 확인 (K8s Workloads) |
| spec | [IV3_S17](Test-Specs-IV3#iv3_s17) |
| v0.6 TC-ID | TC-INFRA-K8S-04, TC-INFRA-K8S-01 |
| 판정 · 커버리지 | ✅ PASS · 3/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S17_K8sWorkloads_AddCluster-Creating_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-20) · 녹화 `v07_IV3_S17_K8sWorkloads_AddCluster-Creating_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S17_K8sWorkloads_AddCluster-Creating_Alibaba.webm`
- **GCP** ⏭️ SKIP (2026-10-20)
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S17_K8sWorkloads_AddCluster-Creating_Tencent.webm`
- **NHN Cloud** ⏭️ SKIP (2026-10-20)
- **NCP** ⏭️ SKIP (2026-10-20)
- **IBM** ⏭️ SKIP (2026-10-20)
- **KT** ⏭️ SKIP (2026-10-19)

### TC-INFRA-023

**K8s 직접 생성 타입 B: Cluster + NodeGroup 한 번에 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S18](Test-Scenarios-IV3#iv3_s18) K8s 직접 생성 타입 B: Cluster 와 NodeGroup 한 번에 생성 요청 → 목록에서 Creating 확인 (K8s Workloads) |
| spec | [IV3_S18](Test-Specs-IV3#iv3_s18) |
| v0.6 TC-ID | TC-INFRA-K8S-04, TC-INFRA-K8S-01, TC-INFRA-K8S-03 |
| 판정 · 커버리지 | ✅ PASS · 5/9 |

**Provider 결과 (v07)**

- **AWS** ⏭️ SKIP (2026-10-07) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_Azure.webm`
- **Alibaba** ⏭️ SKIP (2026-10-16)
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-16)
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-27) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S18_K8sWorkloads_AddClusterWithNodeGroup-Creating_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-16)

### TC-INFRA-024

**K8s 직접 생성 Expert 모드: VPC/Subnet/Security Group 선택**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S19](Test-Scenarios-IV3#iv3_s19) K8s 직접 생성 Expert 모드: VPC/Subnet/Security Group 선택 생성 요청 → 목록에서 Creating 확인 (K8s Workloads) |
| spec | [IV3_S19](Test-Specs-IV3#iv3_s19) |
| v0.6 TC-ID | TC-INFRA-K8S-04, TC-INFRA-K8S-03 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S19_K8sWorkloads_AddClusterExpert-Creating_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-19)

### TC-INFRA-025

**K8s Expert 생성 Subnet 1개(단일 AZ) 선택 시 오류**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / Infra/K8s 생성 / K8s |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S22](Test-Scenarios-IV3#iv3_s22) K8s Expert 생성 — Subnet 1개(단일 AZ) 선택 시 오류 (예상실패) |
| spec | [IV3_S22](Test-Specs-IV3#iv3_s22) |
| v0.6 TC-ID | TC-INFRA-K8S-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S22_K8sWorkloads_AddClusterExpert-SingleSubnet_AWS_NG.webm`

### TC-INFRA-026

**SSH 접속 정보 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S17](Test-Scenarios-IV4#iv4_s17) SSH 접속 정보 확인 (Node Info · SSH Keys Private Key Copy) |
| spec | [IV4_S17](Test-Specs-IV4#iv4_s17) |
| v0.6 TC-ID | TC-INFRA-SSH-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S17_AWS.webm`

### TC-INFRA-027

**SSH 클라이언트로 노드 접속**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S18](Test-Scenarios-IV4#iv4_s18) SSH 클라이언트로 노드 접속 |
| spec | [IV4_S18](Test-Specs-IV4#iv4_s18) |
| v0.6 TC-ID | TC-INFRA-SSH-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S18_AWS.webm`

### TC-INFRA-028

**Infra Terminal 접속·원격 커맨드 (Infra/Node)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S06](Test-Scenarios-IV4#iv4_s06) Infra Terminal 접속 (Infra/Node) |
| spec | [IV4_S06](Test-Specs-IV4#iv4_s06) |
| v0.6 TC-ID | TC-INFRA-SSH-03 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S06_IBM.webm`
- **KT** ✅ PASS (2026-10-30) · 녹화 `v07_IV4_S06_KT.webm`

### TC-INFRA-029

**Terminal 파일 전송 (Public IP Terminal)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S12](Test-Scenarios-IV4#iv4_s12) Terminal 파일 전송 (Public IP Terminal) |
| spec | [IV4_S12](Test-Specs-IV4#iv4_s12) |
| v0.6 TC-ID | TC-INFRA-SSH-03 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S12_AWS.webm`
- **Azure** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_GCP.webm`
- **Tencent** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_NCP.webm`
- **IBM** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S12_IBM.webm`
- **KT** ✅ PASS (2026-10-30) · 녹화 `v07_IV4_S12_KT.webm`

### TC-INFRA-030

**생성된 Infra 에 NodeGroup 추가**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S03](Test-Scenarios-IV3#iv3_s03) 생성한 Infra에 nodegroup 추가 |
| spec | [IV3_S03](Test-Specs-IV3#iv3_s03) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 10/10 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_AWS.webm`
- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_AWS-GCP.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S03_InfraWorkloads_AddNodeGroup-ViewNodeInfo_KT.webm`

### TC-INFRA-031

**Infra NodeGroup Scale out (Scale Group Size)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S07](Test-Scenarios-IV4#iv4_s07) Infra NodeGroup Scale (Scale Group Size) out |
| spec | [IV4_S07](Test-Specs-IV4#iv4_s07) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S07_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `results-v07/iv4infra/v07_IV4_S07_Azure_scaleout_g2b.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S07_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S07_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S07_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S07_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S07_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S07_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S07_KT.webm`

### TC-INFRA-032

**Scale Policy 등록 → 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S08](Test-Scenarios-IV4#iv4_s08) Scale Policy 등록 → 확인 |
| spec | [IV4_S08](Test-Specs-IV4#iv4_s08) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_AWS.webm`
- **Azure** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_GCP.webm`
- **Tencent** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_NCP.webm`
- **IBM** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_IBM.webm`
- **KT** ✅ PASS (2026-10-26) · 녹화 `v07_IV4_S08_KT.webm`

### TC-INFRA-033

**K8s Cluster → NodeGroup → node 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S21](Test-Scenarios-IV3#iv3_s21) K8s 목록에서 Cluster 선택 → NodeGroup 선택 → node 확인 |
| spec | [IV3_S21](Test-Specs-IV3#iv3_s21) |
| v0.6 TC-ID | TC-INFRA-K8S-04 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S21_K8sWorkloads_SelectCluster-NodeGroup-ViewNode_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-19)

### TC-INFRA-034

**K8s NodeGroup 추가 (Cluster Active 상태)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S20](Test-Scenarios-IV3#iv3_s20) K8s NodeGroup 추가 요청 → Creating 확인 (타입 A, Cluster Active 상태에서 시작) |
| spec | [IV3_S20](Test-Specs-IV3#iv3_s20) |
| v0.6 TC-ID | TC-INFRA-K8S-03 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S20_K8sWorkloads_AddNodeGroup-Creating_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-19)

### TC-INFRA-035

**K8s NodeGroup Scale out (1→2)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S02](Test-Scenarios-IV4#iv4_s02) [K8s] K8s NodeGroup(K8s node) Scale out (1→2)  ※ Scale in 은 IV4_S16, Infra NodeGroup scale 은 IV4_S07 |
| spec | [IV4_S02](Test-Specs-IV4#iv4_s02) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ❌ FAIL · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `results-v07/iv4k8s/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_AWS.webm / 이전: results/v07/recordings/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `results-v07/iv5c/v07_TC-INFRA-035_K8sWorkloads_EditScaling-ScaleOut_Azure_run1-0926.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `results-v07/iv4k8s/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `results-v07/iv4infra/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `results-v07/iv4c/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-21) · 녹화 `results-v07/iv5b/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-27) · 녹화 `results-v07/iv5d/v07_TC-INFRA-035_K8sWorkloads_EditScaling-ScaleOut_NCP.webm`
- **IBM** ❌ FAIL (2026-10-20) · 녹화 `results-v07/iv5d/v07_IV4_S02_K8sWorkloads_EditScaling-ScaleOut_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-12)

### TC-INFRA-036

**K8s NodeGroup Scale in (2→1)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S16](Test-Scenarios-IV4#iv4_s16) [K8s] K8s NodeGroup(K8s node) Scale in (2→1)  (IV4_S02 Scale out 의 후속) |
| spec | [IV4_S16](Test-Specs-IV4#iv4_s16) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ❌ FAIL · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-21) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-27) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_NCP.webm`
- **IBM** ❌ FAIL (2026-10-27) · 녹화 `v07_IV4_S16_K8sWorkloads_EditScaling-ScaleIn_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-12)

### TC-INFRA-037

**kubectl 접속 정보 획득 (kubeconfig / token)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S19](Test-Scenarios-IV4#iv4_s19) [K8s] kubectl 접속 정보 획득 (kubeconfig / token) |
| spec | [IV4_S19](Test-Specs-IV4#iv4_s19) |
| v0.6 TC-ID | TC-INFRA-K8S-05 |
| 판정 · 커버리지 | ✅ PASS · 2/2 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S19_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S19_GCP.webm`

### TC-INFRA-038

**kubectl 로 앱 배포**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S20](Test-Scenarios-IV4#iv4_s20) [K8s] kubectl 로 앱 배포 |
| spec | [IV4_S20](Test-Specs-IV4#iv4_s20) |
| v0.6 TC-ID | TC-INFRA-K8S-06 |
| 판정 · 커버리지 | ✅ PASS · 2/2 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S20_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S20_GCP.webm`

### TC-INFRA-039

**Infra 상세에서 Data Disk attach / detach**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S04](Test-Scenarios-IV3#iv3_s04) Disk attach/detach: Infra 상세에서 |
| spec | [IV3_S04](Test-Specs-IV3#iv3_s04) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S04_InfraWorkloads_CreateDisk-AttachDisk-DetachDisk_KT.webm`

### TC-INFRA-040

**Disks 화면 action item 에서 Data Disk attach**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S05](Test-Scenarios-IV3#iv3_s05) Disk attach/detach: Disks 화면 action item에서 |
| spec | [IV3_S05](Test-Specs-IV3#iv3_s05) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S05_Disks_Create-AttachDisk-DetachDisk_KT.webm`

### TC-INFRA-041

**Data Disk attach (AttachDisk)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S15](Test-Scenarios-IV3#iv3_s15) Data Disk attach (AttachDisk) |
| spec | [IV3_S15](Test-Specs-IV3#iv3_s15) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S15_InfraWorkloads_AttachDisk_KT.webm`

### TC-INFRA-042

**Data Disk attach — Create New (node 와 같은 AZ 에 새 disk)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S25](Test-Scenarios-IV3#iv3_s25) Data Disk attach — Create New (node 와 같은 AZ 에 새 disk 생성 후 attach) |
| spec | [IV3_S25](Test-Specs-IV3#iv3_s25) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S25_InfraWorkloads_AttachDiskCreateNew_KT.webm`

### TC-INFRA-043

**Data Disk detach (DetachDisk)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S16](Test-Scenarios-IV3#iv3_s16) Data Disk detach (DetachDisk) |
| spec | [IV3_S16](Test-Specs-IV3#iv3_s16) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_AWS.webm`
- **Azure** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S16_InfraWorkloads_DetachDisk_KT.webm`

### TC-INFRA-044

**Disks 상세에서 Data Disk Detach**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S30](Test-Scenarios-IV3#iv3_s30) Disks 화면에서 Data Disk Detach (Data Disk Detail 의 Detach) |
| spec | [IV3_S30](Test-Specs-IV3#iv3_s30) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S30_Disks_DetachFromDetail_AWS.webm`

### TC-INFRA-045

**NLB 생성 → 실행 중인 여러 Infra 할당**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / NLB |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S07](Test-Scenarios-IV3#iv3_s07) NLB 생성 → 같은 Infra 의 NodeGroup node 할당 |
| spec | [IV3_S07](Test-Specs-IV3#iv3_s07) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_AWS.webm`
- **Azure** ✅ PASS (2026-10-28) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_GCP.webm`
- **Tencent** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_Tencent.webm`
- **NHN Cloud** ❌ FAIL (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_NHNCloud.webm`
- **NCP** ❌ FAIL (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_NCP.webm`
- **IBM** ✅ PASS (2026-10-19) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_IBM.webm`
- **KT** ✅ PASS (2026-10-30) · 녹화 `v07_IV3_S07_NLB_Create-AssignInfra_KT.webm`

### TC-INFRA-046

**NLB Edit: 대상 node 할당 해제 / 재할당**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / NLB |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S29](Test-Scenarios-IV3#iv3_s29) NLB Edit: NLB 대상 node 할당 해제 / 재할당 |
| spec | [IV3_S29](Test-Specs-IV3#iv3_s29) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S29_NLB_EditAssignNodes_AWS.webm`

### TC-INFRA-047

**Infra 에서 Custom Image 생성 → MyImages 목록 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Custom Image |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S06](Test-Scenarios-IV3#iv3_s06) Infra에서 Custom Image 생성 → MyImages 목록 표시 |
| spec | [IV3_S06](Test-Specs-IV3#iv3_s06) |
| v0.6 TC-ID | TC-INFRA-IMG-02 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_IBM.webm`
- **KT** ✅ PASS (2026-10-16) · 녹화 `v07_IV3_S06_InfraWorkloads_CreateMyImage_KT.webm`

### TC-INFRA-048

**Infra 상세(nodegroup·node) 확인 → Node Reboot**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S01](Test-Scenarios-IV4#iv4_s01) Infra Node 라이프사이클 ①: 상세(nodegroup·node) 확인 → Node Reboot |
| spec | [IV4_S01](Test-Specs-IV4#iv4_s01) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S01_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S01_KT.webm`

### TC-INFRA-049

**멀티 CSP Infra: nodegroup별 CSP 확인 → Node Reboot**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S03](Test-Scenarios-IV4#iv4_s03) 멀티 CSP Infra 제어: nodegroup별 CSP 확인 → Node reboot |
| spec | [IV4_S03](Test-Specs-IV4#iv4_s03) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S03.webm`

### TC-INFRA-050

**Infra Node Suspend → Suspended 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S04](Test-Scenarios-IV4#iv4_s04) [Infra] Infra Node 라이프사이클 ②-1: Suspend → Suspended 확인  (Resume 은 IV4_S15) |
| spec | [IV4_S04](Test-Specs-IV4#iv4_s04) |
| v0.6 TC-ID | TC-INFRA-LC-01 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S04_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S04_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S04_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S04_KT.webm`

### TC-INFRA-051

**Infra Node Resume → Running 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S15](Test-Scenarios-IV4#iv4_s15) [Infra] Infra Node 라이프사이클 ②-2: Resume → Running 확인  (IV4_S04 Suspend 의 후속) |
| spec | [IV4_S15](Test-Specs-IV4#iv4_s15) |
| v0.6 TC-ID | TC-INFRA-LC-01 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S15_InfraWorkloads_NodeResume_KT.webm`

### TC-INFRA-052

**Infra 전체 중지 (테스트 종료·비용 방지)**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S05](Test-Scenarios-IV4#iv4_s05) CSP 테스트 종료: Infra 전체 중지 (비용 방지, 녹화 선택) |
| spec | [IV4_S05](Test-Specs-IV4#iv4_s05) |
| v0.6 TC-ID | TC-INFRA-LC-01 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_IBM.webm`
- **KT** ✅ PASS (2026-10-16) · 녹화 `v07_IV4_S05_KT.webm`

### TC-INFRA-053

**Infra Node Terminate**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S09](Test-Scenarios-IV4#iv4_s09) Infra Node 라이프사이클 ③: Node Terminate |
| spec | [IV4_S09](Test-Specs-IV4#iv4_s09) |
| v0.6 TC-ID | TC-INFRA-LC-02 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S09_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S09_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S09_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S09_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S09_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S09_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S09_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S09_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S09_KT.webm`

### TC-INFRA-054

**Terminated Node Delete**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S10](Test-Scenarios-IV4#iv4_s10) Infra Node 라이프사이클 ④: Terminated Node Delete |
| spec | [IV4_S10](Test-Specs-IV4#iv4_s10) |
| v0.6 TC-ID | TC-INFRA-LC-02 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S10_AWS.webm`
- **Azure** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S10_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S10_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S10_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S10_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S10_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S10_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S10_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S10_KT.webm`

### TC-INFRA-055

**NodeGroup 삭제 (nodegroup 내 node 전체 삭제)**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S11](Test-Scenarios-IV4#iv4_s11) NodeGroup 삭제 (nodegroup 내 node 전체 삭제) |
| spec | [IV4_S11](Test-Specs-IV4#iv4_s11) |
| v0.6 TC-ID | TC-INFRA-LC-02 |
| 판정 · 커버리지 | ✅ PASS · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV4_S11_AWS.webm`
- **Azure** ✅ PASS (2026-10-28) · 녹화 `results-v07/azng/v07_TC-INFRA-055_Azure_ngdelete_g2b.webm`
- **Alibaba** ✅ PASS (2026-10-19) · 녹화 `v07_IV4_S11_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S11_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S11_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S11_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S11_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S11_IBM.webm`
- **KT** ✅ PASS (2026-10-14) · 녹화 `v07_IV4_S11_KT.webm`

### TC-INFRA-056

**멀티 CSP Infra 삭제 (자원 잔존 없음 확인)**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / Infra |
| 유형 | 정상 |
| 테스트 시나리오 | [CL_S02](Test-Scenarios-CL#cl_s02) 멀티 CSP Infra mc10 삭제 (비용 방지, 녹화 선택) |
| spec | [CL_S02](Test-Specs-CL#cl_s02) |
| v0.6 TC-ID | TC-INFRA-LC-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_CL_S02.webm`

### TC-INFRA-057

**K8s NodeGroup 삭제 요청 → Deleting 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S13](Test-Scenarios-IV4#iv4_s13) K8s NodeGroup 삭제 요청 → Deleting 확인 |
| spec | [IV4_S13](Test-Specs-IV4#iv4_s13) |
| v0.6 TC-ID | TC-INFRA-K8S-07 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S13_K8sWorkloads_DeleteNodeGroup-Deleting_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-12)

### TC-INFRA-058

**K8s NodeGroup 삭제 완료 확인 (목록/상세에서 제거)**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV4_S14](Test-Scenarios-IV4#iv4_s14) K8s NodeGroup 삭제 완료 확인 (목록/상세에서 NodeGroup 제거) |
| spec | [IV4_S14](Test-Specs-IV4#iv4_s14) |
| v0.6 TC-ID | TC-INFRA-K8S-07 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_GCP.webm`
- **Tencent** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_IV4_S14_K8sWorkloads_CheckNodeGroupDeleted_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-12)

### TC-INFRA-059

**K8s 클러스터 삭제 (테스트 자원 정리)**

| 항목 | 내용 |
|---|---|
| 분류 | C7 운용 중 서비스 관리2 / VM/K8s 인프라 라이프 사이클 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [CL_S01](Test-Scenarios-CL#cl_s01) CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택) |
| spec | [CL_S01](Test-Specs-CL#cl_s01) |
| v0.6 TC-ID | TC-INFRA-K8S-08, TC-INFRA-LC-02 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_CL_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-27) · 녹화 `v07_CL_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-06) · 녹화 `v07_CL_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_CL_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `v07_CL_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `v07_CL_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-27) · 녹화 `v07_CL_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-20) · 녹화 `v07_CL_S01_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-27)

### TC-INFRA-060

**Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S31](Test-Scenarios-IV3#iv3_s31) Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부 (예상실패) |
| spec | [IV3_S31](Test-Specs-IV3#iv3_s31) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S31_InfraWorkloads_AttachDisk-AZMismatch_AWS_NG.webm`

### TC-INFRA-061

**NLB 삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / NLB |
| 유형 | 정상 |
| 테스트 시나리오 | [IV3_S32](Test-Scenarios-IV3#iv3_s32) NLB 삭제 |
| spec | [IV3_S32](Test-Specs-IV3#iv3_s32) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV3_S32_NLB_Delete_AWS.webm`

### TC-INFRA-062

**Disks 화면 action item 에서 Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 인프라 자원 운용 / Data Disk |
| 유형 | 예외 |
| 테스트 시나리오 | [IV3_S47](Test-Scenarios-IV3#iv3_s47) Disks 화면 action item 에서 Data Disk attach — disk 와 node 의 AZ 가 다를 때 거부 (예상실패) |
| spec | [IV3_S47](Test-Specs-IV3#iv3_s47) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV3_S47_Disks_AttachDisk-AZMismatch_AWS_NG.webm`

### TC-INFRA-065

**원격 명령 실행 — 사용자 토큰 확인 결과에 따른 화면 표시 (정상·401 재시도·401 계속·503·갱신 실패)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV4_S21](Test-Scenarios-IV4#iv4_s21) 원격 명령 실행 — 사용자 토큰 확인 결과에 따른 화면 표시 [로컬 가짜 서버]: 정상·401 재시도·401 계속·503·갱신 실패 |
| spec | [IV4_S21](Test-Specs-IV4#iv4_s21) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-11-30) · 녹화 `~/mcmp-e2e-web124/results/web124/recordings/web124_TC-INFRA-065.webm`

### TC-INFRA-066

**파일 업로드 — 사용자 토큰 확인 결과에 따른 화면 표시 (정상·401 재시도·401 계속·503·갱신 실패)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 서비스 확인 및 확장 / Infra |
| 유형 | 예외 |
| 테스트 시나리오 | [IV4_S22](Test-Scenarios-IV4#iv4_s22) 파일 업로드 — 사용자 토큰 확인 결과에 따른 화면 표시 [로컬 가짜 서버]: 정상·401 재시도·401 계속·503·갱신 실패 |
| spec | [IV4_S22](Test-Specs-IV4#iv4_s22) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-11-30) · 녹화 `~/mcmp-e2e-web124/results/web124/recordings/web124_TC-INFRA-066.webm`
