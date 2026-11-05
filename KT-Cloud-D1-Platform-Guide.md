# kt cloud D1 플랫폼 해지·신청 가이드

2026-11-05 작성

D1은 Zone DX-M1의 자원을 모두 지워야 해지할 수 있습니다. 자원조회 결과가 "조회되는 자원이 없습니다"일 때만 해지 버튼이 동작합니다. 다시 쓰려면 해지의 역순으로 신청하고 구성합니다.

이 페이지는 2026-11-05에 실제로 해지한 순서와, 다시 신청할 때 쓸 역순 체크리스트를 담고 있습니다. M-CMP(mc-web-console)로 KT 자원을 쓰고 있었다면 해지 전과 신청 후에 해야 할 작업이 따로 있습니다. 1장과 4장을 함께 보세요.

- 대상: kt cloud 콘솔 > Platform > D1 (@Openstack) > Zone DX-M1
- 콘솔 메뉴: Servers 하위의 Virtual Machine, Networking, Tier
- 결과 확인: 삭제·생성 결과는 화면 오른쪽 위 토스트로 표시됩니다. 성공은 초록, 실패는 빨강과 사유입니다.

## 1. 해지 전 M-CMP 작업

kt cloud 콘솔에서 VM을 먼저 지우면 M-CMP 쪽 기록이 그대로 남습니다. 남은 기록은 다음에 같은 이름으로 자원을 만들 때 오류를 일으킵니다(4장 참고). 해지하기 전에 mc-web-console에서 아래 순서로 먼저 정리합니다.

| 단계 | 화면 | 할 일 |
| --- | --- | --- |
| M1 | Monitorings > Config | KT node의 Monitoring Agent·Log Agent를 Uninstall합니다 |
| M2 | Workloads > Infra Workloads | KT Infra(예: `mc9`)를 Terminate한 뒤 Delete합니다 |
| M3 | Settings > Cloud Resources > Security Groups, SSH Keys, Networks | 연결이 `kt-kr1`인 자원을 지웁니다. 지우는 순서는 Security Group, SSH Key, Network(`default-shared-kt-kr1`)입니다 |

- 다른 사람이 만든 자원(예: `kt-test-seokho-*`)은 지우지 않습니다.
- M2까지 끝나면 kt cloud 쪽 VM·포트포워딩도 함께 지워졌는지 콘솔에서 확인합니다. 남은 것은 2장에서 지웁니다.

## 2. D1 해지 순서

연결된 자원부터 지웁니다. 순서는 VM → 방화벽 → 포트포워딩 → Tier → IP → 자원조회 → 해지입니다. 포트포워딩이 남아 있으면 Tier가 지워지지 않고, Tier가 남아 있으면 해지가 막힙니다.

| 단계 | 콘솔 위치 | 할 일 | 완료 확인 |
| --- | --- | --- | --- |
| H1 | Servers > Virtual Machine | VM 선택 → 정지 → 삭제 → '완전 삭제' 체크 → 확인 | 목록에서 VM이 사라짐 |
| H2 | Servers > Networking > 방화벽 설정 | 남은 규칙 선택 → 삭제. Kubernetes 자동 생성 경고는 클러스터가 없으면 확인을 누릅니다 | 목록 0건 |
| H3 | Servers > Networking > IP 선택 > 접속 설정 | 남은 포트포워딩 삭제. VM이 '(정보 없음)'인 것도 지웁니다 | 목록 0건 |
| H4 | Servers > Tier | 유형이 '추가'인 Tier를 하나씩 삭제. Private, DMZ는 그대로 둡니다 | 'Tier 삭제 성공' 토스트 |
| H5 | Servers > Networking | 공인 IP 삭제. 추가 IP와 기본 IP 모두 지웁니다 | 'IP 삭제 요청 성공' 토스트 |
| H6 | Platform > D1 > DX-M1 | 자원조회 | "조회되는 자원이 없습니다. 해지가능 합니다." |
| H7 | Platform > D1 > DX-M1 | 해지 | 버튼이 '신청'으로 바뀌고 자원조회 버튼이 사라짐 |

해지 체크리스트

- [ ] M1~M3 M-CMP 쪽 Agent·Infra·Cloud Resources 정리
- [ ] H1 VM 정지 후 삭제(완전 삭제)
- [ ] H2 방화벽 규칙 모두 삭제
- [ ] H3 모든 공인 IP의 포트포워딩 삭제
- [ ] H4 추가 Tier 모두 삭제
- [ ] H5 공인 IP 모두 삭제
- [ ] H6 자원조회 → "해지가능" 확인
- [ ] H7 해지 → 버튼이 '신청'으로 바뀐 것 확인

자원조회는 남은 자원의 종류를 알려 줍니다.
- "server,Network 자원이 남아있습니다"가 나오면 H1부터 다시 봅니다.
- "Network 자원이 남아있습니다"가 나오면 H2~H5를 다시 봅니다.
- Static Route 3개(Private, DMZ, external)는 지우지 않아도 해지됐습니다.

## 3. D1 신청 순서 (해지의 역순)

신청은 해지를 거꾸로 따라갑니다. 순서는 신청 → IP → Tier → VM → 포트포워딩 → 방화벽 → SSH 확인입니다. 표에 각 단계와 짝이 되는 해지 단계를 함께 적었습니다. 나중에 해지할 때는 여기서 만든 것을 아래부터 지우면 됩니다.

M-CMP로 VM을 만들 때는 S3~S5를 M-CMP가 대신합니다. 이 경우 S1·S2를 마친 뒤 4장으로 넘어갑니다.

| 단계 | 대응 해지 | 콘솔 위치 | 할 일 | 완료 확인 |
| --- | --- | --- | --- | --- |
| S1 | H7 | Platform > D1 > DX-M1 | 신청 | 버튼이 '자원조회 / 해지'로 바뀌고 왼쪽 메뉴에 Platform @D가 표시됨 |
| S2 | H5 | Servers > Networking > IP 생성 | 기본 IP(SRCNAT)가 생겼는지 확인하고, 포트포워딩용 추가 IP를 만듭니다 | 목록에 기본·추가 IP 표시 |
| S3 | H4 | Servers > Tier > Tier 생성 | VM을 둘 추가 Tier를 만듭니다. VM 생성 때 함께 만들어지면 건너뜁니다 | '추가' Tier 1개, CIDR 확인 |
| S4 | H1 | Servers > SSH Keypair, Virtual Machine > VM 생성 | 키페어를 만들고 개인키를 보관한 뒤 VM을 만듭니다(S3 Tier, S4 키페어 지정) | VM 상태 '사용' |
| S5 | H3 | Virtual Machine > VM 선택 > 접속 설정 | 포트포워딩 추가: Private 22 → 추가 IP:22, TCP | 목록에 규칙 1건 |
| S6 | H2 | Servers > Networking > 방화벽 설정 | Inbound: external → `PF_<추가IP>_22_22_TCP`, 22, Source는 내 IP/32 · Outbound: VM IP → external | 목록에 규칙 2건 |
| S7 | – | 로컬 터미널 | `ssh -i <키>.pem ubuntu@<추가 IP>` | 로그인 성공 |

신청 체크리스트

- [ ] S1 D1 신청 → 버튼이 '자원조회 / 해지'로 바뀐 것 확인
- [ ] S2 기본 IP 확인, 추가 IP 생성
- [ ] S3 추가 Tier 생성 (또는 VM 생성 때 자동 생성 확인)
- [ ] S4 SSH Keypair 생성·보관 → VM 생성, 상태 '사용'
- [ ] S5 추가 IP에 22번 포트포워딩
- [ ] S6 방화벽 Inbound 22(내 IP만), Outbound 허용
- [ ] S7 SSH 접속 성공
- [ ] 4장 M-CMP 작업

아직 확인하지 못한 것이 두 가지 있습니다. 기본 IP가 신청 때 자동으로 생기는지, Tier가 VM 생성 때 자동으로 생기는지입니다. 다음 신청 때 S2·S3에서 확인해 이 표를 고칩니다.

## 4. 신청 후 M-CMP 작업

D1을 다시 신청하면 kt cloud 쪽 자원은 새로 시작하지만, M-CMP에는 예전 자원의 기록이 남아 있을 수 있습니다. 계정이나 프로젝트를 바꾼 경우도 같습니다. 2026-11-05에 KT credential을 다른 계정으로 바꿨을 때 아래 순서로 정상화했습니다.

| 단계 | 화면 | 할 일 | 완료 확인 | 관련 TC |
| --- | --- | --- | --- | --- |
| P1 | Settings > Cloud SPs > Credentials | Register Credential: holder `admin`, Provider `kt`. 같은 holder·CSP가 있으면 덮어씁니다. Key 7개(IdentityEndpoint, Username, Password, DomainName, ProjectID, S3AccessKey, S3SecretKey)에 값을 넣습니다 | 'registered successfully' 토스트, 연결 `kt-kr1` verified | TC-INFRA-005 (KT) |
| P2 | Settings > Cloud Resources > Security Groups, SSH Keys, Networks | 1장 M3를 하지 않았다면 여기서 `kt-kr1` 자원 기록을 지웁니다. 특히 Network `default-shared-kt-kr1`을 지웁니다 | 목록에서 사라짐 | – |
| P3 | Workloads > Infra Workloads | 예전 KT Infra(Failed 등)가 남아 있으면 Delete합니다 | 목록에서 사라짐 | – |
| P4 | Workloads > Infra Workloads > Add Infra | Infra `mc9`, NodeGroup `g9`(node 1), 연결 `kt-kr1`, spec `1x1.itl`, Express. Deploy 후 경고 확인창이 뜨면 Confirm합니다 | Infra Running, node에 Public IP 표시 | TC-INFRA-018 (KT) |
| P5 | Monitorings > Config | `g9-1`의 Monitoring Agent를 Install합니다. 이미 `SERVICE_INACTIVE` + Uninstall로 보이면 Uninstall한 뒤 Install합니다 | `SUCCESS` | TC-OBS-001 (KT) |
| P6 | Applications > SW Catalogs | Apache HTTP Server(포트 8081)를 `mc9` / `g9-1`에 Deploy합니다. 사양이 권장보다 낮다는 확인창은 계속 진행합니다 | App Status Running | TC-APP-013 (KT) |
| P7 | 로컬 터미널 | SSH 접속을 확인합니다. 안 되면 [kt cloud VM SSH 접속 설정](KT-Cloud-VM-SSH-Guide)의 포트포워딩·방화벽을 확인합니다 | 로그인 성공 | – |

### 4장에서 만나는 오류와 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| Infra 생성이 2분 안에 Failed. tumblebug 로그에 `Network <id> could not be found` (KT 400) | `default-shared-kt-kr1` vNet 기록이 예전 계정·프로젝트의 network ID를 가리킴. SSH Key는 tumblebug이 없어진 것을 감지해 다시 만들지만 vNet은 다시 만들지 않음 | P2: Cloud Resources에서 Network `default-shared-kt-kr1`과 KT Security Group·SSH Key 기록을 지운 뒤 다시 생성. [cloud-barista/cb-tumblebug#2853](https://github.com/cloud-barista/cb-tumblebug/issues/2853) |
| Deploy 후 화면이 멈춘 것처럼 보이고 Infra가 목록에 안 생김 | 생성 전 검토 결과가 Warning이면 "Infra Deployment Warning … Deploy anyway?" 확인창이 한 번 더 뜸. 이전 실패 이력이 있으면 "Spec … failure rate" 경고가 붙음 | 확인창에서 Confirm |
| 새로 만든 VM인데 Monitoring/Log Agent가 `SERVICE_INACTIVE` + Uninstall로 표시됨 | mc-observability가 node를 이름(ns/infra/node)으로만 구분해 예전 같은 이름 node의 agent 기록을 이어받음. VM에는 agent가 없음 | Uninstall로 기록을 정리한 뒤 Install. [m-cmp/mc-observability#366](https://github.com/m-cmp/mc-observability/issues/366) |
| spec 선택 시 `.itl`이 아닌 spec으로 생성 실패 | 현재 KT 프로비저닝은 이름에 `.itl`이 들어간 spec만 지원(검토 결과 NOTICE) | `.itl` spec 사용(예: `1x1.itl`) |

## 5. SSH 접속 설정 참고

SSH로 접속하려면 두 가지가 모두 있어야 합니다. 추가 IP의 포트포워딩(S5)과, 그 포트포워딩을 대상으로 한 방화벽 Inbound 규칙(S6)입니다. 아래는 해지 전 실제로 접속되던 설정입니다. 공인 IP는 예시 값으로 바꿨습니다.

| 항목 | 값 |
| --- | --- |
| VM | Ubuntu 24.04, 1vCore / 1GB, 사설 IP 10.217.0.157 |
| 포트포워딩 | 203.0.113.20:22 → VM 22, TCP |
| 방화벽 Inbound | external / all → any / `PF_203.0.113.20_22_22_TCP`, 포트 22 |
| 방화벽 Outbound | VM 10.217.0.157/32 → external / all, ALL |
| 접속 | `ssh -i <키>.pem ubuntu@203.0.113.20` |

- 포트포워딩에는 기본 IP(SRCNAT)가 아니라 추가 IP를 씁니다.
- Public Port 11000~12500은 예약돼 있어 쓸 수 없습니다.
- Inbound Source는 all 대신 내 IP/32로 제한합니다. 전 포트를 여는 규칙(Risk 빨강)은 만들지 않습니다.
- 자세한 설정 방법은 [kt cloud VM SSH 접속 설정](KT-Cloud-VM-SSH-Guide)을 봅니다.

## 6. 해지 중 트러블슈팅

해지 중 막힌 곳은 두 군데였습니다. 둘 다 이미 지운 VM의 흔적이 남아 있던 것이 원인이었습니다.

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| Tier 삭제 실패 토스트: "해당 리소스는 이미 사용 중입니다 [port forwarding]" | 기본 IP(예: 203.0.113.10)에 VM '(정보 없음)'으로 가는 포트포워딩 22→22가 남아 있었음 | Networking > 기본 IP > 접속 설정에서 삭제한 뒤 Tier를 다시 삭제 |
| 방화벽 규칙 삭제 시 Kubernetes 자동 생성 Rule 경고 | 일반 안내 문구. Managed KS 미신청, Auto-Scaling Group 없음 | 클러스터가 없으면 확인을 눌러 삭제 |
| 자원조회가 계속 "Network 자원이 남아있습니다" | 추가 Tier와 기본 IP가 남아 있었음 | H4 Tier, H5 기본 IP까지 삭제 |
| SSH 접속 안 됨 (해지 전) | 예전 규칙이 다른 Tier와 기본 IP를 가리킴 | 추가 IP 포트포워딩(S5)과 그 대상 Inbound 규칙(S6) 설정 |

추가 IP의 포트포워딩과 방화벽은 VM을 지울 때 함께 사라졌지만, 기본 IP 쪽은 남아 있었습니다. 그래서 H3에서는 모든 IP를 확인합니다.

D1 해지와 별개로 All Services > 서비스 해지에는 Server, Auto Scaling, Monitoring, Messaging, Object Storage 신청이 남아 있습니다. 요금이 나가는지는 확인하지 못했습니다.
