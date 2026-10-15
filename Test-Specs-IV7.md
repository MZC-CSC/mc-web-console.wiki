# Test Specs — IV7 Monitoring (에이전트 설치)

> 생성: 2026-10-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV7_S01](#iv7_s01) | `tests/iv7/IV7_S01.spec.ts` | 47 | 21f3a7c6 |
| [IV7_S02](#iv7_s02) | `tests/iv7/IV7_S02.spec.ts` | 26 | fba5559c |
| [IV7_S03](#iv7_s03) | `tests/iv7/IV7_S03.spec.ts` | 40 | 3d70ed74 |
| [IV7_S04](#iv7_s04) | `tests/iv7/IV7_S04.spec.ts` | 53 | 4c18be18 |
| [IV7_S05](#iv7_s05) | `tests/iv7/IV7_S05.spec.ts` | 33 | 858f38fc |
| [IV7_S06](#iv7_s06) | `tests/iv7/IV7_S06.spec.ts` | 57 | ec132281 |
| [IV7_S07](#iv7_s07) | `tests/iv7/IV7_S07.spec.ts` | 28 | ac736a8c |
| [IV7_S08](#iv7_s08) | `tests/iv7/IV7_S08.spec.ts` | 25 | 0d31db7b |
| [IV7_S09](#iv7_s09) | `tests/iv7/IV7_S09.spec.ts` | 23 | 08733ae5 |
| [IV7_S10](#iv7_s10) | `tests/iv7/IV7_S10.spec.ts` | 34 | 2a51d86a |
| [IV7_S11](#iv7_s11) | `tests/iv7/IV7_S11.spec.ts` | 25 | 0da02eea |
| [IV7_S12](#iv7_s12) | `tests/iv7/IV7_S12.spec.ts` | 28 | d9f34955 |
| [IV7_S13](#iv7_s13) | `tests/iv7/IV7_S13.spec.ts` | 31 | f0125ce5 |
| [IV7_S14](#iv7_s14) | `tests/iv7/IV7_S14.spec.ts` | 30 | c1c4f52b |
| [IV7_S15](#iv7_s15) | `tests/iv7/IV7_S15.spec.ts` | 34 | db2d0c54 |
| [IV7_S16](#iv7_s16) | `tests/iv7/IV7_S16.spec.ts` | 30 | e1851c70 |
| [IV7_S17](#iv7_s17) | `tests/iv7/IV7_S17.spec.ts` | 30 | 2f0355ad |
| [IV7_S18](#iv7_s18) | `tests/iv7/IV7_S18.spec.ts` | 29 | 10c50ab9 |
| [IV7_S19](#iv7_s19) | `tests/iv7/IV7_S19.spec.ts` | 37 | 8df7af22 |
| [IV7_S20](#iv7_s20) | `tests/iv7/IV7_S20.spec.ts` | 33 | 9e224647 |
| [IV7_S21](#iv7_s21) | `tests/iv7/IV7_S21.spec.ts` | 44 | a51ea5a9 |
| [IV7_S22](#iv7_s22) | `tests/iv7/IV7_S22.spec.ts` | 33 | 40bcbd88 |
| [IV7_S23](#iv7_s23) | `tests/iv7/IV7_S23.spec.ts` | 29 | b5463123 |
| [IV7_S24](#iv7_s24) | `tests/iv7/IV7_S24.spec.ts` | 38 | eb5eb930 |
| [IV7_S25](#iv7_s25) | `tests/iv7/IV7_S25.spec.ts` | 27 | 2b86eb15 |
| [IV7_S26](#iv7_s26) | `tests/iv7/IV7_S26.spec.ts` | 28 | 0a66fffe |
| [IV7_S27](#iv7_s27) | `tests/iv7/IV7_S27.spec.ts` | 50 | 255e0125 |
| [IV7_S28](#iv7_s28) | `tests/iv7/IV7_S28.spec.ts` | 44 | ee5cfc00 |
| [IV7_S29](#iv7_s29) | `tests/iv7/IV7_S29.spec.ts` | 35 | 1067e8f8 |
| [IV7_S30](#iv7_s30) | `tests/iv7/IV7_S30.spec.ts` | 32 | 211db6a2 |
| [IV7_S31](#iv7_s31) | `tests/iv7/IV7_S31.spec.ts` | 25 | 146ac1b8 |
| [IV7_S32](#iv7_s32) | `tests/iv7/IV7_S32.spec.ts` | 23 | 6e53aa33 |
| [IV7_S33](#iv7_s33) | `tests/iv7/IV7_S33.spec.ts` | 28 | d211f549 |
| [IV7_S34](#iv7_s34) | `tests/iv7/IV7_S34.spec.ts` | 36 | 2b6c55dc |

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

`tests/iv7/IV7_S06.spec.ts` · 57줄 · 해시 `ec132281` · [시나리오 보기](Test-Scenarios-IV7#iv7_s06)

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
      // 'Failed Install'(K8s 설치 실패, 2026-10-15 GKE)처럼 Install 버튼만 있으면 Uninstall 없이 바로 Install 단계로
      if (classify(t) !== 'not-installed' && /Uninstall/.test(t)) {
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

## IV7_S07

`tests/iv7/IV7_S07.spec.ts` · 28줄 · 해시 `ac736a8c` · [시나리오 보기](Test-Scenarios-IV7#iv7_s07)

````ts
// IV7_S07: TC-OBS-007 모니터링 플러그인(item) 등록 (Monitoring Agent) [정상, 공통]
// v0.6 TC-ID: TC-OBS-AGENT-04
// 화면: Monitorings > Config → Agent 설치 완료 node → 메트릭(플러그인) 토글 표
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 node Monitoring Agent SUCCESS(TC-OBS-AGENT-03)
// 절차: 1.설치 완료 node 선택 2.등록 item(GET …/node/{nodeId}/item)·사용 가능 플러그인(GET /api/o11y/monitoring/plugins) 3.비활성 플러그인 ON 4.등록(POST …/node/{nodeId}/item) 5.item 목록 갱신 6.(원복) 켠 플러그인 OFF(DELETE …/item/{itemSeq})
// 기대결과: 플러그인 등록 2xx, item 목록(seq, pluginName, state)
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S07 TC-OBS-007 모니터링 플러그인(item) 등록', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const items = collectResponses(page, new RegExp(`/api/o11y/monitoring/${OBS_NS}/${OBS_INFRA}/node/${OBS_NODE}/item`));
  await loginAsAdmin(page);
  const f = await openObs(page, 'config');
  await f.locator('tr').filter({ hasText: OBS_NODE }).first().click();
  await expect.poll(() => items.length, { timeout: 30_000 }).toBeGreaterThan(0);
  const before: any[] = items.at(-1)!.json?.data ?? [];
  const off = f.locator('tr').filter({ has: f.locator('input[type="checkbox"]:not(:checked)') }).first();
  const name = (await off.innerText()).trim().split(/\s+/)[0];
  await off.locator('input[type="checkbox"]').check();
  await expect.poll(() => items.some((i) => i.method === 'POST' && i.status < 300), { timeout: 30_000 }).toBe(true);
  test.info().annotations.push({ type: 'item', description: `${name} ON / 이전 ${before.length}개` });
  await off.locator('input[type="checkbox"]').uncheck(); // 원복
  await expect.poll(() => items.some((i) => i.method === 'DELETE' && i.status < 300), { timeout: 30_000 }).toBe(true);
});
````

## IV7_S08

`tests/iv7/IV7_S08.spec.ts` · 25줄 · 해시 `0d31db7b` · [시나리오 보기](Test-Scenarios-IV7#iv7_s08)

````ts
// IV7_S08: TC-OBS-008 Monitoring Agent 제거 (Uninstall) [정상, 공통]
// v0.6 TC-ID: TC-OBS-AGENT-05
// 화면: Monitorings > Config → node 행 Monitoring Agent 의 Uninstall → 확인
// 시작 상태: admin(mcmp) 로그인, ws01/default. 설치된 node(OBS_WRITE_NODE — 다른 세션이 쓰는 node 는 지정 금지)
// 절차: 1.node 행 Monitoring Agent Uninstall → 확인 2.제거 호출(DELETE /api/o11y/monitoring/{ns}/{infra}/node/{node}) 3.미등록 상태 전환 4.(원복) 재설치는 IV7_S01 절차
// 기대결과: 제거 응답 2xx, node 미등록 상태
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, OBS_INFRA } from '../../lib/iv7-obs';
import { agentAction, cellText } from './monitoring';

test('IV7_S08 TC-OBS-008 Monitoring Agent 제거 (Uninstall)', async ({ page, dialogs }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const node = process.env.OBS_WRITE_NODE ?? '';
  test.skip(!node, 'OBS_WRITE_NODE 미지정(공용 node 보호)');
  const del = collectResponses(page, new RegExp(`/api/o11y/monitoring/${OBS_NS}/${OBS_INFRA}/node/${node}`));
  await loginAsAdmin(page);
  const f = page.frameLocator('iframe').first();
  await openObs(page, 'config');
  await agentAction(page, f, dialogs, node, 'Monitoring', 'Uninstall');
  test.info().annotations.push({ type: 'api', description: del.map((d) => `${d.status} ${d.method} ${d.url}`).join(' | ') });
  expect(await cellText(f, node, 'Monitoring')).toMatch(/NOT[_ ]INSTALLED|Install/i);
});
````

## IV7_S09

`tests/iv7/IV7_S09.spec.ts` · 23줄 · 해시 `08733ae5` · [시나리오 보기](Test-Scenarios-IV7#iv7_s09)

````ts
// IV7_S09: TC-OBS-009 Log Agent 제거 (Uninstall) [정상, 공통]
// v0.6 TC-ID: TC-OBS-AGENT-05(Log)
// 화면: Monitorings > Config → node 행 Log Agent 의 Uninstall → 확인
// 시작 상태: admin(mcmp) 로그인, ws01/default. Log Agent 설치 node(OBS_WRITE_NODE)
// 절차: 1.node 행 Log Agent Uninstall → 확인 2.제거 호출 3.미등록 상태 4.(원복) 재설치는 IV7_S03 절차
// 기대결과: 제거 응답 2xx, node 미등록 상태
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs } from '../../lib/iv7-obs';
import { agentAction, cellText } from './monitoring';

test('IV7_S09 TC-OBS-009 Log Agent 제거 (Uninstall)', async ({ page, dialogs }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const node = process.env.OBS_WRITE_NODE ?? '';
  test.skip(!node, 'OBS_WRITE_NODE 미지정(공용 node 보호)');
  await loginAsAdmin(page);
  const f = page.frameLocator('iframe').first();
  await openObs(page, 'config');
  await agentAction(page, f, dialogs, node, 'Log', 'Uninstall');
  expect(await cellText(f, node, 'Log')).toMatch(/NOT[_ ]INSTALLED|Install/i);
});
````

## IV7_S10

`tests/iv7/IV7_S10.spec.ts` · 34줄 · 해시 `2a51d86a` · [시나리오 보기](Test-Scenarios-IV7#iv7_s10)

````ts
// IV7_S10: TC-OBS-010 Trigger Policy 생성/목록/삭제 [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRIG-01
// 화면: Monitorings > Alert → Policies → + New Policy
// 시작 상태: admin(mcmp) 로그인, ws01/default. mc-o11y-manager / Grafana(알림) 기동
// 절차: 1.Policies 탭 2.목록(GET /api/o11y/trigger/policy) 3.+ New Policy: title/description/resourceType CPU/aggregation AVG/holdDuration 5m/repeatInterval 1h/threshold info·warning·critical → 생성(POST) 4.목록 반영 5.삭제(202) → 목록에서 제거
// 기대결과: 생성 201(id), 목록(content[], totalElements), 삭제 202
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses } from '../../lib/iv7-obs';

export const POLICY = 'iv7-s10-cpu-policy';
test('IV7_S10 TC-OBS-010 Trigger Policy 생성/목록/삭제', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const api = collectResponses(page, /\/api\/o11y\/trigger\/policy/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'alerts');
  await f.getByRole('button', { name: '+ New Policy' }).click();
  await f.getByLabel(/title/i).first().fill(POLICY);
  await f.getByLabel(/description/i).first().fill('IV7_S10 test policy');
  await f.locator('select').filter({ has: f.locator('option', { hasText: 'CPU' }) }).first().selectOption({ label: 'CPU' });
  await f.locator('select').filter({ has: f.locator('option', { hasText: 'AVG' }) }).first().selectOption({ label: 'AVG' });
  await f.getByLabel(/hold/i).first().fill('5m');
  await f.getByLabel(/repeat/i).first().fill('1h');
  for (const [lv, v] of [['info', '50'], ['warning', '70'], ['critical', '90']]) await f.getByLabel(new RegExp(lv, 'i')).first().fill(v);
  await f.getByRole('button', { name: /^(Create|Save)$/ }).first().click();
  await expect.poll(() => api.some((a) => a.method === 'POST' && a.status < 300), { timeout: 30_000 }).toBe(true);
  await expect(f.getByText(POLICY).first()).toBeVisible();
  await f.locator('tr').filter({ hasText: POLICY }).getByRole('button', { name: /Delete/i }).click();
  await f.getByRole('button', { name: /^(Delete|Confirm|OK)$/ }).last().click();
  await expect.poll(() => api.some((a) => a.method === 'DELETE' && a.status < 300), { timeout: 30_000 }).toBe(true);
  await expect(f.getByText(POLICY)).toHaveCount(0);
});
````

## IV7_S11

`tests/iv7/IV7_S11.spec.ts` · 25줄 · 해시 `0da02eea` · [시나리오 보기](Test-Scenarios-IV7#iv7_s11)

````ts
// IV7_S11: TC-OBS-011 정책 ↔ Node/Infra 연결 [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRIG-02
// 화면: Monitorings > Alert → 정책 행 Manage → Alarm targets
// 시작 상태: admin(mcmp) 로그인, ws01/default. 정책 존재(IV7_S10 절차로 생성), 대상 node 존재
// 절차: 1.Manage → Alarm targets 2.Infra 선택 → 레벨 Node(단일 VM) 3.Add targets(POST /api/o11y/trigger/policy/{id}/node) 4.정책 vms 목록 갱신 5.(정리) 대상 제거 · 정책 삭제
// 기대결과: 202 ACCEPTED, 정책 vms 목록 갱신
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S11 TC-OBS-011 정책 ↔ Node/Infra 연결', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const api = collectResponses(page, /\/api\/o11y\/trigger\/policy\/\d+\/node/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'alerts');
  await f.getByRole('button', { name: 'Manage' }).first().click();
  await f.locator('select').filter({ has: f.locator('option', { hasText: OBS_INFRA }) }).first().selectOption({ label: OBS_INFRA });
  await f.getByText('Node', { exact: true }).first().click();
  await f.getByText(OBS_NODE, { exact: true }).first().click();
  await f.getByRole('button', { name: 'Add targets' }).click();
  await expect.poll(() => api.some((a) => a.method === 'POST' && a.status < 300), { timeout: 30_000 }).toBe(true);
  await expect(f.getByText(OBS_NODE).first()).toBeVisible();
});
````

## IV7_S12

`tests/iv7/IV7_S12.spec.ts` · 28줄 · 해시 `d9f34955` · [시나리오 보기](Test-Scenarios-IV7#iv7_s12)

````ts
// IV7_S12: TC-OBS-012 알림 채널 설정 [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRIG-03
// 화면: Monitorings > Alert → 정책 Manage → Notification channels
// 시작 상태: admin(mcmp) 로그인, ws01/default. 정책 존재, Grafana contact point(SMTP 등)·채널별 자격 구성
// 절차: 1.Notification channels 2.지원 채널(GET /api/o11y/trigger/noti/channel) 3.Email 체크 · 수신자 입력 4.Test(POST /api/o11y/trigger/noti/test) 5.Save channels(PUT /api/o11y/trigger/policy/{id}/channel)
// 기대결과: 202, notiChannels 갱신, (테스트 시) 발송 결과
// 비고: 채널 자격(SMTP·Slack 토큰 등)이 없으면 SKIP(지침 4-0). 수신자는 OBS_NOTI_EMAIL
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses } from '../../lib/iv7-obs';

test('IV7_S12 TC-OBS-012 알림 채널 설정', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const to = process.env.OBS_NOTI_EMAIL ?? '';
  test.skip(!to, 'OBS_NOTI_EMAIL 미지정 — 알림 채널 자격·수신자 사전 설정 필요');
  const api = collectResponses(page, /\/api\/o11y\/trigger\/(noti|policy\/\d+\/channel)/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'alerts');
  await f.getByRole('button', { name: 'Manage' }).first().click();
  await f.getByLabel(/email/i).first().check();
  await f.getByPlaceholder(/email|recipient/i).first().fill(to);
  await f.getByRole('button', { name: 'Test', exact: true }).first().click();
  await f.getByRole('button', { name: 'Save channels' }).click();
  await expect.poll(() => api.some((a) => a.method === 'PUT' && a.status < 300), { timeout: 30_000 }).toBe(true);
  test.info().annotations.push({ type: 'api', description: api.map((a) => `${a.status} ${a.method} ${a.url}`).join(' | ') });
});
````

## IV7_S13

`tests/iv7/IV7_S13.spec.ts` · 31줄 · 해시 `f0125ce5` · [시나리오 보기](Test-Scenarios-IV7#iv7_s13)

````ts
// IV7_S13: TC-OBS-013 Trigger / Notification History [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRIG-04 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/trigger.ts runObsTrig04)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Alert (iframe /embed/alerts/{ns}) → Policies(트리거 이력) · Notification History 탭
// 시작 상태: admin(mcmp) 로그인, ws01/default. TC-OBS-011·012 완료, 임계치 초과 트리거 발생
// 절차: 1.트리거 발생 후 History 확인 2.트리거 이력(GET /api/o11y/trigger/history) severity/value/threshold 3.(옵션) 코멘트 수정 4.알림 발송 이력(GET /api/o11y/trigger/noti/history) 5.Notification History 탭 발송 로그
// 기대결과: 트리거 이력 content[](severity, value, threshold), 알림 이력 content[](channelName, isSucceeded)
// 비고: 읽기 TC 로 먼저 진행(사용자 결정 2026-10-14). 정책·트리거가 없으면 SKIP(선행 TC-OBS-010~012 미실행)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, clean } from '../../lib/iv7-obs';

test('IV7_S13 TC-OBS-013 Trigger / Notification History', async ({ page }) => {
  const policy = collectResponses(page, /\/api\/o11y\/trigger\/policy(\?|$)/);
  const notiHist = collectResponses(page, /\/api\/o11y\/trigger\/noti\/history/);
  const trigHist = collectResponses(page, /\/api\/o11y\/trigger\/history/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'alerts');
  await expect.poll(() => policy.length, { timeout: 30_000 }).toBeGreaterThan(0);
  const policies = policy.at(-1)!.json?.data?.totalElements ?? 0;
  await test.step('4~5. Notification History 탭', async () => {
    await f.getByRole('button', { name: 'Notification History', exact: true }).click();
    await page.waitForTimeout(4000);
    test.info().annotations.push({ type: 'noti-history', description: `${notiHist.map((n) => `${n.status} ${n.url.slice(0, 120)} total=${n.json?.data?.totalElements}`).join(' | ') || '(호출 없음)'} / ${clean(await f.locator('body').innerText()).slice(0, 300)}` });
  });
  const trig = trigHist.at(-1)?.json?.data?.totalElements ?? 0;
  const noti = notiHist.at(-1)?.json?.data?.totalElements ?? 0;
  test.info().annotations.push({ type: 'counts', description: `정책 ${policies} / 트리거 이력 ${trig} / 알림 이력 ${noti}` });
  test.skip(!policies || (!trig && !noti), '정책·트리거 이력 없음 — 선행 TC-OBS-010~012(정책 생성·대상 연결·채널) 미실행');
  expect(noti + trig).toBeGreaterThan(0);
});
````

## IV7_S14

`tests/iv7/IV7_S14.spec.ts` · 30줄 · 해시 `c1c4f52b` · [시나리오 보기](Test-Scenarios-IV7#iv7_s14)

````ts
// IV7_S14: TC-OBS-014 NS 목록 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-NS-01 — 기존 spec 없음(레거시는 구 UI DOM 존재만 확인). 2026-10-14 신규 작성
// 화면: Monitorings > Monitoring (iframe :18081/embed/monitoring/{ns})
// 시작 상태: admin(mcmp) 로그인, ws01/default. mc-o11y-manager · CB-Tumblebug 기동, NS 1개 이상
// 절차: 1.Monitoring 진입 2.화면이 부르는 NS 목록(GET /tumblebug/ns) 3.콘솔 Project(=NS) 목록이 NS 목록에 포함 4.iframe 상단 'Namespace — {선택 NS}'
// 기대결과: ns 배열(id, name), NS 목록 표시
// 비고: 콘솔 임베드 화면에는 NS 셀렉터가 없고 콘솔 상단 Project 선택이 NS 로 전달된다(2026-10-14) → Project 선택칸 = NS 목록으로 판정
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, clean } from '../../lib/iv7-obs';

test('IV7_S14 TC-OBS-014 NS 목록 조회', async ({ page }) => {
  const res = collectResponses(page, /\/tumblebug\/ns(\?|$)/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'monitoring');
  await test.step('1~2. NS 목록 응답(GET /tumblebug/ns)', async () => {
    await expect.poll(() => res.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const ns: any[] = res.at(-1)!.json?.ns ?? [];
    test.info().annotations.push({ type: 'ns', description: ns.map((n) => `${n.id}(${n.name})`).join(', ') });
    expect(ns.length).toBeGreaterThan(0);
    expect(ns.every((n) => n.id && n.name)).toBe(true);
    const projects = (await page.locator('#select-current-project option').allInnerTexts()).map(clean).filter((p) => p && !/select/i.test(p));
    test.info().annotations.push({ type: 'console-projects', description: projects.join(', ') });
    for (const p of projects) expect(ns.map((n) => n.id), `Project ${p} 가 NS 목록에`).toContain(p);
  });
  await test.step('3. iframe 상단 Namespace 표시', async () => {
    await expect(f.getByText(new RegExp(`Namespace\\s*—\\s*${OBS_NS}`)).first()).toBeVisible();
  });
});
````

## IV7_S15

`tests/iv7/IV7_S15.spec.ts` · 34줄 · 해시 `db2d0c54` · [시나리오 보기](Test-Scenarios-IV7#iv7_s15)

````ts
// IV7_S15: TC-OBS-015 NS 선택 → Infra 목록 [정상, 공통]
// v0.6 TC-ID: TC-OBS-NS-02 — 2026-10-14 신규 작성(레거시는 드롭다운 DOM 존재만 확인)
// 화면: Monitorings > Monitoring (Node 탭) / Logs 의 Workload(Infra/Cluster) 셀렉터
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 NS 에 Infra 1개 이상
// 절차: 1.Project(=NS) default 선택 2.Infra 목록(GET /tumblebug/ns/{ns}/infra) 3.Monitoring 화면의 Infra 목록·'N Nodes / M Infras' 4.Logs Workload 셀렉터 목록
// 기대결과: infra 배열(id, name, status, node[]), Infra 셀렉터 표시
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, clean } from '../../lib/iv7-obs';

test('IV7_S15 TC-OBS-015 NS 선택 → Infra 목록', async ({ page }) => {
  const res = collectResponses(page, new RegExp(`/tumblebug/ns/${OBS_NS}/infra(\\?|$)`));
  await loginAsAdmin(page);
  const f = await openObs(page, 'monitoring');
  let ids: string[] = [];
  await test.step('1~3. Infra 목록 응답 = Monitoring 화면', async () => {
    await expect.poll(() => res.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const infra: any[] = res.at(-1)!.json?.infra ?? [];
    ids = infra.map((i) => i.id);
    const body = clean(await f.locator('body').innerText());
    test.info().annotations.push({ type: 'infra', description: infra.map((i) => `${i.id}(${i.status}, node ${(i.node ?? []).length})`).join(', ') });
    test.info().annotations.push({ type: 'summary', description: body.match(/\d+ Nodes \/ \d+ Infras/)?.[0] ?? '' });
    expect(ids.length).toBeGreaterThan(0);
    expect(Number(body.match(/(\d+) Infras/)?.[1])).toBe(ids.length);
    for (const id of ids) expect(body, `Infra ${id} 표시`).toContain(id);
  });
  await test.step('4. Logs 의 Workload(Infra/Cluster) 셀렉터', async () => {
    const g = await openObs(page, 'logs');
    const opts = (await g.locator('select').first().locator('option').allInnerTexts()).map(clean).filter((o) => !/^Select/.test(o));
    test.info().annotations.push({ type: 'logs-workload', description: opts.join(', ') });
    expect(opts.sort()).toEqual([...ids].sort());
  });
});
````

## IV7_S16

`tests/iv7/IV7_S16.spec.ts` · 30줄 · 해시 `e1851c70` · [시나리오 보기](Test-Scenarios-IV7#iv7_s16)

````ts
// IV7_S16: TC-OBS-016 Infra 선택 → Node 목록 [정상, 공통]
// v0.6 TC-ID: TC-OBS-NS-03 — 2026-10-14 신규 작성(레거시는 DOM 존재만 확인)
// 화면: Monitorings > Config (iframe /embed/config/{ns}) — Infra 별 Node 표(Name/Node ID/Status/Monitoring Agent/Log Agent)
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 Infra(OBS_INFRA, 기본 mc1) 존재
// 절차: 1.Config 진입 2.Infra 상세(GET /tumblebug/ns/{ns}/infra/{infra}) 또는 목록의 node 3.매니저 등록 node 상태(GET /api/o11y/monitoring/{ns}/{infra}/node) 4.화면의 node 행과 Agent 상태가 응답과 일치
// 기대결과: node 배열, 노드별 monitoring_agent_status / log_agent_status 표시
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, OBS_INFRA, clean } from '../../lib/iv7-obs';

test('IV7_S16 TC-OBS-016 Infra 선택 → Node 목록', async ({ page }) => {
  const res = collectResponses(page, new RegExp(`/api/o11y/monitoring/${OBS_NS}/${OBS_INFRA}/node$`));
  await loginAsAdmin(page);
  const f = await openObs(page, 'config');
  await test.step(`1~4. ${OBS_INFRA} node 행 · Agent 상태 = 응답`, async () => {
    await expect.poll(() => res.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const nodes: any[] = res.at(-1)!.json?.data ?? [];
    test.info().annotations.push({ type: 'nodes', description: nodes.map((n) => `${n.node_id}: mon=${n.monitoring_agent_status} log=${n.log_agent_status}`).join(', ') });
    expect(nodes.length).toBeGreaterThan(0);
    for (const n of nodes) {
      const row = f.locator('tr').filter({ has: f.locator('td', { hasText: new RegExp(`^${n.node_id}$`) }) }).first();
      const t = clean(await row.innerText());
      test.info().annotations.push({ type: `row-${n.node_id}`, description: t });
      expect(t).toContain(n.node_id);
      expect(t.toUpperCase()).toContain(String(n.monitoring_agent_status).toUpperCase());
      expect(t.toUpperCase()).toContain(String(n.log_agent_status).toUpperCase());
    }
  });
});
````

## IV7_S17

`tests/iv7/IV7_S17.spec.ts` · 30줄 · 해시 `2f0355ad` · [시나리오 보기](Test-Scenarios-IV7#iv7_s17)

````ts
// IV7_S17: TC-OBS-017 모니터링 화면 진입 [정상, 공통]
// v0.6 TC-ID: TC-OBS-MON-DATA-01 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-MON-DATA-01-monitoring-data-screen.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Monitoring → node 대시보드(iframe /embed/monitoring/{ns}/{infra}/{node})
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 node(OBS_INFRA/OBS_NODE, 기본 mc1/g1-1)
// 절차: 1.Monitoring 진입 → node 대시보드 경로 2.측정항목 메타(GET /api/o11y/monitoring/influxdb/measurement) 3.좌측 컨트롤(Agent/API, Workload/Server/Measurement/Metric/Aggregation/Range/Period, Start Monitoring)과 차트 영역
// 기대결과: 모니터링 대시보드 화면, 측정항목 목록·차트 컨트롤
// 비고: Infra 개요의 node 카드 클릭으로는 대시보드가 열리지 않아 시트 경로로 iframe 이동(2026-10-14)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, obsGoto, collectResponses, OBS_NS, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S17 TC-OBS-017 모니터링 화면 진입', async ({ page }) => {
  const meas = collectResponses(page, /\/api\/o11y\/monitoring\/influxdb\/measurement$/);
  await loginAsAdmin(page);
  let f = await openObs(page, 'monitoring');
  f = await test.step(`1. node 대시보드 /embed/monitoring/${OBS_NS}/${OBS_INFRA}/${OBS_NODE}`, () => obsGoto(page, f, `/embed/monitoring/${OBS_NS}/${OBS_INFRA}/${OBS_NODE}`));
  await test.step('2. 측정항목 메타 응답', async () => {
    await expect.poll(() => meas.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const m: any[] = meas.at(-1)!.json?.data ?? [];
    test.info().annotations.push({ type: 'measurements', description: m.map((x) => x.measurement).join(', ') });
    expect(m.map((x) => x.measurement)).toEqual(expect.arrayContaining(['cpu', 'mem', 'disk']));
  });
  await test.step('3. 컨트롤 · 차트 영역', async () => {
    await expect(f.getByText('Monitoring Trend').first()).toBeVisible();
    for (const l of ['Workload', 'Server', 'Measurement', 'Metric', 'Aggregation', 'Range', 'Period']) await expect(f.getByText(l, { exact: true }).first()).toBeVisible();
    await expect(f.getByRole('button', { name: 'Start Monitoring' })).toBeVisible();
    await expect(f.getByText(`Node: ${OBS_NODE}`).first()).toBeVisible();
  });
});
````

## IV7_S18

`tests/iv7/IV7_S18.spec.ts` · 29줄 · 해시 `10c50ab9` · [시나리오 보기](Test-Scenarios-IV7#iv7_s18)

````ts
// IV7_S18: TC-OBS-018 콘솔 iframe 모니터링 진입 [정상, 공통]
// v0.6 TC-ID: TC-OBS-IFRAME-01 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-IFRAME-01-console-iframe.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: mc-web-console Monitorings 메뉴 6개(Monitoring/Logs/Config/Insight/Alert/Tracing) → iframe :18081/embed/...
// 시작 상태: admin(mcmp) 로그인, ws01/default. mc-web-console 연동 설정
// 절차: 1.각 메뉴 진입 → iframe src 가 /embed/{monitoring|logs|config|insight|alerts|trace}/{ns} 2.EmbedLayout(헤더/사이드바 없는 화면)으로 로드 3.화면별 핵심 요소 동작
// 기대결과: 네비게이션 크롬 없는 임베드 화면, iframe 내 기능 정상
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, OBS_NS, clean, type ObsMenu } from '../../lib/iv7-obs';

const EXPECT: Record<ObsMenu, RegExp> = {
  monitoring: /Namespace\s*—/, logs: /Log Manage/, config: /Monitor Setting/, insight: /Anomaly Detection/, alerts: /Trigger Policies|Policies/, trace: /Trace Manage/,
};
test('IV7_S18 TC-OBS-018 콘솔 iframe 모니터링 진입', async ({ page }) => {
  await loginAsAdmin(page);
  for (const menu of Object.keys(EXPECT) as ObsMenu[]) {
    await test.step(`${menu}: /embed/${menu}/${OBS_NS} · 임베드 레이아웃 · 핵심 요소`, async () => {
      const f = await openObs(page, menu);
      const path = new URL(f.url()).pathname;
      const body = clean(await f.locator('body').innerText());
      const chrome = await f.locator('nav, aside, header .navbar, .sidebar').count();
      test.info().annotations.push({ type: menu, description: `${path} / nav·sidebar 요소 ${chrome} / ${body.slice(0, 120)}` });
      expect(path).toBe(`/embed/${menu}/${OBS_NS}`);
      expect(body).toMatch(EXPECT[menu]);
      expect(body, '독립 실행 화면의 상단 네비 메뉴 없음').not.toMatch(/MC-Observability\s+(Monitoring\s+Logs|Dashboard)/);
    });
  }
});
````

## IV7_S19

`tests/iv7/IV7_S19.spec.ts` · 37줄 · 해시 `8df7af22` · [시나리오 보기](Test-Scenarios-IV7#iv7_s19)

````ts
// IV7_S19: TC-OBS-019 Agent 기반 시계열 메트릭 (InfluxDB) [정상, 공통]
// v0.6 TC-ID: TC-OBS-METRIC-01 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-METRIC-01-agent-timeseries.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Monitoring → node 대시보드(/embed/monitoring/{ns}/{infra}/{node}, 데이터소스 Agent)
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 node 에 Monitoring Agent SUCCESS · 수집 데이터 존재
// 절차: 1.node 대시보드(Agent) 2.Measurement cpu · Metric usage_idle · Aggregation Mean · Range 1H · Period 1m 3.Start Monitoring 4.노드 메트릭(POST /api/o11y/monitoring/influxdb/metric/{ns}/{infra}/{node}) 5.시계열 차트
// 기대결과: MetricDTO[](name, columns, tags, values[[time,value]]), 시계열 차트 표시
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, obsGoto, collectResponses, selectNear, OBS_NS, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S19 TC-OBS-019 Agent 기반 시계열 메트릭 (InfluxDB)', async ({ page }) => {
  const metric = collectResponses(page, new RegExp(`/influxdb/metric/${OBS_NS}/${OBS_INFRA}/${OBS_NODE}$`));
  await loginAsAdmin(page);
  let f = await openObs(page, 'monitoring');
  f = await obsGoto(page, f, `/embed/monitoring/${OBS_NS}/${OBS_INFRA}/${OBS_NODE}`);
  await test.step('2. cpu · usage_idle · Mean · 1H · 1m', async () => {
    await selectNear(f, 'Measurement', 'cpu');
    await page.waitForTimeout(1500);
    await selectNear(f, 'Metric', 'usage_idle');
    await selectNear(f, 'Aggregation', 'Mean');
    await selectNear(f, 'Range', '1H');
    await selectNear(f, 'Period', '1m');
  });
  await test.step('3~5. Start Monitoring → 메트릭 응답 · 차트', async () => {
    const n0 = metric.length;
    await f.getByRole('button', { name: 'Start Monitoring' }).click();
    await expect.poll(() => metric.slice(n0).find((m) => m.json?.data?.[0]?.columns?.includes('usage_idle')), { timeout: 30_000 }).toBeTruthy();
    const d = metric.slice(n0).find((m) => m.json?.data?.[0]?.columns?.includes('usage_idle'))!.json.data[0];
    const vals = (d.values ?? []).filter((v: any[]) => v[1] !== null);
    test.info().annotations.push({ type: 'metric', description: `${d.name} ${JSON.stringify(d.tags)} columns=${d.columns} 값 ${vals.length}개 예: ${JSON.stringify(vals.slice(0, 2))}` });
    expect(vals.length, '수집된 시계열 값').toBeGreaterThan(0);
    await expect(f.locator('svg:visible, canvas:visible').first()).toBeVisible();
    await expect(f.getByText(/Download CSV/).first(), '차트 영역(다운로드 메뉴)').toBeVisible();
    test.info().annotations.push({ type: 'chart', description: (await f.locator('body').innerText()).replace(/\s+/g, ' ').match(/Node: [^\n]{0,200}/)?.[0] ?? '' });
  });
});
````

## IV7_S20

`tests/iv7/IV7_S20.spec.ts` · 33줄 · 해시 `9e224647` · [시나리오 보기](Test-Scenarios-IV7#iv7_s20)

````ts
// IV7_S20: TC-OBS-020 CSP API 메트릭 (cb-spider) [정상, AWS]
// v0.6 TC-ID: TC-OBS-METRIC-02 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-METRIC-02-csp-api-metrics.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Monitoring → node 대시보드 → 'API' 데이터소스(?source=csp)
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 node Running · CSP Credential 유효(Agent 불필요)
// 절차: 1.node 대시보드에서 API(CSP) 선택 2.connectionName·cspResourceName 3.API Metric CPU Usage Percent 4.CSP 메트릭(GET /api/o11y/monitoring/csp/node/{cspResourceName}/{metricType}?ConnectionName=…) 5.CSP 시계열 차트
// 기대결과: SpiderMonitoringInfo.Data(metricName, metricUnit, timestampValues[]), CSP 메트릭 차트
// 비고: AWS 는 memory_usage 미지원(unsupported:true, 2026-10-14) — 판정은 CPU 로
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, obsGoto, collectResponses, OBS_NS, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S20_AWS TC-OBS-020 CSP API 메트릭 (cb-spider)', async ({ page }) => {
  const csp = collectResponses(page, /\/api\/o11y\/monitoring\/csp\/node\//);
  await loginAsAdmin(page);
  let f = await openObs(page, 'monitoring');
  f = await obsGoto(page, f, `/embed/monitoring/${OBS_NS}/${OBS_INFRA}/${OBS_NODE}`);
  await test.step('1. 데이터소스 API(CSP) 선택', async () => {
    await f.getByRole('button', { name: 'API', exact: true }).click();
    await page.waitForTimeout(4000);
    await expect(f.getByText('API Metric').first()).toBeVisible();
  });
  await test.step('3~5. CPU Usage Percent → CSP 메트릭 응답 · 차트', async () => {
    await f.getByRole('button', { name: 'CPU Usage Percent' }).click();
    await expect.poll(() => csp.find((c) => /cpu_usage/.test(c.url)), { timeout: 30_000 }).toBeTruthy();
    const r = csp.filter((c) => /cpu_usage/.test(c.url)).at(-1)!;
    const unsupported = csp.filter((c) => c.json?.unsupported).map((c) => c.url.match(/node\/[^/]+\/(\w+)/)?.[1]);
    test.info().annotations.push({ type: 'csp', description: `${r.url} → ${r.json?.metricName} (${r.json?.metricUnit}) 값 ${(r.json?.timestampValues ?? []).length}개 / unsupported: ${unsupported.join(', ') || '없음'}` });
    expect(r.url).toMatch(/ConnectionName=[\w-]+/);
    expect((r.json?.timestampValues ?? []).length).toBeGreaterThan(0);
    await expect(f.getByText(/CPU Usage Percent \(Percent\)/).first()).toBeVisible();
  });
});
````

## IV7_S21

`tests/iv7/IV7_S21.spec.ts` · 44줄 · 해시 `a51ea5a9` · [시나리오 보기](Test-Scenarios-IV7#iv7_s21)

````ts
// IV7_S21: TC-OBS-021 Infra / NS 레벨 오버뷰 [정상, 공통]
// v0.6 TC-ID: TC-OBS-METRIC-04 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-METRIC-04-infra-ns-overview.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Monitoring (NS 오버뷰 /embed/monitoring/{ns}, Infra 오버뷰 /embed/monitoring/{ns}/{infra})
// 시작 상태: admin(mcmp) 로그인, ws01/default. 수집 데이터 존재(TC-OBS-019 또는 020)
// 절차: 1.NS 오버뷰 2.노드별 메트릭 병렬 조회(agent: influxdb/metric) 3.Node 탭 노드 카드(CPU/Memory/Disk) 4.K8s 탭 5.데이터소스 Agent/API 토글 → csp/node 조회
// 기대결과: 노드/클러스터 메트릭 요약 카드(CPU/Memory/Disk)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, obsGoto, collectResponses, OBS_NS, OBS_INFRA, clean } from '../../lib/iv7-obs';

test('IV7_S21 TC-OBS-021 Infra / NS 레벨 오버뷰', async ({ page }) => {
  const agent = collectResponses(page, /\/influxdb\/metric\//);
  const csp = collectResponses(page, /\/api\/o11y\/monitoring\/csp\/node\//);
  await loginAsAdmin(page);
  let f = await openObs(page, 'monitoring');
  await test.step('1~3. NS 오버뷰 · 노드 카드 CPU/Memory/Disk', async () => {
    await expect.poll(() => agent.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const body = clean(await f.locator('body').innerText());
    test.info().annotations.push({ type: 'ns-overview', description: `agent 조회 ${agent.length}건 / ${body.slice(0, 300)}` });
    // 2026-10-14 관찰: mc1/g1-1 카드가 'No data' — 화면은 mc1/g1-1 대신 같은 node 이름의 mt1/g1-1 을 조회(이름 충돌 의심). 기록만 한다
    const asked = [...new Set(agent.map((a) => a.url.replace(/.*influxdb\/metric\//, '')))];
    test.info().annotations.push({ type: 'requested-nodes', description: asked.join(', ') });
    for (const k of ['CPU Used', 'Memory Used', 'Disk Used']) expect(body).toContain(k);
  });
  await test.step(`Infra 오버뷰 /embed/monitoring/${OBS_NS}/${OBS_INFRA}: 값 있는 카드`, async () => {
    f = await obsGoto(page, f, `/embed/monitoring/${OBS_NS}/${OBS_INFRA}`);
    await expect.poll(async () => /CPU Used [\d.]+%/.test(clean(await f.locator('body').innerText())), { timeout: 60_000 }).toBe(true);
    const body = clean(await f.locator('body').innerText());
    test.info().annotations.push({ type: 'infra-overview', description: body.slice(0, 500) });
    expect(body).toContain(`Infra Overview — ${OBS_INFRA}`);
  });
  await test.step('4. K8s 탭', async () => {
    await f.getByRole('button', { name: 'K8s', exact: true }).click();
    await page.waitForTimeout(3000);
    test.info().annotations.push({ type: 'k8s', description: clean(await f.locator('body').innerText()).match(/\d+ Nodes \/ \d+ Clusters[^.]*/)?.[0] ?? '' });
    await f.getByRole('button', { name: 'Node', exact: true }).click();
  });
  await test.step('5. 데이터소스 API 토글 → csp/node 조회', async () => {
    await f.getByRole('button', { name: 'API', exact: true }).click();
    await expect.poll(() => csp.length, { timeout: 60_000 }).toBeGreaterThan(0);
    test.info().annotations.push({ type: 'csp', description: `csp/node 조회 ${csp.length}건: ${csp.slice(0, 3).map((c) => c.url.split('?')[0]).join(', ')}` });
  });
});
````

## IV7_S22

`tests/iv7/IV7_S22.spec.ts` · 33줄 · 해시 `40bcbd88` · [시나리오 보기](Test-Scenarios-IV7#iv7_s22)

````ts
// IV7_S22: TC-OBS-022 K8s Cluster 노드 메트릭 [정상, AWS]
// v0.6 TC-ID: TC-OBS-METRIC-03 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-METRIC-03-k8s-node-metrics.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Monitoring → K8s 탭 → 클러스터 → NodeGroup → Node 대시보드(/embed/monitoring/{ns}/k8s/{connection}/{cluster}/{nodeGroup}/{n})
// 시작 상태: admin(mcmp) 로그인, ws01/{K8s 가 있는 Project}. mc-infra-manager 로 K8s 클러스터 생성, CSP Credential 유효
// 절차: 1.K8s 탭(데이터소스 API) 2.클러스터 목록(GET /tumblebug/ns/{ns}/k8sCluster, /api/o11y/monitoring/csp/clusters?ConnectionName=…) 3.Cluster → NodeGroup → Node 4.노드 메트릭(GET /api/o11y/monitoring/csp/cluster/{cluster}/{ng}/{n}/{metricType}) 5.차트
// 기대결과: SpiderMonitoringInfo.Data, 클러스터 노드 메트릭 차트
// 비고: 클러스터가 없으면 SKIP(선행 미충족). 대상 Project 는 OBS_K8S_NS(기본 OBS_NS)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_NS, clean } from '../../lib/iv7-obs';

const NS = process.env.OBS_K8S_NS ?? OBS_NS;
test('IV7_S22_AWS TC-OBS-022 K8s Cluster 노드 메트릭', async ({ page }) => {
  const clusters = collectResponses(page, /\/k8sCluster$|\/csp\/clusters\?/);
  const metrics = collectResponses(page, /\/api\/o11y\/monitoring\/csp\/cluster\//);
  await loginAsAdmin(page);
  const f = await openObs(page, 'monitoring', NS);
  await f.getByRole('button', { name: 'K8s', exact: true }).click();
  await page.waitForTimeout(6000);
  const body = clean(await f.locator('body').innerText());
  const tb = clusters.find((c) => /k8sCluster$/.test(c.url))?.json?.K8sClusterInfo ?? [];
  test.info().annotations.push({ type: 'k8s', description: `${body.match(/\d+ Nodes \/ \d+ Clusters[^.]*/)?.[0] ?? ''} / tumblebug ${tb.length}건 / csp ${clusters.filter((c) => /csp\/clusters/.test(c.url)).map((c) => (c.json ?? []).length).join(',')}` });
  test.skip(!tb.length, `NS ${NS} 에 K8s 클러스터 없음(선행 미충족)`);
  // 데이터소스 기본값은 Agent(노드 에이전트 수집값) — CSP 노드 메트릭은 'API' 토글에서 조회된다(2026-10-15 p1/k1s 확인: Agent 는 '0/1 node(s) reporting', API 는 csp/cluster/{cspId}/{ng}/{n}/{metric} 7종)
  await test.step('3~5. 데이터소스 API → 클러스터 NodeGroup 노드 메트릭', async () => {
    await f.getByRole('button', { name: 'API', exact: true }).click();
    await expect.poll(() => metrics.length, { timeout: 60_000 }).toBeGreaterThan(0);
    const m = metrics.find((x) => (x.json?.timestampValues ?? []).length > 0);
    test.info().annotations.push({ type: 'metric', description: metrics.map((x) => `${x.url.split('?')[0]} ${(x.json?.timestampValues ?? []).length}`).join(', ') });
    expect(m, '값이 있는 클러스터 노드 메트릭').toBeTruthy();
  });
});
````

## IV7_S23

`tests/iv7/IV7_S23.spec.ts` · 29줄 · 해시 `b5463123` · [시나리오 보기](Test-Scenarios-IV7#iv7_s23)

````ts
// IV7_S23: TC-OBS-023 Anomaly Detection 설정 [정상, 공통]
// v0.6 TC-ID: TC-OBS-INSIGHT-01
// 화면: Monitorings > Insight → Anomaly Detection → + New Setting
// 시작 상태: admin(mcmp) 로그인, ws01/default. 수집 데이터(TC-OBS-AGENT-04), insight 엔진 기동
// 절차: 1.Anomaly Detection 탭 2.옵션·측정항목(GET …/anomaly-detection/options, /measurement) 3.측정항목 mem · 대상 node · 주기 5m → 생성(POST …/settings) 4.설정 목록 반영 5.(정리) 삭제(DELETE …/settings/{seq})
// 기대결과: 생성된 설정(settingSeq), 설정 목록 표시
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S23 TC-OBS-023 Anomaly Detection 설정', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const api = collectResponses(page, /\/anomaly-detection\/settings/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'insight');
  await f.getByRole('button', { name: '+ New Setting' }).click();
  await f.locator('select').filter({ has: f.locator('option', { hasText: OBS_INFRA }) }).last().selectOption({ label: OBS_INFRA });
  await f.locator('select').filter({ has: f.locator('option', { hasText: OBS_NODE }) }).last().selectOption({ label: OBS_NODE });
  await f.locator('select').filter({ has: f.locator('option', { hasText: 'mem' }) }).last().selectOption({ label: 'mem' });
  await f.locator('select').filter({ has: f.locator('option', { hasText: '5m' }) }).last().selectOption({ label: '5m' });
  await f.getByRole('button', { name: /^(Create|Save)$/ }).last().click();
  await expect.poll(() => api.some((a) => a.method === 'POST' && a.status < 300), { timeout: 30_000 }).toBe(true);
  const row = f.locator('tr').filter({ hasText: `${OBS_INFRA}/${OBS_NODE}` }).filter({ hasText: 'mem' }).first();
  await expect(row).toBeVisible();
  await row.getByRole('button', { name: 'Delete' }).click();
  await expect.poll(() => api.some((a) => a.method === 'DELETE' && a.status < 300), { timeout: 30_000 }).toBe(true);
});
````

## IV7_S24

`tests/iv7/IV7_S24.spec.ts` · 38줄 · 해시 `eb5eb930` · [시나리오 보기](Test-Scenarios-IV7#iv7_s24)

````ts
// IV7_S24: TC-OBS-024 Anomaly History 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-INSIGHT-02 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/insight.ts runObsInsight02)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Insight → Anomaly Detection 탭 → Anomaly Detection History
// 시작 상태: admin(mcmp) 로그인, ws01/default. Anomaly Detection 설정 존재(설정 후 데이터 누적) — 2026-10-14 기존 설정 default/mc1/g1-1 cpu 30m
// 절차: 1.Insight 진입 2.History 에서 Infra · Node · Measurement 선택 3.Load History 4.이력 조회(GET /api/o11y/insight/anomaly-detection/ns/{ns}/infra/{infra}/node/{node}/history?measurement=…) 5.anomaly_score 차트
// 기대결과: {values:[{timestamp, anomaly_score}]}, 이상치 점수 차트
// 비고: 설정을 새로 만들지 않고 기존 설정의 이력을 읽는다(읽기 전용)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, selectNear, OBS_INFRA, OBS_NODE, clean } from '../../lib/iv7-obs';

test('IV7_S24 TC-OBS-024 Anomaly History 조회', async ({ page }) => {
  const settings = collectResponses(page, /\/anomaly-detection\/settings$/);
  const hist = collectResponses(page, /\/anomaly-detection\/ns\/.+\/history/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'insight');
  await expect.poll(() => settings.length, { timeout: 30_000 }).toBeGreaterThan(0);
  const s = (settings.at(-1)!.json?.data ?? []).find((x: any) => x.infra_id === OBS_INFRA && x.node_id === OBS_NODE);
  test.info().annotations.push({ type: 'setting', description: JSON.stringify(s ?? null) });
  test.skip(!s, `${OBS_INFRA}/${OBS_NODE} Anomaly Detection 설정 없음(선행 TC-OBS-023)`);
  await test.step(`2~4. ${OBS_INFRA} / ${OBS_NODE} / ${s.measurement} → Load History`, async () => {
    await f.locator('select').filter({ has: f.locator('option', { hasText: 'Select Infra / Cluster' }) }).first().selectOption({ label: OBS_INFRA });
    await page.waitForTimeout(2000);
    await f.locator('select').filter({ has: f.locator('option', { hasText: 'Select Node' }) }).first().selectOption({ label: OBS_NODE });
    await f.locator('select').filter({ has: f.locator('option', { hasText: 'Select Measurement' }) }).first().selectOption({ label: s.measurement });
    await f.getByRole('button', { name: 'Load History' }).click();
    await expect.poll(() => hist.length, { timeout: 30_000 }).toBeGreaterThan(0);
  });
  await test.step('5. anomaly_score 값 · 차트', async () => {
    const vals = (hist.at(-1)!.json?.data?.values ?? hist.at(-1)!.json?.values ?? []).filter((v: any) => v.anomaly_score !== null && !Number.isNaN(Number(v.anomaly_score)));
    test.info().annotations.push({ type: 'history', description: `${hist.at(-1)!.status} ${hist.at(-1)!.url.slice(0, 160)} / 값 ${vals.length}개 예: ${JSON.stringify(vals.slice(0, 2))}` });
    expect(hist.at(-1)!.status).toBe(200);
    expect(vals.length, 'anomaly_score 값').toBeGreaterThan(0);
    await expect(f.locator('svg:visible, canvas:visible').first()).toBeVisible();
    test.info().annotations.push({ type: 'screen', description: clean(await f.locator('body').innerText()).match(/Anomaly Detection History.{0,300}/)?.[0] ?? '' });
  });
});
````

## IV7_S25

`tests/iv7/IV7_S25.spec.ts` · 27줄 · 해시 `2b86eb15` · [시나리오 보기](Test-Scenarios-IV7#iv7_s25)

````ts
// IV7_S25: TC-OBS-025 Prediction (예측) [정상, 공통]
// v0.6 TC-ID: TC-OBS-INSIGHT-03
// 화면: Monitorings > Insight → Prediction 탭
// 시작 상태: admin(mcmp) 로그인, ws01/default. 수집 데이터, insight 엔진 기동
// 절차: 1.Prediction 탭 2.옵션(GET …/predictions/options) 3.Infra·Node·측정항목 cpu 선택 → 예측 실행(POST …/predictions/ns/{ns}/infra/{infra}/node/{node}) 4.예측 이력(GET …/history) 5.predicted_value 차트(과거+미래, CPU 는 100-usage_idle)
// 기대결과: {values:[{timestamp, predicted_value}]}, 예측 차트
// 실행 보류(사용자 결정 2026-10-14: 상태를 바꾸는 OBS TC 는 spec 만 작성). OBS_WRITE=1 일 때만 실행. 셀렉터는 2026-10-14 화면 문구 기준 — 첫 실행 때 확인 필요(미검증)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_INFRA, OBS_NODE } from '../../lib/iv7-obs';

test('IV7_S25 TC-OBS-025 Prediction (예측)', async ({ page }) => {
  test.skip(process.env.OBS_WRITE !== '1', '상태 변경 TC — OBS_WRITE=1 일 때만 실행(사용자 결정 2026-10-14)');
  const api = collectResponses(page, /\/insight\/predictions\//);
  await loginAsAdmin(page);
  const f = await openObs(page, 'insight');
  await f.getByRole('button', { name: 'Prediction', exact: true }).click();
  await f.locator('select').filter({ has: f.locator('option', { hasText: OBS_INFRA }) }).first().selectOption({ label: OBS_INFRA });
  await f.locator('select').filter({ has: f.locator('option', { hasText: OBS_NODE }) }).first().selectOption({ label: OBS_NODE });
  await f.locator('select').filter({ has: f.locator('option', { hasText: 'cpu' }) }).first().selectOption({ label: 'cpu' });
  await f.getByRole('button', { name: /Predict|Run|Load/ }).first().click();
  await expect.poll(() => api.some((a) => a.method === 'POST' && a.status < 300), { timeout: 120_000 }).toBe(true);
  const h = api.filter((a) => /history/.test(a.url)).at(-1);
  expect((h?.json?.data?.values ?? []).length).toBeGreaterThan(0);
  await expect(f.locator('svg:visible, canvas:visible').first()).toBeVisible();
});
````

## IV7_S26

`tests/iv7/IV7_S26.spec.ts` · 28줄 · 해시 `0a66fffe` · [시나리오 보기](Test-Scenarios-IV7#iv7_s26)

````ts
// IV7_S26: TC-OBS-026 Loki 라벨 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-01 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/log.ts runObsLog01)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Logs (iframe /embed/logs/{ns}) — Workload(Infra/Cluster)·Server 셀렉터
// 시작 상태: admin(mcmp) 로그인, ws01/default. Loki/fluent-bit 기동·로그 수집(대상 node Log Agent SUCCESS)
// 절차: 1.Logs 진입 2.라벨 키·값(GET /api/o11y/log/labels, /labels/{label}/values — 화면이 부르는 경우) 3.Workload 에서 대상 Infra 선택 → Server 셀렉터에 해당 Infra 의 node 반영
// 기대결과: {labels:[NS_ID, INFRA_ID, NODE_ID, level, service ...]}, 셀렉터에 라벨/값 반영
// 비고: 2026-10-14 v0.7 화면은 Workload 목록을 Tumblebug Infra 목록으로 채우고 labels API 를 부르지 않을 수 있다 → 호출 여부는 기록하고, 셀렉터 값 반영으로 판정
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_INFRA, clean } from '../../lib/iv7-obs';

test('IV7_S26 TC-OBS-026 Loki 라벨 조회', async ({ page }) => {
  const labels = collectResponses(page, /\/api\/o11y\/log\/labels/);
  const infra = collectResponses(page, new RegExp(`/tumblebug/ns/[^/]+/infra/${OBS_INFRA}$`));
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs');
  await test.step(`1~3. Workload ${OBS_INFRA} → Server 셀렉터`, async () => {
    await f.locator('select').first().selectOption({ label: OBS_INFRA });
    await page.waitForTimeout(3000);
    const servers = (await f.locator('select').nth(1).locator('option').allInnerTexts()).map(clean).filter((o) => o !== 'All');
    const nodes = (infra.at(-1)?.json?.node ?? []).map((n: any) => n.id);
    test.info().annotations.push({ type: 'servers', description: `화면 ${servers.join(', ')} / Infra node ${nodes.join(', ')}` });
    test.info().annotations.push({ type: 'labels-api', description: labels.map((l) => `${l.status} ${l.url} ${JSON.stringify(l.json?.data ?? l.json).slice(0, 200)}`).join(' | ') || '(호출 없음)' });
    expect(servers.length).toBeGreaterThan(0);
    if (nodes.length) expect(servers.sort()).toEqual([...nodes].sort());
  });
});
````

## IV7_S27

`tests/iv7/IV7_S27.spec.ts` · 50줄 · 해시 `255e0125` · [시나리오 보기](Test-Scenarios-IV7#iv7_s27)

````ts
// IV7_S27: TC-OBS-027 Loki LogQL 키워드 검색 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-02 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/log.ts runObsLog02)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Logs → Workload · Server · Keyword → Search → List of Log
// 시작 상태: admin(mcmp) 로그인, ws01/default. TC-OBS-026(IV7_S26)
// 절차: 1.Workload(OBS_INFRA)·Server All 선택 후 Keyword 입력 → Search 2.LogQL {NS_ID="…",INFRA_ID="…"} |~ "(?i)keyword" 3.범위 조회(GET /api/o11y/log/query_range?query=…) 4.로그 표(Timestamp/Level/Node/Service/Message, 시간은 로컬)
// 입력값(시트): Keyword error (결과가 없으면 키워드 없이 검색해 표·시간 표시를 확인)
// 기대결과: LogSummaryDto.ResultDto(data[], stats), 로그 테이블(시간은 로컬)
// 비고: 2026-10-14 관찰 — 표 Timestamp 연도가 2001 로 표시됨(응답 시각과 비교해 판정)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, OBS_INFRA, clean } from '../../lib/iv7-obs';

test('IV7_S27 TC-OBS-027 Loki LogQL 키워드 검색', async ({ page }) => {
  const q = collectResponses(page, /\/api\/o11y\/log\/query_range/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs');
  await f.locator('select').first().selectOption({ label: OBS_INFRA });
  await page.waitForTimeout(2000);
  const search = async (kw: string) => {
    const n0 = q.length;
    const box = f.getByPlaceholder(/keyword/i).first().or(f.locator('input[type="text"], input[type="search"]').first());
    await box.fill(kw);
    await f.getByRole('button', { name: 'Search', exact: true }).click();
    await expect.poll(() => q.length, { timeout: 30_000 }).toBeGreaterThan(n0);
    await page.waitForTimeout(2000);
    return q.at(-1)!;
  };
  let r = await test.step('1~3. Keyword error → Search → LogQL query_range', () => search('error'));
  const query = decodeURIComponent(r.url.match(/query=([^&]+)/)?.[1] ?? '').replace(/\+/g, ' ');
  test.info().annotations.push({ type: 'logql', description: `${query} / 결과 ${(r.json?.data?.data ?? []).length}건` });
  expect(query).toContain(`INFRA_ID="${OBS_INFRA}"`);
  expect(query).toMatch(/\|~ "\(\?i\)error"/);
  if (!(r.json?.data?.data ?? []).length) {
    r = await test.step('(error 결과 없음) 키워드 없이 검색 → 표 확인', () => search(''));
  }
  await test.step('4. 로그 표 · Timestamp(로컬)', async () => {
    const rows: any[] = r.json?.data?.data ?? [];
    test.info().annotations.push({ type: 'rows', description: `${rows.length}건 예: ${JSON.stringify(rows[0] ?? {}).slice(0, 300)}` });
    expect(rows.length).toBeGreaterThan(0);
    const body = clean(await f.locator('body').innerText());
    for (const h of ['Timestamp', 'Level', 'Node', 'Service', 'Message']) expect(body).toContain(h);
    const shown = body.match(/List of Log.*?Message (\d{4})-(\d{2})-(\d{2}) (\d{2}:\d{2}:\d{2})/);
    const first = rows[0] ?? {};
    const apiTs = first.timestamp ?? first.time ?? first.ts ?? first.values?.[0]?.[0];
    const apiDate = apiTs ? new Date(/^\d{16,19}$/.test(String(apiTs)) ? Number(String(apiTs).slice(0, 13)) : apiTs) : undefined;
    test.info().annotations.push({ type: 'timestamp', description: `화면 첫 행 ${shown ? shown.slice(1, 5).join('-') : '(없음)'} / 응답 첫 행 ${apiTs} → ${apiDate?.toISOString?.() ?? '?'}` });
    expect(Number(shown?.[1]), '표시 연도 = 응답 시각의 연도').toBe(apiDate ? apiDate.getFullYear() : new Date().getFullYear());
  });
});
````

## IV7_S28

`tests/iv7/IV7_S28.spec.ts` · 44줄 · 해시 `ee5cfc00` · [시나리오 보기](Test-Scenarios-IV7#iv7_s28)

````ts
// IV7_S28: TC-OBS-028 manager trace 조회 (Tempo) [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRACE-01 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/trace.ts runObsTrace01)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Tracing (iframe /embed/trace/{ns}) — Scope Framework / VM, Service, Keyword, Range → Search → List of Trace
// 시작 상태: admin(mcmp) 로그인, ws01/default. Tempo 기동·트레이스 수집(Framework 는 o11y manager/insight 자체 계측)
// 절차: 1.Tracing 진입 2.Scope Framework 3.Service 목록(GET /api/o11y/trace/services?scope=framework) · Service mc-observability-manager · Range 1H → Search 4.트레이스 검색(GET /api/o11y/trace/search?scope=…&service=…) 5.List of Trace 표(Start Time/Root Service/Root Name/Duration/Trace ID)
// 기대결과: TraceSummary[](traceId, rootService, rootName, startTimeMs, durationMs), List of Trace 표·페이저
// 비고: VM scope 는 대상 VM 에 Beyla/OTel(trace agent) 이 있어야 함(2026-10-14 전 node trace_agent NOT_INSTALLED) → Framework 로 판정, VM 은 기록
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, clean } from '../../lib/iv7-obs';

test('IV7_S28 TC-OBS-028 manager trace 조회 (Tempo)', async ({ page }) => {
  const svc = collectResponses(page, /\/api\/o11y\/trace\/services/);
  const search = collectResponses(page, /\/api\/o11y\/trace\/search/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'trace');
  await test.step('2~3. Framework · Service 목록 · mc-observability-manager · 1H → Search', async () => {
    await f.getByRole('button', { name: 'Framework', exact: true }).click();
    await expect.poll(() => svc.length, { timeout: 30_000 }).toBeGreaterThan(0);
    test.info().annotations.push({ type: 'services', description: JSON.stringify(svc.at(-1)!.json?.data) });
    await f.locator('select').first().selectOption({ label: 'mc-observability-manager' });
    await f.locator('select').nth(1).selectOption({ label: '1H' });
    await f.getByRole('button', { name: 'Search', exact: true }).click();
    await expect.poll(() => search.length, { timeout: 30_000 }).toBeGreaterThan(0);
  });
  await test.step('4~5. 검색 응답 · List of Trace 표', async () => {
    const r = search.at(-1)!;
    const list: any[] = r.json?.data ?? [];
    test.info().annotations.push({ type: 'search', description: `${r.url.slice(0, 180)} → ${list.length}건 예: ${JSON.stringify(list[0] ?? {}).slice(0, 250)}` });
    expect(r.url).toMatch(/scope=framework/);
    expect(r.url).toMatch(/service=mc-observability-manager/);
    expect(list.length).toBeGreaterThan(0);
    expect(list.every((t) => t.rootService === 'mc-observability-manager')).toBe(true);
    const body = clean(await f.locator('body').innerText());
    for (const h of ['Start Time', 'Root Service', 'Root Name', 'Duration', 'Trace ID']) expect(body).toContain(h);
    expect(body).toMatch(/List of Trace · \d+ traces/);
  });
  await test.step('(기록) VM scope', async () => {
    await f.getByRole('button', { name: 'VM', exact: true }).click();
    await page.waitForTimeout(3000);
    test.info().annotations.push({ type: 'vm-scope', description: clean(await f.locator('body').innerText()).slice(0, 300) });
  });
});
````

## IV7_S29

`tests/iv7/IV7_S29.spec.ts` · 35줄 · 해시 `1067e8f8` · [시나리오 보기](Test-Scenarios-IV7#iv7_s29)

````ts
// IV7_S29: TC-OBS-029 Grafana Explore 트레이싱 (트레이스 상세 Call Sequence) [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRACE-02 — 기존 spec(mcmp-e2e deploy/scenarios/shared/step-handlers/obs/trace.ts runObsTrace02)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: Monitorings > Tracing → List of Trace 행 클릭 → 같은 행 아래 API Call Sequence 인라인 펼침
// 시작 상태: admin(mcmp) 로그인, ws01/default. TC-OBS-028(IV7_S28) — 목록에서 선택
// 절차: 1.Framework 검색 2.목록 첫 행 클릭 3.단일 트레이스(GET /api/o11y/trace/{traceId}) → Call Sequence(Span/Service/Kind/Offset/Duration/Timeline) 4.행 다시 클릭 → 접힘
// 기대결과: TraceDetail(spans[]), 인라인 Call Sequence
// 비고: TC 이름은 'Grafana Explore' 이나 시트 절차는 o11y 화면의 인라인 Call Sequence(2026-10-14 시트 기준)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, collectResponses, clean } from '../../lib/iv7-obs';

test('IV7_S29 TC-OBS-029 Grafana Explore 트레이싱 (Call Sequence)', async ({ page }) => {
  const detail = collectResponses(page, /\/api\/o11y\/trace\/[0-9a-f]{16,}$/);
  await loginAsAdmin(page);
  const f = await openObs(page, 'trace');
  await f.getByRole('button', { name: 'Search', exact: true }).click();
  const row = f.locator('tbody tr').first();
  await expect(row).toBeVisible({ timeout: 30_000 });
  const traceIdShort = (clean(await row.innerText()).match(/([0-9a-f]{16})…?$/) ?? [])[1] ?? '';
  await test.step('2~3. 첫 행 클릭 → 단일 트레이스 · Call Sequence', async () => {
    await row.click();
    await expect.poll(() => detail.length, { timeout: 30_000 }).toBeGreaterThan(0);
    const d = detail.at(-1)!.json?.data;
    test.info().annotations.push({ type: 'detail', description: `${d?.traceId} spans ${(d?.spans ?? []).length}: ${(d?.spans ?? []).slice(0, 4).map((s: any) => `${s.service}/${s.name}/${s.kind}`).join(' | ')}` });
    expect(d?.traceId?.startsWith(traceIdShort)).toBe(true);
    expect((d?.spans ?? []).length).toBeGreaterThan(0);
    await expect(f.getByText('API Call Sequence').first()).toBeVisible();
    for (const h of ['Span (call order)', 'Service', 'Kind', 'Offset', 'Duration', 'Timeline']) await expect(f.getByText(h, { exact: true }).first()).toBeVisible();
  });
  await test.step('4. 다시 클릭 → 접힘', async () => {
    await row.click();
    await expect(f.getByText('API Call Sequence')).toHaveCount(0, { timeout: 10_000 });
  });
});
````

## IV7_S30

`tests/iv7/IV7_S30.spec.ts` · 32줄 · 해시 `211db6a2` · [시나리오 보기](Test-Scenarios-IV7#iv7_s30)

````ts
// IV7_S30: TC-OBS-030 Grafana 임베드 (Trace 임베드 화면) [정상, 공통]
// v0.6 TC-ID: TC-OBS-TRACE-03 — 기존 spec(mcmp-e2e mc-web-console/specs/obs/TC-OBS-TRACE-03-trace-iframe.spec.ts)은 절차만 참고(사용자 결정 2026-10-14)
// 화면: mc-web-console Monitorings > Tracing → iframe /embed/trace/{ns}
// 시작 상태: admin(mcmp) 로그인, ws01/default. TC-OBS-028, mc-web-console 연동 설정
// 절차: 1./embed/trace/{ns} 로드(콘솔 iframe) 2.EmbedLayout(네비/사이드바 없는 전체화면) 3.임베드 화면에서 Scope/Service/검색 · Call Sequence 동작
// 기대결과: 네비 없는 임베드 Trace 화면, iframe 내 검색/상세 정상 동작
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, OBS_NS, clean } from '../../lib/iv7-obs';

test('IV7_S30 TC-OBS-030 Grafana 임베드 (Trace 임베드 화면)', async ({ page }) => {
  await loginAsAdmin(page);
  const f = await openObs(page, 'trace');
  await test.step('1~2. /embed/trace 경로 · 임베드 레이아웃', async () => {
    const src = await page.locator('iframe').first().getAttribute('src');
    test.info().annotations.push({ type: 'iframe', description: `src=${src} / frame=${f.url()} / nav·sidebar ${await f.locator('nav, aside, .sidebar').count()}` });
    expect(new URL(f.url()).pathname).toBe(`/embed/trace/${OBS_NS}`);
    expect(await f.locator('nav, aside, .sidebar').count()).toBe(0);
  });
  await test.step('3. Scope 전환 · 검색 · Call Sequence', async () => {
    await f.getByRole('button', { name: 'VM', exact: true }).click();
    await page.waitForTimeout(1500);
    await f.getByRole('button', { name: 'Framework', exact: true }).click();
    await f.getByRole('button', { name: 'Search', exact: true }).click();
    const row = f.locator('tbody tr').first();
    await expect(row).toBeVisible({ timeout: 30_000 });
    await row.click();
    await expect(f.getByText('API Call Sequence').first()).toBeVisible({ timeout: 30_000 });
    test.info().annotations.push({ type: 'screen', description: clean(await f.locator('body').innerText()).match(/List of Trace.{0,250}/)?.[0] ?? '' });
  });
});
````

## IV7_S31

`tests/iv7/IV7_S31.spec.ts` · 25줄 · 해시 `146ac1b8` · [시나리오 보기](Test-Scenarios-IV7#iv7_s31)

````ts
// IV7_S31: TC-OBS-031 Infra / NS 레벨 키워드 없이 전체 로그 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-01 — '테스트 시나리오' 시트의 로그 TC(원래 TC-OBS-026). Framework 시트 TC-OBS-026(Loki 라벨 조회)과 정의가 달라 TC-OBS-031 로 별도 부여(사용자 결정 2026-10-15)
// 화면: Monitorings > Logs (iframe /embed/logs/{ns}) → Workload(Infra) · Server All · Keyword 비움 → Search
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 Infra(OBS_INFRA, 기본 mc1) Log Agent 수집
// 절차: 1.Logs 진입 2.Workload mc1 · Server All · Keyword 없이 Search 3.LogQL {NS_ID,INFRA_ID} (키워드 필터 없음) 4.로그 표(Timestamp/Level/Node/Service/Message) · 여러 node 로그
// 기대결과: Infra 범위의 전체 로그가 키워드 필터 없이 표시된다
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, OBS_NS, OBS_INFRA } from '../../lib/iv7-obs';
import { logSearch } from '../../lib/iv7-obs-logs';

test('IV7_S31 TC-OBS-031 Infra / NS 레벨 키워드 없이 전체 로그 조회', async ({ page }) => {
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs');
  const { query, rows, body } = await logSearch(page, f, OBS_INFRA, '');
  expect(query).toContain(`NS_ID="${OBS_NS}"`);
  expect(query).toContain(`INFRA_ID="${OBS_INFRA}"`);
  expect(query, '키워드 필터 없음').not.toMatch(/\|~/);
  expect(rows.length).toBeGreaterThan(0);
  for (const h of ['Timestamp', 'Level', 'Node', 'Service', 'Message']) expect(body).toContain(h);
  const nodes = [...new Set(rows.map((x) => x.labels?.NODE_ID).filter(Boolean))];
  test.info().annotations.push({ type: 'nodes', description: nodes.join(', ') });
  expect(rows.every((x) => x.labels?.INFRA_ID === OBS_INFRA), '모두 대상 Infra 로그').toBe(true);
});
````

## IV7_S32

`tests/iv7/IV7_S32.spec.ts` · 23줄 · 해시 `6e53aa33` · [시나리오 보기](Test-Scenarios-IV7#iv7_s32)

````ts
// IV7_S32: TC-OBS-032 Infra / NS 레벨 키워드 기반 로그 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-02 — '테스트 시나리오' 시트의 로그 TC(원래 TC-OBS-027). Framework 시트 TC-OBS-027(Loki LogQL 키워드 검색)과 정의가 달라 TC-OBS-032 로 별도 부여(사용자 결정 2026-10-15)
// 화면: Monitorings > Logs → Workload(Infra) · Server All · Keyword → Search
// 시작 상태: admin(mcmp) 로그인, ws01/default. 대상 Infra Log Agent 수집
// 절차: 1.Workload mc1 · Server All · Keyword error → Search 2.LogQL |~ "(?i)error" 3.결과 로그가 모두 키워드를 포함
// 기대결과: Infra 범위 로그 중 키워드를 포함한 로그만 표시된다
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, OBS_INFRA } from '../../lib/iv7-obs';
import { logSearch } from '../../lib/iv7-obs-logs';

const KW = process.env.OBS_LOG_KEYWORD ?? 'error';
test('IV7_S32 TC-OBS-032 Infra / NS 레벨 키워드 기반 로그 조회', async ({ page }) => {
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs');
  const { query, rows } = await logSearch(page, f, OBS_INFRA, KW);
  expect(query).toMatch(new RegExp(`\\|~ "\\(\\?i\\)${KW}"`));
  expect(rows.length, `키워드 ${KW} 결과`).toBeGreaterThan(0);
  const miss = rows.filter((x) => !new RegExp(KW, 'i').test(JSON.stringify(x.value ?? x.line ?? x)));
  test.info().annotations.push({ type: 'keyword', description: `${rows.length}건 중 키워드 미포함 ${miss.length}건` });
  expect(miss.length, '모든 결과가 키워드 포함').toBe(0);
});
````

## IV7_S33

`tests/iv7/IV7_S33.spec.ts` · 28줄 · 해시 `d211f549` · [시나리오 보기](Test-Scenarios-IV7#iv7_s33)

````ts
// IV7_S33: TC-OBS-033 K8s Cluster 키워드 없이 전체 로그 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-03 — '테스트 시나리오' 시트의 로그 TC. Framework 시트와 번호가 겹쳐 TC-OBS-033 으로 별도 부여(사용자 결정 2026-10-15)
// 화면: Monitorings > Logs → Workload 에서 K8s Cluster 선택 · Keyword → Search
// 시작 상태: admin(mcmp) 로그인, ws01/{K8s Project}. K8s 클러스터 존재 · 로그 수집(K8s Log Agent, TC-OBS-005)
// 절차: 1.Logs 진입 2.Workload 에 K8s Cluster(OBS_K8S_CLUSTER) 선택 → Search 3.LogQL · 로그 표
// 기대결과: 클러스터 범위 로그가 표시된다
// 비고: K8s 클러스터가 없으면 SKIP(선행 미충족, 2026-10-15 stage 클러스터 0개)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, clean } from '../../lib/iv7-obs';
import { logSearch } from '../../lib/iv7-obs-logs';

const NS = process.env.OBS_K8S_NS ?? 'p1';
const CLUSTER = process.env.OBS_K8S_CLUSTER ?? '';
test('IV7_S33 TC-OBS-033 K8s Cluster 키워드 없이 전체 로그 조회', async ({ page }) => {
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs', NS);
  const opts = (await f.locator('select').first().locator('option').allInnerTexts()).map(clean).filter((o) => !/^Select/.test(o));
  test.info().annotations.push({ type: 'workloads', description: `${NS}: ${opts.join(', ') || '(없음)'}` });
  const target = CLUSTER || opts[0];
  test.skip(!target, `${NS} 에 K8s 클러스터 없음(선행 미충족)`);
  const { query, rows } = await logSearch(page, f, target, '');
  // K8s 클러스터도 Infra 와 같은 라벨 체계: {NS_ID, INFRA_ID=<cluster>, NODE_ID=<node>} (2026-10-15 AWS k1s 확인)
  expect(query).toContain(`INFRA_ID="${target}"`);
  expect(rows.length).toBeGreaterThan(0);
  expect(JSON.stringify(rows[0])).toContain(`"INFRA_ID":"${target}"`);
});
````

## IV7_S34

`tests/iv7/IV7_S34.spec.ts` · 36줄 · 해시 `2b6c55dc` · [시나리오 보기](Test-Scenarios-IV7#iv7_s34)

````ts
// IV7_S34: TC-OBS-034 K8s Cluster 키워드 기반 로그 조회 [정상, 공통]
// v0.6 TC-ID: TC-OBS-LOG-04 — '테스트 시나리오' 시트의 로그 TC. Framework 시트와 번호가 겹쳐 TC-OBS-034 으로 별도 부여(사용자 결정 2026-10-15)
// 화면: Monitorings > Logs → Workload 에서 K8s Cluster 선택 · Keyword error → Search
// 시작 상태: admin(mcmp) 로그인, ws01/{K8s Project}. K8s 클러스터 존재 · 로그 수집(K8s Log Agent, TC-OBS-005)
// 절차: 1.Logs 진입 2.Workload 에 K8s Cluster(OBS_K8S_CLUSTER) 선택 · Keyword error → Search 3.LogQL · 로그 표
// 기대결과: 클러스터 범위 로그가 키워드 필터로 표시된다
// 비고: K8s 클러스터가 없으면 SKIP(선행 미충족, 2026-10-15 stage 클러스터 0개)
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { openObs, clean } from '../../lib/iv7-obs';
import { logSearch } from '../../lib/iv7-obs-logs';

const NS = process.env.OBS_K8S_NS ?? 'p1';
const CLUSTER = process.env.OBS_K8S_CLUSTER ?? '';
test('IV7_S34 TC-OBS-034 K8s Cluster 키워드 기반 로그 조회', async ({ page }) => {
  await loginAsAdmin(page);
  const f = await openObs(page, 'logs', NS);
  const opts = (await f.locator('select').first().locator('option').allInnerTexts()).map(clean).filter((o) => !/^Select/.test(o));
  test.info().annotations.push({ type: 'workloads', description: `${NS}: ${opts.join(', ') || '(없음)'}` });
  const target = CLUSTER || opts[0];
  test.skip(!target, `${NS} 에 K8s 클러스터 없음(선행 미충족)`);
  // 키워드 기본 error(OBS_LOG_KEYWORD 로 변경). 클러스터 로그에 error 가 없으면(2026-10-15 GKE k4s 0건) 표본 로그에 있는 단어로 다시 검색
  let kw = process.env.OBS_LOG_KEYWORD ?? 'error';
  let { query, rows } = await logSearch(page, f, target, kw);
  if (!rows.length && !process.env.OBS_LOG_KEYWORD) {
    const sample = await logSearch(page, f, target, '');
    kw = JSON.stringify(sample.rows[0] ?? {}).match(/\b(stderr|stdout|warn\w*|info)\b/i)?.[1] ?? '';
    test.info().annotations.push({ type: 'keyword-fallback', description: `error 0건 → 표본 로그 단어 '${kw}' 로 재검색` });
    if (kw) ({ query, rows } = await logSearch(page, f, target, kw));
  }
  // K8s 클러스터도 Infra 와 같은 라벨 체계: {NS_ID, INFRA_ID=<cluster>, NODE_ID=<node>} (2026-10-15 AWS k1s 확인)
  expect(query).toContain(`INFRA_ID="${target}"`);
  expect(rows.length).toBeGreaterThan(0);
  expect(JSON.stringify(rows[0])).toContain(`"INFRA_ID":"${target}"`);
});
````
