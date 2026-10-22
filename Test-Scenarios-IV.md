# Test Scenarios — 설치 후 통합 검증(IV) 허브

> 생성: 2026-10-16 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

여정별 시나리오 페이지와 spec 코드 페이지로 연결됩니다. 시나리오 열은 시나리오 수, 결과 열은 CSP별 행 수의 합계(v07)입니다.

| 여정 | 제목(위키 정의) | v07 실행 범위 | 시나리오 | ✅ PASS | ❌ FAIL | 🚧 BLOCKED | ⏭️ SKIP | ⬜ 미실행 | 페이지 |
|---|---|---|---|---|---|---|---|---|
| IV1 | 로그인 & RBAC 초기 설정 | 조직·사용자·역할 (IAM) | 37 | 43 | 0 | 0 | 1 | 0 | [시나리오](Test-Scenarios-IV1) · [spec](Test-Specs-IV1) |
| IV2 | Cloud Resources 제어 | Cloud Resources 제어 (vNet/SG/SSH Key/Disk/Resource Sync) | 8 | 41 | 0 | 0 | 0 | 0 | [시나리오](Test-Scenarios-IV2) · [spec](Test-Specs-IV2) |
| IV3 | Workflows로 Infra/K8s 제어 | Infra / K8s 생성 | 49 | 167 | 2 | 4 | 13 | 16 | [시나리오](Test-Scenarios-IV3) · [spec](Test-Specs-IV3) |
| IV4 | Infra/K8s 제어 | Infra / K8s 제어 | 20 | 120 | 12 | 3 | 4 | 3 | [시나리오](Test-Scenarios-IV4) · [spec](Test-Specs-IV4) |
| IV5 | SW Catalogs 제어 (인프라가 있는 상태에서) | SW 설치 (SW Catalog / App Status) | 29 | 79 | 6 | 5 | 1 | 3 | [시나리오](Test-Scenarios-IV5) · [spec](Test-Specs-IV5) |
| IV6 | Cost Analysis 제어 (인프라가 있는 상태에서) | Cost Analysis | 20 | 17 | 1 | 0 | 26 | 0 | [시나리오](Test-Scenarios-IV6) · [spec](Test-Specs-IV6) |
| IV7 | Monitoring 제어 (인프라가 있는 상태에서) | Monitoring (에이전트 설치) | 34 | 53 | 6 | 2 | 22 | 0 | [시나리오](Test-Scenarios-IV7) · [spec](Test-Specs-IV7) |
| IV8 | Data Migrations 제어 | Data Migrations | 20 | 98 | 0 | 0 | 6 | 0 | [시나리오](Test-Scenarios-IV8) · [spec](Test-Specs-IV8) |
| CL | 정리 (v07 실행 후 자원 삭제) | 정리 (자원 삭제) | 4 | 13 | 4 | 0 | 0 | 4 | [시나리오](Test-Scenarios-CL) · [spec](Test-Specs-CL) |
| **합계** | | | 221 | 631 | 31 | 14 | 73 | 26 | [공용 코드](Test-Specs-Common) |
