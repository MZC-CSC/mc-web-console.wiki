# Test Cases — mc-observability (TC-OBS)

> 생성: 2026-10-13 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 30개 · 테스트 시나리오 있음 6 · ✅ PASS 4 · ❌ FAIL 2 · 📝 미작성 24

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| [TC-OBS-001](#tc-obs-001) | Infra node Monitoring Agent 설치 | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S01](Test-Scenarios-IV7#iv7_s01) | ❌ FAIL | 2/9 | ✅ AWS · ❌ KT · ⬜ 7건 |
| [TC-OBS-002](#tc-obs-002) | Infra node Log Agent 설치 (Monitoring Agent 상태 변화 없음) | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S03](Test-Scenarios-IV7#iv7_s03) | ❌ FAIL | 2/9 | ✅ AWS · ❌ KT · ⬜ 7건 |
| [TC-OBS-003](#tc-obs-003) | Infra node Monitoring Agent + Log Agent 동시 설치 | 정상 | C6 모니터링 사전 설정 / Agent — Infra node | [IV7_S05](Test-Scenarios-IV7#iv7_s05) | ✅ PASS | 1/9 | ✅ AWS · ⬜ 8건 |
| [TC-OBS-004](#tc-obs-004) | K8s node Monitoring Agent 설치 | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S02](Test-Scenarios-IV7#iv7_s02) | ✅ PASS | 1/9 | ✅ AWS · ⬜ 8건 |
| [TC-OBS-005](#tc-obs-005) | K8s node Log Agent 설치 (Monitoring Agent 상태 변화 없음) | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S04](Test-Scenarios-IV7#iv7_s04) | ✅ PASS | 1/9 | ✅ AWS · ⬜ 8건 |
| [TC-OBS-006](#tc-obs-006) | K8s node Monitoring Agent + Log Agent 동시 설치 | 정상 | C6 모니터링 사전 설정 / Agent — K8s node | [IV7_S06](Test-Scenarios-IV7#iv7_s06) | ✅ PASS | 1/9 | ✅ AWS · ⬜ 8건 |
| TC-OBS-007 | 모니터링 플러그인(item) 등록 (Monitoring Agent) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-008 | Monitoring Agent 제거 (Uninstall) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-009 | Log Agent 제거 (Uninstall) | 정상 | C6 모니터링 사전 설정 / Agent — 공통 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-010 | Trigger Policy 생성/목록/삭제 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-011 | 정책 ↔ Node/Infra 연결 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-012 | 알림 채널 설정 | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-013 | Trigger / Notification History | 정상 | C6 모니터링 사전 설정 / Trigger·알림 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-014 | NS 목록 조회 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-015 | NS 선택 → Infra 목록 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-016 | Infra 선택 → Node 목록 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-017 | 모니터링 화면 진입 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-018 | 콘솔 iframe 모니터링 진입 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-019 | Agent 기반 시계열 메트릭 (InfluxDB) | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-020 | CSP API 메트릭 (cb-spider) | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-021 | Infra / NS 레벨 오버뷰 | 정상 | C6 모니터링 / NS·Infra·Node | 미작성 | 📝 미작성 | — |  |
| TC-OBS-022 | K8s Cluster 노드 메트릭 | 정상 | C6 모니터링 / K8s | 미작성 | 📝 미작성 | — |  |
| TC-OBS-023 | Anomaly Detection 설정 | 정상 | C6 인사이트 / 이상 탐지·예측 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-024 | Anomaly History 조회 | 정상 | C6 인사이트 / 이상 탐지·예측 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-025 | Prediction (예측) | 정상 | C6 인사이트 / 이상 탐지·예측 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-026 | Loki 라벨 조회 | 정상 | C6 트레이싱/로깅 / 로깅 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-027 | Loki LogQL 키워드 검색 | 정상 | C6 트레이싱/로깅 / 로깅 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-028 | manager trace 조회 (Tempo) | 정상 | C6 트레이싱/로깅 / 트레이싱 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-029 | Grafana Explore 트레이싱 | 정상 | C6 트레이싱/로깅 / 트레이싱 | 미작성 | 📝 미작성 | — |  |
| TC-OBS-030 | Grafana 임베드 | 정상 | C6 트레이싱/로깅 / 트레이싱 | 미작성 | 📝 미작성 | — |  |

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
| 판정 · 커버리지 | ❌ FAIL · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV7_S01_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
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
| 판정 · 커버리지 | ❌ FAIL · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S03_MonitorConfig_InstallLogAgent_Infra_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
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
| 판정 · 커버리지 | ✅ PASS · 1/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S05_MonitorConfig_InstallBothAgents_Infra_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행

### TC-OBS-004

**K8s node Monitoring Agent 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S02](Test-Scenarios-IV7#iv7_s02) [K8s] Monitoring: Monitoring Agent 설치 |
| spec | [IV7_S02](Test-Specs-IV7#iv7_s02) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 1/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV7_S02_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행

### TC-OBS-005

**K8s node Log Agent 설치 (Monitoring Agent 상태 변화 없음)**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S04](Test-Scenarios-IV7#iv7_s04) [K8s] Monitoring: Log Agent 설치 |
| spec | [IV7_S04](Test-Specs-IV7#iv7_s04) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 1/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S04_MonitorConfig_InstallLogAgent_K8s_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행

### TC-OBS-006

**K8s node Monitoring Agent + Log Agent 동시 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C6 인프라 모니터링/트레이싱/로깅 / 모니터링 사전 설정 / Agent — K8s node |
| 유형 | 정상 |
| 테스트 시나리오 | [IV7_S06](Test-Scenarios-IV7#iv7_s06) [K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 |
| spec | [IV7_S06](Test-Specs-IV7#iv7_s06) |
| v0.6 TC-ID | TC-OBS-AGENT-02, TC-OBS-AGENT-03 |
| 판정 · 커버리지 | ✅ PASS · 1/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-08) · 녹화 `v07_IV7_S06_MonitorConfig_InstallBothAgents_K8s_AWS.webm`
- **Azure** ⬜ 미실행
- **Alibaba** ⬜ 미실행
- **GCP** ⬜ 미실행
- **Tencent** ⬜ 미실행
- **NHN Cloud** ⬜ 미실행
- **NCP** ⬜ 미실행
- **IBM** ⬜ 미실행
- **KT** ⬜ 미실행
