# Test Cases — mc-admin-cli (TC-ADMIN)

> 생성: 2026-10-14 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 26개 · 테스트 시나리오 있음 0 · 📝 미작성 26

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| TC-ADMIN-001 | Mode A 개발 설치 (자체 서명 인증서) | 정상 | C1 시스템 구동 및 환경 설정 / 플랫폼 설치 (INSTALL) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-002 | Mode B 운영 설치 (Let's Encrypt) | 정상 | C1 시스템 구동 및 환경 설정 / 플랫폼 설치 (INSTALL) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-003 | 방화벽 포트 점검 | 정상 | C1 시스템 구동 및 환경 설정 / 플랫폼 설치 (INSTALL) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-004 | IAM 초기화 (iam_manager_init.sh) | 정상 | C1 시스템 구동 및 환경 설정 / 플랫폼 설치 (INSTALL) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-005 | 환경 전체 정리 (cleanAll.sh) | 정상 | C1 시스템 구동 및 환경 설정 / 플랫폼 설치 (INSTALL) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-006 | 풀스택 이미지 풀 및 기동 | 정상 | C1 시스템 구동 및 환경 설정 / Docker Compose 라이프사이클 (mcc infra) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-007 | 단일 서비스 타겟 기동 (-s 플래그) | 정상 | C1 시스템 구동 및 환경 설정 / Docker Compose 라이프사이클 (mcc infra) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-008 | 중지 → 재기동 → 이미지 업데이트 | 정상 | C1 시스템 구동 및 환경 설정 / Docker Compose 라이프사이클 (mcc infra) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-009 | 스택 정리 (remove -v -i) | 정상 | C1 시스템 구동 및 환경 설정 / Docker Compose 라이프사이클 (mcc infra) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-010 | Compose Variant 전환 (cert/mini) | 정상 | C1 시스템 구동 및 환경 설정 / Docker Compose 라이프사이클 (mcc infra) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-011 | K8s 배포 (GKE/EKS/AKS/minikube) | 정상 | C1 시스템 구동 및 환경 설정 / K8s Helm 배포 (mcc k8s) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-012 | Weave Scope 설치/제거 | 정상 | C1 시스템 구동 및 환경 설정 / K8s Helm 배포 (mcc k8s) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-013 | Docker-K8s 상호배타 검증 | 예외 | C1 시스템 구동 및 환경 설정 / K8s Helm 배포 (mcc k8s) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-014 | HTTP 메서드별 호출 (GET/POST/PUT/PATCH/DELETE) | 정상 | C1 시스템 구동 및 환경 설정 / CLI REST 클라이언트 (mcc rest) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-015 | 인증 모드 (Basic / Bearer) | 정상 | C1 시스템 구동 및 환경 설정 / CLI REST 클라이언트 (mcc rest) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-016 | 헤더·바디 설정 | 정상 | C1 시스템 구동 및 환경 설정 / CLI REST 클라이언트 (mcc rest) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-017 | HEAD / verbose | 정상 | C1 시스템 구동 및 환경 설정 / CLI REST 클라이언트 (mcc rest) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-018 | Docker Compose healthcheck exit code 통합 | 정상 | C1 시스템 구동 및 환경 설정 / CLI REST 클라이언트 (mcc rest) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-019 | 서비스·액션 카탈로그 조회 (--list) | 정상 | C1 시스템 구동 및 환경 설정 / CLI 서비스 API 호출 (mcc api) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-020 | 서비스별 기본 호출 (9종) | 정상 | C1 시스템 구동 및 환경 설정 / CLI 서비스 API 호출 (mcc api) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-021 | 경로 파라미터·쿼리 문자열 치환 | 정상 | C1 시스템 구동 및 환경 설정 / CLI 서비스 API 호출 (mcc api) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-022 | 출력 파일 저장 (-o) | 정상 | C1 시스템 구동 및 환경 설정 / CLI 서비스 API 호출 (mcc api) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-023 | api tool Swagger → api.yaml 재생성 | 정상 | C1 시스템 구동 및 환경 설정 / CLI 서비스 API 호출 (mcc api) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-024 | CSP Credential 등록 (RSA-OAEP/AES-CBC) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-025 | 암호화 cross-check (Python PyCryptodome) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
| TC-ADMIN-026 | CB-Tumblebug infra-init (clone + init.sh) | 정상 | C1 시스템 구동 및 환경 설정 / 초기화 (INIT) | 미작성 | 📝 미작성 | — |  |
