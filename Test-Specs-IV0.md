# Test Specs — IV0 플랫폼 설치·운영 CLI (mc-admin-cli)
> 생성: 2026-10-13 · 기준: v07
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases) · [TC-ADMIN](Test-Cases-ADMIN)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다.
IV0 는 브라우저 없이 설치 대상 서버의 터미널 명령으로 확인하는 CLI 테스트입니다. 의존은 `@playwright/test` 뿐이라, **이미 설치된 Playwright 프로젝트의 `tests/iv0/` 에 공용 헬퍼 [`_cli.ts`](#공용-헬퍼-_clits) 와 spec 파일을 복사하면** 실행됩니다.

## 실행 방법

```bash
# 원격 서버(ssh)에서 실행 — 상태를 바꾸지 않는 시나리오만 실행되고 나머지는 건너뜀
ADMIN_CLI_SSH=ubuntu@<host> ADMIN_CLI_SSH_KEY=<key.pem> ADMIN_CLI_BIN=~/mc-admin-cli/bin npx playwright test tests/iv0

# 시나리오 1건
ADMIN_CLI_SSH=ubuntu@<host> ADMIN_CLI_SSH_KEY=<key.pem> npx playwright test tests/iv0/IV0_S14.spec.ts

# 설치·삭제 등 서버 상태를 바꾸는 시나리오(전용 테스트 서버에서만)
ADMIN_CLI_ALLOW_DESTRUCTIVE=1 ADMIN_CLI_SSH=ubuntu@<host> ADMIN_CLI_SSH_KEY=<key.pem> npx playwright test tests/iv0/IV0_S01.spec.ts
```

| 환경변수 | 기본값 | 사용 시나리오 | 설명 |
|---|---|---|---|
| `ADMIN_CLI_SSH` | (없음 = 로컬) | 전체 | 설치 대상 ssh 주소 |
| `ADMIN_CLI_SSH_KEY` | (없음) | 전체 | ssh 개인키 경로 |
| `ADMIN_CLI_BIN` | `~/mc-admin-cli/bin` | 전체 | mc-admin-cli bin 경로 |
| `ADMIN_CLI_ALLOW_DESTRUCTIVE` | (없음) | S01 S02 S05~S12 S24 S26 | `1` 이면 서버 상태를 바꾸는 시나리오 실행 |
| `ADMIN_CLI_ALLOW_REINSTALL` | (없음) | S01 S02 S10 | `1` 이면 기존 mc- 컨테이너가 있어도 설치 진행 |
| `ADMIN_CLI_DOMAIN` | (없음 = Enter, localhost) | S01 | 도메인 입력값. IP 면 자체 서명 인증서 경로 |
| `ADMIN_CLI_FQDN` | (없음) | S02 S10 | 실제 도메인(Let's Encrypt) |
| `ADMIN_CLI_PUBLIC_HOST` | (없음) | S03 | 외부에서 접속할 서버 주소 |
| `ADMIN_CLI_PORTS` | `80,443,3001,33002,7780,9090,9000,3000` | S03 | 점검할 포트 |
| `ADMIN_CLI_DEFAULT_WORKSPACE` / `_PROJECT` | `ws01` / `default` | S04 | 초기화로 생성되는 기본 workspace/project |
| `ADMIN_CLI_TARGET_SERVICE` | `mc-data-manager` | S07 S08 | 대상 서비스(`all`=전체, S08) |
| `ADMIN_CLI_K8S_PROVIDER` / `_VALUES` | `minikube` / `../helm-chart/values.yaml` | S11~S13 | K8s 배포 대상 |
| `ADMIN_CLI_ECHO_PORT` | `18999` | S14~S18 | 임시 echo 서버 포트(대상 서버 127.0.0.1) |
| `ADMIN_CLI_TB_AUTH` | `default:default` | S15 S21~S25 | mc-infra-manager Basic 인증 |
| `ADMIN_CLI_API_CONFIG` | (없음 = api.yaml 호스트명→localhost 사본) | S20~S22 | mcc api 설정 파일 |
| `ADMIN_CLI_CSP` / `ADMIN_CLI_CRED_FILE` | `aws` / (없음) | S24 | 등록할 CSP, credential key=value 파일(이 PC) |
| `ADMIN_CLI_INIT_INPUT` | `y\n1\ny\n` | S26 | infra-init 대화형 입력 |

결과: 명령 출력이 Playwright 리포트 첨부로 남습니다(비밀번호·credential 값은 첨부 전에 가림). 화면이 없어 영상은 생성되지 않습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [공용 헬퍼](#공용-헬퍼-_clits) | `tests/iv0/_cli.ts` | 179 | 1754fd79 |
| [IV0_S01](#iv0_s01) | → [TC-ADMIN-001](Test-Specs-ADMIN#tc-admin-001) | | |
| [IV0_S02](#iv0_s02) | → [TC-ADMIN-002](Test-Specs-ADMIN#tc-admin-002) | | |
| [IV0_S03](#iv0_s03) | → [TC-ADMIN-003](Test-Specs-ADMIN#tc-admin-003) | | |
| [IV0_S04](#iv0_s04) | → [TC-ADMIN-004](Test-Specs-ADMIN#tc-admin-004) | | |
| [IV0_S05](#iv0_s05) | → [TC-ADMIN-005](Test-Specs-ADMIN#tc-admin-005) | | |
| [IV0_S06](#iv0_s06) | → [TC-ADMIN-006](Test-Specs-ADMIN#tc-admin-006) | | |
| [IV0_S07](#iv0_s07) | → [TC-ADMIN-007](Test-Specs-ADMIN#tc-admin-007) | | |
| [IV0_S08](#iv0_s08) | → [TC-ADMIN-008](Test-Specs-ADMIN#tc-admin-008) | | |
| [IV0_S09](#iv0_s09) | → [TC-ADMIN-009](Test-Specs-ADMIN#tc-admin-009) | | |
| [IV0_S10](#iv0_s10) | → [TC-ADMIN-010](Test-Specs-ADMIN#tc-admin-010) | | |
| [IV0_S11](#iv0_s11) | → [TC-ADMIN-011](Test-Specs-ADMIN#tc-admin-011) | | |
| [IV0_S12](#iv0_s12) | → [TC-ADMIN-012](Test-Specs-ADMIN#tc-admin-012) | | |
| [IV0_S13](#iv0_s13) | → [TC-ADMIN-013](Test-Specs-ADMIN#tc-admin-013) | | |
| [IV0_S14](#iv0_s14) | → [TC-ADMIN-014](Test-Specs-ADMIN#tc-admin-014) | | |
| [IV0_S15](#iv0_s15) | → [TC-ADMIN-015](Test-Specs-ADMIN#tc-admin-015) | | |
| [IV0_S16](#iv0_s16) | → [TC-ADMIN-016](Test-Specs-ADMIN#tc-admin-016) | | |
| [IV0_S17](#iv0_s17) | → [TC-ADMIN-017](Test-Specs-ADMIN#tc-admin-017) | | |
| [IV0_S18](#iv0_s18) | → [TC-ADMIN-018](Test-Specs-ADMIN#tc-admin-018) | | |
| [IV0_S19](#iv0_s19) | → [TC-ADMIN-019](Test-Specs-ADMIN#tc-admin-019) | | |
| [IV0_S20](#iv0_s20) | → [TC-ADMIN-020](Test-Specs-ADMIN#tc-admin-020) | | |
| [IV0_S21](#iv0_s21) | → [TC-ADMIN-021](Test-Specs-ADMIN#tc-admin-021) | | |
| [IV0_S22](#iv0_s22) | → [TC-ADMIN-022](Test-Specs-ADMIN#tc-admin-022) | | |
| [IV0_S23](#iv0_s23) | → [TC-ADMIN-023](Test-Specs-ADMIN#tc-admin-023) | | |
| [IV0_S24](#iv0_s24) | → [TC-ADMIN-024](Test-Specs-ADMIN#tc-admin-024) | | |
| [IV0_S25](#iv0_s25) | → [TC-ADMIN-025](Test-Specs-ADMIN#tc-admin-025) | | |
| [IV0_S26](#iv0_s26) | → [TC-ADMIN-026](Test-Specs-ADMIN#tc-admin-026) | | |

## 공용 헬퍼 _cli.ts

`tests/iv0/_cli.ts` · 179줄 · 해시 `1754fd79`

````ts
import { expect, test, type TestInfo } from '@playwright/test';
import { spawn } from 'node:child_process';

// IV0 공용 헬퍼 — mc-admin-cli(CLI) 테스트를 설치 대상 서버의 터미널 명령으로 실행한다.
// 외부 의존은 @playwright/test 뿐이다. 이미 설치된 Playwright 프로젝트의 tests/iv0/ 에 이 파일과 spec 을 함께 복사한다.
//
// 공통 환경변수
//   ADMIN_CLI_SSH          설치 대상 ssh 주소(예: ubuntu@1.2.3.4). 비우면 로컬에서 실행
//   ADMIN_CLI_SSH_KEY      ssh 개인키 경로(선택)
//   ADMIN_CLI_BIN          mc-admin-cli 의 bin 경로 (기본 ~/mc-admin-cli/bin)
//   ADMIN_CLI_TB_AUTH      mc-infra-manager Basic 인증 user:password (기본 default:default)
//   ADMIN_CLI_ALLOW_DESTRUCTIVE=1  설치·삭제처럼 서버 상태를 바꾸는 TC 실행 허용(기본: 건너뜀)

export const SSH = process.env.ADMIN_CLI_SSH ?? '';
export const KEY = process.env.ADMIN_CLI_SSH_KEY ?? '';
export const BIN = process.env.ADMIN_CLI_BIN ?? '~/mc-admin-cli/bin';
export const TB_AUTH = process.env.ADMIN_CLI_TB_AUTH ?? 'default:default';
export const TB = 'http://localhost:1323/tumblebug';

export type Run = { code: number; out: string };

const q = (s: string) => `'${s.replace(/'/g, `'\\''`)}'`;

// 대상 서버에서 bash 명령 실행. stdin 으로 대화형 입력을 넘긴다. stdout+stderr 를 합쳐 돌려준다.
export function sh(cmd: string, stdin = '', timeout = 120_000): Promise<Run> {
  const args = SSH
    ? ['-o', 'StrictHostKeyChecking=accept-new', '-o', 'ServerAliveInterval=30', ...(KEY ? ['-i', KEY] : []), SSH, 'bash', '-lc', q(cmd)]
    : ['-lc', cmd];
  return new Promise((resolve) => {
    const p = spawn(SSH ? 'ssh' : 'bash', args, { env: { ...process.env, TERM: 'dumb' } });
    let out = '';
    p.stdout.on('data', (d) => (out += d));
    p.stderr.on('data', (d) => (out += d));
    const t = setTimeout(() => p.kill('SIGTERM'), timeout);
    p.on('close', (code) => { clearTimeout(t); resolve({ code: code ?? -1, out }); });
    p.stdin.end(stdin);
  });
}

// bin 폴더에서 실행 (mcc, *.sh 는 bin 기준 상대경로를 쓴다)
export const inBin = (cmd: string, stdin = '', timeout?: number) => sh(`cd ${BIN} && ${cmd}`, stdin, timeout);

// 명령 출력을 리포트에 첨부
export async function attach(testInfo: TestInfo, name: string, r: Run) {
  await testInfo.attach(name, { body: `exit=${r.code}\n${r.out}`, contentType: 'text/plain' });
}

// 서버 상태를 바꾸는 TC 는 명시적으로 허용했을 때만 실행
export function requireDestructive(what: string) {
  test.skip(process.env.ADMIN_CLI_ALLOW_DESTRUCTIVE !== '1', `${what} — 서버 상태를 바꾸므로 ADMIN_CLI_ALLOW_DESTRUCTIVE=1 일 때만 실행`);
}

// installAll.sh 의 EXPECTED_CONTAINERS / NO_HEALTH_CHECK_CONTAINERS 배열 (버전마다 다르므로 스크립트에서 읽음)
export async function readArray(name: string): Promise<string[]> {
  const r = await inBin(`sed -n '/^${name}=(/,/^)/p' installAll.sh`);
  return r.out.split('\n').map((l) => l.trim()).filter((l) => /^"[^"]+"$/.test(l)).map((l) => l.slice(1, -1));
}

// mcc infra info 출력에서 컨테이너별 상태 행을 찾는다(앞쪽 compose ps 표만 사용)
export function psLine(info: string, name: string): string | undefined {
  return info.split('[v]Status of M-CMP runtime images')[0].split('\n').find((l) => new RegExp(`^${name}\\s`).test(l));
}

// 기대 컨테이너 전체가 Up(+health check 가 있으면 healthy)인지 확인. 문제 목록을 돌려준다.
// docker compose 버전에 따라 상태가 'Up 5 minutes (healthy)' 또는 'running (healthy)' 로 나온다.
export async function unhealthy(names?: string[]): Promise<{ bad: string[]; info: Run }> {
  const info = await inBin('./mcc infra info');
  const expected = names ?? (await readArray('EXPECTED_CONTAINERS'));
  const noHealth = new Set(await readArray('NO_HEALTH_CHECK_CONTAINERS'));
  const bad: string[] = [];
  for (const name of expected) {
    const line = psLine(info.out, name);
    if (!line) bad.push(`${name}: 없음`);
    else if (!/\bUp\b|\brunning\b/.test(line) || /unhealthy|starting|restarting/i.test(line)) bad.push(`${name}: ${line.replace(/\s{2,}/g, ' ')}`);
    else if (!noHealth.has(name) && !/\(healthy\)/.test(line)) bad.push(`${name}: healthy 표시 없음`);
  }
  return { bad, info };
}

// healthy 가 될 때까지 대기
export async function waitHealthy(names?: string[], timeoutMs = 20 * 60_000) {
  let last: string[] = [];
  await expect.poll(async () => (last = (await unhealthy(names)).bad).length, { timeout: timeoutMs, intervals: [15_000] })
    .toBe(0)
    .catch(() => { throw new Error(`healthy 아닌 컨테이너:\n${last.join('\n')}`); });
}

// M-CMP(mcc compose 프로젝트) 컨테이너 이름 목록 — 이름이 mc- 로 시작하는 다른 제품 컨테이너(mc-terrarium 등)는 제외
export async function mcContainers(all = true): Promise<string[]> {
  const r = await sh(`docker ps ${all ? '-a' : ''} --filter label=com.docker.compose.project=mcc --format '{{.Names}}'`);
  return r.out.split('\n').map((s) => s.trim()).filter(Boolean);
}

// 클린 설치 TC 의 선행 상태: mc- 컨테이너가 없어야 한다
export async function requireClean() {
  const existing = await mcContainers();
  if (existing.length && process.env.ADMIN_CLI_ALLOW_REINSTALL !== '1') {
    throw new Error(`M-CMP(mcc) 컨테이너 ${existing.length}개가 이미 있습니다. 클린 설치가 아니면 TC-ADMIN-005(cleanAll.sh) 후 실행하거나 ADMIN_CLI_ALLOW_REINSTALL=1 로 진행하세요.`);
  }
}

// mc-infra-manager(tumblebug) REST 호출 — 대상 서버의 localhost 기준
export async function tb(path: string, method = 'GET', body?: unknown): Promise<{ status: number; json: any; raw: string }> {
  const data = body === undefined ? '' : ` -H 'Content-Type: application/json' -d ${q(JSON.stringify(body))}`;
  const r = await sh(`curl -s -u ${q(TB_AUTH)} -X ${method} -w '\\n%{http_code}' ${q(TB + path)}${data}`);
  const lines = r.out.trimEnd().split('\n');
  const status = Number(lines.pop());
  const raw = lines.join('\n');
  let json: any = null;
  try { json = JSON.parse(raw); } catch { /* 본문이 JSON 이 아님 */ }
  return { status, json, raw };
}

// mc-iam-manager 플랫폼 관리자 토큰 — 계정은 대상 서버 .env 에서 읽고 화면·리포트에 남기지 않는다
export async function iamToken(): Promise<string> {
  const env = `${BIN}/../conf/docker/conf/mc-iam-manager/.env`;
  const r = await sh(
    `set -a; . ${env}; set +a; ` +
      `curl -s -X POST http://localhost:5000/api/auth/login -H 'Content-Type: application/json' ` +
      `-d "{\\"id\\":\\"$MC_IAM_MANAGER_PLATFORMADMIN_ID\\",\\"password\\":\\"$MC_IAM_MANAGER_PLATFORMADMIN_PASSWORD\\"}"`,
  );
  const token = (() => { try { return JSON.parse(r.out).access_token as string; } catch { return ''; } })();
  expect(token, `플랫폼 관리자 로그인 실패: ${r.out.slice(0, 200)}`).toBeTruthy();
  return token;
}

// mc-iam-manager POST */list 호출
export async function iamList(token: string, path: string): Promise<any> {
  const r = await sh(`curl -s -X POST ${q('http://localhost:5000' + path)} -H 'Content-Type: application/json' -H ${q('Authorization: Bearer ' + token)} -d '{}'`);
  try { return JSON.parse(r.out); } catch { return r.out; }
}

// ── mcc rest 검증용 echo 서버 ─────────────────────────────────────────────
// 대상 서버에 받은 요청(method, path, headers, body)을 JSON 으로 돌려주는 임시 서버를 띄운다.
// ?status=NNN 이면 그 상태 코드로 응답한다. 테스트 끝에 stopEcho() 로 종료.
export const ECHO_PORT = Number(process.env.ADMIN_CLI_ECHO_PORT ?? 18999);
export const ECHO = `http://127.0.0.1:${ECHO_PORT}/echo`;
const ECHO_PY = `
import json, sys
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse, parse_qs
class H(BaseHTTPRequestHandler):
    def _h(self):
        n = int(self.headers.get('Content-Length') or 0)
        body = self.rfile.read(n).decode() if n else ''
        st = int(parse_qs(urlparse(self.path).query).get('status', ['200'])[0])
        out = json.dumps({'method': self.command, 'path': self.path, 'headers': dict(self.headers), 'body': body}).encode()
        self.send_response(st); self.send_header('Content-Type', 'application/json'); self.send_header('X-Echo', 'iv0')
        self.send_header('Content-Length', str(len(out))); self.end_headers()
        if self.command != 'HEAD': self.wfile.write(out)
    do_GET = do_POST = do_PUT = do_PATCH = do_DELETE = do_HEAD = _h
    def log_message(self, *a): pass
HTTPServer(('127.0.0.1', int(sys.argv[1])), H).serve_forever()
`;
export async function startEcho() {
  await sh(`cat > /tmp/iv0-echo.py <<'PYEOF'\n${ECHO_PY}\nPYEOF\nnohup python3 /tmp/iv0-echo.py ${ECHO_PORT} >/dev/null 2>&1 & echo $! > /tmp/iv0-echo.pid; sleep 1`);
  expect((await sh(`curl -s -o /dev/null -w '%{http_code}' ${ECHO}`)).out, 'echo 서버 기동 실패').toBe('200');
}
export async function stopEcho() {
  await sh('kill $(cat /tmp/iv0-echo.pid) 2>/dev/null; rm -f /tmp/iv0-echo.pid /tmp/iv0-echo.py');
}
// mcc 출력에서 echo 응답 JSON 을 찾는다
export function echoed(out: string): any {
  const m = out.match(/\{"method".*\}/);
  return m ? JSON.parse(m[0]) : null;
}

// ── mcc api 설정 ────────────────────────────────────────────────────────
// conf/api.yaml 의 baseurl 은 docker 내부 호스트명(http://mc-infra-manager:1323 …)이라 서버 셸에서는 풀리지 않는다.
// 문서 안내대로 '실제 서버 주소에 맞게' 호스트명만 localhost 로 바꾼 사본(/tmp/iv0-api.yaml)을 만든다.
// ADMIN_CLI_API_CONFIG 를 주면 그 파일을 그대로 쓴다.
export async function apiConfig(): Promise<string> {
  if (process.env.ADMIN_CLI_API_CONFIG) return process.env.ADMIN_CLI_API_CONFIG;
  await inBin(`sed -E 's#(baseurl: *"?https?://)[a-z0-9-]+:#\\1localhost:#' ../conf/api.yaml > /tmp/iv0-api.yaml`);
  return '/tmp/iv0-api.yaml';
}
const [TBU, TBP] = TB_AUTH.split(':');
// mc-infra-manager 호출 시 인증을 명령 인자로 덮어쓴다(--authUser/--authPassword)
export const TB_AUTH_ARGS = `--authUser ${q(TBU)} --authPassword ${q(TBP)}`;
````

## IV0_S01

→ [Test-Specs-ADMIN#tc-admin-001](Test-Specs-ADMIN#tc-admin-001) — spec 이 `tests/admin/TC-ADMIN-001.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S02

→ [Test-Specs-ADMIN#tc-admin-002](Test-Specs-ADMIN#tc-admin-002) — spec 이 `tests/admin/TC-ADMIN-002.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S03

→ [Test-Specs-ADMIN#tc-admin-003](Test-Specs-ADMIN#tc-admin-003) — spec 이 `tests/admin/TC-ADMIN-003.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S04

→ [Test-Specs-ADMIN#tc-admin-004](Test-Specs-ADMIN#tc-admin-004) — spec 이 `tests/admin/TC-ADMIN-004.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S05

→ [Test-Specs-ADMIN#tc-admin-005](Test-Specs-ADMIN#tc-admin-005) — spec 이 `tests/admin/TC-ADMIN-005.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S06

→ [Test-Specs-ADMIN#tc-admin-006](Test-Specs-ADMIN#tc-admin-006) — spec 이 `tests/admin/TC-ADMIN-006.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S07

→ [Test-Specs-ADMIN#tc-admin-007](Test-Specs-ADMIN#tc-admin-007) — spec 이 `tests/admin/TC-ADMIN-007.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S08

→ [Test-Specs-ADMIN#tc-admin-008](Test-Specs-ADMIN#tc-admin-008) — spec 이 `tests/admin/TC-ADMIN-008.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S09

→ [Test-Specs-ADMIN#tc-admin-009](Test-Specs-ADMIN#tc-admin-009) — spec 이 `tests/admin/TC-ADMIN-009.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S10

→ [Test-Specs-ADMIN#tc-admin-010](Test-Specs-ADMIN#tc-admin-010) — spec 이 `tests/admin/TC-ADMIN-010.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S11

→ [Test-Specs-ADMIN#tc-admin-011](Test-Specs-ADMIN#tc-admin-011) — spec 이 `tests/admin/TC-ADMIN-011.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S12

→ [Test-Specs-ADMIN#tc-admin-012](Test-Specs-ADMIN#tc-admin-012) — spec 이 `tests/admin/TC-ADMIN-012.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S13

→ [Test-Specs-ADMIN#tc-admin-013](Test-Specs-ADMIN#tc-admin-013) — spec 이 `tests/admin/TC-ADMIN-013.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S14

→ [Test-Specs-ADMIN#tc-admin-014](Test-Specs-ADMIN#tc-admin-014) — spec 이 `tests/admin/TC-ADMIN-014.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S15

→ [Test-Specs-ADMIN#tc-admin-015](Test-Specs-ADMIN#tc-admin-015) — spec 이 `tests/admin/TC-ADMIN-015.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S16

→ [Test-Specs-ADMIN#tc-admin-016](Test-Specs-ADMIN#tc-admin-016) — spec 이 `tests/admin/TC-ADMIN-016.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S17

→ [Test-Specs-ADMIN#tc-admin-017](Test-Specs-ADMIN#tc-admin-017) — spec 이 `tests/admin/TC-ADMIN-017.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S18

→ [Test-Specs-ADMIN#tc-admin-018](Test-Specs-ADMIN#tc-admin-018) — spec 이 `tests/admin/TC-ADMIN-018.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S19

→ [Test-Specs-ADMIN#tc-admin-019](Test-Specs-ADMIN#tc-admin-019) — spec 이 `tests/admin/TC-ADMIN-019.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S20

→ [Test-Specs-ADMIN#tc-admin-020](Test-Specs-ADMIN#tc-admin-020) — spec 이 `tests/admin/TC-ADMIN-020.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S21

→ [Test-Specs-ADMIN#tc-admin-021](Test-Specs-ADMIN#tc-admin-021) — spec 이 `tests/admin/TC-ADMIN-021.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S22

→ [Test-Specs-ADMIN#tc-admin-022](Test-Specs-ADMIN#tc-admin-022) — spec 이 `tests/admin/TC-ADMIN-022.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S23

→ [Test-Specs-ADMIN#tc-admin-023](Test-Specs-ADMIN#tc-admin-023) — spec 이 `tests/admin/TC-ADMIN-023.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S24

→ [Test-Specs-ADMIN#tc-admin-024](Test-Specs-ADMIN#tc-admin-024) — spec 이 `tests/admin/TC-ADMIN-024.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S25

→ [Test-Specs-ADMIN#tc-admin-025](Test-Specs-ADMIN#tc-admin-025) — spec 이 `tests/admin/TC-ADMIN-025.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## IV0_S26

→ [Test-Specs-ADMIN#tc-admin-026](Test-Specs-ADMIN#tc-admin-026) — spec 이 `tests/admin/TC-ADMIN-026.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).
