# Test Cases — mc-application-manager (TC-APP)

> 생성: 2026-10-13 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 23개 · 테스트 시나리오 있음 8 · ✅ PASS 3 · ❌ FAIL 5 · 📝 미작성 15

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| TC-APP-001 | Repository 목록 조회 | 정상 | C4 애플리케이션 배포 / Repository | 미작성 | 📝 미작성 | — |  |
| TC-APP-002 | Repository 신규 생성 | 정상 | C4 애플리케이션 배포 / Repository | 미작성 | 📝 미작성 | — |  |
| TC-APP-003 | Repository 상세 진입 | 정상 | C4 애플리케이션 배포 / Repository | 미작성 | 📝 미작성 | — |  |
| TC-APP-004 | Repository 컴포넌트 삭제 | 정상 | C4 애플리케이션 배포 / Repository | 미작성 | 📝 미작성 | — |  |
| TC-APP-005 | Repository 삭제 | 정상 | C4 애플리케이션 배포 / Repository | 미작성 | 📝 미작성 | — |  |
| TC-APP-006 | 빌트인 Catalog 목록 표시 | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-007 | Catalog 상세 펼침/접힘 | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-008 | 외부 검색 결과 표시 (DockerHub/ArtifactHub) | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-009 | 외부 검색 결과 업로드 | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-010 | Catalog 신규 등록 (Regist) | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-011 | Catalog 수정 (Edit) | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| TC-APP-012 | Catalog 삭제 (Trash) | 정상 | C4 애플리케이션 배포 / SW Catalog | 미작성 | 📝 미작성 | — |  |
| [TC-APP-013](#tc-app-013) | SW Catalogs 에서 Infra 에 SW 설치 | 정상 | C4 애플리케이션 배포 / VM | [IV5_S01](Test-Scenarios-IV5#iv5_s01) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| [TC-APP-014](#tc-app-014) | Infra 상세 Install SW 버튼으로 SW 설치 | 정상 | C4 애플리케이션 배포 / VM | [IV5_S03](Test-Scenarios-IV5#iv5_s03) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| TC-APP-015 | VM 다중 배포 (Clustering) | 정상 | C4 애플리케이션 배포 / VM | 미작성 | 📝 미작성 | — |  |
| [TC-APP-016](#tc-app-016) | SW Catalogs 에서 K8s 에 SW/workload 배포 (Helm) | 정상 | C4 애플리케이션 배포 / K8s | [IV5_S02](Test-Scenarios-IV5#iv5_s02) | ❌ FAIL | 6/9 | ✅ 5건 · ❌ Tencent · 🚧 NHN Cloud, NCP · ⬜ KT |
| TC-APP-017 | 애플리케이션 배포 상태 목록 갱신 (Refresh) | 정상 | C5 애플리케이션 접속 및 활용 / 공통 | 미작성 | 📝 미작성 | — |  |
| TC-APP-018 | 애플리케이션 Rating 제출 | 정상 | C5 애플리케이션 접속 및 활용 / 공통 | 미작성 | 📝 미작성 | — |  |
| [TC-APP-019](#tc-app-019) | Terminal 로 VM 접속·Docker 확인 (SW 설치 후) | 정상 | C5 애플리케이션 접속 및 활용 / VM | [IV5_S04](Test-Scenarios-IV5#iv5_s04) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| [TC-APP-020](#tc-app-020) | 설치된 SW 호출 확인: Apache·Nginx HTTP 응답 | 정상 | C5 애플리케이션 접속 및 활용 / VM | [IV5_S05](Test-Scenarios-IV5#iv5_s05) | ❌ FAIL | 9/9 | ✅ 8건 · ❌ KT |
| [TC-APP-021](#tc-app-021) | 설치 SW Uninstall → 삭제 확인 (Apache·Nginx) | 정상 | C5 애플리케이션 접속 및 활용 / VM | [IV5_S07](Test-Scenarios-IV5#iv5_s07) | ✅ PASS | 8/9 | ✅ 8건 · 🚧 KT |
| [TC-APP-022](#tc-app-022) | 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod | 정상 | C5 애플리케이션 접속 및 활용 / K8s | [IV5_S06](Test-Scenarios-IV5#iv5_s06) | ✅ PASS | 5/9 | ✅ 5건 · 🚧 Tencent, NHN Cloud, NCP · ⬜ KT |
| [TC-APP-023](#tc-app-023) | Nginx(Helm) Uninstall → 삭제 확인 | 정상 | C5 애플리케이션 접속 및 활용 / K8s | [IV5_S08](Test-Scenarios-IV5#iv5_s08) | ✅ PASS | 5/9 | ✅ 5건 · 🚧 Tencent, NHN Cloud, NCP · ⬜ KT |

## 상세 (테스트 시나리오가 있는 TC)

### TC-APP-013

**SW Catalogs 에서 Infra 에 SW 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / 애플리케이션 배포 / VM |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S01](Test-Scenarios-IV5#iv5_s01) SW Catalogs: Infra에 SW 설치 |
| spec | [IV5_S01](Test-Specs-IV5#iv5_s01) |
| v0.6 TC-ID | TC-APP-DEP-01 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV5_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S01_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV5_S01_KT.webm`

### TC-APP-014

**Infra 상세 Install SW 버튼으로 SW 설치**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / 애플리케이션 배포 / VM |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S03](Test-Scenarios-IV5#iv5_s03) Infra 상세 Install SW 버튼으로 SW 설치 |
| spec | [IV5_S03](Test-Specs-IV5#iv5_s03) |
| v0.6 TC-ID | TC-APP-DEP-01 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV5_S03_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S03_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S03_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV5_S03_KT.webm`

### TC-APP-016

**SW Catalogs 에서 K8s 에 SW/workload 배포 (Helm)**

| 항목 | 내용 |
|---|---|
| 분류 | C4 서비스 생성 및 활용 (WF 미활용) / 애플리케이션 배포 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S02](Test-Scenarios-IV5#iv5_s02) SW Catalogs: K8s에 SW/workload 배포 |
| spec | [IV5_S02](Test-Specs-IV5#iv5_s02) |
| v0.6 TC-ID | TC-APP-DEP-03 |
| 판정 · 커버리지 | ❌ FAIL · 6/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV5_S02_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_GCP.webm`
- **Tencent** ❌ FAIL (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_Tencent.webm`
- **NHN Cloud** 🚧 BLOCKED (2026-10-13)
- **NCP** 🚧 BLOCKED (2026-10-13)
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S02_IBM.webm`
- **KT** ⬜ 미실행

### TC-APP-019

**Terminal 로 VM 접속·Docker 확인 (SW 설치 후)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 애플리케이션 접속 및 활용 / VM |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S04](Test-Scenarios-IV5#iv5_s04) Terminal 로 VM 접속·Docker 확인 (SW 설치 후) |
| spec | [IV5_S04](Test-Specs-IV5#iv5_s04) |
| v0.6 TC-ID | TC-APP-APPS-02, TC-INFRA-SSH-03 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV5_S04_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S04_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S04_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV5_S04_KT.webm`

### TC-APP-020

**설치된 SW 호출 확인: Apache·Nginx HTTP 응답**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 애플리케이션 접속 및 활용 / VM |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S05](Test-Scenarios-IV5#iv5_s05) [Infra] 설치된 SW 호출 확인: Apache(8081)·Nginx(8082) HTTP 응답 |
| spec | [IV5_S05](Test-Specs-IV5#iv5_s05) |
| v0.6 TC-ID | TC-APP-APPS-02 |
| 판정 · 커버리지 | ❌ FAIL · 9/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV5_S05_InfraWorkloads_CallInstalledSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S05_InfraWorkloads_CallInstalledSw_IBM.webm`
- **KT** ❌ FAIL (2026-10-12) · 녹화 `v07_IV5_S05_InfraWorkloads_CallInstalledSw_KT.webm`

### TC-APP-021

**설치 SW Uninstall → 삭제 확인 (Apache·Nginx)**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 애플리케이션 접속 및 활용 / VM |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S07](Test-Scenarios-IV5#iv5_s07) [Infra] 설치 SW Uninstall → 삭제 확인: Apache·Nginx |
| spec | [IV5_S07](Test-Specs-IV5#iv5_s07) |
| v0.6 TC-ID | TC-APP-APPS-03 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV5_S07_AppStatus_UninstallSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_GCP.webm`
- **Tencent** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5c/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_NCP.webm`
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S07_AppStatus_UninstallSw_IBM.webm`
- **KT** 🚧 BLOCKED (2026-10-12)

### TC-APP-022

**설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 애플리케이션 접속 및 활용 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S06](Test-Scenarios-IV5#iv5_s06) [K8s] 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod |
| spec | [IV5_S06](Test-Specs-IV5#iv5_s06) |
| v0.6 TC-ID | TC-APP-APPS-02 |
| 판정 · 커버리지 | ✅ PASS · 5/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV5_S06_AppStatus_CheckK8sSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_GCP.webm`
- **Tencent** 🚧 BLOCKED (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_Tencent.webm`
- **NHN Cloud** 🚧 BLOCKED (2026-10-13)
- **NCP** 🚧 BLOCKED (2026-10-13)
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S06_AppStatus_CheckK8sSw_IBM.webm`
- **KT** ⬜ 미실행

### TC-APP-023

**Nginx(Helm) Uninstall → 삭제 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C5 운용 중 서비스 관리1 / 애플리케이션 접속 및 활용 / K8s |
| 유형 | 정상 |
| 테스트 시나리오 | [IV5_S08](Test-Scenarios-IV5#iv5_s08) [K8s] Nginx(Helm) Uninstall → 삭제 확인 |
| spec | [IV5_S08](Test-Specs-IV5#iv5_s08) |
| v0.6 TC-ID | TC-APP-APPS-03 |
| 판정 · 커버리지 | ✅ PASS · 5/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV5_S08_AppStatus_UninstallK8sSw_AWS.webm`
- **Azure** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_GCP.webm`
- **Tencent** 🚧 BLOCKED (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_Tencent.webm`
- **NHN Cloud** 🚧 BLOCKED (2026-10-13)
- **NCP** 🚧 BLOCKED (2026-10-13)
- **IBM** ✅ PASS (2026-10-13) · 녹화 `WSL ~/mcmp-e2e-iv5b/results/v07/recordings/v07_IV5_S08_AppStatus_UninstallK8sSw_IBM.webm`
- **KT** ⬜ 미실행
