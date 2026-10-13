# Test Scenarios — IV6 Cost Analysis

> 생성: 2026-10-13 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV6_S01](#iv6_s01) | [TC-COST-007](Test-Cases-COST#tc-cost-007) | Cost Analysis: Infra/K8s 비용 항목 확인 | 정상 | ⏭️ 7건 · ⬜ AWS, GCP | [IV6_S01](Test-Specs-IV6#iv6_s01) (stub) |
| [IV6_S02](#iv6_s02) | [TC-COST-001](Test-Cases-COST#tc-cost-001) | Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) | 정상 | ✅ AWS, GCP · ⏭️ 7건 | [IV6_S02](Test-Specs-IV6#iv6_s02) |
| [IV6_S03](#iv6_s03) | [TC-COST-008](Test-Cases-COST#tc-cost-008) | Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 | 정상 | ✅ AWS, GCP · ⏭️ 7건 | [IV6_S03](Test-Specs-IV6#iv6_s03) |
| [IV6_S04](#iv6_s04) | [TC-COST-009](Test-Cases-COST#tc-cost-009) | Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 | 정상 | ✅ 공통 | [IV6_S04](Test-Specs-IV6#iv6_s04) |
| [IV6_S05](#iv6_s05) | [TC-COST-010](Test-Cases-COST#tc-cost-010) | Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 | 정상 | ✅ 공통 | [IV6_S05](Test-Specs-IV6#iv6_s05) |
| [IV6_S06](#iv6_s06) | [TC-COST-011](Test-Cases-COST#tc-cost-011) | Alarm: Resource Recommendation 인스턴스 목록 표시 확인 | 정상 | ✅ 공통 | [IV6_S06](Test-Specs-IV6#iv6_s06) |

## 상세

### IV6_S01

**Cost Analysis: Infra/K8s 비용 항목 확인**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-COST-007](Test-Cases-COST#tc-cost-007) Cost Analysis: Infra/K8s 비용 항목 확인 |
| 화면 | Cost Analysis(iframe) 조회 화면 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra+K8s 존재 (중지 상태 가능, 과금 시차 허용) |
| 자동화 | [IV6_S01](Test-Specs-IV6#iv6_s01) (stub) |

**절차**

[Cost 데이터 축적 후 확인] 1.Cost Analysis 진입 2.Billing Report Base Info / Dash Board 에서 CSP 금액 확인(Project=default, 대상 CSP 비용 > 0) 3.Dash Board Top 5 Services 에 대상 CSP 서비스 표시 확인 4.CSP 별 합계가 Base Info Total 과 일치하는지 확인

**기대결과**

항목 존재, CSP 집계 일관성(Total = CSP 합계)

**결과 (v07)**

- **Azure** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **Alibaba** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **Tencent** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NHN Cloud** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NCP** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **IBM** ⏭️ SKIP (2026-10-07) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **KT** ⏭️ SKIP (2026-10-08) — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP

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

- **AWS** ✅ PASS (2026-10-07) — v07 PASS(25s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_AWS.webm`
- **Azure** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **Alibaba** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **GCP** ✅ PASS (2026-10-07) — v07 PASS(26s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_GCP.webm`
- **Tencent** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NHN Cloud** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NCP** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **IBM** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **KT** ⏭️ SKIP (2026-10-08) — v07 SKIP(26s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S02_BillingReport_CostSetupTab_KT.webm`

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

- **AWS** ✅ PASS (2026-10-07) — v07 PASS(29s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_AWS.webm`
- **Azure** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **Alibaba** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **GCP** ✅ PASS (2026-10-07) — v07 PASS(27s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_GCP.webm`
- **Tencent** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NHN Cloud** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **NCP** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **IBM** ⏭️ SKIP — Cost Setup 탭 없음(현재 AWS·GCP 탭만 제공) - SKIP
- **KT** ⏭️ SKIP (2026-10-08) — v07 SKIP(24s): [screen] Home Billing Report Alarm Budget Cost Setup Base Info Total Amount 0.01 USD AWS 0.00 USD AZURE 0.00 USD GCP 0.01 USD NCP 0.00 USD Monthly Overview 0.012 USD 0.01 USD 0.008 USD 0.006 USD 0.004 USD 0.002 USD 0 USD Nov 25 Feb 26 May 26 Aug 26 Oct 26 AZURE GC… · 녹화 `v07_IV6_S03_BillingReport_BaseInfo_KT.webm`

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

- **공통** ✅ PASS (2026-10-07) — v07 PASS(26s): [screen] Home Billing Report Alarm Budget Billing Summary (Oct 26) 0.010 USD Compared to last month 100.0% (0.0 USD) 0.01 USD 0.00 USD 0.01 Jul 26 Aug 26 Sep 26 Oct 26 Top 5 Services by Cost 100.0% Total 0.01 USD Compute Engine (GCP) Accumulated cost by Service Ot… · 녹화 `v07_IV6_S04_CostDashboard_Home.webm`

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

- **공통** ✅ PASS (2026-10-07) — v07 PASS(25s): [screen] Home Billing Report Alarm Budget Year 2026 2026 Budget vs Usage Comparison Show CSP Breakdown $0 USD Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usage Budget Usag… · 녹화 `v07_IV6_S05_Budget_View.webm`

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

- **공통** ✅ PASS (2026-10-07) — v07 PASS(24s): [screen] Home Billing Report Alarm Budget Resource Recommendation History Resource Recommendation Request Select instances to get resizing recommendations. Provider No API key registered yet. Add one via "API Key Management" to enable recommendations. 🔑 API Key M… · 녹화 `v07_IV6_S06_Alarm_ResourceRecommendation.webm`
