## What is MC-Web-Console?

MC-Web-Console은 [M-CMP 플랫폼](https://github.com/m-cmp/docs)의 멀티 클라우드 통합 관리 웹 콘솔이다.
M-CMP를 구성하는 프레임워크(mc-infra-manager, mc-iam-manager, mc-workflow-manager, mc-application-manager,
mc-observability, mc-cost-optimizer, mc-data-manager)의 기능을 하나의 화면 체계로 통합해 제공한다.

- **멀티 클라우드 인프라 관리** — 여러 CSP에 걸친 Infra Workload(VM 기반)와 K8s Workload 생성·제어·삭제
- **클라우드 리소스 관리** — VPC, Security Group, SSH Key, Disk, NLB, Image/Spec 등록·조회·동기화
- **조직·권한 관리** — Workspace/Project, 사용자·그룹·역할, 역할별 메뉴 권한(RBAC)
- **프레임워크 UI 통합** — Workflow, SW Catalog, Monitoring, Cost, Data Migration 화면을 콘솔 안에서 제공

## Getting Started

- 설치: [Install Guide](Install-Guide) — 플랫폼 전체 설치는 [mc-admin-cli](https://github.com/m-cmp/mc-admin-cli) 권장
- 기능 한눈에 보기: [MC-Web-Console Features](MC-Web-Console-Features) — 화면 61개 · 기능 411개
- 따라 하기: [Features & Usages](Features-and-Usages) — 멀티 클라우드 서비스 생성 Step 가이드

## Test Reports

> 생성: 2026-09-28 · 결과 기준: 최근 실행 2026-09-16 · 대상 배포 버전: `web:0.5.2 infra:0.12.9 conn:0.12.18 wf:0.5.1 app:0.5.2 data:0.5.3 cost:0.5.2 obs:0.5.0`

mc-web-console과 연동 프레임워크의 기능을 자동화 테스트로 검증하고 결과를 공개한다.
테스트 케이스 197건, 여정 12건을 운영한다.

| 전체 TC | ✅ PASS | ❌ FAIL | 🚧 BLOCKED | ⏭️ SKIP | ⬜ 미실행 | 📝 미구현 |
|---|---|---|---|---|---|---|
| 197 | 40 | 12 | 3 | 5 | 11 | 126 |


- [Test Guide](Test-Guide) — 테스트 전략(4계층), TC 작성 규칙, 실행 방법
- [Test Scenarios](Test-Scenarios) — 영역별 TC 절차와 여정 시나리오
- [Test Results](Test-Results) — TC별 최근 결과, CSP 매트릭스, 알려진 이슈
- [API Coverage](API-Coverage) — 프레임워크 API 검증 커버리지
- [Test History (Legacy)](Test-History-Legacy) — 이전 세대 테스트 이력
