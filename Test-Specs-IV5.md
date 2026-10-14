# Test Specs — IV5 SW 설치 (SW Catalog / App Status)

> 생성: 2026-10-14 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV5_S01](#iv5_s01) | `tests/iv5/IV5_S01.spec.ts` | 32 | 4c203285 |
| [IV5_S02](#iv5_s02) | `tests/iv5/IV5_S02.spec.ts` | 42 | eb84b3c2 |
| [IV5_S03](#iv5_s03) | `tests/iv5/IV5_S03.spec.ts` | 28 | 93f828e5 |
| [IV5_S04](#iv5_s04) | `tests/iv5/IV5_S04.spec.ts` | 37 | 86135518 |
| [IV5_S05](#iv5_s05) | `tests/iv5/IV5_S05.spec.ts` | 69 | 87f17b3d |
| [IV5_S06](#iv5_s06) | `tests/iv5/IV5_S06.spec.ts` | 47 | 987d3a9b |
| [IV5_S07](#iv5_s07) | `tests/iv5/IV5_S07.spec.ts` | 67 | d1ef508b |
| [IV5_S08](#iv5_s08) | `tests/iv5/IV5_S08.spec.ts` | 27 | b95cdfad |

## IV5_S01

`tests/iv5/IV5_S01.spec.ts` · 32줄 · 해시 `4c203285` · [시나리오 보기](Test-Scenarios-IV5#iv5_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin, selectWorkspaceProject } from '../../lib/ui';
import { CATALOG_URL, openNode, catalogFrame, deployToVm, appStatus, vmTarget } from '../../lib/iv5';

// IV5_S01 : SW Catalogs: Infra에 SW 설치 [정상, CSP별]
// Applications > SW Catalogs(iframe) → Deploy → Application Installation 모달(VM / mc{n} / g{n}-1 / SW) → Deploy
// 선행: IV3 Infra mc{n} 의 g{n}-1 Running. 같은 VM 에 IV5_S03(Nginx)도 설치하므로 여기서는 Apache HTTP Server(포트 8081)를 쓴다.
const APP = 'Apache HTTP Server';
const PORT = '8081';

for (const c of activeCsps()) {
  test(`${tid('IV5_S01', c)} SW Catalogs: Infra에 SW 설치`, async ({ page, dialogs }) => {
    await loginAsAdmin(page);
    // 선행 확인: 대상 node Running
    const st = await openNode(page, c);
    expect(st, '선행조건: 대상 node Running').toMatch(/Running/i);

    await page.goto(CATALOG_URL);
    await selectWorkspaceProject(page, 'ws01', 'default', true);
    const f = await catalogFrame(page);
    const r = await deployToVm(page, f, c, { app: APP, port: PORT });

    // 기대결과: 설치 요청 접수(오류 알럿/문구 없음)
    const errs = [...dialogs, ...r.msgs, r.after].filter((s) => /error|fail|invalid|오류|실패/i.test(s));
    expect(errs, '설치 요청 오류 없음').toEqual([]);
    // 2026-10-05 첫 실행: 요청은 접수됐으나 App Status=Failed(SSH Docker 준비 실패, g1-1 Public IP 없음)인데 통과 처리됨 → 상태까지 판정
    const s = await appStatus(page, vmTarget(c), APP);
    expect(s, 'App Status 설치 완료(Failed 면 deployment-logs 어노테이션 참조)').toMatch(/^Running$/i);
  });
}
````

## IV5_S02

`tests/iv5/IV5_S02.spec.ts` · 42줄 · 해시 `eb84b3c2` · [시나리오 보기](Test-Scenarios-IV5#iv5_s02)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { loginAsAdmin, selectWorkspaceProject } from '../../lib/ui';
import { gotoK8s, clusterCells } from '../../lib/iv3-k8s';
import { CATALOG_URL, catalogFrame, deployToK8s, appStatus } from '../../lib/iv5';

// IV5_S02 : SW Catalogs: K8s에 SW/workload 배포 [정상, CSP별]
// Applications > SW Catalogs(iframe) → Deploy → Application Installation 모달 Target Infra=K8S(namespace=Project 고정, Cluster, Helm chart)
// → Nginx Helm chart, Port 80 → Spec Check → Deploy → Applications > App Status 에서 상태 확인
// 대상: 기본 k{n} / p{n}. Azure 는 사용자 지시(2026-10-06)로 IV3_S18 클러스터 k2e(NodeGroup g2e, p2). 환경변수 K8S_CLUSTER 로 덮어쓸 수 있음.
const APP = 'Nginx';
const PORT = '80';
const CLUSTER: Record<string, string> = { Azure: 'k2e' };

for (const c of activeCsps()) {
  test(`${tid('IV5_S02', c)} SW Catalogs: K8s에 SW/workload 배포`, async ({ page, dialogs }) => {
    const prj = process.env.K8S_PROJECT || k8sProject(c); // K8S_PROJECT 로 프로젝트 지정 가능(2026-10-13 NHN: default 의 기존 vNet 사용)
    const cluster = process.env.K8S_CLUSTER || CLUSTER[c.code] || k8sName(c);
    await loginAsAdmin(page, 'ws01', prj);

    // 선행 확인: 클러스터 Active
    await gotoK8s(page, prj);
    // 목록이 늦게 채워짐(2026-10-06: 진입 직후 읽으면 행 없음) → 행이 나올 때까지 대기
    let cells: Record<string, string> = {};
    await expect.poll(async () => (cells = await clusterCells(page, cluster)).status ?? '', { timeout: 60_000, intervals: [3000] }).not.toBe('');
    test.info().annotations.push({ type: 'cluster', description: `${prj}/${cluster}: status=${cells.status ?? '(목록에 없음)'} version=${cells.version ?? ''} nodegroup=${cells.nodegroup ?? ''}` });
    expect(cells.status, `선행조건: 클러스터 ${cluster} Active`).toMatch(/Active/i);

    await page.goto(CATALOG_URL);
    await selectWorkspaceProject(page, 'ws01', prj, true);
    const f = await catalogFrame(page, prj);
    const r = await deployToK8s(page, f, cluster, { app: APP, port: PORT });

    const errs = [...dialogs, ...r.msgs, r.after].filter((s) => /error|fail|invalid|오류|실패/i.test(s));
    expect(errs, '배포 요청 오류 없음').toEqual([]);
    // 기대결과: 배포 요청 접수 + App Status Running
    const s = await appStatus(page, { key: cluster, project: prj }, APP);
    expect(s, 'App Status 에 배포 SW 행 표시').not.toBe('');
    expect(s, 'App Status 배포 완료(Failed 면 deployment-logs 어노테이션 참조)').toMatch(/^Running$/i);
  });
}
````

## IV5_S03

`tests/iv5/IV5_S03.spec.ts` · 28줄 · 해시 `93f828e5` · [시나리오 보기](Test-Scenarios-IV5#iv5_s03)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { openNode, installFromNode, appStatus, vmTarget } from '../../lib/iv5';

// IV5_S03 : Infra 상세 Install SW 버튼으로 SW 설치 [정상, CSP별]
// Infra Workloads > mc{n} > node g{n}-1 > Node Info 'Install SW' → "Install SW — Node [g{n} / g{n}-1]" 모달(대상 고정)
// → Nginx 선택 → Spec Check → Deploy → Applications > App Status 에서 상태 확인
const APP = 'Nginx';
const PORT = '8082';

for (const c of activeCsps()) {
  test(`${tid('IV5_S03', c)} Infra 상세 Install SW 버튼으로 SW 설치`, async ({ page, dialogs }) => {
    await loginAsAdmin(page);
    const st = await openNode(page, c);
    expect(st, '선행조건: 대상 node Running').toMatch(/Running/i);

    const r = await installFromNode(page, c, { app: APP, port: PORT });

    const errs = [...dialogs, ...r.msgs, r.after].filter((s) => /error|fail|invalid|오류|실패/i.test(s));
    expect(errs, '설치 요청 오류 없음').toEqual([]);
    // 기대결과: 진행/완료 상태 표시
    const s = await appStatus(page, vmTarget(c), APP);
    expect(s, 'App Status 에 설치 SW 행 표시').not.toBe('');
    expect(s, 'App Status 설치 완료(Failed 면 deployment-logs 어노테이션 참조)').toMatch(/^Running$/i);
  });
}
````

## IV5_S04

`tests/iv5/IV5_S04.spec.ts` · 37줄 · 해시 `86135518` · [시나리오 보기](Test-Scenarios-IV5#iv5_s04)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { openNode, termRunLong } from '../../lib/iv5';
import { openNodeTerminal, termRun } from '../../lib/iv4-infra';

// IV5_S04 : Terminal 로 VM 접속·Docker 확인 (SW 설치 후) [정상, CSP별]
// Infra Workloads > mc{n} > node g{n}-1 > Node Info Public IP 옆 'Terminal' → Confirm → Remote Terminal(xterm)
// 1) 접속 확인: echo hello / whoami / hostname   2) Docker 확인: which docker / docker version 2>&1 / sudo docker version 2>&1
// 선행: IV5_S03 으로 SW 설치 완료(App Status Running) → Docker 가 준비되어 있어야 함.
// 2026-10-06 배경: Public IP 가 Tumblebug 에 없을 때 Terminal 명령 출력이 비어 있었고 SW 설치도 실패했다(설치 전 docker: command not found 는 정상).
for (const c of activeCsps()) {
  test(`${tid('IV5_S04', c)} Terminal 로 VM 접속·Docker 확인`, async ({ page }) => {
    await loginAsAdmin(page);
    const st = await openNode(page, c);
    expect(st, '선행조건: 대상 node Running').toMatch(/Running/i);
    await openNodeTerminal(page);

    // 1) 접속 확인 — 출력이 비어 있으면 원격 명령 경로(SSH/Public IP) 문제
    expect(await termRun(page, 'echo hello'), 'echo 출력').toContain('hello');
    const who = await termRun(page, 'whoami');
    expect(who, 'whoami 출력').not.toBe('');
    expect(await termRun(page, 'hostname'), 'hostname 출력').not.toBe('');

    // 2) Docker 확인 — 오류 출력도 보이도록 2>&1
    const which = await termRun(page, 'which docker');
    expect(which, 'docker 설치 경로(IV5_S03 설치로 준비됨)').toMatch(/\/docker\b/);
    // 출력이 길어 termRunLong 사용(앞부분은 화면 밖으로 밀릴 수 있어 끝부분 Server 섹션으로 판정)
    const plain = await termRunLong(page, 'docker version 2>&1');
    // sudo 없이: docker 그룹이 아니면 permission denied 가 날 수 있음 → 판정에 쓰지 않고 기록만
    test.info().annotations.push({ type: 'docker-no-sudo', description: /permission denied/i.test(plain) ? `권한 오류(${who} 가 docker 그룹 아님)` : /Server/.test(plain) ? 'Server 응답' : '기타(terminal 어노테이션 참조)' });
    const sudo = await termRunLong(page, 'sudo docker version 2>&1');
    expect(sudo, 'sudo docker version: Server(데몬 응답)').toMatch(/Server/);
    expect(sudo, 'sudo docker version: Engine 버전').toMatch(/Version:\s*\d+\.\d+/);
  });
}
````

## IV5_S05

`tests/iv5/IV5_S05.spec.ts` · 69줄 · 해시 `87f17b3d` · [시나리오 보기](Test-Scenarios-IV5#iv5_s05)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { openNode, appStatus, vmTarget, termRunLong, appAction } from '../../lib/iv5';
import { openNodeTerminal } from '../../lib/iv4-infra';

// IV5_S05 : [Infra] 설치된 SW 호출 확인 — Apache(8081)·Nginx(8082) HTTP 응답 [정상, CSP별]  (사용자 지시 2026-10-07)
// 대상: Infra node (K8s 아님). 선행: IV5_S01(Apache 8081)·IV5_S03(Nginx 8082) 설치, 대상 node Running (Suspend 상태면 Resume 후)
// 화면: Infra Workloads > mc{n} > node g{n}-1 > Node Info Terminal(Remote Terminal) + Applications > App Status
// 절차: 1.node Running 확인 2.App Status 에서 두 SW 상태 확인(기록) 3.Terminal 에서 curl http://localhost:{port}/ → HTTP 200 + 기본 페이지 본문 4.공인 IP:{port} 외부 호출 결과 기록
// 기대결과: Apache(8081)·Nginx(8082) 가 HTTP 200 과 기본 페이지 본문으로 응답
// 판정: HTTP 200 + 응답 헤더 Server 값. 본문은 Nginx 만 기본 페이지 문구로 확인(Apache 컨테이너의 기본 응답은 'It works!' 가 아니라 HTML 4.01 형식 페이지였음, 2026-10-07 → 본문 앞부분은 기록만)
const APPS = [
  { name: 'Apache HTTP Server', port: '8081', server: /Server:\s*Apache/i, sign: null as RegExp | null },
  { name: 'Nginx', port: '8082', server: /Server:\s*nginx/i, sign: /Welcome to nginx/i },
];

for (const c of activeCsps()) {
  test(`${tid('IV5_S05', c)} [Infra] 설치된 SW 호출 확인: Apache(8081)·Nginx(8082) HTTP 응답`, async ({ page, request }) => {
    test.setTimeout(30 * 60_000);
    test.info().annotations.push({ type: 'target', description: 'Infra node (K8s 아님): mc/g-1 의 Docker 컨테이너 SW' });
    await loginAsAdmin(page);
    const st = await openNode(page, c);
    expect(st, '선행조건: 대상 node Running').toMatch(/Running/i);
    const pip = (await page.getByText('Public IP(IPv4)', { exact: true }).locator('xpath=following-sibling::*[1]').first().innerText().catch(() => '')).trim();

    // 2. App Status 상태 기록. VM 을 Suspend→Resume 하면 Docker 컨테이너가 다시 올라오지 않아 Stopped(Resume 직후에는 Error)로 보인다(2026-10-07 AWS 관찰).
    //    Stopped 이면 App Status 의 'Start' 로 기동한 뒤 호출한다.
    const statuses: Record<string, string> = {};
    for (const a of APPS) {
      statuses[a.name] = await appStatus(page, vmTarget(c), a.name, 3 * 60_000);
      if (/stopped/i.test(statuses[a.name])) {
        await appAction(page, vmTarget(c), a.name, 'Start');
        statuses[a.name] += ` → Start → ${await appStatus(page, vmTarget(c), a.name, 5 * 60_000)}`;
      }
    }
    test.info().annotations.push({ type: 'app-status-summary', description: JSON.stringify(statuses) });

    // 3. Terminal 에서 호출(localhost)
    await openNode(page, c);
    await openNodeTerminal(page);
    const dock = await termRunLong(page, 'sudo docker ps --format "{{.Names}} {{.Status}} {{.Ports}}"');
    test.info().annotations.push({ type: 'docker-ps', description: dock.replace(/\s+/g, ' ').slice(0, 300) });
    const results: string[] = [];
    for (const a of APPS) {
      const code = await termRunLong(page, `curl -s -o /dev/null -w "HTTP_%{http_code}" -m 5 http://localhost:${a.port}/`);
      const hdr = await termRunLong(page, `curl -sI -m 5 http://localhost:${a.port}/ | grep -i "^server"`);
      const body = await termRunLong(page, `curl -s -m 5 http://localhost:${a.port}/ | head -c 100`);
      results.push(`${a.name}(:${a.port}) code=${code.replace(/\s+/g, ' ').slice(-12)} ${hdr.replace(/\s+/g, ' ').slice(-30)} body=${body.replace(/\s+/g, ' ').slice(0, 70)}`);
      expect.soft(code, `${a.name} localhost:${a.port} HTTP 200`).toContain('HTTP_200');
      expect.soft(hdr, `${a.name} 응답 헤더 Server`).toMatch(a.server);
      if (a.sign) expect.soft(body, `${a.name} 본문`).toMatch(a.sign);
    }
    test.info().annotations.push({ type: 'localhost-call', description: results.join(' | ') });

    // 4. 외부 호출(공인 IP) — 보안그룹 등으로 차단될 수 있어 기록만
    const ext: string[] = [];
    for (const a of APPS) {
      try {
        const r = await request.get(`http://${pip}:${a.port}/`, { timeout: 10_000, failOnStatusCode: false });
        ext.push(`${a.name}(:${a.port}) ${r.status()} ${(await r.text()).replace(/\s+/g, ' ').slice(0, 50)}`);
      } catch (e) {
        ext.push(`${a.name}(:${a.port}) 외부 호출 불가(${String(e).split('\n')[0].slice(0, 60)})`);
      }
    }
    test.info().annotations.push({ type: 'external-call', description: `${pip}: ${ext.join(' | ')}` });
  });
}
````

## IV5_S06

`tests/iv5/IV5_S06.spec.ts` · 47줄 · 해시 `987d3a9b` · [시나리오 보기](Test-Scenarios-IV5#iv5_s06)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { appStatus } from '../../lib/iv5';

// IV5_S06 : [K8s] 설치된 Nginx(Helm) 동작 확인 — 상태·Health Check·Pod [정상, CSP별]  (사용자 지시 2026-10-07)
// 대상: K8s cluster (Infra 아님). 선행: IV5_S02(Nginx Helm 배포) 완료, K8s Active (Project p{n})
// 화면: Applications > App Status(Project p{n}) > K8S 행 선택 > Application Detail(Status, Health Check, Network & Service Information)
// 절차: 1.App Status 에서 K8S (p{n} / {cluster}) Nginx for Kubernetes Running 확인 2.행 선택 → Application Detail: Status Running, Health Check Healthy, Pod n/n running, Service Port 80
// 기대결과: Nginx(Helm) 가 Running / Healthy 이고 Pod 가 모두 running. PUBLIC IP 가 있으면 호출 확인(AWS 는 비어 있음 → 상태/Health 로 확인)
// 대상 클러스터: 기본 k{n}, K8S_CLUSTER 로 변경(v07 AWS: k1d)
const APP = 'Nginx for Kubernetes';

for (const c of activeCsps()) {
  test(`${tid('IV5_S06', c)} [K8s] 설치된 Nginx(Helm) 동작 확인: 상태·Health Check·Pod`, async ({ page, request }) => {
    const prj = process.env.K8S_PROJECT || k8sProject(c); // K8S_PROJECT 로 프로젝트 지정 가능(2026-10-13 NHN: default 의 기존 vNet 사용)
    const cluster = process.env.K8S_CLUSTER || k8sName(c);
    test.info().annotations.push({ type: 'target', description: `K8s cluster (Infra 아님): ${prj} / ${cluster}` });
    await loginAsAdmin(page, 'ws01', prj);
    const s = await appStatus(page, { key: cluster, project: prj }, APP, 3 * 60_000);
    expect(s, `App Status ${APP} Running`).toMatch(/^Running$/i);

    // 상세: 행(앱 이름) 클릭 → Application Detail
    const f = page.frames().find((x) => x.url().includes('/applications/status'))!;
    await f.getByText(APP, { exact: true }).first().click();
    await expect(f.getByText('Application Detail').first()).toBeVisible({ timeout: 30_000 });
    await page.waitForTimeout(3000);
    const body = (await f.locator('body').innerText()).replace(/\s+/g, ' ');
    const detail = body.slice(body.indexOf('Application Detail'), body.indexOf('Application Detail') + 1600);
    test.info().annotations.push({ type: 'app-detail', description: detail.slice(0, 700) });
    expect(detail, 'Status Running').toMatch(/Status:\s*Running/i);
    expect(detail, 'Health Check Healthy').toMatch(/Health Check:\s*Healthy/i);
    const pod = detail.match(/(\d+)\/(\d+) running/);
    test.info().annotations.push({ type: 'pods', description: pod ? pod[0] : '(Pod 정보 없음)' });
    expect(pod, 'Pod running 표시').not.toBeNull();
    expect(pod![1], 'Pod 모두 running').toBe(pod![2]);
    // PUBLIC IP 가 있으면 호출(없으면 기록만)
    const pubIp = detail.match(/PUBLIC IP[^0-9]{0,40}(\d+\.\d+\.\d+\.\d+)/)?.[1];
    if (pubIp) {
      const r = await request.get(`http://${pubIp}/`, { timeout: 10_000, failOnStatusCode: false }).catch((e) => e);
      test.info().annotations.push({ type: 'external-call', description: `${pubIp}: ${typeof r.status === 'function' ? r.status() : String(r).split('\n')[0].slice(0, 80)}` });
    } else {
      test.info().annotations.push({ type: 'external-call', description: '서비스 PUBLIC IP 없음 → 외부 호출 불가(상태/Health Check 로 확인)' });
    }
  });
}
````

## IV5_S07

`tests/iv5/IV5_S07.spec.ts` · 67줄 · 해시 `d1ef508b` · [시나리오 보기](Test-Scenarios-IV5#iv5_s07)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { openNode, appStatus, vmTarget, termRunLong, appAction, waitUninstalled } from '../../lib/iv5';
import { openNodeTerminal } from '../../lib/iv4-infra';

// IV5_S07 : [Infra] 설치 SW Uninstall → 삭제 확인: Apache(8081)·Nginx(8082) [정상, CSP별]  (사용자 지시 2026-10-07)
// 대상: Infra node (K8s 아님). 선행: IV5_S05 완료, 대상 node Running (Suspend 상태면 Resume 후)
// 절차: 1.App Status 에서 두 SW 가 Running 인지 확인(Stopped 면 Start) 2.각 SW 행 Uninstall → 확인 3.행 제거(또는 Uninstalled) 확인
//       4.Terminal: docker ps 에 해당 컨테이너 없음, curl localhost:{port} 연결 실패(HTTP_000)
// 기대결과: Uninstall 후 App Status 에서 제거되고 컨테이너/포트가 정리된다
const APPS = [
  { name: 'Apache HTTP Server', port: '8081', ctr: /apache/i },
  { name: 'Nginx', port: '8082', ctr: /nginx/i },
];

for (const c of activeCsps()) {
  test(`${tid('IV5_S07', c)} [Infra] 설치 SW Uninstall → 삭제 확인: Apache·Nginx`, async ({ page }) => {
    test.setTimeout(60 * 60_000);
    test.info().annotations.push({ type: 'target', description: 'Infra node (K8s 아님): mc/g-1 의 Docker 컨테이너 SW' });
    await loginAsAdmin(page);
    const st = await openNode(page, c);
    expect(st, '선행조건: 대상 node Running').toMatch(/Running/i);

    // 1. 사전 상태: Running 이 아니면(Resume 후 Stopped) Start
    for (const a of APPS) {
      let s = await appStatus(page, vmTarget(c), a.name, 3 * 60_000);
      if (/stopped/i.test(s)) { await appAction(page, vmTarget(c), a.name, 'Start'); s += ` → Start → ${await appStatus(page, vmTarget(c), a.name, 5 * 60_000)}`; }
      test.info().annotations.push({ type: 'pre-status', description: `${a.name}: ${s}` });
    }

    // 2~3. Uninstall → 제거 확인
    const progress: string[] = [];
    for (const a of APPS) {
      await appAction(page, vmTarget(c), a.name, 'Uninstall');
      const r = await waitUninstalled(page, vmTarget(c), a.name, 5 * 60_000);
      progress.push(`${a.name}: ${r.seen.join(' → ')}${r.done ? '' : ' (시간 내 제거 안 됨)'}`);
      expect.soft(r.done, `${a.name} App Status 에서 제거/Uninstalled`).toBe(true);
    }
    test.info().annotations.push({ type: 'uninstall-progress', description: progress.join(' | ') });

    // 4. Terminal 확인 (Resume 직후에는 bastion 공인 IP 갱신 지연으로 연결 실패할 수 있어 재시도)
    let first = '';
    for (let i = 0; i < 8; i++) {
      await openNode(page, c);
      try { first = await openNodeTerminal(page); } catch (e) { first = 'ERR ' + String(e).split('\n')[0].slice(0, 80); }
      if (!/Error|ERR/i.test(first)) break;
      test.info().annotations.push({ type: 'terminal-retry', description: `${i + 1}회차 실패: ${first.replace(/\s+/g, ' ').slice(0, 100)}` });
      await page.waitForTimeout(150_000);
    }
    expect(first, 'Terminal 접속').not.toMatch(/Error|ERR/i);
    const dock = (await termRunLong(page, 'sudo docker ps -a --format "{{.Names}} {{.Status}}"')).replace(/\s+/g, ' ');
    test.info().annotations.push({ type: 'docker-ps-a', description: dock.slice(-300) });
    const res: string[] = [];
    for (const a of APPS) {
      const code = (await termRunLong(page, `curl -s -o /dev/null -w "HTTP_%{http_code}" -m 5 http://localhost:${a.port}/`)).replace(/\s+/g, ' ');
      const tail = code.slice(-14);
      res.push(`${a.name}(:${a.port}) ${tail}`);
      expect.soft(code, `${a.name} 호출 실패(HTTP_000)`).toMatch(/HTTP_000\s*@@L\d+@@\s*$|HTTP_000/);
      expect.soft(code.endsWith('HTTP_200') || /HTTP_200@@L\d+@@\s*$/.test(code), `${a.name} 200 응답 아님`).toBe(false);
    }
    // docker ps -a 출력 끝부분만(명령 에코 제외) 보고 컨테이너 잔존 여부 확인
    const after = dock.split('@@')[1] ?? dock;
    for (const a of APPS) expect.soft(after, `${a.name} 컨테이너 잔존 없음`).not.toMatch(a.ctr);
    test.info().annotations.push({ type: 'curl-after', description: res.join(' | ') });
  });
}
````

## IV5_S08

`tests/iv5/IV5_S08.spec.ts` · 27줄 · 해시 `b95cdfad` · [시나리오 보기](Test-Scenarios-IV5#iv5_s08)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { appStatus, appAction, waitUninstalled } from '../../lib/iv5';

// IV5_S08 : [K8s] Nginx(Helm) Uninstall → 삭제 확인 [정상, CSP별]  (사용자 지시 2026-10-07)
// 대상: K8s cluster (Infra 아님). 선행: IV5_S06 완료, K8s Active (Project p{n}). 대상 클러스터는 K8S_CLUSTER(v07 AWS: k1d)
// 절차: 1.App Status(Project p{n}) 에서 K8S 행 Nginx for Kubernetes Running 확인 2.Uninstall → 확인 3.행 제거(또는 Uninstalled) 확인
// 기대결과: Uninstall 후 App Status 에서 제거된다(Helm release/Pod 정리는 화면으로 직접 확인할 수 없어 행 제거로 판단 — 필요 시 별도 확인)
const APP = 'Nginx for Kubernetes';

for (const c of activeCsps()) {
  test(`${tid('IV5_S08', c)} [K8s] Nginx(Helm) Uninstall → 삭제 확인`, async ({ page }) => {
    test.setTimeout(30 * 60_000);
    const prj = process.env.K8S_PROJECT || k8sProject(c); // K8S_PROJECT 로 프로젝트 지정 가능(2026-10-13 NHN: default 의 기존 vNet 사용)
    const cluster = process.env.K8S_CLUSTER || k8sName(c);
    const t = { key: cluster, project: prj };
    test.info().annotations.push({ type: 'target', description: `K8s cluster (Infra 아님): ${prj} / ${cluster}` });
    await loginAsAdmin(page, 'ws01', prj);
    const s = await appStatus(page, t, APP, 3 * 60_000);
    expect(s, `선행조건: ${APP} Running`).toMatch(/^Running$/i);
    await appAction(page, t, APP, 'Uninstall');
    const r = await waitUninstalled(page, t, APP, 10 * 60_000);
    test.info().annotations.push({ type: 'uninstall-progress', description: `${APP}: ${r.seen.join(' → ')}${r.done ? '' : ' (시간 내 제거 안 됨)'}` });
    expect(r.done, 'App Status 에서 제거/Uninstalled').toBe(true);
  });
}
````
