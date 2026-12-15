# Test Cases — 기능 TC 체계 (v0.7)

> 생성: 2026-10-16 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 는 **기능 테스트** 단위입니다. Provider(AWS, Azure, GCP …) 별 실행은 TC 아래의 **커버리지 항목**입니다.

```
명칭(C1~C9) > 대분류 > 중분류 > 소분류 > 세분류 = TC (TC-{FW}-nnn, 기능 테스트)
   └ 테스트 시나리오 (IV 번호: 절차·입력·기대결과)
       └ 커버리지 항목 (Provider 별 실행 = 판정)
           └ 증거 (spec 코드, 녹화)
```

- TC 판정: 커버리지 항목 중 FAIL 1건 이상 → ❌ FAIL / 아니면 PASS 1건 이상 → ✅ PASS / BLOCKED → 🚧 / 전부 SKIP → ⏭️ / 그 밖 → ⬜ 미실행 / 테스트 시나리오 없음 → 📝 미작성
- 커버리지 = PASS·FAIL 이 난 Provider 수 / 대상 Provider 수
- 아래 표는 기능목록 제외 TC 5개(TC-IAM-044, TC-IAM-045, TC-IAM-046, TC-IAM-047, TC-INFRA-020)를 뺀 277개 기준입니다. 제외 TC 도 Framework 페이지에는 있습니다.

## Framework 별

| Framework | TC | 시나리오 있음 | ✅ PASS | ❌ FAIL | 🚧 BLOCKED | ⏭️ SKIP | ⬜ 미실행 | 📝 미작성 | 페이지 |
|---|---|---|---|---|---|---|---|---|---|
| mc-admin-cli | 26 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | [Test-Cases-ADMIN](Test-Cases-ADMIN) |
| mc-iam-manager | 65 | 44 | 43 | 0 | 0 | 0 | 1 | 21 | [Test-Cases-IAM](Test-Cases-IAM) |
| mc-infra-manager | 63 | 63 | 57 | 5 | 0 | 1 | 0 | 0 | [Test-Cases-INFRA](Test-Cases-INFRA) |
| mc-application-manager | 29 | 29 | 20 | 6 | 2 | 1 | 0 | 0 | [Test-Cases-APP](Test-Cases-APP) |
| mc-workflow-manager | 19 | 19 | 17 | 1 | 1 | 0 | 0 | 0 | [Test-Cases-WF](Test-Cases-WF) |
| mc-data-manager | 21 | 20 | 20 | 0 | 0 | 0 | 0 | 1 | [Test-Cases-DATA](Test-Cases-DATA) |
| mc-observability | 34 | 34 | 26 | 6 | 1 | 1 | 0 | 0 | [Test-Cases-OBS](Test-Cases-OBS) |
| mc-cost-optimizer | 20 | 20 | 12 | 1 | 0 | 7 | 0 | 0 | [Test-Cases-COST](Test-Cases-COST) |
| **합계** | 277 | 229 | 195 | 19 | 4 | 10 | 1 | 48 | |

## 분류 (명칭 > 대분류 > 중분류 > 소분류)

| 명칭 | 대분류 | 중분류 | 소분류 | TC | 시나리오 있음 | 판정 (TC 수) | 커버리지 |
|---|---|---|---|---|---|---|---|
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | 플랫폼 설치 (INSTALL) | [TC-ADMIN-001 ~ 005](Test-Cases-ADMIN) | 0/5 | 📝 5 | 0/0 |
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | Docker Compose 라이프사이클 (mcc infra) | [TC-ADMIN-006 ~ 010](Test-Cases-ADMIN) | 0/5 | 📝 5 | 0/0 |
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | K8s Helm 배포 (mcc k8s) | [TC-ADMIN-011 ~ 013](Test-Cases-ADMIN) | 0/3 | 📝 3 | 0/0 |
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | CLI REST 클라이언트 (mcc rest) | [TC-ADMIN-014 ~ 018](Test-Cases-ADMIN) | 0/5 | 📝 5 | 0/0 |
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | CLI 서비스 API 호출 (mcc api) | [TC-ADMIN-019 ~ 023](Test-Cases-ADMIN) | 0/5 | 📝 5 | 0/0 |
| C1 | 환경구성 | 시스템 구동 및 환경 설정 | 초기화 (INIT) | [TC-ADMIN-024 ~ 026](Test-Cases-ADMIN)<br>[TC-IAM-001 ~ 004](Test-Cases-IAM)<br>[TC-WF-001](Test-Cases-WF) | 1/8 | ✅ 1 📝 7 | 1/1 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 인증 | [TC-IAM-005 ~ 012<br>TC-IAM-072<br>TC-IAM-074 ~ 075](Test-Cases-IAM) | 8/11 | ✅ 8 📝 3 | 8/8 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 사용자 | [TC-IAM-013 ~ 018](Test-Cases-IAM) | 3/6 | ✅ 3 📝 3 | 3/3 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 회사(법인) | [TC-IAM-019 ~ 020](Test-Cases-IAM) | 0/2 | 📝 2 | 0/0 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 조직(그룹) | [TC-IAM-021 ~ 032](Test-Cases-IAM) | 12/12 | ✅ 12 | 12/12 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 역할·권한 | [TC-IAM-033 ~ 043<br>TC-IAM-048](Test-Cases-IAM) | 7/12 | ✅ 7 📝 5 | 7/7 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | 워크스페이스·프로젝트 | [TC-IAM-049 ~ 056](Test-Cases-IAM) | 4/8 | ✅ 4 📝 4 | 4/4 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | CSP Role·정책 | [TC-IAM-063 ~ 071<br>TC-IAM-073](Test-Cases-IAM) | 10/10 | ✅ 9 ⬜ 1 | 9/10 |
| C2 | [운영자]환경구성 | 플랫폼 온보딩 | CSP Credential | [TC-INFRA-001 ~ 006](Test-Cases-INFRA) | 6/6 | ✅ 5 ⏭️ 1 | 12/13 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | WF 등록 | Workflow | [TC-WF-002 ~ 003](Test-Cases-WF) | 2/2 | ✅ 2 | 2/2 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | 등록된 WF 조회 및 수정 | Workflow | [TC-WF-004 ~ 006](Test-Cases-WF) | 3/3 | ✅ 3 | 3/3 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | 서비스 생성용 WF 실행 | Infra | [TC-WF-007<br>TC-WF-019<br>TC-WF-008 ~ 010](Test-Cases-WF) | 5/5 | ✅ 4 🚧 1 | 9/13 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | 서비스 생성용 WF 실행 | K8s | [TC-WF-011](Test-Cases-WF) | 1/1 | ❌ 1 | 1/9 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | 서비스 생성용 WF 실행 | Event Listener | [TC-WF-012 ~ 013](Test-Cases-WF) | 2/2 | ✅ 2 | 2/2 |
| C3 | [사용자]서비스 생성 및 활용 (WF 활용) | Event Listener 관리 | Event Listener | [TC-WF-014 ~ 018](Test-Cases-WF) | 5/5 | ✅ 5 | 5/5 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | Infra/K8s 생성 | 인프라 자원 | [TC-INFRA-007 ~ 015](Test-Cases-INFRA) | 9/9 | ✅ 9 | 50/50 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | Infra/K8s 생성 | Infra | [TC-INFRA-016 ~ 019](Test-Cases-INFRA) | 4/4 | ✅ 4 | 28/28 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | Infra/K8s 생성 | K8s | [TC-INFRA-021 ~ 025](Test-Cases-INFRA) | 5/5 | ✅ 5 | 18/29 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | 애플리케이션 배포 | Repository | [TC-APP-001 ~ 005](Test-Cases-APP) | 5/5 | ✅ 5 | 5/5 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | 애플리케이션 배포 | SW Catalog | [TC-APP-006 ~ 012](Test-Cases-APP) | 7/7 | ✅ 5 🚧 2 | 5/7 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | 애플리케이션 배포 | VM | [TC-APP-013 ~ 015](Test-Cases-APP) | 3/3 | ❌ 3 | 19/19 |
| C4 | 서비스 생성 및 활용 (WF 미활용) | 애플리케이션 배포 | K8s | [TC-APP-016](Test-Cases-APP) | 1/1 | ❌ 1 | 8/9 |
| C5 | 운용 중 서비스 관리1 | 서비스 확인 및 확장 | Infra | [TC-INFRA-026 ~ 032<br>TC-INFRA-065 ~ 066](Test-Cases-INFRA) | 9/9 | ✅ 6 ❌ 3 | 50/50 |
| C5 | 운용 중 서비스 관리1 | 서비스 확인 및 확장 | K8s | [TC-INFRA-033 ~ 038](Test-Cases-INFRA) | 6/6 | ✅ 5 ❌ 1 | 31/40 |
| C5 | 운용 중 서비스 관리1 | 인프라 자원 운용 | Data Disk | [TC-INFRA-039 ~ 044<br>TC-INFRA-060<br>TC-INFRA-062](Test-Cases-INFRA) | 8/8 | ✅ 8 | 48/48 |
| C5 | 운용 중 서비스 관리1 | 인프라 자원 운용 | NLB | [TC-INFRA-045 ~ 046<br>TC-INFRA-061](Test-Cases-INFRA) | 3/3 | ✅ 2 ❌ 1 | 4/11 |
| C5 | 운용 중 서비스 관리1 | 인프라 자원 운용 | Custom Image | [TC-INFRA-047](Test-Cases-INFRA) | 1/1 | ✅ 1 | 9/9 |
| C5 | 운용 중 서비스 관리1 | 애플리케이션 접속 및 활용 | 공통 | [TC-APP-017 ~ 018](Test-Cases-APP) | 2/2 | ✅ 1 ⏭️ 1 | 1/2 |
| C5 | 운용 중 서비스 관리1 | 애플리케이션 접속 및 활용 | VM | [TC-APP-019 ~ 021](Test-Cases-APP) | 3/3 | ✅ 1 ❌ 2 | 26/27 |
| C5 | 운용 중 서비스 관리1 | 애플리케이션 접속 및 활용 | K8s | [TC-APP-022 ~ 023](Test-Cases-APP) | 2/2 | ✅ 2 | 14/18 |
| C5 | 운용 중 서비스 관리1 | 애플리케이션 접속 및 활용 | Object Storage(Jupyter) | [TC-APP-024 ~ 029](Test-Cases-APP) | 6/6 | ✅ 6 | 7/7 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 사전 설정 | Agent — Infra node | [TC-OBS-001 ~ 003](Test-Cases-OBS) | 3/3 | ✅ 1 ❌ 2 | 26/27 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 사전 설정 | Agent — K8s node | [TC-OBS-004 ~ 006](Test-Cases-OBS) | 3/3 | ✅ 2 ❌ 1 | 6/27 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 사전 설정 | Agent — 공통 | [TC-OBS-007 ~ 009](Test-Cases-OBS) | 3/3 | ✅ 2 ❌ 1 | 3/3 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 사전 설정 | Trigger·알림 | [TC-OBS-010 ~ 013](Test-Cases-OBS) | 4/4 | ✅ 2 🚧 1 ⏭️ 1 | 2/4 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 | NS·Infra·Node | [TC-OBS-014 ~ 021](Test-Cases-OBS) | 8/8 | ✅ 8 | 8/8 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 모니터링 | K8s | [TC-OBS-022](Test-Cases-OBS) | 1/1 | ✅ 1 | 2/2 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 인사이트 | 이상 탐지·예측 | [TC-OBS-023 ~ 025](Test-Cases-OBS) | 3/3 | ✅ 2 ❌ 1 | 3/3 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 트레이싱/로깅 | 로깅 | [TC-OBS-026 ~ 027<br>TC-OBS-031 ~ 034](Test-Cases-OBS) | 6/6 | ✅ 5 ❌ 1 | 6/6 |
| C6 | 인프라 모니터링/트레이싱/로깅 | 트레이싱/로깅 | 트레이싱 | [TC-OBS-028 ~ 030](Test-Cases-OBS) | 3/3 | ✅ 3 | 3/3 |
| C7 | 운용 중 서비스 관리2 | VM/K8s 인프라 라이프 사이클 | Infra | [TC-INFRA-048 ~ 056](Test-Cases-INFRA) | 9/9 | ✅ 9 | 64/65 |
| C7 | 운용 중 서비스 관리2 | VM/K8s 인프라 라이프 사이클 | K8s | [TC-INFRA-057 ~ 059](Test-Cases-INFRA) | 3/3 | ✅ 3 | 20/27 |
| C8 | 데이터 백업/복구/마이그레이션 | Data Manager Service | 사전 작업 | [TC-DATA-001](Test-Cases-DATA) | 0/1 | 📝 1 | 0/0 |
| C8 | 데이터 백업/복구/마이그레이션 | Data Manager Service | 콘솔 연동 | [TC-DATA-002 ~ 003](Test-Cases-DATA) | 2/2 | ✅ 2 | 2/2 |
| C8 | 데이터 백업/복구/마이그레이션 | Data Manager Service | Object Storage | [TC-DATA-004 ~ 007<br>TC-DATA-016 ~ 017](Test-Cases-DATA) | 6/6 | ✅ 6 | 48/54 |
| C8 | 데이터 백업/복구/마이그레이션 | Data Manager Service | RDBMS | [TC-DATA-008 ~ 011<br>TC-DATA-018 ~ 019](Test-Cases-DATA) | 6/6 | ✅ 6 | 25/25 |
| C8 | 데이터 백업/복구/마이그레이션 | Data Manager Service | NRDBMS | [TC-DATA-012 ~ 015<br>TC-DATA-020 ~ 021](Test-Cases-DATA) | 6/6 | ✅ 6 | 23/23 |
| C9 | 클라우드 비용 확인 | 클라우드 비용(사용량) 확인 | Test를 위한 설정 | [TC-COST-001 ~ 006](Test-Cases-COST) | 6/6 | ✅ 4 ⏭️ 2 | 5/14 |
| C9 | 클라우드 비용 확인 | 클라우드 비용(사용량) 확인 | Operation | [TC-COST-007 ~ 020](Test-Cases-COST) | 14/14 | ✅ 8 ❌ 1 ⏭️ 5 | 13/30 |
