# Test Specs — IV7 Monitoring (에이전트 설치)

> 생성: 2026-10-13 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV7_S01](#iv7_s01) | `tests/iv7/IV7_S01.spec.ts` | 47 | 21f3a7c6 |
| [IV7_S02](#iv7_s02) | `tests/iv7/IV7_S02.spec.ts` | 26 | fba5559c |
| [IV7_S03](#iv7_s03) | `tests/iv7/IV7_S03.spec.ts` | 40 | 3d70ed74 |
| [IV7_S04](#iv7_s04) | `tests/iv7/IV7_S04.spec.ts` | 53 | 4c18be18 |
| [IV7_S05](#iv7_s05) | `tests/iv7/IV7_S05.spec.ts` | 33 | 858f38fc |
| [IV7_S06](#iv7_s06) | `tests/iv7/IV7_S06.spec.ts` | 56 | ccfd8703 |

## IV7_S01

`tests/iv7/IV7_S01.spec.ts` · 47줄 · 해시 `21f3a7c6` · [시나리오 보기](Test-Scenarios-IV7#iv7_s01)

````ts
// IV7_S01: Monitoring: Infra Monitoring Agent 설치 [정상, CSP별]
// 대상: Infra node (K8s 아님)
// 화면: Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Monitoring Agent 열 Install 버튼
//   (Monitoring 화면에서는 node 옆 'Go to Config to install agent' 버튼으로 같은 화면으로 이동. 2026-10-07 프로브 확인)
// 시작 상태: admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV3 Infra Running
// 절차 (예: AWS 기준): 1.Monitorings > Config 진입 2.Workload mc1 의 첫 node(g1-1) Monitoring Agent 가 Not installed 인지 확인
//   3.Monitoring Agent 'Install' 클릭 → 확인창 확인(Log Agent 는 누르지 않음) 4.요청 접수 및 Installing → Installed(SUCCESS) 확인
// 기대결과: 설치 요청 접수, Monitoring Agent 가 설치된다
// 2026-10-12: 화면의 '첫 Install 버튼' 이 아니라 대상 node({ng}-1, MON_NODE 로 변경 가능)의 Monitoring Agent 칸을 지정해 누른다 — 다른 Infra/CSP 의 node 를 잘못 누르지 않도록(KT mc9 추가).
//   이미 설치돼 있으면(preexisting) 설치 단계는 건너뛰고 상태만 기록한다.
// 선행 Infra 가 Config 화면에 없으면 BLOCKED 로 skip 한다.

import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, infraName, infraNodegroups, DEFAULT_PROJECT } from '../../lib/data';
import { openConfig, waitNodeRunning, agentAction, cellText, classify, settleAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) { // 엑셀에 있는 CSP: AWS, Azure, Alibaba, GCP, Tencent, NHN Cloud, NCP, IBM, KT
  test(`${tid("IV7_S01", c)} ` + "[Infra] Monitoring: Infra 에이전트 설치", async ({ page, dialogs }) => {
    test.setTimeout(30 * 60 * 1000);
    const infra = infraName(c);
    const node = process.env.MON_NODE || `${infraNodegroups(c)[0]}-1`;
    test.info().annotations.push({ type: 'target', description: `Infra node (K8s 아님): infra=${infra} node=${node}` });
    const first = await openConfig(page, DEFAULT_PROJECT);
    test.skip(!first.text.includes(infra), `BLOCKED: 선행 Infra ${infra} 가 Monitor Setting 화면에 없음 (IV3 Infra Running 필요)`);
    const fr = await waitNodeRunning(page, DEFAULT_PROJECT, node);
    const monBefore = await settleAgent(page, fr, node, 'Monitoring');
    const logBefore = await cellText(fr, node, 'Log');
    test.info().annotations.push({ type: 'before', description: `Monitoring: ${monBefore} / Log: ${logBefore}` });
    if (classify(monBefore) === 'installed' || classify(monBefore) === 'inactive') {
      test.info().annotations.push({ type: 'preexisting', description: `Monitoring Agent 이미 설치됨(${monBefore}) → 설치 단계 건너뜀` });
      return;
    }
    expect(classify(monBefore), `시작: Monitoring Agent Not installed(현재 ${monBefore})`).toMatch(/not-installed|failed/);
    if (classify(monBefore) === 'failed') { // 이전 시도 흔적(FAILED)은 Uninstall 로 정리한 뒤 다시 설치
      const u = await agentAction(page, fr, dialogs, node, 'Monitoring', 'Uninstall');
      test.info().annotations.push({ type: 'precondition', description: `Monitoring Agent(failed) Uninstall → ${u.state}` });
      expect(u.done, `Monitoring Agent Uninstall 후 Not installed — 마지막 상태: ${u.state}`).toBe(true);
    }
    const r = await agentAction(page, fr, dialogs, node, 'Monitoring', 'Install');
    test.info().annotations.push({ type: 'monitoring-result', description: `Monitoring Agent 설치 결과: ${r.cls} (${r.seen.join(' → ')})` });
    const logAfter = await cellText(fr, node, 'Log');
    test.info().annotations.push({ type: 'after', description: `Monitoring: ${r.state} / Log: ${logAfter}` });
    expect.soft(logAfter, 'Log Agent 상태 변화 없음').toBe(logBefore);
    expect(r.done, `Monitoring Agent 설치 완료(Installed) — 마지막 상태: ${r.state}`).toBe(true);
  });
}
````

## IV7_S02

`tests/iv7/IV7_S02.spec.ts` · 26줄 · 해시 `fba5559c` · [시나리오 보기](Test-Scenarios-IV7#iv7_s02)

````ts
// IV7_S02: Monitoring: K8s 모니터링 설치 [정상, CSP별]
// 대상: K8s cluster / K8s node (Infra 아님)
// 화면: Monitorings > Config(Monitor Setting, iframe, Namespace=Project) → K8s {cluster} 의 node → Monitoring Agent 'Install'
// 시작 상태: admin 로그인 상태, Workspace=ws01 / Project=p1 선택 상태에서 시작. IV3 K8s Ready
// 절차 (예: AWS 기준): 1.Monitoring(K8s 탭)에서 k1d 의 node 가 'agent not installed' 인지 확인 2.Config 화면 K8s k1d 의 node Monitoring Agent 'Install' 클릭
//   3.설치 요청 접수(알림 또는 상태 변화) 확인
// 기대결과: 설치 요청 접수
// 선행 K8s(k{n}) 가 Config 화면에 없으면 BLOCKED 로 skip 한다.
// 대상 K8s: 기본 k{n}(IV3_S13 Workflow 의 {prefix}-{csp} 이름은 k1-aws 라 다를 수 있음) — K8S_CLUSTER 로 변경(v07 AWS: k1d)

import { test } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { openConfig, installFirstAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) { // 엑셀에 있는 CSP: AWS, Azure, Alibaba, GCP, Tencent, NHN Cloud, NCP, IBM, KT
  test(`${tid("IV7_S02", c)} ` + "[K8s] Monitoring: K8s 모니터링 설치", async ({ page, dialogs }) => {
    test.setTimeout(10 * 60 * 1000);
    const cluster = process.env.K8S_CLUSTER || k8sName(c);
    test.info().annotations.push({ type: 'target', description: `K8s cluster/node (Infra 아님): cluster=${cluster}, project=${k8sProject(c)}` });
    const { fr, text } = await openConfig(page, k8sProject(c));
    test.skip(!text.includes(cluster), `BLOCKED: 선행 K8s ${cluster} 가 Monitor Setting 화면에 없음 (IV3 K8s Ready, Project ${k8sProject(c)} 필요)`);
    // 클러스터가 여러 개면(k1-aws 는 node 0) 대상 클러스터 구역의 Install 을 눌러야 한다 — 'No nodes' 인 클러스터를 건너뛰고 첫 Install 을 사용
    await installFirstAgent(page, fr, dialogs);
  });
}
````

## IV7_S03

`tests/iv7/IV7_S03.spec.ts` · 40줄 · 해시 `3d70ed74` · [시나리오 보기](Test-Scenarios-IV7#iv7_s03)

````ts
// IV7_S03: [Infra] Monitoring: Log Agent 설치 [정상, CSP별]
// 대상: Infra node (K8s 아님)
// 화면: Monitorings > Config(Monitor Setting, /webconsole/_view/mc011yconfig, iframe) → 대상 node 의 Log Agent 열 Install 버튼
// 전제: admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default. IV3 Infra mc{n} Running
// 절차(AWS): 1.Monitorings > Config 진입 2.Workload mc1 의 node g1-1 Log Agent 가 Not installed 인지 확인(FAILED 등 이전 시도 흔적이 있으면 Uninstall 로 정리)
//   3.Log Agent 'Install' 클릭(Monitoring Agent 는 누르지 않음) → 확인창 확인 4.요청 접수 및 Installing → Installed(SUCCESS) 확인 5.Monitoring Agent 상태는 시작 때와 같은지 확인
// 기대결과: Log Agent 설치 요청이 접수되고 Log Agent 만 설치된다(Monitoring Agent 상태 변화 없음)
// 상태 문구: Not installed / INSTALLING Installing… / SUCCESS(또는 Installed) / FAILED / SERVICE_INACTIVE (+ Uninstall 버튼). FAILED 는 설치 실패이며 Uninstall 로 정리 가능
// 선행 Infra 가 Config 화면에 없으면 BLOCKED 로 skip. 대상 node 는 첫 node({ng}-1), MON_NODE 환경변수로 변경 가능(NODE 는 node 실행 경로 환경변수라 쓰지 않는다)
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, infraName, infraNodegroups, DEFAULT_PROJECT } from '../../lib/data';
import { openConfig, waitNodeRunning, agentAction, cellText, classify, settleAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) {
  test(`${tid("IV7_S03", c)} ` + "[Infra] Monitoring: Log Agent 설치", async ({ page, dialogs }) => {
    test.setTimeout(30 * 60 * 1000);
    const infra = infraName(c);
    const node = process.env.MON_NODE ||`${infraNodegroups(c)[0]}-1`;
    test.info().annotations.push({ type: 'target', description: `Infra node (K8s 아님): infra=${infra} node=${node}` });
    const first = await openConfig(page, DEFAULT_PROJECT);
    test.skip(!first.text.includes(infra), `BLOCKED: 선행 Infra ${infra} 가 Monitor Setting 화면에 없음 (IV3 Infra Running 필요)`);
    const fr = await waitNodeRunning(page, DEFAULT_PROJECT, node);
    const monBefore = await cellText(fr, node, 'Monitoring');
    let logBefore = await settleAgent(page, fr, node, 'Log');
    test.info().annotations.push({ type: 'before', description: `Monitoring: ${monBefore} / Log: ${logBefore}` });
    // 전제 준비: 설치돼 있거나 실패 흔적이 있으면 Uninstall 로 Not installed 로 맞춘다
    if (!/not-installed/.test(classify(logBefore))) {
      const u = await agentAction(page, fr, dialogs, node, 'Log', 'Uninstall');
      test.info().annotations.push({ type: 'precondition', description: `Log Agent(${classify(logBefore)}) Uninstall → ${u.state}` });
      expect(u.done, `Log Agent Uninstall 후 Not installed — 마지막 상태: ${u.state}`).toBe(true);
    }
    const r = await agentAction(page, fr, dialogs, node, 'Log', 'Install');
    test.info().annotations.push({ type: 'log-result', description: `Log Agent 설치 결과: ${r.cls} (${r.seen.join(' → ')})` });
    const monAfter = await cellText(fr, node, 'Monitoring');
    test.info().annotations.push({ type: 'after', description: `Monitoring: ${monAfter} / Log: ${r.state}` });
    expect.soft(monAfter, 'Monitoring Agent 상태 변화 없음').toBe(monBefore);
    expect(r.done, `Log Agent 설치 완료(Installed) — 마지막 상태: ${r.state}`).toBe(true);
  });
}
````

## IV7_S04

`tests/iv7/IV7_S04.spec.ts` · 53줄 · 해시 `4c18be18` · [시나리오 보기](Test-Scenarios-IV7#iv7_s04)

````ts
// IV7_S04: [K8s] Monitoring: Log Agent 설치 [정상, CSP별]
// 대상: K8s cluster / K8s node (Infra 아님)
// 화면: Monitorings > Config(Monitor Setting, iframe, Namespace=Project) → K8s {cluster} 의 node → Log Agent 열 Install 버튼
// 전제: admin 로그인 상태, Workspace=ws01 / Project=p{n}. IV3 K8s Active. AWS: Project p1 / k1d / NodeGroup g1s
// 절차(AWS): 1.K8s Workloads 에서 k1d NodeGroup g1s 의 node 확인 2.Monitorings > Config(p1) 의 K8s k1d 에서 그 node 행의 Log Agent 확인
//   3.Log Agent 가 Not installed 가 아니면(이전 시도/설치) Uninstall 로 정리(전제 준비) 4.Log Agent 'Install' 클릭(Monitoring Agent 는 누르지 않음) → 확인
//   5.Log Agent Installing → Installed 확인 6.Monitoring Agent 상태는 시작 때와 같은지 확인
// 기대결과: Log Agent 설치 요청이 접수되고 Log Agent 만 설치된다(Monitoring Agent 상태 변화 없음)
// 대상 클러스터/NodeGroup: K8S_CLUSTER(기본 k{n}), K8S_NG(기본 g{n}s) — v07 AWS: k1d / g1s
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { gotoK8s, selectNodeGroup } from '../../lib/iv3-k8s';
import { openConfig, waitNodeRunning, agentAction, cellText, classify, settleAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) {
  test(`${tid("IV7_S04", c)} ` + "[K8s] Monitoring: Log Agent 설치", async ({ page, dialogs }) => {
    test.setTimeout(40 * 60 * 1000);
    const prj = k8sProject(c);
    const cluster = process.env.K8S_CLUSTER || k8sName(c);
    const ngName = process.env.K8S_NG || `g${c.n}s`;
    await loginAsAdmin(page);
    await gotoK8s(page, prj);
    const st = await selectNodeGroup(page, cluster, ngName);
    const node = st.nodes[0];
    test.info().annotations.push({ type: 'target', description: `K8s cluster/node (Infra 아님): ${prj} / ${cluster} / NodeGroup ${ngName} / node ${node ?? '(없음)'}` });
    test.skip(!node, `BLOCKED: NodeGroup ${ngName} 에 node 없음`);
    // K8s 목록은 화면 제목보다 늦게 채워진다 → 최대 3회 다시 열어 확인
    let seen = false;
    for (let i = 0; i < 3 && !seen; i++) {
      const o = await openConfig(page, prj);
      seen = o.text.includes(cluster) && o.text.includes(node);
      if (!seen) await page.waitForTimeout(15_000);
    }
    test.skip(!seen, `BLOCKED: ${cluster} / ${node} 가 Monitor Setting 화면에 없음`);
    const fr = await waitNodeRunning(page, prj, node);
    const monBefore = await settleAgent(page, fr, node, 'Monitoring');
    const logBefore = await settleAgent(page, fr, node, 'Log');
    test.info().annotations.push({ type: 'before', description: `Monitoring: ${monBefore} / Log: ${logBefore}` });
    if (classify(logBefore) !== 'not-installed') {
      const u = await agentAction(page, fr, dialogs, node, 'Log', 'Uninstall');
      test.info().annotations.push({ type: 'precondition', description: `Log Agent(${classify(logBefore)}) Uninstall → ${u.state}` });
      expect(u.done, `Log Agent Uninstall 후 Not installed — 마지막 상태: ${u.state}`).toBe(true);
    }
    const r = await agentAction(page, fr, dialogs, node, 'Log', 'Install');
    test.info().annotations.push({ type: 'log-result', description: `Log Agent 설치 결과: ${r.cls} (${r.seen.join(' → ')})` });
    const monAfter = await cellText(fr, node, 'Monitoring');
    test.info().annotations.push({ type: 'after', description: `Monitoring: ${monAfter} / Log: ${r.state}` });
    expect.soft(monAfter, 'Monitoring Agent 상태 변화 없음').toBe(monBefore);
    expect(r.done, `Log Agent 설치 완료(Installed) — 마지막 상태: ${r.state}`).toBe(true);
  });
}
````

## IV7_S05

`tests/iv7/IV7_S05.spec.ts` · 33줄 · 해시 `858f38fc` · [시나리오 보기](Test-Scenarios-IV7#iv7_s05)

````ts
// IV7_S05: [Infra] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 [정상, CSP별]
// 대상: Infra node (K8s 아님)
// 화면: Monitorings > Config(Monitor Setting, iframe) → 대상 node 의 Monitoring Agent 열 Install, Log Agent 열 Install
// 전제: admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default. IV3 Infra mc{n} Running, 두 에이전트가 모두 Not installed 인 node 필요(AWS: g1-2)
// 절차(AWS): 1.Monitorings > Config 진입 2.Workload mc1 의 두 에이전트가 모두 Not installed 인 node(g1-2) 확인 3.Monitoring Agent 'Install' → 확인 4.Log Agent 'Install' → 확인
//   5.두 에이전트 모두 Installing → Installed(Uninstall 버튼) 확인(약 3분)
// 기대결과: 두 에이전트 설치 요청이 각각 접수되고 모두 Installed 가 된다
// 대상 node 는 MON_NODE 환경변수로 지정(기본 {ng}-2). 두 에이전트가 이미 설치/일부 설치된 node 면 BLOCKED 로 skip
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, infraName, infraNodegroups, DEFAULT_PROJECT } from '../../lib/data';
import { openConfig, waitNodeRunning, agentAction, cellText, classify, settleAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) {
  test(`${tid("IV7_S05", c)} ` + "[Infra] Monitoring: Monitoring Agent + Log Agent 둘 다 설치", async ({ page, dialogs }) => {
    test.setTimeout(30 * 60 * 1000);
    const infra = infraName(c);
    const node = process.env.MON_NODE ||`${infraNodegroups(c)[0]}-2`;
    test.info().annotations.push({ type: 'target', description: `Infra node (K8s 아님): infra=${infra} node=${node}` });
    const first = await openConfig(page, DEFAULT_PROJECT);
    test.skip(!first.text.includes(infra), `BLOCKED: 선행 Infra ${infra} 가 Monitor Setting 화면에 없음 (IV3 Infra Running 필요)`);
    const fr = await waitNodeRunning(page, DEFAULT_PROJECT, node);
    const mon0 = await settleAgent(page, fr, node, 'Monitoring');
    const log0 = await settleAgent(page, fr, node, 'Log');
    test.info().annotations.push({ type: 'before', description: `Monitoring: ${mon0} / Log: ${log0}` });
    test.skip(!(classify(mon0) === 'not-installed' && classify(log0) === 'not-installed'), `BLOCKED: ${node} 의 두 에이전트가 모두 Not installed 가 아님`);
    const m = await agentAction(page, fr, dialogs, node, 'Monitoring', 'Install');
    const l = await agentAction(page, fr, dialogs, node, 'Log', 'Install');
    test.info().annotations.push({ type: 'after', description: `Monitoring: ${await cellText(fr, node, 'Monitoring')} / Log: ${await cellText(fr, node, 'Log')}` });
    expect.soft(m.done, `Monitoring Agent 설치 완료 — 마지막 상태: ${m.state}`).toBe(true);
    expect.soft(l.done, `Log Agent 설치 완료 — 마지막 상태: ${l.state}`).toBe(true);
  });
}
````

## IV7_S06

`tests/iv7/IV7_S06.spec.ts` · 56줄 · 해시 `ccfd8703` · [시나리오 보기](Test-Scenarios-IV7#iv7_s06)

````ts
// IV7_S06: [K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치 [정상, CSP별]
// 대상: K8s cluster / K8s node (Infra 아님)
// 화면: Monitorings > Config(Monitor Setting, iframe, Namespace=Project) → K8s {cluster} 의 node → Monitoring Agent 열 Install, Log Agent 열 Install
// 전제: admin 로그인 상태, Workspace=ws01 / Project=p{n}. IV3 K8s Active. AWS: Project p1 / k1d / NodeGroup g1s(사용자 지시 2026-10-08)
// 절차(AWS): 1.K8s Workloads 에서 k1d NodeGroup g1s 의 node 확인 2.Monitorings > Config(p1) 의 K8s k1d 에서 그 node 행 확인
//   3.Monitoring Agent 가 이미 설치돼 있으면(IV7_S02) 먼저 Uninstall 로 Not installed 상태를 만든다(전제 준비) 4.Monitoring Agent 'Install' → 확인 5.Log Agent 'Install' → 확인
//   6.두 에이전트 모두 Installing → Installed 확인
// 기대결과: 두 에이전트 설치 요청이 각각 접수되고 모두 Installed 가 된다
// 대상 클러스터/NodeGroup: K8S_CLUSTER(기본 k{n}), K8S_NG(기본 g{n}s) — v07 AWS: k1d / g1s
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { gotoK8s, selectNodeGroup } from '../../lib/iv3-k8s';
import { openConfig, waitNodeRunning, agentAction, cellText, classify, settleAgent } from './monitoring';

for (const c of activeCsps(["AWS","Azure","Alibaba","GCP","Tencent","NHN Cloud","NCP","IBM","KT"])) {
  test(`${tid("IV7_S06", c)} ` + "[K8s] Monitoring: Monitoring Agent + Log Agent 둘 다 설치", async ({ page, dialogs }) => {
    test.setTimeout(40 * 60 * 1000);
    const prj = k8sProject(c);
    const cluster = process.env.K8S_CLUSTER || k8sName(c);
    const ngName = process.env.K8S_NG || `g${c.n}s`;
    await loginAsAdmin(page);
    await gotoK8s(page, prj);
    const st = await selectNodeGroup(page, cluster, ngName);
    const node = st.nodes[0];
    test.info().annotations.push({ type: 'target', description: `K8s cluster/node (Infra 아님): ${prj} / ${cluster} / NodeGroup ${ngName} / node ${node ?? '(없음)'}` });
    test.skip(!node, `BLOCKED: NodeGroup ${ngName} 에 node 없음`);
    // K8s 목록은 화면 제목보다 늦게 채워진다(2026-10-08: 첫 로드에서 'Monitor Setting Namespace: p1 Refresh' 만 보임) → 최대 3회 다시 열어 확인
    let seen = false;
    for (let i = 0; i < 3 && !seen; i++) {
      const o = await openConfig(page, prj);
      seen = o.text.includes(cluster) && o.text.includes(node);
      if (!seen) await page.waitForTimeout(15_000);
    }
    test.skip(!seen, `BLOCKED: ${cluster} / ${node} 가 Monitor Setting 화면에 없음`);
    const fr = await waitNodeRunning(page, prj, node);
    const mon = await settleAgent(page, fr, node, 'Monitoring');
    const log = await settleAgent(page, fr, node, 'Log');
    test.info().annotations.push({ type: 'before', description: `Monitoring: ${mon} / Log: ${log}` });
    // 전제 준비: 이미 설치된 에이전트는 Uninstall 해서 둘 다 Not installed 로 맞춘다
    for (const kind of ['Monitoring', 'Log'] as const) {
      const t = kind === 'Monitoring' ? mon : log;
      if (classify(t) !== 'not-installed') {
        const u = await agentAction(page, fr, dialogs, node, kind, 'Uninstall');
        test.info().annotations.push({ type: 'precondition', description: `${kind} Agent Uninstall → ${u.state}` });
        expect(u.done, `${kind} Agent Uninstall 후 Not installed — 마지막 상태: ${u.state}`).toBe(true);
      }
    }
    const m = await agentAction(page, fr, dialogs, node, 'Monitoring', 'Install');
    const l = await agentAction(page, fr, dialogs, node, 'Log', 'Install');
    test.info().annotations.push({ type: 'after', description: `Monitoring: ${await cellText(fr, node, 'Monitoring')} / Log: ${await cellText(fr, node, 'Log')}` });
    expect.soft(m.done, `Monitoring Agent 설치 완료 — 마지막 상태: ${m.state}`).toBe(true);
    expect.soft(l.done, `Log Agent 설치 완료 — 마지막 상태: ${l.state}`).toBe(true);
  });
}
````
