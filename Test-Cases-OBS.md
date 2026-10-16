# Test Cases — mc-observability (TC-OBS)

> 생성: 2026-10-16 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 34개 · 테스트 시나리오 있음 34 · ✅ PASS 26 · ❌ FAIL 6 · 🚧 BLOCKED 1 · ⏭️ SKIP 1

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| [TC-OBS-001](#tc-obs-001) | Infra node Monitoring Agent 설치 | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S01](Test-Scenarios-IV7#iv7_s01) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| [TC-OBS-002](#tc-obs-002) | Infra node Log Agent 설치 (Monitoring Agent 상태 변화 없음) | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S03](Test-Scenarios-IV7#iv7_s03) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| [TC-OBS-003](#tc-obs-003) | Infra node Monitoring Agent + Log Agent 동시 설치 | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S05](Test-Scenarios-IV7#iv7_s05) | ✅ PASS | 8/9 | ✅ 8건 · 🚧 KT |
| [TC-OBS-004](#tc-obs-004) | K8s node Monitoring Agent 설치 | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S02](Test-Scenarios-IV7#iv7_s02) | ✅ PASS | 2/9 | ✅ AWS, GCP · ⏭️ 7건 |
| [TC-OBS-005](#tc-obs-005) | K8s node Log Agent 설치 (Monitoring Agent 상태 변화 없음) | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S04](Test-Scenarios-IV7#iv7_s04) | ✅ PASS | 2/9 | ✅ AWS, GCP · ⏭️ 7건 |
| [TC-OBS-006](#tc-obs-006) | K8s node Monitoring Agent + Log Agent 동시 설치 | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S06](Test-Scenarios-IV7#iv7_s06) | ❌ FAIL | 2/9 | ✅ AWS · ❌ GCP · ⏭️ 7건 |
| [TC-OBS-007](#tc-obs-007) | 모니터링 플러그인(item) 등록 (Monitoring Agent) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | [IV7_S07](Test-Scenarios-IV7#iv7_s07) | ❌ FAIL | 1/1 | ❌ 공통 |
| [TC-OBS-008](#tc-obs-008) | Monitoring Agent 제거 (Uninstall) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | [IV7_S08](Test-Scenarios-IV7#iv7_s08) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-009](#tc-obs-009) | Log Agent 제거 (Uninstall) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | [IV7_S09](Test-Scenarios-IV7#iv7_s09) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-010](#tc-obs-010) | Trigger Policy 생성/목록/삭제 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | [IV7_S10](Test-Scenarios-IV7#iv7_s10) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-011](#tc-obs-011) | 정책 ↔ Node/Infra 연결 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | [IV7_S11](Test-Scenarios-IV7#iv7_s11) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-012](#tc-obs-012) | 알림 채널 설정 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | [IV7_S12](Test-Scenarios-IV7#iv7_s12) | ⏭️ SKIP | 0/1 | ⏭️ 공통 |
| [TC-OBS-013](#tc-obs-013) | Trigger / Notification History | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | [IV7_S13](Test-Scenarios-IV7#iv7_s13) | 🚧 BLOCKED | 0/1 | 🚧 공통 |
| [TC-OBS-014](#tc-obs-014) | NS 목록 조회 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S14](Test-Scenarios-IV7#iv7_s14) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-015](#tc-obs-015) | NS 선택 → Infra 목록 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S15](Test-Scenarios-IV7#iv7_s15) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-016](#tc-obs-016) | Infra 선택 → Node 목록 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S16](Test-Scenarios-IV7#iv7_s16) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-017](#tc-obs-017) | 모니터링 화면 진입 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S17](Test-Scenarios-IV7#iv7_s17) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-018](#tc-obs-018) | 콘솔 iframe 모니터링 진입 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S18](Test-Scenarios-IV7#iv7_s18) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-019](#tc-obs-019) | Agent 기반 시계열 메트릭 (InfluxDB) | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S19](Test-Scenarios-IV7#iv7_s19) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-020](#tc-obs-020) | CSP API 메트릭 (cb-spider) | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S20](Test-Scenarios-IV7#iv7_s20) | ✅ PASS | 1/1 | ✅ AWS |
| [TC-OBS-021](#tc-obs-021) | Infra / NS 레벨 오버뷰 | 정상 | C6 모니터링 / NS·Infra·Node | [IV7_S21](Test-Scenarios-IV7#iv7_s21) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-022](#tc-obs-022) | K8s Cluster 노드 메트릭 | 정상 | C6 모니터링 / K8s | [IV7_S22](Test-Scenarios-IV7#iv7_s22) | ✅ PASS | 2/2 | ✅ AWS, GCP |
| [TC-OBS-023](#tc-obs-023) | Anomaly Detection 설정 | 정상 | C6 인사이트 / 이상 탐지·예측 | [IV7_S23](Test-Scenarios-IV7#iv7_s23) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-024](#tc-obs-024) | Anomaly History 조회 | 정상 | C6 인사이트 / 이상 탐지·예측 | [IV7_S24](Test-Scenarios-IV7#iv7_s24) | ❌ FAIL | 1/1 | ❌ 공통 |
| [TC-OBS-025](#tc-obs-025) | Prediction (예측) | 정상 | C6 인사이트 / 이상 탐지·예측 | [IV7_S25](Test-Scenarios-IV7#iv7_s25) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-026](#tc-obs-026) | Loki 라벨 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S26](Test-Scenarios-IV7#iv7_s26) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-027](#tc-obs-027) | Loki LogQL 키워드 검색 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S27](Test-Scenarios-IV7#iv7_s27) | ❌ FAIL | 1/1 | ❌ 공통 |
| [TC-OBS-028](#tc-obs-028) | manager trace 조회 (Tempo) | 정상 | C6 트레이싱/로깅 / 트레이싱 | [IV7_S28](Test-Scenarios-IV7#iv7_s28) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-029](#tc-obs-029) | Grafana Explore 트레이싱 | 정상 | C6 트레이싱/로깅 / 트레이싱 | [IV7_S29](Test-Scenarios-IV7#iv7_s29) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-030](#tc-obs-030) | Grafana 임베드 | 정상 | C6 트레이싱/로깅 / 트레이싱 | [IV7_S30](Test-Scenarios-IV7#iv7_s30) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-031](#tc-obs-031) | Infra / NS 레벨 키워드 없이 전체 로그 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S31](Test-Scenarios-IV7#iv7_s31) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-032](#tc-obs-032) | Infra / NS 레벨 키워드 기반 로그 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S32](Test-Scenarios-IV7#iv7_s32) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-033](#tc-obs-033) | K8s Cluster 키워드 없이 전체 로그 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S33](Test-Scenarios-IV7#iv7_s33) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-OBS-034](#tc-obs-034) | K8s Cluster 키워드 기반 로그 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | [IV7_S34](Test-Scenarios-IV7#iv7_s34) | ✅ PASS | 1/1 | ✅ 공통 |

## 상세 (테스트 시나리오가 있는 TC)

### TC-OBS-001

**Infra node Monitoring Agent 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — Infra node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S01](Test-Scenarios-IV7#iv7_s01) [Infra] Monitoring: Monitoring Agent 설치 |
| spec | [IV7_S01](Test-Specs-IV7#iv7_s01) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-01, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV7_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S01_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV7_S01_KT.webm`

### TC-OBS-002

**Infra node Log Agent 설치 (Monitoring Agent 상태 변화 없음)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — Infra node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S03](Test-Scenarios-IV7#iv7_s03) [Infra] Monitoring: Log Agent 설치 |
| spec | [IV7_S03](Test-Specs-IV7#iv7_s03) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_KT.webm`

### TC-OBS-003

**Infra node Monitoring Agent + Log Agent 동시 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — Infra node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S05](Test-Scenarios-IV7#iv7_s05) [Infra] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 |
| spec | [IV7_S05](Test-Specs-IV7#iv7_s05) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-01, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_AWS.webm`
- **Azure** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_GCP.webm`
- **Tencent** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_NCP.webm`
- **IBM** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_IBM.webm`
- **KT** 🚧 BLOCKED (2026-10-16)

### TC-OBS-004

**K8s node Monitoring Agent 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S02](Test-Scenarios-IV7#iv7_s02) [K8s] Monitoring: Monitoring Agent 설치 |
| spec | [IV7_S02](Test-Specs-IV7#iv7_s02) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S02_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-16)
- **Alibaba** ⏭️ SKIP (2026-10-16)
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S02_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-16)
- **NHN Cloud** ⏭️ SKIP (2026-10-16)
- **NCP** ⏭️ SKIP (2026-10-16)
- **IBM** ⏭️ SKIP (2026-10-16)
- **KT** ⏭️ SKIP (2026-10-16)

### TC-OBS-005

**K8s node Log Agent 설치 (Monitoring Agent 상태 변화 없음)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S04](Test-Scenarios-IV7#iv7_s04) [K8s] Monitoring: Log Agent 설치 |
| spec | [IV7_S04](Test-Specs-IV7#iv7_s04) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S04_MonitorConfig_InstallLogAgent_K8s_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-16)
- **Alibaba** ⏭️ SKIP (2026-10-16)
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S04_MonitorConfig_InstallLogAgent_K8s_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-16)
- **NHN Cloud** ⏭️ SKIP (2026-10-16)
- **NCP** ⏭️ SKIP (2026-10-16)
- **IBM** ⏭️ SKIP (2026-10-16)
- **KT** ⏭️ SKIP (2026-10-16)

### TC-OBS-006

**K8s node Monitoring Agent + Log Agent 동시 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S06](Test-Scenarios-IV7#iv7_s06) [K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 |
| spec | [IV7_S06](Test-Specs-IV7#iv7_s06) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ❌ FAIL · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S06_MonitorConfig_InstallBothAgents_K8s_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-16)
- **Alibaba** ⏭️ SKIP (2026-10-16)
- **GCP** ❌ FAIL (2026-10-15) · 녹화 `v07_IV7_S06_MonitorConfig_InstallBothAgents_K8s_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-16)
- **NHN Cloud** ⏭️ SKIP (2026-10-16)
- **NCP** ⏭️ SKIP (2026-10-16)
- **IBM** ⏭️ SKIP (2026-10-16)
- **KT** ⏭️ SKIP (2026-10-16)

### TC-OBS-007

**모니터링 플러그인(item) 등록 (Monitoring Agent)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — 공통 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S07](Test-Scenarios-IV7#iv7_s07) 모니터링 플러그인(item) 등록 (Monitoring Agent) |
| spec | [IV7_S07](Test-Specs-IV7#iv7_s07) |
| v0.6 TC-ID | TC-OBS-AGENT-04 |
| 판정 · 커버리지 | ❌ FAIL · 1/1 |

**Provider 결과 (v07)**

- **공통** ❌ FAIL (2026-10-16) · 녹화 `v07_IV7_S07.webm`

### TC-OBS-008

**Monitoring Agent 제거 (Uninstall)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — 공통 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S08](Test-Scenarios-IV7#iv7_s08) Monitoring Agent 제거 (Uninstall) |
| spec | [IV7_S08](Test-Specs-IV7#iv7_s08) |
| v0.6 TC-ID | TC-OBS-AGENT-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S08.webm`

### TC-OBS-009

**Log Agent 제거 (Uninstall)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — 공통 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S09](Test-Scenarios-IV7#iv7_s09) Log Agent 제거 (Uninstall) |
| spec | [IV7_S09](Test-Specs-IV7#iv7_s09) |
| v0.6 TC-ID | TC-OBS-AGENT-05 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S09.webm`

### TC-OBS-010

**Trigger Policy 생성/목록/삭제**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Trigger·알림 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S10](Test-Scenarios-IV7#iv7_s10) Trigger Policy 생성/목록/삭제 |
| spec | [IV7_S10](Test-Specs-IV7#iv7_s10) |
| v0.6 TC-ID | TC-OBS-TRIG-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S10.webm`

### TC-OBS-011

**정책 ↔ Node/Infra 연결**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Trigger·알림 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S11](Test-Scenarios-IV7#iv7_s11) 정책 ↔ Node/Infra 연결 |
| spec | [IV7_S11](Test-Specs-IV7#iv7_s11) |
| v0.6 TC-ID | TC-OBS-TRIG-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S11.webm`

### TC-OBS-012

**알림 채널 설정**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Trigger·알림 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S12](Test-Scenarios-IV7#iv7_s12) 알림 채널 설정 |
| spec | [IV7_S12](Test-Specs-IV7#iv7_s12) |
| v0.6 TC-ID | TC-OBS-TRIG-03 |
| 판정 · 커버리지 | ⏭️ SKIP · 0/1 |

**Provider 결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-16) · 녹화 `v07_IV7_S12.webm`

### TC-OBS-013

**Trigger / Notification History**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Trigger·알림 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S13](Test-Scenarios-IV7#iv7_s13) Trigger / Notification History |
| spec | [IV7_S13](Test-Specs-IV7#iv7_s13) |
| v0.6 TC-ID | TC-OBS-TRIG-04 |
| 판정 · 커버리지 | 🚧 BLOCKED · 0/1 |

**Provider 결과 (v07)**

- **공통** 🚧 BLOCKED (2026-10-14) · 녹화 `v07_IV7_S13.webm`

### TC-OBS-014

**NS 목록 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S14](Test-Scenarios-IV7#iv7_s14) NS 목록 조회 |
| spec | [IV7_S14](Test-Specs-IV7#iv7_s14) |
| v0.6 TC-ID | TC-OBS-NS-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S14.webm`

### TC-OBS-015

**NS 선택 → Infra 목록**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S15](Test-Scenarios-IV7#iv7_s15) NS 선택 → Infra 목록 |
| spec | [IV7_S15](Test-Specs-IV7#iv7_s15) |
| v0.6 TC-ID | TC-OBS-NS-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S15.webm`

### TC-OBS-016

**Infra 선택 → Node 목록**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S16](Test-Scenarios-IV7#iv7_s16) Infra 선택 → Node 목록 |
| spec | [IV7_S16](Test-Specs-IV7#iv7_s16) |
| v0.6 TC-ID | TC-OBS-NS-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S16.webm`

### TC-OBS-017

**모니터링 화면 진입**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S17](Test-Scenarios-IV7#iv7_s17) 모니터링 화면 진입 |
| spec | [IV7_S17](Test-Specs-IV7#iv7_s17) |
| v0.6 TC-ID | TC-OBS-NS-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S17.webm`

### TC-OBS-018

**콘솔 iframe 모니터링 진입**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S18](Test-Scenarios-IV7#iv7_s18) 콘솔 iframe 모니터링 진입 |
| spec | [IV7_S18](Test-Specs-IV7#iv7_s18) |
| v0.6 TC-ID | TC-OBS-IFRAME-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S18.webm`

### TC-OBS-019

**Agent 기반 시계열 메트릭 (InfluxDB)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S19](Test-Scenarios-IV7#iv7_s19) Agent 기반 시계열 메트릭 (InfluxDB) |
| spec | [IV7_S19](Test-Specs-IV7#iv7_s19) |
| v0.6 TC-ID | TC-OBS-METRIC-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S19.webm`

### TC-OBS-020

**CSP API 메트릭 (cb-spider)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S20](Test-Scenarios-IV7#iv7_s20) CSP API 메트릭 (cb-spider) |
| spec | [IV7_S20](Test-Specs-IV7#iv7_s20) |
| v0.6 TC-ID | TC-OBS-METRIC-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S20_AWS.webm`

### TC-OBS-021

**Infra / NS 레벨 오버뷰**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / NS·Infra·Node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S21](Test-Scenarios-IV7#iv7_s21) Infra / NS 레벨 오버뷰 |
| spec | [IV7_S21](Test-Specs-IV7#iv7_s21) |
| v0.6 TC-ID | TC-OBS-METRIC-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S21.webm`

### TC-OBS-022

**K8s Cluster 노드 메트릭**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S22](Test-Scenarios-IV7#iv7_s22) K8s Cluster 노드 메트릭 |
| spec | [IV7_S22](Test-Specs-IV7#iv7_s22) |
| v0.6 TC-ID | TC-OBS-METRIC-03 |
| 판정 · 커버리지 | ✅ PASS · 2/2 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S22_AWS.webm`
- **GCP** ✅ PASS (2026-10-15)

### TC-OBS-023

**Anomaly Detection 설정**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 인사이트 / 이상 탐지·예측 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S23](Test-Scenarios-IV7#iv7_s23) Anomaly Detection 설정 |
| spec | [IV7_S23](Test-Specs-IV7#iv7_s23) |
| v0.6 TC-ID | TC-OBS-INSIGHT-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S23.webm`

### TC-OBS-024

**Anomaly History 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 인사이트 / 이상 탐지·예측 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S24](Test-Scenarios-IV7#iv7_s24) Anomaly History 조회 |
| spec | [IV7_S24](Test-Specs-IV7#iv7_s24) |
| v0.6 TC-ID | TC-OBS-INSIGHT-02 |
| 판정 · 커버리지 | ❌ FAIL · 1/1 |

**Provider 결과 (v07)**

- **공통** ❌ FAIL (2026-10-14) · 녹화 `v07_IV7_S24.webm`

### TC-OBS-025

**Prediction (예측)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 인사이트 / 이상 탐지·예측 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S25](Test-Scenarios-IV7#iv7_s25) Prediction (예측) |
| spec | [IV7_S25](Test-Specs-IV7#iv7_s25) |
| v0.6 TC-ID | TC-OBS-INSIGHT-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-16) · 녹화 `v07_IV7_S25.webm`

### TC-OBS-026

**Loki 라벨 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S26](Test-Scenarios-IV7#iv7_s26) Loki 라벨 조회 |
| spec | [IV7_S26](Test-Specs-IV7#iv7_s26) |
| v0.6 TC-ID | TC-OBS-LOG-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S26.webm`

### TC-OBS-027

**Loki LogQL 키워드 검색**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S27](Test-Scenarios-IV7#iv7_s27) Loki LogQL 키워드 검색 |
| spec | [IV7_S27](Test-Specs-IV7#iv7_s27) |
| v0.6 TC-ID | TC-OBS-LOG-02 |
| 판정 · 커버리지 | ❌ FAIL · 1/1 |

**Provider 결과 (v07)**

- **공통** ❌ FAIL (2026-10-14) · 녹화 `v07_IV7_S27.webm`

### TC-OBS-028

**manager trace 조회 (Tempo)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 트레이싱 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S28](Test-Scenarios-IV7#iv7_s28) manager trace 조회 (Tempo) |
| spec | [IV7_S28](Test-Specs-IV7#iv7_s28) |
| v0.6 TC-ID | TC-OBS-TRACE-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S28.webm`

### TC-OBS-029

**Grafana Explore 트레이싱**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 트레이싱 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S29](Test-Scenarios-IV7#iv7_s29) Grafana Explore 트레이싱 (Call Sequence) |
| spec | [IV7_S29](Test-Specs-IV7#iv7_s29) |
| v0.6 TC-ID | TC-OBS-TRACE-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S29.webm`

### TC-OBS-030

**Grafana 임베드**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 트레이싱 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S30](Test-Scenarios-IV7#iv7_s30) Grafana 임베드 (Trace 임베드 화면) |
| spec | [IV7_S30](Test-Specs-IV7#iv7_s30) |
| v0.6 TC-ID | TC-OBS-TRACE-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-14) · 녹화 `v07_IV7_S30.webm`

### TC-OBS-031

**Infra / NS 레벨 키워드 없이 전체 로그 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S31](Test-Scenarios-IV7#iv7_s31) Infra / NS 레벨 키워드 없이 전체 로그 조회 |
| spec | [IV7_S31](Test-Specs-IV7#iv7_s31) |
| v0.6 TC-ID | TC-OBS-LOG-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S31.webm`

### TC-OBS-032

**Infra / NS 레벨 키워드 기반 로그 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S32](Test-Scenarios-IV7#iv7_s32) Infra / NS 레벨 키워드 기반 로그 조회 |
| spec | [IV7_S32](Test-Specs-IV7#iv7_s32) |
| v0.6 TC-ID | TC-OBS-LOG-02 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S32.webm`

### TC-OBS-033

**K8s Cluster 키워드 없이 전체 로그 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S33](Test-Scenarios-IV7#iv7_s33) K8s Cluster 키워드 없이 전체 로그 조회 |
| spec | [IV7_S33](Test-Specs-IV7#iv7_s33) |
| v0.6 TC-ID | TC-OBS-LOG-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S33.webm`

### TC-OBS-034

**K8s Cluster 키워드 기반 로그 조회**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 트레이싱/로깅 / 로깅 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S34](Test-Scenarios-IV7#iv7_s34) K8s Cluster 키워드 기반 로그 조회 |
| spec | [IV7_S34](Test-Specs-IV7#iv7_s34) |
| v0.6 TC-ID | TC-OBS-LOG-04 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-15) · 녹화 `v07_IV7_S34.webm`
