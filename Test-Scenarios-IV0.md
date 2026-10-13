# Test Scenarios — IV0 플랫폼 설치 (mc-admin-cli)

> 생성: 2026-10-13 · 기준: v07 설치 검증(IV0) · 원본: 통합테스트 시나리오 엑셀(MCMP_0.7통합테스트_시나리오)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 | spec |
|---|---|---|---|---|---|
| [IV0_S01](#iv0_s01) | [TC-ADMIN-001](Test-Cases-ADMIN#tc-admin-001) | Mode A 개발 설치: installAll.sh(1 Developer / Enter localhost / 2 Background) → mcc infra info 전체 healthy | 정상 | ⬜ 공통 | [IV0_S01](Test-Specs-IV0#iv0_s01) |

## 상세

### IV0_S01

**Mode A 개발 설치: installAll.sh → mcc infra info 전체 healthy**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-ADMIN-001](Test-Cases-ADMIN#tc-admin-001) Mode A 개발 설치 (자체 서명 인증서) |
| 화면 | 터미널 (설치 대상 서버, mc-admin-cli bin 폴더) |
| 구분 | 정상 · 공통 |
| 사전 조건 | docker / docker compose 설치, mc-admin-cli clone 완료, mc- 컨테이너 없음(클린 상태, 필요하면 TC-ADMIN-005 cleanAll.sh 먼저) |
| 자동화 | [IV0_S01](Test-Specs-IV0#iv0_s01) |

**절차**

1.bin 폴더에서 `./installAll.sh` 실행 2.모드 선택 `1`(Developer Mode) 3.도메인 입력 Enter(기본값 localhost) 4.실행 방식 `2`(Background Mode) 5.설치·컨테이너 모니터링 완료 대기 6.`./mcc infra info` 실행

**입력값**

모드 선택 1 (Developer Mode) / 도메인 입력 Enter (기본값 localhost) / 실행 방식 2 (Background Mode)

**기대결과**

설치 스크립트가 "All environments have been set up!" 으로 끝나고(종료 코드 0, mc-iam-manager-post-initial 정상 종료), `./mcc infra info` 에서 installAll.sh 의 기대 컨테이너 전체가 Up — health check 가 있는 컨테이너는 (healthy)

**참고**

도메인을 Enter(localhost)로 두면 installAll.sh 는 plain HTTP(인증서 없음) 경로로 설정한다. 기능명의 "자체 서명 인증서"는 도메인에 서버 IP 를 넣었을 때의 경로이므로, 그 경로를 확인하려면 `ADMIN_CLI_DOMAIN=<서버 IP>` 로 실행한다.

**결과 (v07)**

- **공통** ⬜ 미실행
