# Test Specs — CL 정리 (자원 삭제)

> 생성: 2026-10-26 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [CL_S01](#cl_s01) | → [TC-INFRA-059](Test-Specs-INFRA#tc-infra-059) | | |
| [CL_S02](#cl_s02) | → [TC-INFRA-056](Test-Specs-INFRA#tc-infra-056) | | |
| [CL_S03](#cl_s03) | `tests/cl/CL_S03.spec.ts` | 73 | f4d80770 |
| [CL_S04](#cl_s04) | `tests/cl/CL_S04.spec.ts` | 130 | b8dbff50 |

## CL_S01

→ [Test-Specs-INFRA#tc-infra-059](Test-Specs-INFRA#tc-infra-059) — spec 이 `tests/infra/TC-INFRA-059.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## CL_S02

→ [Test-Specs-INFRA#tc-infra-056](Test-Specs-INFRA#tc-infra-056) — spec 이 `tests/infra/TC-INFRA-056.spec.ts` 로 옮겨졌습니다(TC-ID 통일, 2026-10-22).

## CL_S03

`tests/cl/CL_S03.spec.ts` · 73줄 · 해시 `f4d80770` · [시나리오 보기](Test-Scenarios-CL#cl_s03)

````ts
// CL_S03: v07 테스트 자원 정리(UI, 녹화) [정리, 공통] — 2026-10-21 사용자 지시(KT 외 정리, mt1·mw* 포함, 녹화용 spec)
// 순서(의존성): ① NLB → ② Infra(Terminate → Delete, Infra 별 녹화) → ③ Data Disk → ④ MyImage → ⑤ Security Group → ⑥ SSH Key → ⑦ vNet
// 화면: ① Cloud Resources > NLB ② Infra Workloads 목록 ⌄ Terminate/Delete(lib/iv3-mc10 infraListAction) ③~⑦ Cloud Resources 각 화면 행 체크 → 'Delete selected' → Confirm
// 대상: 실행 시 콘솔 API 로 목록을 다시 뽑아 기록. KT 연결 자원(mc9·img9·kt-kr1 vNet/SG/Key)은 아직 테스트 중이라 제외, NHN·NCP 기존 VPC 4개 보호(lib/cleanup PROTECT),
//       Project 는 default·p1~p8 만(ns01·deltest·system 제외)
// 실행 선택: CL_STEPS(쉼표, 기본 전체: nlb,infra,disk,myimage,sg,key,vnet), CL_INFRAS(쉼표, 기본 mc1~mc8,mt1,mw1~mw5,mw8)
// 기대결과: 각 단계 대상이 목록에서 사라짐(남으면 FAIL 로 남은 이름 기록). 화면으로 볼 수 없는 CSP 콘솔 잔존은 결과 문서에 확인 요청
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { CLEAN_PROJECTS, bulkDelete, deleteInfraUi, listTargets, type CrKind } from '../../lib/cleanup';

const STEPS = new Set((process.env.CL_STEPS ?? 'nlb,infra,disk,myimage,sg,key,vnet').split(',').map((s) => s.trim()));
const INFRAS = (process.env.CL_INFRAS ?? 'mc1,mc2,mc3,mc4,mc5,mc6,mc7,mc8,mt1,mw1,mw2,mw3,mw4,mw5,mw8').split(',').map((s) => s.trim()).filter(Boolean);
for (const n of INFRAS) if (/^m[ctw]9$/.test(n)) throw new Error(`KT Infra ${n} 는 정리 대상 아님(사용자 지시)`);

// ① NLB (default)
test('CL_S03_01_NLB NLB 삭제(KT 제외)', async ({ page }) => {
  test.skip(!STEPS.has('nlb'), 'CL_STEPS 에 nlb 없음');
  test.setTimeout(20 * 60_000);
  await loginAsAdmin(page);
  const names = await listTargets(page, 'nlb', 'default');
  test.skip(!names.length, 'NLB 없음');
  await bulkDelete(page, 'nlb', 'default', names);
});

// ② Infra — Infra 마다 별도 테스트(녹화)
for (const name of INFRAS) {
  test(`CL_S03_02_Infra_${name} Infra ${name} Terminate → Delete`, async ({ page }) => {
    test.skip(!STEPS.has('infra'), 'CL_STEPS 에 infra 없음');
    test.setTimeout(60 * 60_000);
    await loginAsAdmin(page);
    await deleteInfraUi(page, name);
  });
}

// ③~④ Disk·MyImage (default)
for (const [no, kind, label] of [['03', 'disk', 'Data Disk'], ['04', 'myimage', 'MyImage']] as const) {
  test(`CL_S03_${no}_${kind === 'disk' ? 'Disk' : 'MyImage'} ${label} 삭제(KT 제외)`, async ({ page }) => {
    test.skip(!STEPS.has(kind), `CL_STEPS 에 ${kind} 없음`);
    test.setTimeout(30 * 60_000);
    await loginAsAdmin(page);
    const names = await listTargets(page, kind, 'default');
    test.skip(!names.length, `${label} 없음`);
    await bulkDelete(page, kind, 'default', names);
  });
}

// ⑤~⑦ SG·SSH Key·vNet — Project 마다 별도 테스트(녹화). vNet 은 SG 이후(SG 가 vNet 에 묶임)
for (const [no, kind, label] of [['05', 'sg', 'SG'], ['06', 'key', 'SSHKey'], ['07', 'vnet', 'vNet']] as [string, CrKind, string][]) {
  for (const prj of CLEAN_PROJECTS) {
    test(`CL_S03_${no}_${label}_${prj} ${label} 삭제 — Project ${prj}(KT·보호 VPC 제외)`, async ({ page }) => {
      test.skip(!STEPS.has(kind), `CL_STEPS 에 ${kind} 없음`);
      test.setTimeout(30 * 60_000);
      await loginAsAdmin(page);
      const names = await listTargets(page, kind, prj);
      test.skip(!names.length, `${prj} ${label} 없음`);
      await bulkDelete(page, kind, prj, names);
    });
  }
}

// ⑧ 이름 지정 삭제 — CL_NAMED="<순번>:<kind>:<project>:<이름,이름>;..." (예: "1:sg:default:wf-object-storage-test-g1;2:vnet:default:default-shared-aws-ap-northeast-2-ap-northeast-2a")
//    2026-10-21 사용자 승인: 다른 세션이 남긴 고아 SG 와 그 SG 때문에 남은 vNet(DependencyViolation)
for (const spec of (process.env.CL_NAMED ?? '').split(';').map((s) => s.trim()).filter(Boolean)) {
  const [no, kind, prj, names] = spec.split(':');
  test(`CL_S03_08_${no}_${kind}_${prj} 이름 지정 삭제(${names})`, async ({ page }) => {
    test.setTimeout(30 * 60_000);
    await loginAsAdmin(page);
    await bulkDelete(page, kind as CrKind, prj, names.split(',').filter(Boolean));
    await page.waitForTimeout(3000);
  });
}
````

## CL_S04

`tests/cl/CL_S04.spec.ts` · 130줄 · 해시 `b8dbff50` · [시나리오 보기](Test-Scenarios-CL#cl_s04)

````ts
// CL_S04: 콘솔 밖 고아 CSP 자원 정리 — Resource Sync 등록 → 콘솔 UI 삭제 (단계별 녹화) [정리, NCP] — 2026-10-21 사용자 지시(2번 방식)
// 배경: CL_S03 에서 SG ncp-kr-400806 이 409(NCP 1007004 'The Network Interface assigned to the ACG exists').
//       ACG 400806 을 쓰는 NCP 서버 tb6q66k8mrs0uv9ttoh1(145750788, 2026-09-28 생성·09-30 이후 정지, VPC 149274)는 tumblebug·spider 미등록이라 콘솔에 보이지 않음.
// 순서: ① Resource Sync Schedule 로 대상 서버를 Infra 로 등록(접두어 clncp) → 등록 확인 후 Schedule 삭제 → Infra 목록에 등록 Infra 확인
//       ② 등록 Infra Terminate → Delete(CSP 서버 반납 → NIC 해제) ③ SG ncp-kr-400806 + 이번에 등록된 SG·SSH Key 삭제
// 제외: NCP Default ACG(365868·400804, VPC 삭제 때만 사라짐), 보호 VPC 2개, NCP LB(tumblebug 등록 경로 없음 → 별도)
// 상태 파일: CL04_STATE(기본 /tmp/cl04-state.json) — ① 이 등록 전후 차이를 적고 ②·③ 이 읽는다
// SSH Key 는 2026-10-21 첫 시도(Run Sync)에서 connection 전체가 등록됐다(ncp-kr 16개) — 대상 서버 로그인 키(tb6i8l8he69k52cqc162)만 삭제, 나머지는 등록만 된 채 남김(CSP 키 보존)
import fs from 'node:fs';
import type { Page } from '@playwright/test';
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, selectWorkspaceProject } from '../../lib/ui';
import { SYNC_URL } from '../../lib/sync';
import { gotoInfraList, waitInfraListed } from '../../lib/iv4-infra';
import { bulkDelete, deleteInfraUi } from '../../lib/cleanup';

const STATE = process.env.CL04_STATE ?? '/tmp/cl04-state.json';
const TARGET_SERVER = { name: 'tb6q66k8mrs0uv9ttoh1', id: '145750788' };
const TARGET_SG = 'ncp-kr-400806';
const DEFAULT_ACG = new Set(['ncp-kr-365868', 'ncp-kr-400804']);
// SSH Key 는 connection 단위 전체 등록(ncp-kr 16개, 다른 사용자 키 포함) → 대상 서버의 로그인 키만 지운다
const TARGET_KEY_CSP = 'tb6i8l8he69k52cqc162';

type Snap = { infra: { id: string; nodes: { id: string; csp: string; cspName: string; conn: string }[] }[]; sg: { id: string; desc: string }[]; key: string[]; keyCsp: Record<string, string>; vnet: string[] };
async function snap(page: Page): Promise<Snap> {
  return page.evaluate(async () => {
    const api = (window as any).webconsolejs['common/api/http'];
    const call = async (op: string) => (await api.commonAPIPost(`/api/mc-infra-manager/${op}`, { pathParams: { nsId: 'default' } }))?.data?.responseData ?? {};
    const infra = ((await call('GetAllInfra')).infra ?? []).map((m: any) => ({ id: m.id, nodes: (m.node ?? m.vm ?? []).map((v: any) => ({ id: v.id, csp: String(v.cspResourceId ?? ''), cspName: String(v.cspResourceName ?? ''), conn: v.connectionName ?? '' })) }));
    const ncp = (x: any) => /^ncp-kr$/.test(x.connectionName ?? '');
    const sg = ((await call('GetAllSecurityGroup')).securityGroup ?? []).filter(ncp).map((x: any) => ({ id: x.id, desc: String(x.description ?? '') }));
    const keys = ((await call('GetAllSshKey')).sshKey ?? []).filter(ncp);
    const key = keys.map((x: any) => x.id);
    const keyCsp = Object.fromEntries(keys.map((x: any) => [x.id, String(x.cspResourceName ?? x.cspResourceId ?? '')]));
    const vnet = ((await call('GetAllVNet')).vNet ?? []).filter(ncp).map((x: any) => x.id);
    return { infra, sg, key, keyCsp, vnet };
  });
}
const isTarget = (n: { csp: string; cspName: string }) => n.csp === TARGET_SERVER.id || n.cspName === TARGET_SERVER.name;

// ① 등록: Resource Sync > Schedule '+ Add Schedule'(NS default · ncp-kr · vNet/SG/SSH Key/Node · Interval 60 · Infra Name Prefix) → 첫 실행(60초 후) 등록 확인 → Schedule 삭제
//    콘솔의 다른 두 경로는 막힘(2026-10-21 확인, 녹화 보관):
//    - Sync Status 'Run Sync': infraNamePrefix·infraFlag 미전송 → tumblebug Infra 이름 '-145750788' 검증 실패로 node 등록 실패(응답 200, 화면 메시지 없음)
//    - Infra 목록 'Import Node': 버튼이 페이지 로드 시점 Project 로만 활성화 + Connection 목록(ListCspAccounts)이 stage 에서 빈 배열 → 선택 불가
const PREFIX = process.env.CL04_PREFIX ?? 'clncp';
test('CL_S04_01_NCP_ScheduleRegister 고아 NCP 서버 Resource Sync Schedule 등록', async ({ page }) => {
  test.setTimeout(30 * 60_000);
  await loginAsAdmin(page);
  const before = await snap(page);
  test.info().annotations.push({ type: 'before', description: `infra=${before.infra.map((m) => m.id).join(',')} / ncp sg=${before.sg.map((s) => s.id).join(',')} / ncp key ${before.key.length}개 / ncp vNet=${before.vnet.join(',')}` });
  expect(before.infra.some((m) => m.nodes.some(isTarget)), '등록 전에는 콘솔에 대상 서버 없음').toBe(false);

  await page.goto(SYNC_URL);
  await selectWorkspaceProject(page, 'ws01', 'default', true);
  await page.getByRole('tab', { name: 'Schedule', exact: true }).or(page.locator('a.nav-link', { hasText: /^Schedule$/ })).first().click();
  await page.waitForTimeout(3000);
  expect(await page.locator('#schedule-table .tabulator-row').filter({ hasText: 'ncp-kr' }).count(), '기존 ncp-kr Schedule 없음(다른 사용자 작업 보호)').toBe(0);
  await page.getByRole('button', { name: /Add Schedule/ }).click();
  const m = page.locator('#modal-add-schedule');
  await expect(m).toBeVisible();
  await expect(page.locator('#modal-connection option[value="ncp-kr"]')).toHaveCount(1, { timeout: 60_000 });
  await expect(page.locator('#modal-ns option[value="default"]')).toHaveCount(1, { timeout: 60_000 });
  await page.locator('#modal-ns').selectOption('default');
  await page.locator('#modal-connection').selectOption('ncp-kr');
  for (const t of ['vNet', 'securityGroup', 'sshKey', 'node']) await m.locator(`.modal-type-cb[value="${t}"]`).check();
  await page.locator('#modal-interval').fill('60');
  await expect(page.locator('#modal-mci-prefix')).toBeVisible();
  await page.locator('#modal-mci-prefix').fill(PREFIX);
  await page.waitForTimeout(1000);
  await m.getByRole('button', { name: 'Create', exact: true }).click();
  await expect(m).toBeHidden({ timeout: 30_000 });
  const jobRow = page.locator('#schedule-table .tabulator-row').filter({ hasText: 'ncp-kr' }).first();
  await expect(jobRow, 'Schedule List 에 ncp-kr 작업').toBeVisible({ timeout: 30_000 });
  test.info().annotations.push({ type: 'schedule-created', description: (await jobRow.innerText()).replace(/\s+/g, ' ') });

  // 첫 실행(60초 후) → 대상 서버 Infra 등록 확인
  let after = before;
  for (let i = 0; i < 30; i++) { await page.waitForTimeout(15_000); after = await snap(page).catch(() => after); if (after.infra.some((x) => x.nodes.some(isTarget))) break; }
  const holder = after.infra.filter((x) => x.nodes.some(isTarget)).map((x) => x.id);
  const newSg = after.sg.filter((s) => !before.sg.some((b) => b.id === s.id)).map((s) => s.id);
  const newKey = after.key.filter((k) => !before.key.includes(k));
  const newVnet = after.vnet.filter((v) => !before.vnet.includes(v));
  const state = { holder, newInfra: after.infra.filter((x) => !before.infra.some((b) => b.id === x.id)).map((x) => `${x.id}[${x.nodes.map((n) => `${n.id}:${n.cspName || n.csp}`).join(',')}]`), newSg, newKey, newVnet };
  fs.writeFileSync(STATE, JSON.stringify(state, null, 1));
  test.info().annotations.push({ type: 'registered', description: JSON.stringify(state) });

  // Schedule 삭제(주기 재등록 방지) — 등록 결과와 무관하게 정리
  await page.goto(SYNC_URL);
  await selectWorkspaceProject(page, 'ws01', 'default', true);
  await page.getByRole('tab', { name: 'Schedule', exact: true }).or(page.locator('a.nav-link', { hasText: /^Schedule$/ })).first().click();
  const row2 = page.locator('#schedule-table .tabulator-row').filter({ hasText: 'ncp-kr' }).first();
  await expect(row2).toBeVisible({ timeout: 30_000 });
  test.info().annotations.push({ type: 'schedule-before-delete', description: (await row2.innerText()).replace(/\s+/g, ' ') });
  await row2.locator('button.btn-outline-danger').click(); // 🗑 → 브라우저 확인창(fixture 가 수락)
  await expect(page.locator('#schedule-table .tabulator-row').filter({ hasText: 'ncp-kr' }), 'Schedule 삭제됨').toHaveCount(0, { timeout: 30_000 });

  expect(holder.length, `대상 서버 ${TARGET_SERVER.name} 가 Infra 로 등록됨`).toBe(1);
  await gotoInfraList(page);
  expect(await waitInfraListed(page, holder[0]), `Infra 목록에 ${holder[0]} 표시`).toBeTruthy();
  await page.waitForTimeout(3000);
});

test('CL_S04_02_NCP_InfraDelete 등록 Infra Terminate → Delete(CSP 서버 반납)', async ({ page }) => {
  test.setTimeout(60 * 60_000);
  const st = JSON.parse(fs.readFileSync(STATE, 'utf8'));
  expect(st.holder?.length, '① 에서 찾은 등록 Infra 1개').toBe(1);
  await loginAsAdmin(page);
  const cur = await snap(page);
  const m = cur.infra.find((x) => x.id === st.holder[0]);
  test.skip(!m, `${st.holder[0]} 이미 없음`);
  // 안전장치: 대상 서버만 들어 있는 Infra 만 지운다
  const others = m!.nodes.filter((n) => !isTarget(n));
  expect(others.map((n) => n.id), `${m!.id} 에 대상 서버 외 node 없음`).toEqual([]);
  test.info().annotations.push({ type: 'target-infra', description: `${m!.id} nodes=${m!.nodes.map((n) => `${n.id}(${n.cspName}/${n.csp})`).join(',')}` });
  await deleteInfraUi(page, m!.id);
});

test('CL_S04_03_NCP_SG_Key ACG 400806·대상 서버 SSH Key 삭제', async ({ page }) => {
  test.setTimeout(30 * 60_000);
  const st = JSON.parse(fs.readFileSync(STATE, 'utf8'));
  await loginAsAdmin(page);
  const cur = await snap(page);
  const sgs = [...new Set([TARGET_SG, ...(st.newSg ?? [])])].filter((s) => !DEFAULT_ACG.has(s) && cur.sg.some((x) => x.id === s && !/default-acg/i.test(x.desc)));
  const keys = cur.key.filter((k) => cur.keyCsp[k] === TARGET_KEY_CSP || k === `ncp-kr-${TARGET_KEY_CSP}`);
  test.info().annotations.push({ type: 'targets', description: `sg=${sgs.join(',') || '(없음)'} key=${keys.join(',') || '(없음)'} / 등록 SG 중 Default ACG 제외=${(st.newSg ?? []).filter((s: string) => !sgs.includes(s)).join(',') || '(없음)'}` });
  if (sgs.length) await bulkDelete(page, 'sg', 'default', sgs);
  if (keys.length) await bulkDelete(page, 'key', 'default', keys);
  await page.waitForTimeout(3000);
});
````
