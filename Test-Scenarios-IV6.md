# Test Scenarios — IV6 Cost Analysis

> 생성: 2026-10-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV6_S01](#iv6_s01) | [TC-COST-007](Test-Cases-COST#tc-cost-007) | Cost Analysis: Infra/K8s 비용 항목 확인 | 정상 | ✅ Azure, NCP · ❌ AWS, GCP · ⏭️ 5건 | [IV6_S01](Test-Specs-IV6#iv6_s01) |
| [IV6_S02](#iv6_s02) | [TC-COST-001](Test-Cases-COST#tc-cost-001) | Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) | 정상 | ✅ AWS, GCP · ⏭️ 7건 | [IV6_S02](Test-Specs-IV6#iv6_s02) |
| [IV6_S03](#iv6_s03) | [TC-COST-008](Test-Cases-COST#tc-cost-008) | Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 | 정상 | ✅ AWS, GCP · ⏭️ 7건 | [IV6_S03](Test-Specs-IV6#iv6_s03) |
| [IV6_S04](#iv6_s04) | [TC-COST-009](Test-Cases-COST#tc-cost-009) | Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 | 정상 | ✅ 공통 | [IV6_S04](Test-Specs-IV6#iv6_s04) |
| [IV6_S05](#iv6_s05) | [TC-COST-010](Test-Cases-COST#tc-cost-010) | Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 | 정상 | ✅ 공통 | [IV6_S05](Test-Specs-IV6#iv6_s05) |
| [IV6_S06](#iv6_s06) | [TC-COST-011](Test-Cases-COST#tc-cost-011) | Alarm: Resource Recommendation 인스턴스 목록 표시 확인 | 정상 | ✅ 공통 | [IV6_S06](Test-Specs-IV6#iv6_s06) |
| [IV6_S07](#iv6_s07) | [TC-COST-002](Test-Cases-COST#tc-cost-002) | 비용 수집 결과 화면 반영: NCP | 정상 | ✅ NCP | [IV6_S07](Test-Specs-IV6#iv6_s07) |
| [IV6_S08](#iv6_s08) | [TC-COST-003](Test-Cases-COST#tc-cost-003) | 비용 수집 결과 화면 반영: Azure | 정상 | ✅ Azure | [IV6_S08](Test-Specs-IV6#iv6_s08) |
| [IV6_S09](#iv6_s09) | [TC-COST-004](Test-Cases-COST#tc-cost-004) | 비용 수집 결과 화면 반영: GCP | 정상 | ✅ GCP | [IV6_S09](Test-Specs-IV6#iv6_s09) |
| [IV6_S10](#iv6_s10) | [TC-COST-005](Test-Cases-COST#tc-cost-005) | Alarm: 알림 채널 설정 (Gmail / Slack) | 정상 | ⏭️ 공통 | [IV6_S10](Test-Specs-IV6#iv6_s10) |
| [IV6_S11](#iv6_s11) | [TC-COST-006](Test-Cases-COST#tc-cost-006) | Alarm: LLM 채널 설정 (Gemini) → Recommendation | 정상 | ⏭️ 공통 | [IV6_S11](Test-Specs-IV6#iv6_s11) |
| [IV6_S12](#iv6_s12) | [TC-COST-012](Test-Cases-COST#tc-cost-012) | 덤프 데이터로 화면 확인 및 최적화 알람 수신 | 정상 | ⏭️ 공통 | [IV6_S12](Test-Specs-IV6#iv6_s12) |

## 상세

### IV6_S01

**Cost Analysis: Infra/K8s 비용 항목 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-007](Test-Cases-COST#tc-cost-007) Cost Analysis: Infra/K8s 비용 항목 확인 |
| 화면 | Cost Analysis(iframe) 조회 화면 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra+K8s 존재 (중지 상태 가능, 과금 시차 허용) |
| 자동화 | [IV6_S01](Test-Specs-IV6#iv6_s01) |

**절차**

1.Cost Analysis > Billing Report → Base Info 의 대상 CSP 금액 2.Dash Board Top 5 Services 에 대상 CSP 3.CSP 별 합계 = 당월 합계(Dash Board)

**기대결과**

항목 존재, CSP 집계 일관성(Total = CSP 합계)

**결과 (v07)**

- **AWS** ❌ FAIL (2026-10-16) — [2026-10-16 00:00 재실행, stage 재시작 후] AWS 수집 배치(curCollectJob 00:00:07) 완료에도 Billing Report Base Info Total 0, Dash Board 'No billing data'. Invoice 는 AWS EC2 5건. 원인: cost-optimizer-be 비용 요약 조회가 Table 'cost.azure_cost_resource_daily' doesn't exist 로 실패(10분 334회) — CSP 하나의 테이블 부재로 … · 녹화 `v07_IV6_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-14) — v07 PASS(41s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 2.5941 / NCP 0.0643 \| 화면 Total 3.39 USD \| 당월(Dash Board) 0.8299 USD / [judge] AZURE 0.43087107142857145 USD, Top5 포함, Invoice 1건, CSP 합계 3.3855 = Base Info Total 3.39 · 녹화 `v07_IV6_S01_Azure.webm`
- **Alibaba** ⏭️ SKIP (2026-10-14) — v07 SKIP(1s, 재실행 2026-10-14 오후): [skip] Alibaba: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP) · 녹화 `v07_IV6_S01_Alibaba.webm`
- **GCP** ❌ FAIL (2026-10-16) — [2026-10-16 00:00 재실행, stage 재시작 후] Base Info Total 0, GCP 항목 없음(GCP 수집 09:20 전). 원인 AWS 와 같음: cost-optimizer-be 요약 조회가 azure_cost_resource_daily 부재로 실패(결함 후보). 수집 이후 재확인 예정 / 이전: PASS v07 PASS(40s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 2.5941 / NC… · 녹화 `v07_IV6_S01_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-14) — v07 SKIP(1s, 재실행 2026-10-14 오후): [skip] Tencent: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP) · 녹화 `v07_IV6_S01_Tencent.webm`
- **NHN Cloud** ⏭️ SKIP (2026-10-14) — v07 SKIP(1s, 재실행 2026-10-14 오후): [skip] NHN Cloud: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP) · 녹화 `v07_IV6_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-14) — v07 PASS(39s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 2.5941 / NCP 0.0643 \| 화면 Total 3.39 USD \| 당월(Dash Board) 0.8299 USD / [judge] NCP 0.06428571428571428 USD, Top5 포함, Invoice 1건, CSP 합계 3.3855 = Base Info Total 3.39 · 녹화 `v07_IV6_S01_NCP.webm`
- **IBM** ⏭️ SKIP (2026-10-14) — v07 SKIP(1s, 재실행 2026-10-14 오후): [skip] IBM: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP) · 녹화 `v07_IV6_S01_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-14) — v07 SKIP(1s, 재실행 2026-10-14 오후): [skip] KT: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP) · 녹화 `v07_IV6_S01_KT.webm`

### IV6_S02

**Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-001](Test-Cases-COST#tc-cost-001) Cost Setup: CSP 탭 설정 상태 확인 (설정 전/후) |
| 화면 | Cost Analysis > Billing Report 메뉴 > Cost Setup 모달 > CSP 탭 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV6_S02](Test-Specs-IV6#iv6_s02) |

**절차**

1.Cost Analysis > Billing Report 진입 2.Cost Setup 클릭 → 모달(Cost Setup — AWS …) 3.AWS 탭 선택 4.설정 상태 확인: 설정 완료면 Configured + AWS CUR setup is complete, S3 BUCKET, CUR REPORT 표시(설정 전이면 설정 단계 화면이 다르게 표시됨) 5.Close(Reconfigure 는 누르지 않음)

**기대결과**

AWS 탭에 설정 상태가 표시된다(완료: Configured, S3 Bucket, CUR Report / 미설정: 설정 단계 화면)

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) — v07 PASS(27s, 재실행 2026-10-14 오후): [cost-setup-state] Cost Setup — AWS Complete AWS ✓ GCP Configured AWS CUR setup is complete. S3 BUCKET mcmp-costopti-cur-<ACCOUNT_ID> CUR REPORT mcmp-costopti Close Reconfigure · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-14) — v07 SKIP(28s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_Azure.webm`
- **Alibaba** ⏭️ SKIP (2026-10-14) — v07 SKIP(30s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-14) — v07 PASS(27s, 재실행 2026-10-14 오후): [cost-setup-state] GCP Setup — Waiting for Table AWS GCP ● ✓ Dataset ✓ Billing Export 3 Table Detection Dataset mcmp_billing_export Change ⏳ Waiting for billing table GCP will automatically create the table within 3 days after billing export is … · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-14) — v07 SKIP(27s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_Tencent.webm`
- **NHN Cloud** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_NHNCloud.webm`
- **NCP** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_NCP.webm`
- **IBM** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-14) — v07 SKIP(27s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_KT.webm`

### IV6_S03

**Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-008](Test-Cases-COST#tc-cost-008) Billing Report: Base Info·Monthly Overview·Invoices 표시 |
| 화면 | Cost Analysis > Billing Report 메뉴 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV6_S03](Test-Specs-IV6#iv6_s03) |

**절차**

1.Cost Analysis > Billing Report 진입 2.Base Info 에 AWS 금액 항목 표시 확인 3.Monthly Overview 차트 범례에 AWS 표시 확인 4.Invoices(CSV/XLS/Archive)·Archive Status 영역 표시 확인

**기대결과**

설정된 AWS 기준으로 Base Info·Monthly Overview·Invoices 가 표시된다(설정 직후 24시간~3일은 금액 0/No invoice 허용)

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) — v07 PASS(32s, 재실행 2026-10-14 오후): [base-info] AWS 금액: 0.30 USD / Total: 0.83 USD · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_AWS.webm`
- **Azure** ⏭️ SKIP (2026-10-14) — v07 SKIP(25s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_Azure.webm`
- **Alibaba** ⏭️ SKIP (2026-10-14) — v07 SKIP(25s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-14) — v07 PASS(26s, 재실행 2026-10-14 오후): [base-info] GCP 금액: 0.04 USD / Total: 0.83 USD · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_GCP.webm`
- **Tencent** ⏭️ SKIP (2026-10-14) — v07 SKIP(25s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_Tencent.webm`
- **NHN Cloud** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_NHNCloud.webm`
- **NCP** ⏭️ SKIP (2026-10-14) — v07 SKIP(25s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_NCP.webm`
- **IBM** ⏭️ SKIP (2026-10-14) — v07 SKIP(27s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_IBM.webm`
- **KT** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [skip] Cost Setup 탭 없음(현재 탭: AWS, GCP) - SKIP · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_KT.webm`

### IV6_S04

**Dash Board(Home): Billing Summary·Top 5 Services 표시 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-009](Test-Cases-COST#tc-cost-009) Dash Board(Home): Billing Summary·Top 5 Services 표시 |
| 화면 | Cost Analysis > Dash Board 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV6_S04](Test-Specs-IV6#iv6_s04) |

**절차**

1.사이드바 Cost Analysis > Dash Board 메뉴 클릭 2.Billing Summary(당월 금액, 전월 대비) 확인 3.Top 5 Services by Cost 확인

**기대결과**

Billing Summary 와 Top 5 서비스가 표시된다(데이터 없으면 0 표시 허용)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-14) — v07 PASS(24s, 재실행 2026-10-14 오후): [summary] Billing Summary (Oct 26) 0.830 USD Compared to last month 100.0% (0.8 USD) 1.00 USD 0.80 USD 0.60 USD 0.40 USD 0.20 USD 0.00 USD 0.83 J · 녹화 `v07_IV6_S04_CostDashboard_Home.webm`

### IV6_S05

**Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-010](Test-Cases-COST#tc-cost-010) Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 |
| 화면 | Cost Analysis > Budget |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV6_S05](Test-Specs-IV6#iv6_s05) |

**절차**

1.사이드바 Cost Analysis > Budget 메뉴 클릭 2.Year 선택, Budget vs Usage 차트·Monthly Summary 확인 3.CSP Budget Setting 표(AWS/Azure/NCP/GCP 월별) 표시 확인(Save Budget·Reset 은 누르지 않음)

**기대결과**

예산 대비 사용 차트·월별 요약·CSP 예산 표가 표시된다

**결과 (v07)**

- **공통** ✅ PASS (2026-10-14) — v07 PASS(24s, 재실행 2026-10-14 오후): · 녹화 `v07_IV6_S05_Budget_View.webm`

### IV6_S06

**Alarm: Resource Recommendation 인스턴스 목록 표시 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-011](Test-Cases-COST#tc-cost-011) Alarm: Resource Recommendation 인스턴스 목록 표시 |
| 화면 | Cost Analysis > Cost Alarm 메뉴 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV6_S06](Test-Specs-IV6#iv6_s06) |

**절차**

1.사이드바 Cost Analysis > Cost Alarm 메뉴 클릭 2.Resource Recommendation Request 의 인스턴스 목록에 IV3 에서 만든 VM(g1-1 등)이 CSP·Spec·Status 와 함께 표시되는지 확인 3.API Key 미등록 안내 확인

**기대결과**

인스턴스 목록이 표시된다(API Key 미등록 안내 허용, 추천 요청은 하지 않음)

**결과 (v07)**

- **공통** ✅ PASS (2026-10-14) — v07 PASS(24s, 재실행 2026-10-14 오후): [instances] 4건: i-02a6b2fa5b39e9f84 g1-1 AWS \| i-0443748b996a59088 g1b-1 AWS \| i-06c925d824face06e g1-2 AWS \| i-0933bead313d60913 g1-aws-1 AWS / [api-key] API Key 미등록 안내 표시 · 녹화 `v07_IV6_S06_Alarm_ResourceRecommendation.webm`

### IV6_S07

**비용 수집 결과 화면 반영: NCP**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-002](Test-Cases-COST#tc-cost-002) Tumblebug 크레덴셜 설정 (암호화) |
| 화면 | Cost Analysis > Billing Report(Base Info·Invoices) / Dash Board(Top 5 Services) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. NCP 비용 수집 사전 설정(NCP API 인증키·Billing 조회 권한) |
| 자동화 | [IV6_S07](Test-Specs-IV6#iv6_s07) |

**절차**

1.Cost Analysis > Billing Report → Base Info 의 NCP 금액 확인 2.Invoices 의 NCP 행 확인(참고) 3.Dash Board → Top 5 Services 에 NCP 서비스 확인

**기대결과**

NCP 비용이 화면(Base Info·Top 5)에 반영된다. 금액이 없으면 사전 설정 미비로 SKIP

**결과 (v07)**

- **NCP** ✅ PASS (2026-10-14) — v07 PASS(41s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 0.0386 / NCP 0.0643 \| 화면 Total 0.83 USD \| 당월(Dash Board) 0.8299 USD / [invoice-check] Invoices 에 NCP 1행 · 녹화 `v07_IV6_S07_NCP.webm`

### IV6_S08

**비용 수집 결과 화면 반영: Azure**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-003](Test-Cases-COST#tc-cost-003) Tumblebug 초기화 및 MCI 생성 |
| 화면 | Cost Analysis > Billing Report(Base Info·Invoices) / Dash Board(Top 5 Services) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. Azure 비용 수집 사전 설정(Entra ID 앱·Cost Management Reader) |
| 자동화 | [IV6_S08](Test-Specs-IV6#iv6_s08) |

**절차**

1.Cost Analysis > Billing Report → Base Info 의 Azure 금액 확인 2.Invoices 의 Azure 행 확인(참고) 3.Dash Board → Top 5 Services 에 Azure 서비스 확인

**기대결과**

Azure 비용이 화면(Base Info·Top 5)에 반영된다. 금액이 없으면 사전 설정 미비로 SKIP

**결과 (v07)**

- **Azure** ✅ PASS (2026-10-14) — v07 PASS(41s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 0.0386 / NCP 0.0643 \| 화면 Total 0.83 USD \| 당월(Dash Board) 0.8299 USD / [invoice-check] Invoices 에 AZURE 1행 · 녹화 `v07_IV6_S08_Azure.webm`

### IV6_S09

**비용 수집 결과 화면 반영: GCP**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-004](Test-Cases-COST#tc-cost-004) 메트릭 수집 주기 설정 (1시간) |
| 화면 | Cost Analysis > Billing Report(Base Info·Invoices) / Dash Board(Top 5 Services) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. GCP 비용 수집 사전 설정(BigQuery 비용 내보내기·서비스 계정) |
| 자동화 | [IV6_S09](Test-Specs-IV6#iv6_s09) |

**절차**

1.Cost Analysis > Billing Report → Base Info 의 GCP 금액 확인 2.Invoices 의 GCP 행 확인(참고) 3.Dash Board → Top 5 Services 에 GCP 서비스 확인

**기대결과**

GCP 비용이 화면(Base Info·Top 5)에 반영된다. 금액이 없으면 사전 설정 미비로 SKIP

**결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) — v07 PASS(41s, 재실행 2026-10-14 오후): [cost-base-info] AWS 0.2962 / AZURE 0.4309 / GCP 0.0386 / NCP 0.0643 \| 화면 Total 0.83 USD \| 당월(Dash Board) 0.8299 USD / [invoice-check] Invoices 에 GCP 행 없음(Base Info·Top 5 에는 반영) — 참고 · 녹화 `v07_IV6_S09_GCP.webm`

### IV6_S10

**Alarm: 알림 채널 설정 (Gmail / Slack)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-005](Test-Cases-COST#tc-cost-005) 알림 채널 설정 (Gmail / Slack) |
| 화면 | Cost Analysis > Alarm |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. Gmail 앱 비밀번호·Slack 토큰(사전 설정) |
| 자동화 | [IV6_S10](Test-Specs-IV6#iv6_s10) |

**절차**

1.Cost Analysis > Alarm 2.Gmail/Slack 채널 설정(Mailing/Slack Apply·Guide) 기능 확인 3.사전 설정이 있으면 저장·테스트 발송

**기대결과**

채널 설정 후 테스트 메일·메시지 수신. 화면 기능 또는 사전 설정이 없으면 SKIP

**결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-14) — v07 SKIP(25s, 재실행 2026-10-14 오후): [mail-slack] Alarm 화면에 Gmail/Slack 채널 설정 버튼 없음 / [skip] Alarm 화면에 Gmail/Slack 채널 설정(Mailing/Slack Apply·Guide) 기능 없음 — 현 화면 미제공(SKIP) · 녹화 `v07_IV6_S10.webm`

### IV6_S11

**Alarm: LLM 채널 설정 (Gemini) → Recommendation**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-006](Test-Cases-COST#tc-cost-006) LLM 채널 설정 (Gemini) |
| 화면 | Cost Analysis > Alarm > API Key Management |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. Gemini API 키(사전 설정) |
| 자동화 | [IV6_S11](Test-Specs-IV6#iv6_s11) |

**절차**

1.Cost Analysis > Alarm 2.API Key Management 모달에서 Google (Gemini) 등록 상태 확인 3.등록돼 있으면 Provider=Google 로 인스턴스 선택 → Recommend → 결과 카드

**기대결과**

추천 결과 카드 표시. 키가 없으면 SKIP

**결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-14) — v07 SKIP(26s, 재실행 2026-10-14 오후): [api-key-modal] API Key Management Enter your API key for each provider. Keys are encrypted with AES-256-GCM before storage. Saved keys are displayed as masked and the original value will never be exposed again. OpenAI (GPT) Anthropic (Claude) G… · 녹화 `v07_IV6_S11.webm`

### IV6_S12

**덤프 데이터로 화면 확인 및 최적화 알람 수신**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-012](Test-Cases-COST#tc-cost-012) 덤프데이터를 통한 화면 확인 및 최적화 알람 수신 |
| 화면 | Cost Analysis > Dash Board |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. cost DB 덤프 적재(사전 설정) |
| 자동화 | [IV6_S12](Test-Specs-IV6#iv6_s12) |

**절차**

1.Cost Analysis 화면 상태 기록 2.덤프 적재 여부 — DB 직접 작업이라 화면 밖

**기대결과**

덤프 값으로 4화면 렌더·알람 수신. 덤프 미적재면 SKIP

**결과 (v07)**

- **공통** ⏭️ SKIP (2026-10-14) — v07 SKIP(24s, 재실행 2026-10-14 오후): [skip] 덤프 데이터 적재(cost DB 직접 import)·알람 채널 설정은 화면 밖 사전 설정 — 미적재로 SKIP · 녹화 `v07_IV6_S12.webm`
