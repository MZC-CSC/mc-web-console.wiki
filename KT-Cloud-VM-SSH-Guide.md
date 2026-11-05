# kt cloud VM SSH 접속 설정 가이드

kt cloud에서 VM을 만든 뒤 외부에서 SSH로 접속하려면 **공인 IP 포트포워딩**과 **방화벽 Inbound 허용**이 둘 다 있어야 합니다. 둘 중 하나만 빠져도 접속되지 않습니다.

> M-CMP(cb-tumblebug/cb-spider)로 만든 KT VM도 같습니다. KT의 Security Group은 cb-spider 내부에만 저장되고, kt cloud 쪽에 포트포워딩·방화벽 규칙으로 자동 반영되지 않는 경우가 있습니다. 접속이 안 되면 아래 두 설정이 kt cloud 콘솔에 실제로 있는지 먼저 확인하세요.

> D1 플랫폼을 해지하거나 다시 신청할 때의 순서와 M-CMP 쪽 후속 작업은 [kt cloud D1 플랫폼 해지·신청 가이드](KT-Cloud-D1-Platform-Guide)를 봅니다.

## 구성 요소

| 항목 | 설명 | 콘솔 위치 |
|---|---|---|
| 기본 공인 IP (SRCNAT) | VM이 외부로 나갈 때 쓰는 IP. 포트포워딩 용도가 아님 | Networking |
| 추가 공인 IP (PORTFORWARDING) | **SSH 접속에 쓰는 IP** | Networking → IP 생성 |
| 포트포워딩 | 추가 공인 IP:포트 → VM 사설 IP:22 | Virtual Machine → VM 선택 → 접속 설정 |
| 방화벽 규칙 | external → `PF_<공인IP>_22_22_TCP` 22번 허용 | Networking → 방화벽 설정 |
| SSH Keypair | VM 생성 시 지정한 키페어의 개인키(.pem) | Server → SSH Key |

## 설정 순서

1. **추가 공인 IP 만들기**
   - Networking → IP 생성으로 추가 IP를 만듭니다.
   - 기본 IP(SRCNAT)는 포트포워딩에 쓰지 않습니다.

2. **포트포워딩 등록** (Virtual Machine → VM 선택 → 접속 설정)

   | 항목 | 값 |
   |---|---|
   | Private Port | 22 |
   | Public IP | 1단계에서 만든 추가 IP |
   | Public Port | 22, 또는 외부에 노출할 다른 포트 |
   | Protocol | TCP |

   - Public Port **11000~12500은 예약 범위**라 쓸 수 없습니다.

3. **방화벽 Inbound 허용** (Networking → 방화벽 설정)

   | 항목 | 값 |
   |---|---|
   | Action | Allow |
   | Src Network | external |
   | Src CIDR | 접속할 PC의 공인 IP/32 (권장) |
   | Protocol | TCP |
   | Destination | 2단계에서 생긴 `PF_<추가공인IP>_22_22_TCP` |
   | Dest Port | 22 |

4. **(필요하면) Outbound 허용**
   - VM에서 외부로 나가는 통신(apt 등)이 필요하면 `VM 사설 IP/32 → external, ALL` 규칙을 추가합니다.

5. **접속**

   ```bash
   ssh -i <키페어>.pem ubuntu@<추가 공인 IP>
   ```

   - 개인키는 VM에 지정한 키페어의 것을 씁니다. `chmod 400 <키페어>.pem`이 필요할 수 있습니다.
   - Ubuntu 이미지의 사용자명은 보통 `ubuntu`입니다. 안 되면 `root`로 시도합니다.
   - Public Port를 22가 아닌 값으로 정했다면 `-p <Public Port>`를 붙입니다.

## 예시: 접속되는 상태의 VM

실제 값은 예시 값으로 바꿨습니다.

| 항목 | 값 |
|---|---|
| VM | Ubuntu 24.04, 1vCore/1GB, DX-M1 |
| Tier | 10.217.0.0/18 |
| 사설 IP | 10.217.0.157 |
| 기본 IP (SRCNAT) | 203.0.113.10 (포트포워딩 없음) |
| 추가 IP (PORTFORWARDING) | 203.0.113.20 (SSH 접속용) |
| 포트포워딩 | 203.0.113.20:22 → VM:22, TCP |

방화벽 규칙:

| No | Source | Destination | Port | 비고 |
|---|---|---|---|---|
| 1 | external / all | 다른 Tier / `PF_203.0.113.10_22_22_TCP` | 22 | 이 VM에는 적용되지 않음 |
| 2 | external / all | 다른 Tier / `PF_203.0.113.10_22_22_TCP` | 전체 | 이 VM에는 적용되지 않음, TCP 전체 개방(위험) |
| 3 | VM Tier / 10.217.0.157/32 | external / all | ALL | Outbound 허용 |
| **4** | **external / all** | **any / `PF_203.0.113.20_22_22_TCP`** | **22** | **Inbound 22 허용 (접속을 가능하게 하는 규칙)** |

## 접속이 안 될 때 확인할 것

- **방화벽 규칙의 Destination이 내 VM의 포트포워딩인가?**
  - 다른 Tier나 다른 공인 IP의 포트포워딩(`PF_<다른IP>_…`)을 대상으로 한 규칙은 내 VM에 적용되지 않습니다.
  - 위 예시의 1·2번 규칙이 그런 경우입니다. 4번 규칙과 추가 IP 포트포워딩이 생기기 전에는 이 VM으로 들어오는 SSH 경로가 없었을 가능성이 높습니다.
- **기본 IP(SRCNAT)로 접속하고 있지 않은가?** SSH는 포트포워딩을 등록한 추가 IP로 접속해야 합니다.
- **포트포워딩의 Public Port가 예약 범위(11000~12500)는 아닌가?**
- **개인키와 사용자명이 맞는가?** (`ubuntu` / `root`)

## 보안 권장 사항

- Inbound 22번 규칙의 Source를 `all` 대신 **접속할 IP/32**로 좁힙니다.
- TCP 전체 포트를 외부에 연 규칙(콘솔에서 Risk 빨강으로 표시)은 쓰지 않으면 삭제합니다.
- 쓰지 않는 포트포워딩과 그 포트포워딩을 대상으로 한 방화벽 규칙은 함께 정리합니다.

### 위 예시 VM에서 정리하면 좋은 것

- **4번 규칙**: Source가 all이라 전 세계에서 22번에 접근할 수 있습니다. 회사나 집의 IP/32로 좁히는 것을 권장합니다.
- **2번 규칙**: TCP 전체 포트를 외부 전체에 열어 두었습니다(Risk 빨강). 쓰지 않는다면 1번과 함께 삭제하는 것이 좋습니다.
