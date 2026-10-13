# Test Specs — IV0 플랫폼 설치 (mc-admin-cli)

> 생성: 2026-10-13 · 기준: v07 설치 검증(IV0) · 원본: 통합테스트 시나리오 엑셀(MCMP_0.7통합테스트_시나리오)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다.
IV0 는 브라우저 없이 설치 대상 서버의 터미널 명령으로 확인하는 CLI 테스트입니다. `@playwright/test` 외 의존이 없어, **이미 설치된 Playwright 프로젝트의 `tests/` 아래에 파일만 복사하면** 실행됩니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV0_S01](#iv0_s01) | `tests/iv0/IV0_S01.spec.ts` | 96 | 81fabeab |

## 실행 방법

```bash
# 원격 서버(ssh)에 설치
ADMIN_CLI_SSH=ubuntu@<host> ADMIN_CLI_SSH_KEY=<key.pem> npx playwright test tests/iv0/IV0_S01.spec.ts
# 설치 대상 서버에서 직접 실행
ADMIN_CLI_BIN=~/mc-admin-cli/bin npx playwright test tests/iv0/IV0_S01.spec.ts
```

| 환경변수 | 기본값 | 설명 |
|---|---|---|
| `ADMIN_CLI_SSH` | (없음 = 로컬) | 설치 대상 ssh 주소 |
| `ADMIN_CLI_SSH_KEY` | (없음) | ssh 개인키 경로 |
| `ADMIN_CLI_BIN` | `~/mc-admin-cli/bin` | mc-admin-cli bin 경로 |
| `ADMIN_CLI_DOMAIN` | (없음 = Enter, localhost) | 도메인 입력값. IP 를 넣으면 자체 서명 인증서(HTTPS) 경로 |
| `ADMIN_CLI_ALLOW_REINSTALL` | (없음) | `1` 이면 기존 mc- 컨테이너가 있어도 진행. 기본은 중단(사용 중인 서버 보호) |

결과: 설치 로그(`installAll.log`)와 `mcc infra info` 출력이 Playwright 리포트 첨부로 남습니다. 화면이 없어 영상은 생성되지 않습니다.

## IV0_S01

`tests/iv0/IV0_S01.spec.ts` · 96줄 · 해시 `81fabeab` · [시나리오 보기](Test-Scenarios-IV0#iv0_s01)

````ts
import { test, expect } from '@playwright/test';
import { spawn } from 'node:child_process';

// IV0_S01 : mc-admin-cli Mode A 개발 설치 (installAll.sh, 대화형 입력) — TC-ADMIN-001
// 브라우저 없이 설치 대상 서버의 터미널 명령으로 확인하는 CLI 테스트다. 외부 의존은 @playwright/test 뿐이라
// 이미 설치된 Playwright 프로젝트의 tests/ 아래에 이 파일만 복사하면 실행된다.
//
// 환경변수
//   ADMIN_CLI_SSH        설치 대상 ssh 주소(예: ubuntu@1.2.3.4). 비우면 로컬에서 실행
//   ADMIN_CLI_SSH_KEY    ssh 개인키 경로(선택)
//   ADMIN_CLI_BIN        mc-admin-cli 의 bin 경로 (기본 ~/mc-admin-cli/bin)
//   ADMIN_CLI_DOMAIN     도메인 입력값. 비우면 Enter(기본값 localhost, HTTP). IP 를 넣으면 자체 서명 인증서(HTTPS) 경로
//   ADMIN_CLI_ALLOW_REINSTALL=1  mc- 컨테이너가 이미 있어도 진행 (기본: 중단 — 사용 중인 서버를 덮어쓰지 않기 위해)
// 실행: ADMIN_CLI_SSH=ubuntu@<host> ADMIN_CLI_SSH_KEY=~/.ssh/key.pem npx playwright test tests/iv0/IV0_S01.spec.ts

const SSH = process.env.ADMIN_CLI_SSH ?? '';
const KEY = process.env.ADMIN_CLI_SSH_KEY ?? '';
const BIN = process.env.ADMIN_CLI_BIN ?? '~/mc-admin-cli/bin';
const DOMAIN = process.env.ADMIN_CLI_DOMAIN ?? '';
const INSTALL_TIMEOUT = 45 * 60_000; // 이미지 pull + 4 wave 기동 + 컨테이너 모니터링(스크립트 자체 20분)

type Run = { code: number; out: string };

// 대상 서버에서 bash 명령 실행. stdin 으로 대화형 입력을 넘긴다.
function sh(cmd: string, stdin = '', timeout = 120_000): Promise<Run> {
  const args = SSH
    ? ['-o', 'StrictHostKeyChecking=accept-new', '-o', 'ServerAliveInterval=30', ...(KEY ? ['-i', KEY] : []), SSH, 'bash', '-lc', `'${cmd.replace(/'/g, `'\\''`)}'`]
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

// installAll.sh 의 EXPECTED_CONTAINERS / NO_HEALTH_CHECK_CONTAINERS 배열을 읽는다(버전마다 목록이 달라 하드코딩하지 않음).
async function readArray(name: string): Promise<string[]> {
  const r = await sh(`cd ${BIN} && sed -n '/^${name}=(/,/^)/p' installAll.sh`);
  return r.out.split('\n').map((l) => l.trim()).filter((l) => /^"[^"]+"$/.test(l)).map((l) => l.slice(1, -1));
}

test('IV0_S01 Mode A 개발 설치 (installAll.sh → mcc infra info 전체 healthy)', async ({}, testInfo) => {
  test.setTimeout(INSTALL_TIMEOUT + 10 * 60_000);

  await test.step('1. 선행 상태 확인 (docker, mc-admin-cli, 기존 컨테이너 없음)', async () => {
    const docker = await sh('docker compose version');
    expect(docker.code, `docker compose 없음: ${docker.out}`).toBe(0);
    const files = await sh(`cd ${BIN} && ls installAll.sh mcc`);
    expect(files.code, `${BIN} 에 installAll.sh / mcc 없음: ${files.out}`).toBe(0);
    const existing = (await sh(`docker ps -a --format '{{.Names}}' | grep -E '^mc-' || true`)).out.trim();
    testInfo.annotations.push({ type: 'precondition', description: existing ? `기존 mc- 컨테이너 ${existing.split('\n').length}개` : '기존 mc- 컨테이너 없음(클린)' });
    if (existing && process.env.ADMIN_CLI_ALLOW_REINSTALL !== '1') {
      throw new Error('mc- 컨테이너가 이미 있습니다. 클린 설치가 아니면 TC-ADMIN-005(cleanAll.sh) 후 실행하거나 ADMIN_CLI_ALLOW_REINSTALL=1 로 진행하세요.');
    }
  });

  let install: Run = { code: -1, out: '' };
  await test.step(`2. installAll.sh 실행 — 모드 1(Developer) / 도메인 ${DOMAIN || 'Enter(localhost)'} / 실행 방식 2(Background)`, async () => {
    install = await sh(`cd ${BIN} && ./installAll.sh`, `1\n${DOMAIN}\n2\n`, INSTALL_TIMEOUT);
    await testInfo.attach('installAll.log', { body: install.out, contentType: 'text/plain' });
  });

  await test.step('3. 설치 완료 메시지 확인', async () => {
    expect(install.out).toContain(`Using domain: ${DOMAIN || 'localhost'}`);
    expect(install.out).toMatch(/Local HTTP mode configuration completed|Developer mode configuration completed/);
    expect(install.out, '컨테이너 모니터링이 healthy 로 끝나지 않음').toContain('All environments have been set up!');
    expect(install.code, 'installAll.sh 종료 코드').toBe(0);
    expect(install.out, 'mc-iam-manager-post-initial 미완료').not.toContain('mc-iam-manager-post-initial did not complete');
  });

  await test.step('4. ./mcc infra info 실행 → 전체 framework healthy', async () => {
    const info = await sh(`cd ${BIN} && ./mcc infra info`);
    await testInfo.attach('mcc-infra-info.txt', { body: info.out, contentType: 'text/plain' });
    expect(info.code).toBe(0);

    const expected = await readArray('EXPECTED_CONTAINERS');
    const noHealth = new Set(await readArray('NO_HEALTH_CHECK_CONTAINERS'));
    expect(expected.length, 'installAll.sh 에서 EXPECTED_CONTAINERS 를 읽지 못함').toBeGreaterThan(0);

    // 앞부분 docker compose ps 표만 본다(뒤의 images 표도 컨테이너 이름으로 시작함)
    const lines = info.out.split('[v]Status of M-CMP runtime images')[0].split('\n');
    const bad: string[] = [];
    for (const name of expected) {
      const line = lines.find((l) => new RegExp(`^${name}\\s`).test(l));
      if (!line) bad.push(`${name}: 없음`);
      else if (!/\bUp\b/.test(line) || /unhealthy|starting|restarting/i.test(line)) bad.push(`${name}: ${line.replace(/\s{2,}/g, ' ')}`);
      else if (!noHealth.has(name) && !/\(healthy\)/.test(line)) bad.push(`${name}: healthy 표시 없음`);
    }
    testInfo.annotations.push({ type: 'containers', description: `기대 ${expected.length}개 중 정상 ${expected.length - bad.length}개` });
    expect(bad, `healthy 아닌 컨테이너:\n${bad.join('\n')}`).toEqual([]);
  });
});
````
