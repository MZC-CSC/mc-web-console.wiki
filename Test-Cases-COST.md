# Test Cases — mc-cost-optimizer (TC-COST)

> 생성: 2026-10-14 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 12개 · 테스트 시나리오 있음 6 · ✅ PASS 5 · ⬜ 미실행 1 · 📝 미작성 6

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| [TC-COST-001](#tc-cost-001) | Cost Setup: CSP 탭 설정 상태 확인 (설정 전/후) | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | [IV6_S02](Test-Scenarios-IV6#iv6_s02) | ✅ PASS | 2/9 | ✅ AWS, GCP · ⏭️ 7건 |
| TC-COST-002 | Tumblebug 크레덴셜 설정 (암호화) | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | 미작성 | 📝 미작성 | — |  |
| TC-COST-003 | Tumblebug 초기화 및 MCI 생성 | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | 미작성 | 📝 미작성 | — |  |
| TC-COST-004 | 메트릭 수집 주기 설정 (1시간) | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | 미작성 | 📝 미작성 | — |  |
| TC-COST-005 | 알림 채널 설정 (Gmail / Slack) | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | 미작성 | 📝 미작성 | — |  |
| TC-COST-006 | LLM 채널 설정 (Gemini) | 정상 | C9 클라우드 비용(사용량) 확인 / Test를 위한 설정 | 미작성 | 📝 미작성 | — |  |
| [TC-COST-007](#tc-cost-007) | Cost Analysis: Infra/K8s 비용 항목 확인 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | [IV6_S01](Test-Scenarios-IV6#iv6_s01) | ⬜ 미실행 | 0/9 | ⏭️ 7건 · ⬜ AWS, GCP |
| [TC-COST-008](#tc-cost-008) | Billing Report: Base Info·Monthly Overview·Invoices 표시 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | [IV6_S03](Test-Scenarios-IV6#iv6_s03) | ✅ PASS | 2/9 | ✅ AWS, GCP · ⏭️ 7건 |
| [TC-COST-009](#tc-cost-009) | Dash Board(Home): Billing Summary·Top 5 Services 표시 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | [IV6_S04](Test-Scenarios-IV6#iv6_s04) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-COST-010](#tc-cost-010) | Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | [IV6_S05](Test-Scenarios-IV6#iv6_s05) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-COST-011](#tc-cost-011) | Alarm: Resource Recommendation 인스턴스 목록 표시 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | [IV6_S06](Test-Scenarios-IV6#iv6_s06) | ✅ PASS | 1/1 | ✅ 공통 |
| TC-COST-012 | 덤프데이터를 통한 화면 확인 및 최적화 알람 수신 | 정상 | C9 클라우드 비용(사용량) 확인 / Operation | 미작성 | 📝 미작성 | — |  |

## 상세 (테스트 시나리오가 있는 TC)

### TC-COST-001

**Cost Setup: CSP 탭 설정 상태 확인 (설정 전/후)**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Test를 위한 설정 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S02](Test-Scenarios-IV6#iv6_s02) Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) |
| spec | [IV6_S02](Test-Specs-IV6#iv6_s02) |
| v0.6 TC-ID | TC-COSTOPT-INIT-01 |
| 판정 · 커버리지 | ✅ PASS · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ⏭️ SKIP
- **GCP** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_GCP.webm`
- **Tencent** ⏭️ SKIP
- **NHN Cloud** ⏭️ SKIP
- **NCP** ⏭️ SKIP
- **IBM** ⏭️ SKIP
- **KT** ⏭️ SKIP (2026-10-08) · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_KT.webm`

### TC-COST-007

**Cost Analysis: Infra/K8s 비용 항목 확인**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Operation |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S01](Test-Scenarios-IV6#iv6_s01) Cost Analysis: Infra/K8s 비용 항목 확인 |
| spec | [IV6_S01](Test-Specs-IV6#iv6_s01) (stub) |
| v0.6 TC-ID | TC-COSTOPT-OPER-01 |
| 판정 · 커버리지 | ⬜ 미실행 · 0/9 |

**Provider 결과 (v07)**

- **AWS** ⬜ 미실행
- **Azure** ⏭️ SKIP (2026-10-07)
- **Alibaba** ⏭️ SKIP (2026-10-07)
- **GCP** ⬜ 미실행
- **Tencent** ⏭️ SKIP (2026-10-07)
- **NHN Cloud** ⏭️ SKIP (2026-10-07)
- **NCP** ⏭️ SKIP (2026-10-07)
- **IBM** ⏭️ SKIP (2026-10-07)
- **KT** ⏭️ SKIP (2026-10-08)

### TC-COST-008

**Billing Report: Base Info·Monthly Overview·Invoices 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Operation |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S03](Test-Scenarios-IV6#iv6_s03) Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 |
| spec | [IV6_S03](Test-Specs-IV6#iv6_s03) |
| v0.6 TC-ID | TC-COSTOPT-OPER-01 |
| 판정 · 커버리지 | ✅ PASS · 2/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ⏭️ SKIP
- **GCP** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_GCP.webm`
- **Tencent** ⏭️ SKIP
- **NHN Cloud** ⏭️ SKIP
- **NCP** ⏭️ SKIP
- **IBM** ⏭️ SKIP
- **KT** ⏭️ SKIP (2026-10-08) · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_KT.webm`

### TC-COST-009

**Dash Board(Home): Billing Summary·Top 5 Services 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Operation |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S04](Test-Scenarios-IV6#iv6_s04) Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 |
| spec | [IV6_S04](Test-Specs-IV6#iv6_s04) |
| v0.6 TC-ID | TC-COSTOPT-OPER-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S04_CostDashboard_Home.webm`

### TC-COST-010

**Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Operation |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S05](Test-Scenarios-IV6#iv6_s05) Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 |
| spec | [IV6_S05](Test-Specs-IV6#iv6_s05) |
| v0.6 TC-ID | TC-COSTOPT-OPER-01 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S05_Budget_View.webm`

### TC-COST-011

**Alarm: Resource Recommendation 인스턴스 목록 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C9 클라우드 비용 확인 / 클라우드 비용(사용량) 확인 / Operation |
| 유형 | 정상 |
| 테스트 시나리오 | [IV6_S06](Test-Scenarios-IV6#iv6_s06) Alarm: Resource Recommendation 인스턴스 목록 표시 확인 |
| spec | [IV6_S06](Test-Specs-IV6#iv6_s06) |
| v0.6 TC-ID | TC-COSTOPT-OPER-03 |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-07) · 녹화 `v07_IV6_S06_Alarm_ResourceRecommendation.webm`
