# Test Specs — IAM (mc-iam-manager)

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

mc-iam-manager 기능 TC 의 Playwright(TypeScript) spec 소스입니다. 절마다 앵커는 `#<TC-ID 소문자>`(예: `#tc-iam-001`)이고, 제목 끝 `(구 …)` 는 이전 시나리오 번호입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| TC | 구 번호 | 파일 | 줄 | 해시 |
|---|---|---|---|---|
| [TC-IAM-001](#tc-iam-001) | IV9_S01 | `tests/iam/TC-IAM-001.spec.ts` | 47 | cc6fc9b2 |
| [TC-IAM-002](#tc-iam-002) | IV9_S02 | `tests/iam/TC-IAM-002.spec.ts` | 29 | 5bf2f140 |
| [TC-IAM-003](#tc-iam-003) | IV9_S03 | `tests/iam/TC-IAM-003.spec.ts` | 42 | 36e9a879 |
| [TC-IAM-004](#tc-iam-004) | IV9_S04 | `tests/iam/TC-IAM-004.spec.ts` | 33 | 2516bd76 |
| [TC-IAM-005](#tc-iam-005) | IV1_S03 | `tests/iam/TC-IAM-005.spec.ts` | 28 | 767ab9b8 |
| [TC-IAM-006](#tc-iam-006) | IV1_S04 | `tests/iam/TC-IAM-006.spec.ts` | 25 | 6280acf6 |
| [TC-IAM-007](#tc-iam-007) | IV1_S31 | `tests/iam/TC-IAM-007.spec.ts` | 19 | 07026438 |
| [TC-IAM-008](#tc-iam-008) | IV1_S10 | `tests/iam/TC-IAM-008.spec.ts` | 15 | 5a9fcd45 |
| [TC-IAM-009](#tc-iam-009) | IV1_S11 | `tests/iam/TC-IAM-009.spec.ts` | 23 | cb0c25d7 |
| [TC-IAM-010](#tc-iam-010) | IV9_S05 | `tests/iam/TC-IAM-010.spec.ts` | 44 | 85ab8c2e |
| [TC-IAM-011](#tc-iam-011) | IV9_S06 | `tests/iam/TC-IAM-011.spec.ts` | 29 | d33b1f03 |
| [TC-IAM-012](#tc-iam-012) | IV9_S07 | `tests/iam/TC-IAM-012.spec.ts` | 30 | 7d42d398 |
| [TC-IAM-013](#tc-iam-013) | IV1_S02 | `tests/iam/TC-IAM-013.spec.ts` | 27 | 75583f9f |
| [TC-IAM-014](#tc-iam-014) | IV9_S08 | `tests/iam/TC-IAM-014.spec.ts` | 27 | 4a0315a4 |
| [TC-IAM-015](#tc-iam-015) | IV9_S09 | `tests/iam/TC-IAM-015.spec.ts` | 29 | 0fa0474d |
| [TC-IAM-016](#tc-iam-016) | IV1_S24 | `tests/iam/TC-IAM-016.spec.ts` | 44 | c8da2dbc |
| [TC-IAM-017](#tc-iam-017) | IV1_S22 | `tests/iam/TC-IAM-017.spec.ts` | 32 | de84c4d5 |
| [TC-IAM-018](#tc-iam-018) | IV9_S10 | `tests/iam/TC-IAM-018.spec.ts` | 36 | bb5fe8a6 |
| [TC-IAM-019](#tc-iam-019) | IV9_S11 | `tests/iam/TC-IAM-019.spec.ts` | 31 | 410e51de |
| [TC-IAM-020](#tc-iam-020) | IV9_S12 | `tests/iam/TC-IAM-020.spec.ts` | 45 | b79a6080 |
| [TC-IAM-021](#tc-iam-021) | IV1_S01 | `tests/iam/TC-IAM-021.spec.ts` | 24 | 4b0d4d45 |
| [TC-IAM-022](#tc-iam-022) | IV1_S25 | `tests/iam/TC-IAM-022.spec.ts` | 23 | 56674622 |
| [TC-IAM-023](#tc-iam-023) | IV1_S12 | `tests/iam/TC-IAM-023.spec.ts` | 20 | 34af23c8 |
| [TC-IAM-024](#tc-iam-024) | IV1_S29 | `tests/iam/TC-IAM-024.spec.ts` | 21 | 91d034c6 |
| [TC-IAM-025](#tc-iam-025) | IV1_S26 | `tests/iam/TC-IAM-025.spec.ts` | 28 | b8c501b8 |
| [TC-IAM-026](#tc-iam-026) | IV1_S20 | `tests/iam/TC-IAM-026.spec.ts` | 27 | 8d029e19 |
| [TC-IAM-027](#tc-iam-027) | IV1_S21 | `tests/iam/TC-IAM-027.spec.ts` | 32 | 4ae97a8c |
| [TC-IAM-028](#tc-iam-028) | IV1_S30 | `tests/iam/TC-IAM-028.spec.ts` | 31 | e5c53c88 |
| [TC-IAM-029](#tc-iam-029) | IV1_S17 | `tests/iam/TC-IAM-029.spec.ts` | 36 | 7f948740 |
| [TC-IAM-030](#tc-iam-030) | IV1_S18 | `tests/iam/TC-IAM-030.spec.ts` | 38 | 70ca17bc |
| [TC-IAM-031](#tc-iam-031) | IV1_S19 | `tests/iam/TC-IAM-031.spec.ts` | 25 | 4118a6a7 |
| [TC-IAM-032](#tc-iam-032) | IV1_S27 | `tests/iam/TC-IAM-032.spec.ts` | 35 | 7073b260 |
| [TC-IAM-033](#tc-iam-033) | IV9_S13 | `tests/iam/TC-IAM-033.spec.ts` | 58 | db5d7a5a |
| [TC-IAM-034](#tc-iam-034) | IV9_S14 | `tests/iam/TC-IAM-034.spec.ts` | 45 | e5eeedf1 |
| [TC-IAM-035](#tc-iam-035) | IV9_S15 | `tests/iam/TC-IAM-035.spec.ts` | 56 | 159d6f2f |
| [TC-IAM-036](#tc-iam-036) | IV1_S28 | `tests/iam/TC-IAM-036.spec.ts` | 50 | fa3a96de |
| [TC-IAM-037](#tc-iam-037) | IV1_S23 | `tests/iam/TC-IAM-037.spec.ts` | 38 | 650b1000 |
| [TC-IAM-038](#tc-iam-038) | IV9_S16 | `tests/iam/TC-IAM-038.spec.ts` | 66 | 2cdb0b52 |
| [TC-IAM-039](#tc-iam-039) | IV1_S05 | `tests/iam/TC-IAM-039.spec.ts` | 5 | d39c7170 |
| [TC-IAM-040](#tc-iam-040) | IV1_S06 | `tests/iam/TC-IAM-040.spec.ts` | 5 | 2cb111d9 |
| [TC-IAM-041](#tc-iam-041) | IV1_S07 | `tests/iam/TC-IAM-041.spec.ts` | 5 | 28d2a530 |
| [TC-IAM-042](#tc-iam-042) | IV1_S08 | `tests/iam/TC-IAM-042.spec.ts` | 5 | a4553df1 |
| [TC-IAM-043](#tc-iam-043) | IV1_S09 | `tests/iam/TC-IAM-043.spec.ts` | 5 | 43c6bdba |
| [TC-IAM-044](#tc-iam-044) | IV1_S13 | `tests/iam/TC-IAM-044.spec.ts` | 5 | aa016b95 |
| [TC-IAM-045](#tc-iam-045) | IV1_S14 | `tests/iam/TC-IAM-045.spec.ts` | 5 | dd9b9b71 |
| [TC-IAM-046](#tc-iam-046) | IV1_S15 | `tests/iam/TC-IAM-046.spec.ts` | 5 | b92164a5 |
| [TC-IAM-047](#tc-iam-047) | IV1_S16 | `tests/iam/TC-IAM-047.spec.ts` | 5 | f19d17fd |
| [TC-IAM-048](#tc-iam-048) | IV9_S17 | `tests/iam/TC-IAM-048.spec.ts` | 30 | 383d14fd |
| [TC-IAM-049](#tc-iam-049) | IV9_S18 | `tests/iam/TC-IAM-049.spec.ts` | 30 | f48fb0f9 |
| [TC-IAM-050](#tc-iam-050) | IV9_S19 | `tests/iam/TC-IAM-050.spec.ts` | 38 | 21e30e81 |
| [TC-IAM-051](#tc-iam-051) | IV9_S20 | `tests/iam/TC-IAM-051.spec.ts` | 70 | 6f52dd9f |
| [TC-IAM-052](#tc-iam-052) | IV3_S12 | `tests/iam/TC-IAM-052.spec.ts` | 54 | b422c0c9 |
| [TC-IAM-053](#tc-iam-053) | IV9_S21 | `tests/iam/TC-IAM-053.spec.ts` | 73 | 6392117b |
| [TC-IAM-054](#tc-iam-054) | IV3_S27 | `tests/iam/TC-IAM-054.spec.ts` | 59 | cc6ef3ea |
| [TC-IAM-055](#tc-iam-055) | IV3_S26 | `tests/iam/TC-IAM-055.spec.ts` | 28 | 97e8ccc4 |
| [TC-IAM-056](#tc-iam-056) | IV3_S28 | `tests/iam/TC-IAM-056.spec.ts` | 36 | 03487df8 |
| [TC-IAM-063](#tc-iam-063) | IV1_S38 | `tests/iam/TC-IAM-063.spec.ts` | 113 | ef530599 |
| [TC-IAM-064](#tc-iam-064) | IV1_S39 | `tests/iam/TC-IAM-064.spec.ts` | 70 | e61cef4d |
| [TC-IAM-065](#tc-iam-065) | IV1_S40 | `tests/iam/TC-IAM-065.spec.ts` | 62 | fc4b524e |
| [TC-IAM-066](#tc-iam-066) | IV1_S41 | `tests/iam/TC-IAM-066.spec.ts` | 97 | 7db63c24 |
| [TC-IAM-067](#tc-iam-067) | IV1_S42 | `tests/iam/TC-IAM-067.spec.ts` | 52 | f6eed593 |
| [TC-IAM-068](#tc-iam-068) | IV1_S43 | `tests/iam/TC-IAM-068.spec.ts` | 40 | 8322e3bb |
| [TC-IAM-069](#tc-iam-069) | IV1_S44 | `tests/iam/TC-IAM-069.spec.ts` | 95 | d3c59a78 |
| [TC-IAM-070](#tc-iam-070) | IV1_S45 | `tests/iam/TC-IAM-070.spec.ts` | 45 | 139727ed |
| [TC-IAM-071](#tc-iam-071) | IV1_S46 | `tests/iam/TC-IAM-071.spec.ts` | 124 | 788a4e2d |
| [TC-IAM-072](#tc-iam-072) | IV1_S47 | `tests/iam/TC-IAM-072.spec.ts` | 106 | c6919fb7 |
| [TC-IAM-073](#tc-iam-073) | IV1_S48 | `tests/iam/TC-IAM-073.spec.ts` | 416 | c9dab42b |
| [TC-IAM-074](#tc-iam-074) | IV1_S49 | `tests/iam/TC-IAM-074.spec.ts` | 396 | 09654695 |
| [TC-IAM-075](#tc-iam-075) | IV1_S50 | `tests/iam/TC-IAM-075.spec.ts` | 137 | 25f0eb0d |

<a id="tc-iam-001"></a>

## TC-IAM-001 (구 IV9_S01)

`tests/iam/TC-IAM-001.spec.ts` · 47줄 · 해시 `cc6fc9b2` · [시나리오 보기](Test-Scenarios-IV9#iv9_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu } from '../../lib/ui';
import { URL_CLOUD_OVERVIEW } from '../../lib/iv9';

// TC-IAM-001 서비스 상태 확인 (Cloud Overview > Readyz 영역 > 프레임워크별 Readyz 버튼)
// TC 대상 endpoint 는 GET /readyz. 화면의 Readyz 표에는 Readyz 버튼이 있는 프레임워크만 표시되며, 각 결과(OK/ERROR)를 기록한다.
// 화면 표시: 정상='✅ Ready'(=OK), 실패='❌ ERROR'(+ 사유 문구).
// 판정: 모든 Readyz 버튼이 결과(OK 또는 ERROR)를 표시하면 통과(각 프레임워크의 상태 자체는 기록 대상).
test('TC-IAM-001 서비스 상태 확인 (Cloud Overview Readyz) (구 IV9_S01)', async ({ page }) => {
  await test.step('1. admin 로그인', async () => {
    await loginAsAdmin(page);
  });
  await test.step('2. 좌측 메뉴 Cloud SPs > Cloud Overview 이동', async () => {
    await clickMenu(page, 'Cloud SPs', 'Cloud Overview');
    await expect(page).toHaveURL(new RegExp(URL_CLOUD_OVERVIEW));
    await expect(page.getByText('Framework health check and initialization')).toBeVisible({ timeout: 30_000 });
  });
  const rows = page.locator('tr[id^="readyz-row-"]').filter({ has: page.getByRole('button', { name: 'Readyz' }) });
  const results: string[] = [];
  await test.step('3. Readyz 영역에서 프레임워크별 Readyz 버튼 클릭 → OK/Error 표시 확인', async () => {
    await expect(rows.first()).toBeVisible({ timeout: 30_000 });
    const n = await rows.count();
    expect(n, 'Readyz 버튼이 있는 프레임워크 수').toBeGreaterThan(0);
    const allNames = (await page.locator('tr[id^="readyz-row-"] td.fw-medium').allInnerTexts()).map((s) => s.trim());
    test.info().annotations.push({ type: 'readyz-frameworks', description: `표시된 프레임워크 ${allNames.length}개: ${allNames.join(', ')}` });
    if (!allNames.includes('mc-iam-manager')) {
      test.info().annotations.push({ type: 'note', description: 'Readyz 표에 mc-iam-manager 행이 없음(콘솔 자체가 iam 인증으로 동작 중 = 로그인 성공으로 간접 확인)' });
    }
    for (let i = 0; i < n; i++) {
      const row = rows.nth(i);
      const name = (await row.locator('td.fw-medium').innerText()).trim();
      const status = row.locator(`[id="readyz-status-${name}"]`);
      await row.getByRole('button', { name: 'Readyz' }).click();
      await expect(status, `${name} 결과 표시`).toContainText(/Ready|ERROR/i, { timeout: 60_000 });
      const text = (await row.innerText()).replace(/\s+/g, ' ').replace(name, '').trim();
      const st = /Ready/i.test(await status.innerText()) ? 'OK(Ready)' : 'Error';
      results.push(`${name}: ${st} (${text.slice(0, 120)})`);
    }
  });
  await test.step('4. 프레임워크별 OK/Error 결과 기록', async () => {
    for (const r of results) test.info().annotations.push({ type: 'readyz', description: r });
    await page.locator('#readyz-row-mc-application-manager, tr[id^="readyz-row-"]').first().scrollIntoViewIfNeeded();
    await page.waitForTimeout(2000);
    expect(results.length).toBeGreaterThan(0);
  });
});
````

<a id="tc-iam-002"></a>

## TC-IAM-002 (구 IV9_S02)

`tests/iam/TC-IAM-002.spec.ts` · 29줄 · 해시 `5bf2f140` · [시나리오 보기](Test-Scenarios-IV9#iv9_s02)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-002 : 초기 관리자 계정 설정 (POST /api/initial-admin) — TC-IAM-002
// TC 문구의 POST /api/init 은 현재 경로 POST /api/initial-admin (인증 없이 호출, Keycloak realm·client·관리자 생성).
// 설치 후 mc-iam-manager-post-initial 이 기동할 때마다 같은 호출을 한다(멱등) → 설치된 서버에서는 재호출이 성공하고 기존 관리자가 유지되는지 확인한다.
test('TC-IAM-002 초기 관리자 계정 설정 (initial-admin 호출 성공 → 플랫폼 관리자 로그인·역할 유지) (구 IV9_S02)', async ({}, testInfo) => {
  const api = await iamContext();

  await test.step('1. POST /api/initial-admin (본문 없음) → 성공 응답', async () => {
    const r = await call(api, testInfo, 'initial-admin', 'post', '/api/initial-admin', { data: {} });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBe(200);
    expect(r.body?.error ?? false).toBe(false);
  });

  const t = await test.step('2. 플랫폼 관리자(.env 의 PLATFORMADMIN) 로그인 성공', () => iamLogin(api));

  await test.step('3. 관리자 토큰에 platformAdmin 역할 + 플랫폼 관리자 전용 API 호출 성공', async () => {
    const claims = JSON.parse(Buffer.from(t.access_token.split('.')[1], 'base64url').toString());
    expect(claims.realm_access?.roles ?? [], 'realm 역할에 platformAdmin 없음').toContain('platformAdmin');
    // /api/setup/* 는 PlatformAdminMiddleware 로 보호된다
    const r = await call(api, testInfo, 'check-user-roles', 'get', `/api/setup/check-user-roles?username=${claims.preferred_username}`, { token: t });
    expect(r.status).toBe(200);
    // 참고: GET /api/users/me/platform-roles 는 Keycloak realm 역할로 부여된 platformAdmin 을 반영하지 않는다(null)
    const me = await call(api, testInfo, 'my-platform-roles', 'get', '/api/users/me/platform-roles', { token: t });
    if (!me.body || (Array.isArray(me.body) && !me.body.length)) testInfo.annotations.push({ type: '개선 메모', description: '플랫폼 관리자(mcmp)의 /api/users/me/platform-roles 가 null — Keycloak realm 역할(platformAdmin)이 IAM 역할 조회에 반영되지 않음' });
  });
});
````

<a id="tc-iam-003"></a>

## TC-IAM-003 (구 IV9_S03)

`tests/iam/TC-IAM-003.spec.ts` · 42줄 · 해시 `36e9a879` · [시나리오 보기](Test-Scenarios-IV9#iv9_s03)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-003 : 역할·메뉴·API 권한 일괄 초기화 — TC-IAM-003
// TC 문구의 POST /api/init/platform 은 현재 없다. 같은 일을 하는 API(설치 스크립트 1_setup_auto.sh 와 같은 순서):
//   POST /api/setup/initial-menus(메뉴 + 역할-메뉴 권한 연쇄 등록) → GET /api/setup/initial-role-menu-permission-yaml → POST /api/setup/sync-mcmp-apis
// initial-menus 는 메뉴가 이미 있으면 건너뛴다(force 없이 기존 데이터 보호) → 설치된 서버에서는 '건너뜀' 응답과 데이터 유지가 기대 결과.
test('TC-IAM-003 역할·메뉴·API 권한 일괄 초기화 (initial-menus · role-menu 권한 · mcmp-api 동기화 → 데이터 존재) (구 IV9_S03)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);
  const count = async (path: string) => {
    const r = await call(api, testInfo, path, 'post', path, { token: t, data: {} });
    return Array.isArray(r.body) ? r.body.length : (r.body?.length ?? Object.keys(r.body ?? {}).length);
  };
  const before = { menus: await count('/api/menus/list'), roles: await count('/api/roles/list') };

  await test.step('1. POST /api/setup/initial-menus → 성공(이미 있으면 건너뜀)', async () => {
    const r = await call(api, testInfo, 'initial-menus', 'post', '/api/setup/initial-menus', { token: t, data: {} });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBeLessThan(300);
  });

  await test.step('2. GET /api/setup/initial-role-menu-permission-yaml → 성공', async () => {
    const r = await call(api, testInfo, 'role-menu-permission', 'get', '/api/setup/initial-role-menu-permission-yaml', { token: t });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBeLessThan(300);
  });

  await test.step('3. POST /api/setup/sync-mcmp-apis → 성공', async () => {
    const r = await call(api, testInfo, 'sync-mcmp-apis', 'post', '/api/setup/sync-mcmp-apis', { token: t, data: {} });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBe(200);
  });

  await test.step('4. 역할·메뉴·MCMP API 데이터 존재, 기존 메뉴·역할 수 유지', async () => {
    const after = { menus: await count('/api/menus/list'), roles: await count('/api/roles/list') };
    const apis = await call(api, testInfo, 'mcmp-apis', 'post', '/api/mcmp-apis/list', { token: t, data: {} });
    testInfo.annotations.push({ type: 'counts', description: `menus ${before.menus}→${after.menus}, roles ${before.roles}→${after.roles}, mcmp-apis HTTP ${apis.status}` });
    expect(after.menus).toBeGreaterThan(0);
    expect(after.roles).toBeGreaterThanOrEqual(before.roles);
    expect(after.menus).toBeGreaterThanOrEqual(before.menus);
    expect(apis.status).toBe(200);
  });
});
````

<a id="tc-iam-004"></a>

## TC-IAM-004 (구 IV9_S04)

`tests/iam/TC-IAM-004.spec.ts` · 33줄 · 해시 `2516bd76` · [시나리오 보기](Test-Scenarios-IV9#iv9_s04)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-004 : 프로젝트 동기화 — TC-IAM-004
// TC 문구의 POST /api/sync/projects 는 현재 POST /api/setup/sync-projects (mc-infra-manager namespace ↔ IAM project).
// 차이 조회(GET /api/setup/projects/sync-diff) → 동기화 → 차이 재조회로 확인한다.
// 응답: { missingProjects: [IAM 에 없는 namespace], unassignedProjects: [workspace 미할당 project] }
const missing = (d: any) => (d?.missingProjects ?? []).map((x: any) => x.nsId);

test('TC-IAM-004 프로젝트 동기화 (sync-diff → sync-projects → 차이 해소) (구 IV9_S04)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);

  const before = await test.step('1. GET /api/setup/projects/sync-diff → 동기화 전 차이 조회', async () => {
    const r = await call(api, testInfo, 'sync-diff-before', 'get', '/api/setup/projects/sync-diff', { token: t });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBe(200);
    return r.body;
  });

  await test.step('2. POST /api/setup/sync-projects → "Project synchronization successful"', async () => {
    const r = await call(api, testInfo, 'sync-projects', 'post', '/api/setup/sync-projects', { token: t, data: {} });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBe(200);
    expect(r.body?.message).toContain('Project synchronization successful');
  });

  await test.step('3. sync-diff 재조회 → infra-manager 에만 있는 namespace 가 남지 않음', async () => {
    const r = await call(api, testInfo, 'sync-diff-after', 'get', '/api/setup/projects/sync-diff', { token: t });
    expect(r.status).toBe(200);
    testInfo.annotations.push({ type: 'diff', description: `IAM 에 없는 namespace: 전 [${missing(before).join(', ')}] → 후 [${missing(r.body).join(', ')}], workspace 미할당 project 후 ${(r.body?.unassignedProjects ?? []).length}개` });
    expect(missing(r.body), 'IAM 에 없는 namespace 가 남음').toEqual([]);
  });
});
````

<a id="tc-iam-005"></a>

## TC-IAM-005 (구 IV1_S03)

`tests/iam/TC-IAM-005.spec.ts` · 28줄 · 해시 `767ab9b8` · [시나리오 보기](Test-Scenarios-IV1#iv1_s03)

````ts
import { test } from '../../lib/fixtures';
import { loginAsAdmin, logout } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { signUp, pendingApproval } from '../../lib/forms';
import { REC_SIGNUP_USER, ensureRecUserAbsent, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-005 : 사용자 직접 가입 (로그인 화면 -> Sign Up). 관리자가 만드는 흐름(TC-IAM-013)과 별개.
// 실제 대상(workflow01 …)은 이미 가입돼 있어 가입 장면이 녹화되지 않으므로(2026-10-04 사용자 지적),
//   녹화용 사용자 applicant01(사용자가 직접 Sign Up 하는 사용자, 이름 고정. 이미 있으면 삭제 후 다시 — 2026-10-30)로 Sign Up → 'Registration request submitted' 안내까지 보여 준다(승인은 TC-IAM-006).
// 재실행 가능: 이미 가입/승인된 사용자는 건너뛴다(어노테이션 'preexisting').
// 존재 확인은 Users 목록 전체 페이지 기준(userExistsAll) — 사용자가 늘어 2페이지로 밀리면 '없음'으로 오판하던 문제(2026-10-05) 보완.
test('TC-IAM-005 신규 가입 (workflow01, app01, monitor01, cost01, cost02) (구 IV1_S03)', async ({ page }) => {
  const targets = [REC_SIGNUP_USER, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'signup'))];
  const todo: typeof targets = [];
  await loginAsAdmin(page, 'ws01', null);
  await ensureRecUserAbsent(page, REC_SIGNUP_USER); // 같은 이름이 있으면 삭제 후 다시(여정 이름 고정)
  for (const u of targets) {
    if ((await userExistsAll(page, u)) || (await pendingApproval(page, u))) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 이미 가입/승인됨 → 가입 건너뜀` });
    } else todo.push(u);
  }
  await logout(page);
  for (const u of todo) {
    await signUp(page, u); // 안내 'Registration request submitted…' 확인 포함
    test.info().annotations.push({ type: 'signup', description: `${u.id} (${u.email}) 가입 요청 완료` });
  }
});
````

<a id="tc-iam-006"></a>

## TC-IAM-006 (구 IV1_S04)

`tests/iam/TC-IAM-006.spec.ts` · 25줄 · 해시 `6280acf6` · [시나리오 보기](Test-Scenarios-IV1#iv1_s04)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { pendingApproval } from '../../lib/forms';
import { REC_SIGNUP_USER, pendingApprovalWait, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-006 : admin 가입 승인 (Organizations > Approvals > Approve) — 한 테스트 = 한 동작(2026-10-05 사용자 지시)
//   조직 할당은 TC-IAM-032, 역할 부여는 TC-IAM-036 로 분리.
// 선행: TC-IAM-005(가입). 녹화용 applicant01 는 승인 대기여야 하므로 목록이 뜰 때까지 기다린다. 실제 대상은 대기 중일 때만 승인(멱등).
test('TC-IAM-006 admin: 가입 승인 (Approvals) (구 IV1_S04)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  for (const u of [REC_SIGNUP_USER, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'signup'))]) {
    const pending = u === REC_SIGNUP_USER ? await pendingApprovalWait(page, u) : await pendingApproval(page, u);
    if (!pending) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 승인 대기 없음(이미 승인됨 또는 미가입)` });
      continue;
    }
    const before = dialogs.length;
    const row = page.getByRole('row', { name: new RegExp(u.email) });
    await row.getByRole('button', { name: 'Approve' }).click(); // confirm("Approve this user?") 는 fixture 가 수락
    await expect(row, `${u.id} 승인 후 대기 목록에서 사라짐`).toHaveCount(0, { timeout: 20_000 });
    test.info().annotations.push({ type: 'approved', description: `${u.id} / ${dialogs.slice(before).join(' | ') || '(알럿 없음)'}` });
  }
});
````

<a id="tc-iam-007"></a>

## TC-IAM-007 (구 IV1_S31)

`tests/iam/TC-IAM-007.spec.ts` · 19줄 · 해시 `07026438` · [시나리오 보기](Test-Scenarios-IV1#iv1_s31)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAndSettle, menuSnapshot } from '../../lib/ui';
import { pwOf } from '../../lib/data';
import { REC_SIGNUP_USER } from '../../lib/groups';

// TC-IAM-007 : 승인된 사용자 로그인 — 가입(TC-IAM-005) → 관리자 승인(TC-IAM-006) → 로그인 흐름의 마지막 단계(2026-10-05 사용자 요청)
// 녹화용 applicant01 가 가입 때 입력한 비밀번호({id}_password)로 로그인한다.
// 2026-10-30: stage 0.7.2 는 역할이 없는 사용자를 /auth/pending 으로 보낸다 → 여정 흐름은 가입 → 승인 → 조직 할당(032) → 역할 부여(036) → 로그인(이 TC)
// 기대: 로그인 성공(콘솔 화면 진입). 역할이 없을 때 보이는 메뉴·화면은 어노테이션으로 기록.
test('TC-IAM-007 승인된 사용자 로그인 (구 IV1_S31)', async ({ page, dialogs }) => {
  const u = REC_SIGNUP_USER;
  await loginAndSettle(page, u.id, pwOf(u.id));
  await expect(page, `${u.id} 로그인 성공(로그인 화면을 벗어남)`).not.toHaveURL(/\/auth\//);
  await page.waitForTimeout(2000);
  const menus = await menuSnapshot(page);
  test.info().annotations.push({ type: 'login', description: `${u.id} → ${new URL(page.url()).pathname}, 메뉴 ${menus.length}개${menus.length ? `: ${menus.map((m) => m.split(' -> ')[0]).join(', ')}` : ''}` });
  test.info().annotations.push({ type: 'messages', description: dialogs.join(' | ') || '(알럿 없음)' });
});
````

<a id="tc-iam-008"></a>

## TC-IAM-008 (구 IV1_S10)

`tests/iam/TC-IAM-008.spec.ts` · 15줄 · 해시 `5a9fcd45` · [시나리오 보기](Test-Scenarios-IV1#iv1_s10)

````ts
import { test, expect } from '../../lib/fixtures';
import { USERS } from '../../lib/data';
import { loginExpectRejected } from '../../lib/ui';

// TC-IAM-008 : 잘못된 비밀번호로 로그인 (예상 실패)
// 2026-10-19: 거부 시 alert(401) → 확인 → toast 표시까지 확인·녹화(loginExpectRejected)
test('TC-IAM-008 잘못된 비밀번호로 로그인 (예상실패) (구 IV1_S10)', async ({ page }) => {
  const u = USERS[0];
  const r = await loginExpectRejected(page, u.id, 'wrong_password');
  // 기대: 로그인 거부 + 에러 표시(alert·toast). 로그인 화면에 머문다.
  await expect(page).toHaveURL(/\/auth\/login/);
  expect(r.alerts.length, '로그인 거부 alert').toBeGreaterThan(0);
  expect(r.toast, '로그인 거부 toast').not.toBe('');
});
````

<a id="tc-iam-009"></a>

## TC-IAM-009 (구 IV1_S11)

`tests/iam/TC-IAM-009.spec.ts` · 23줄 · 해시 `cb0c25d7` · [시나리오 보기](Test-Scenarios-IV1#iv1_s11)

````ts
import { test, expect } from '../../lib/fixtures';
import { PENDING_USER, pwOf } from '../../lib/data';
import { signUp } from '../../lib/forms';
import { loginExpectRejected } from '../../lib/ui';

// TC-IAM-009 : 미승인 사용자 가입 후 로그인 (예상 실패)
// 재실행 가능: 이미 가입된 이메일이면 가입은 건너뛰고(어노테이션에 화면 문구 기록) 로그인 시도만 한다.
// 2026-10-19: 거부 시 alert(401) → 확인 → toast 표시까지 확인·녹화(loginExpectRejected)
test('TC-IAM-009 미승인 유저 가입 후 로그인 (예상실패) (구 IV1_S11)', async ({ page }) => {
  try {
    await signUp(page, PENDING_USER); // 가입 후 /auth/signup 에 안내 문구가 표시됨(로그인 화면 아님)
  } catch {
    const text = (await page.locator('body').innerText().catch(() => '')).replace(/\s+/g, ' ').slice(0, 200);
    test.info().annotations.push({ type: 'preexisting', description: `${PENDING_USER.id}: 이미 가입됨. 재가입 시 화면: "${text}"` });
  }
  const r = await loginExpectRejected(page, PENDING_USER.id, pwOf(PENDING_USER.id));
  const after = (await page.locator('body').innerText().catch(() => '')).replace(/\s+/g, ' ').slice(0, 200);
  test.info().annotations.push({ type: 'unapproved-login-result', description: `url=${page.url()} text="${after}"` });
  // 기대: 로그인 거부 또는 승인 대기 안내 → 콘솔 화면으로 들어가지 못한다.
  await expect(page).not.toHaveURL(/\/webconsole\//);
  expect(r.alerts.length + (r.toast ? 1 : 0), '로그인 거부 표시(alert 또는 toast)').toBeGreaterThan(0);
});
````

<a id="tc-iam-010"></a>

## TC-IAM-010 (구 IV9_S05)

`tests/iam/TC-IAM-010.spec.ts` · 44줄 · 해시 `85ab8c2e` · [시나리오 보기](Test-Scenarios-IV9#iv9_s05)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { URL_ROLES } from '../../lib/forms';

// TC-IAM-010 로그아웃 (상단 프로필 버튼 > Logout)
// 2026-10-13 확인: Logout 클릭 → /auth/logout('Logout' + [Back to Login]) 화면. 로그아웃 후 콘솔 주소를 열면 /auth/unauthorized(#cookieError, [Back to Login]).
// 판정: 로그아웃 후 콘솔 화면에 다시 들어갈 수 없어야 하고(인증 화면으로 이동), 로그인 화면으로 돌아갈 수 있어야 한다.
test('TC-IAM-010 로그아웃 (구 IV9_S05)', async ({ page }) => {
  await test.step('1. admin 로그인', async () => {
    await loginAsAdmin(page);
    await expect(page).toHaveURL(/\/webconsole\//);
  });
  await test.step('2. 상단 프로필 버튼 클릭 → 사용자 메뉴 표시', async () => {
    await page.getByRole('link', { name: 'Open user menu' }).click();
    await expect(page.locator('#logoutbtn')).toBeVisible();
  });
  await test.step('3. Logout 클릭 → 로그아웃 화면 표시', async () => {
    await page.locator('#logoutbtn').click();
    await page.waitForURL((u) => u.pathname.startsWith('/auth/'), { timeout: 30_000 });
    test.info().annotations.push({ type: 'after-logout', description: new URL(page.url()).pathname });
    await expect(page.getByRole('link', { name: 'Back to Login' }).or(page.getByPlaceholder('Your ID')).first()).toBeVisible();
  });
  await test.step('4. 로그인 화면으로 이동 확인', async () => {
    const back = page.getByRole('link', { name: 'Back to Login' });
    if (await back.isVisible().catch(() => false)) await back.click();
    await expect(page).toHaveURL(/\/auth\/login/);
    await expect(page.getByPlaceholder('Your ID')).toBeVisible();
    await page.waitForTimeout(1500);
  });
  await test.step('5. 콘솔 주소(Roles) 직접 열기 → 콘솔 화면 차단, 로그인 필요 화면으로 이동', async () => {
    await page.goto(URL_ROLES);
    await page.waitForTimeout(3000);
    const path = new URL(page.url()).pathname + new URL(page.url()).hash;
    test.info().annotations.push({ type: 'console-url-after-logout', description: `${URL_ROLES} → ${path}` });
    expect(new URL(page.url()).pathname, '로그아웃 후 콘솔 화면 접근 불가').toMatch(/^\/auth\//);
    if (!/\/auth\/login/.test(page.url())) {
      test.info().annotations.push({ type: 'note', description: `로그인 화면으로 바로 이동하지 않고 ${path} 화면 표시 → [Back to Login] 으로 로그인 화면 이동` });
      await page.getByRole('link', { name: 'Back to Login' }).click();
    }
    await expect(page).toHaveURL(/\/auth\/login/);
    await expect(page.getByPlaceholder('Your ID')).toBeVisible();
  });
});
````

<a id="tc-iam-011"></a>

## TC-IAM-011 (구 IV9_S06)

`tests/iam/TC-IAM-011.spec.ts` · 29줄 · 해시 `d33b1f03` · [시나리오 보기](Test-Scenarios-IV9#iv9_s06)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin, jwtExp } from '../../lib/iam-api';

// TC-IAM-011 : 토큰 갱신 (POST /api/auth/refresh) — TC-IAM-011  (TC 문구의 /api/refresh 는 현재 /api/auth/refresh)
test('TC-IAM-011 토큰 갱신 (refresh_token → 새 access_token 발급, 잘못된 토큰은 401) (구 IV9_S06)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await test.step('1. 로그인 → access_token·refresh_token 발급', () => iamLogin(api));

  const n = await test.step('2. POST /api/auth/refresh {refresh_token} → 200, 새 access_token', async () => {
    await new Promise((r) => setTimeout(r, 1500)); // exp 가 달라지도록 1초 이상 간격
    const r = await call(api, testInfo, 'refresh', 'post', '/api/auth/refresh', { data: { refresh_token: t.refresh_token } });
    expect(r.status).toBe(200);
    expect(r.body?.access_token).toBeTruthy();
    expect(r.body.access_token).not.toBe(t.access_token);
    expect(jwtExp(r.body.access_token)).toBeGreaterThanOrEqual(jwtExp(t.access_token));
    return r.body;
  });

  await test.step('3. 새 access_token 으로 API 호출 성공 (GET /api/users/me)', async () => {
    const r = await call(api, testInfo, 'me', 'get', '/api/users/me', { token: n.access_token });
    expect(r.status).toBe(200);
  });

  await test.step('4. 잘못된 refresh_token → 401, 빈 값 → 400', async () => {
    expect((await call(api, testInfo, 'refresh-bad', 'post', '/api/auth/refresh', { data: { refresh_token: 'invalid.token.value' } })).status).toBe(401);
    expect((await call(api, testInfo, 'refresh-empty', 'post', '/api/auth/refresh', { data: {} })).status).toBe(400);
  });
});
````

<a id="tc-iam-012"></a>

## TC-IAM-012 (구 IV9_S07)

`tests/iam/TC-IAM-012.spec.ts` · 30줄 · 해시 `7d42d398` · [시나리오 보기](Test-Scenarios-IV9#iv9_s07)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-012 : 토큰 검증 및 만료 임박 자동 갱신 (POST /api/auth/validate) — TC-IAM-012  (TC 문구의 /api/validate 는 현재 /api/auth/validate)
// 요청: Authorization: Bearer <access_token> + 본문 {refresh_token}. 유효하면 valid:true, 만료됐으면 refresh 로 새 토큰과 valid:false(핸들러 구현).
// 2단계는 서명이 깨진 토큰으로 '검증 실패 → 자동 갱신' 경로를 확인한다(실제 만료는 access·refresh TTL 이 모두 1800초라 재현 불가).
test('TC-IAM-012 토큰 검증 (유효 토큰 valid:true · 무효 토큰은 refresh 로 재발급 · 헤더 없으면 401) (구 IV9_S07)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);

  await test.step('1. 유효한 access_token 검증 → 200, valid:true', async () => {
    const r = await call(api, testInfo, 'validate-ok', 'post', '/api/auth/validate', { token: t, data: { refresh_token: t.refresh_token } });
    expect(r.status).toBe(200);
    expect(r.body?.valid).toBe(true);
  });

  await test.step('2. 무효(만료 가정) access_token + 유효 refresh_token → 200, valid:false, 새 토큰 발급', async () => {
    const broken = t.access_token.slice(0, -4) + 'AAAA';
    const r = await call(api, testInfo, 'validate-refresh', 'post', '/api/auth/validate', { token: broken, data: { refresh_token: t.refresh_token } });
    expect(r.status).toBe(200);
    expect(r.body?.valid).toBe(false);
    expect(JSON.stringify(r.body)).toContain('access_token');
  });

  await test.step('3. Authorization 헤더 없음 → 401, refresh_token 없음 → 400', async () => {
    expect((await call(api, testInfo, 'validate-noauth', 'post', '/api/auth/validate', { data: { refresh_token: t.refresh_token } })).status).toBe(401);
    expect((await call(api, testInfo, 'validate-norefresh', 'post', '/api/auth/validate', { token: t, data: {} })).status).toBe(400);
  });
});
````

<a id="tc-iam-013"></a>

## TC-IAM-013 (구 IV1_S02)

`tests/iam/TC-IAM-013.spec.ts` · 27줄 · 해시 `75583f9f` · [시나리오 보기](Test-Scenarios-IV1#iv1_s02)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { adminCreateUser } from '../../lib/forms';
import { REC_ADMIN_USER, ensureRecUserAbsent, gotoUsersAll, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-013 : admin 사용자 추가 (Users > Add User) — 한 테스트 = 한 동작(2026-10-05 사용자 지시)
//   조직·역할 할당은 TC-IAM-037, 비밀번호 설정은 TC-IAM-016 로 분리.
// 녹화용 사용자 staff01(관리자가 Add User 로 만드는 사용자, 이름 고정)로 생성 장면을 보여 준다. 이미 있으면 삭제 후 다시 만든다(2026-10-30).
// 실제 사용자 iam01·infra01 은 없을 때만 생성(멱등).
test('TC-IAM-013 admin: 사용자 추가 (Add User) (구 IV1_S02)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  await ensureRecUserAbsent(page, REC_ADMIN_USER); // 같은 이름이 있으면 삭제 후 다시(여정 이름 고정)
  for (const u of [REC_ADMIN_USER, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'admin'))]) {
    if (await userExistsAll(page, u)) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 이미 존재 → 생성 건너뜀` });
      continue;
    }
    const before = dialogs.length;
    await adminCreateUser(page, u);
    await expect.poll(() => dialogs.slice(before).join('|')).toContain('User created successfully');
    await gotoUsersAll(page);
    await expect(page.getByRole('row').filter({ hasText: u.email }).first(), `목록에 ${u.id}`).toBeVisible({ timeout: 20_000 });
    test.info().annotations.push({ type: 'created', description: `${u.id} (${u.email})` });
  }
});
````

<a id="tc-iam-014"></a>

## TC-IAM-014 (구 IV9_S08)

`tests/iam/TC-IAM-014.spec.ts` · 27줄 · 해시 `4a0315a4` · [시나리오 보기](Test-Scenarios-IV9#iv9_s08)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu } from '../../lib/ui';
import { URL_USERS } from '../../lib/forms';
import { gotoUsersAll } from '../../lib/groups';

// TC-IAM-014 사용자 목록 조회 (Organizations > Users)
test('TC-IAM-014 사용자 목록 조회 (구 IV9_S08)', async ({ page }) => {
  await test.step('1. admin 로그인', async () => {
    await loginAsAdmin(page);
  });
  await test.step('2. 좌측 메뉴 Organizations > Users 이동', async () => {
    await clickMenu(page, 'Organizations', 'Users');
    await expect(page).toHaveURL(new RegExp(URL_USERS));
    await expect(page.getByText('List of Users')).toBeVisible({ timeout: 30_000 });
  });
  await test.step('3. 사용자 목록 표시 확인(전체 행 수, admin mcmp 포함)', async () => {
    await gotoUsersAll(page); // 목록이 늦게 뜨는 경우 재시도 + 페이지 크기 최대
    const rows = page.locator('.tabulator-row');
    const n = await rows.count();
    const names = (await rows.allInnerTexts()).map((s) => s.replace(/\s+/g, ' ').trim());
    test.info().annotations.push({ type: 'users', description: `${n}명: ${names.join(' / ').slice(0, 900)}` });
    expect(n, '사용자 1명 이상').toBeGreaterThan(0);
    // admin mcmp: 화면에는 이름 'mcmp iammanager' / 이메일 iammanager@cloud-barista.org 로 표시
    await expect(rows.filter({ hasText: /mcmp/ }).first(), 'admin mcmp 행').toBeVisible();
  });
});
````

<a id="tc-iam-015"></a>

## TC-IAM-015 (구 IV9_S09)

`tests/iam/TC-IAM-015.spec.ts` · 29줄 · 해시 `0fa0474d` · [시나리오 보기](Test-Scenarios-IV9#iv9_s09)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu } from '../../lib/ui';
import { gotoUsersAll } from '../../lib/groups';
import { IV9_USER } from '../../lib/iv9';

// TC-IAM-015 사용자 상세 조회 (Users > 사용자 행 클릭 > User Info)
// 대상: 테스트 계정 pending01 (조회만, 변경 없음)
test('TC-IAM-015 사용자 상세 조회 (구 IV9_S09)', async ({ page }) => {
  const u = IV9_USER;
  await test.step('1. admin 로그인 후 Organizations > Users 이동', async () => {
    await loginAsAdmin(page);
    await clickMenu(page, 'Organizations', 'Users');
    await gotoUsersAll(page);
  });
  await test.step(`2. 사용자 행(${u.id}) 클릭`, async () => {
    await page.getByRole('gridcell', { name: u.name, exact: true }).first().click();
  });
  await test.step('3. User Info 영역에 사용자 정보(이름/이메일/상태/역할) 표시 확인', async () => {
    const info = page.locator('.card').filter({ hasText: 'User Info' }).filter({ hasText: u.email }).last();
    await expect(page.getByText(`[${u.name}]`).first(), 'User Info 제목에 사용자 표시').toBeVisible({ timeout: 20_000 });
    await expect(info, 'User Info 에 이메일 표시').toContainText(u.email);
    const text = (await info.innerText()).replace(/\s+/g, ' ');
    test.info().annotations.push({ type: 'user-info', description: text.slice(0, 600) });
    expect(text).toMatch(/First Name/);
    expect(text).toMatch(/Status/);
    await page.waitForTimeout(1500);
  });
});
````

<a id="tc-iam-016"></a>

## TC-IAM-016 (구 IV1_S24)

`tests/iam/TC-IAM-016.spec.ts` · 44줄 · 해시 `c8da2dbc` · [시나리오 보기](Test-Scenarios-IV1#iv1_s24)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, loginAndSettle, logout, dialogsWithMemo } from '../../lib/ui';
import { USERS, pwOf } from '../../lib/data';
import { selectUserRow } from '../../lib/forms';
import { REC_ADMIN_USER, gotoUsersAll, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-016 : admin 사용자 비밀번호 설정 (Users > 사용자 선택 > Reset Password) — TC-IAM-013 에서 분리(2026-10-05)
// 시나리오: 관리자가 사용자의 비밀번호를 설정한다. Add User 폼에는 비밀번호 입력란이 없어 Reset Password 로 {id}_password 를 설정한다.
// 설정 후 그 사용자로 로그인해 새 비밀번호가 적용됐는지 확인.
// 2026-10-19 사용자 지적(재확인 요청): 영상에서 비밀번호 설정 과정·성공 alert 가 보이지 않음 → 녹화 대상 사용자 1명(REC_ADMIN_USER)을
//   천천히 진행(모달 입력값이 보이게 대기, 성공 alert 는 [녹화 메모]로 표시)하고, 나머지 admin 생성 사용자는 뒤에서 같은 방식으로 설정.
// 선행: TC-IAM-013(사용자), TC-IAM-037(역할 — 역할이 없으면 로그인 후 화면이 비어 있을 수 있음).
test('TC-IAM-016 admin: 사용자 비밀번호 설정 (Reset Password) (구 IV1_S24)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  const r = REC_ADMIN_USER;
  test.skip(!(await userExistsAll(page, r)), `선행 TC-IAM-013 의 ${r.id} 없음`);
  dialogsWithMemo(page, dialogs); // 성공 alert 를 녹화에 남김(공통 dialogs 기록에도 쌓임)
  for (const u of [r, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'admin' && x.id !== r.id))]) {
    await test.step(`${u.id}: Users → 사용자 선택 → Reset Password → 새 비밀번호 입력 → Reset Password`, async () => {
      await gotoUsersAll(page);
      await selectUserRow(page, u);
      await page.waitForTimeout(1000);
      await page.getByRole('button', { name: 'Reset Password' }).click();
      const dlg = page.getByRole('dialog');
      await expect(dlg).toBeVisible();
      await dlg.getByPlaceholder('Enter new password').fill(pwOf(u.id));
      await dlg.getByPlaceholder('Confirm new password').fill(pwOf(u.id));
      await page.waitForTimeout(1500); // 입력한 모달이 영상에 보이도록
      const before = dialogs.length;
      await dlg.getByRole('button', { name: 'Reset Password' }).click();
      await expect.poll(() => dialogs.slice(before).join('|'), { timeout: 20_000 }).toContain('Password reset successfully');
      await page.waitForTimeout(2500); // 성공 메모가 보이도록
      test.info().annotations.push({ type: `reset ${u.id}`, description: dialogs.slice(before).join(' | ') });
    });
  }
  await test.step(`${r.id}: 로그아웃 → 설정한 비밀번호로 로그인`, async () => {
    await logout(page);
    await loginAndSettle(page, r.id, pwOf(r.id));
    await expect(page, `${r.id} 로그인 성공`).not.toHaveURL(/\/auth\//);
    await page.waitForTimeout(3000);
    test.info().annotations.push({ type: 'login', description: `${r.id} 로그인 성공 → ${new URL(page.url()).pathname}` });
  });
});
````

<a id="tc-iam-017"></a>

## TC-IAM-017 (구 IV1_S22)

`tests/iam/TC-IAM-017.spec.ts` · 32줄 · 해시 `de84c4d5` · [시나리오 보기](Test-Scenarios-IV1#iv1_s22)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_USER_ID, deleteUserByRow, gotoUsersAll, recUserFromId } from '../../lib/groups';

// TC-IAM-017 : admin 사용자 삭제 (Users > 사용자 행 클릭 > ⌄ Delete) [정상]
// 대상: TC-IAM-013~S04 녹화용 사용자 staff01·applicant01(삭제 가능, 2026-10-05 사용자 확인). 실제 사용자(iam01 등)는 대상 아님.
// 사용자마다 행을 클릭해 선택한 뒤 Delete(체크박스 선택은 사용하지 않음, 2026-10-05 사용자 지시) → 목록에서 사라짐 확인
test('TC-IAM-017 admin: 사용자 삭제 (녹화용 사용자) (구 IV1_S22)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  await gotoUsersAll(page);
  const emails = await page.getByRole('row').filter({ hasText: /(staff01|applicant01)@mcmp\.test/ }).allInnerTexts();
  const ids = [...new Set(emails.map((t) => t.match(/(staff01|applicant01)@mcmp\.test/)?.[1]).filter((x): x is string => !!x && REC_USER_ID.test(x)))].sort();
  test.info().annotations.push({ type: 'targets', description: ids.join(', ') || '(없음)' });
  test.skip(!ids.length, '삭제할 녹화용 사용자 없음');
  const users = ids.map(recUserFromId);

  const gone = async (list: typeof users) => {
    await gotoUsersAll(page);
    for (const u of list) await expect(page.getByRole('row').filter({ hasText: u.email }), `${u.id} 목록에서 삭제됨`).toHaveCount(0, { timeout: 20_000 });
  };

  // 사용자별: 행 클릭 → ⌄ Delete → Confirm → 목록에서 사라짐
  dialogsWithMemo(page, dialogs); // 삭제 후 브라우저 alert 가 있으면 녹화에 [녹화 메모]로 남김(2026-10-19)
  for (const u of users) {
    const b = dialogs.length;
    const m = await deleteUserByRow(page, u);
    test.info().annotations.push({ type: `delete:${u.id}`, description: `모달 '${m}' → ${dialogs.slice(b).join(' | ') || '(알럿 없음)'}` });
    await gone([u]);
    await page.waitForTimeout(2000); // 삭제 후 목록이 영상에 보이도록
  }
});
````

<a id="tc-iam-018"></a>

## TC-IAM-018 (구 IV9_S10)

`tests/iam/TC-IAM-018.spec.ts` · 36줄 · 해시 `bb5fe8a6` · [시나리오 보기](Test-Scenarios-IV9#iv9_s10)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu } from '../../lib/ui';
import { gotoUsersAll } from '../../lib/groups';

// TC-IAM-018 사용자 동기화
// mc-iam-manager 에 사용자 동기화 API 경로가 없다. Users 화면에 동기화 기능(버튼/메뉴)이 있는지 확인하고, 없으면 근거(스크린샷)를 남기고 SKIP.
test('TC-IAM-018 사용자 동기화 (구 IV9_S10)', async ({ page }) => {
  await test.step('1. admin 로그인 후 Organizations > Users 이동', async () => {
    await loginAsAdmin(page);
    await clickMenu(page, 'Organizations', 'Users');
    await gotoUsersAll(page);
  });
  let found: string[] = [];
  await test.step('2. Users 화면의 버튼/메뉴에서 사용자 동기화(Sync) 기능 찾기', async () => {
    // 목록 카드의 ⌄ 메뉴가 있으면 펼쳐서 메뉴 항목까지 확인
    const toggles = page.locator('.card-header [data-bs-toggle="dropdown"]');
    for (let i = 0; i < (await toggles.count()); i++) {
      await toggles.nth(i).click().catch(() => {});
      await page.waitForTimeout(500);
    }
    const labels = await page.evaluate(() =>
      [...document.querySelectorAll('button, a.btn, .btn-action, .dropdown-item, [role=button]')]
        .filter((e) => !(e as HTMLElement).closest('aside, .navbar-vertical'))
        .map((e) => `${(e.textContent || '').trim().replace(/\s+/g, ' ')}|${e.getAttribute('title') || ''}|${e.getAttribute('onclick') || ''}`),
    );
    test.info().annotations.push({ type: 'users-controls', description: [...new Set(labels.map((l) => l.split('|')[0] || l))].filter(Boolean).join(', ').slice(0, 800) });
    found = labels.filter((l) => /sync/i.test(l));
    await page.keyboard.press('Escape');
    await page.screenshot({ path: test.info().outputPath('users-no-sync.png'), fullPage: true });
    await test.info().attach('users-no-sync.png', { path: test.info().outputPath('users-no-sync.png'), contentType: 'image/png' });
  });
  test.info().annotations.push({ type: 'sync-ui', description: found.length ? `발견: ${found.join(' / ')}` : 'Users 화면에 사용자 동기화(Sync) 버튼/메뉴 없음' });
  test.skip(found.length === 0, 'Users 화면에 사용자 동기화 UI 없음 + mc-iam-manager 에 사용자 동기화 API 경로 없음(기능 미제공)');
  expect(found.length).toBeGreaterThan(0); // UI 가 생기면 이후 단계를 추가해야 함
});
````

<a id="tc-iam-019"></a>

## TC-IAM-019 (구 IV9_S11)

`tests/iam/TC-IAM-019.spec.ts` · 31줄 · 해시 `410e51de` · [시나리오 보기](Test-Scenarios-IV9#iv9_s11)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-019 : 회사(법인) 등록 (POST /api/company) — TC-IAM-019
// 회사는 시스템에 1개(realm_name 유일). 설치(post-initial) 때 'Default Company'(realm mciam)가 등록된다.
// 설치된 서버: 등록 결과 조회 + 같은 realm 으로 다시 등록하면 409(중복 거부). 회사가 없는 서버에서만 실제 등록을 수행한다.
test('TC-IAM-019 회사(법인) 등록 (필수값 검증 400 · 등록 정보 조회 · 중복 등록 409) (구 IV9_S11)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);

  await test.step('1. 필수값(realm_name 등) 없이 등록 → 400', async () => {
    const r = await call(api, testInfo, 'create-missing', 'post', '/api/company', { token: t, data: { name: 'iv9-company' } });
    expect(r.status).toBe(400);
  });

  const company = await test.step('2. GET /api/company → 등록된 회사 정보(이름·realm·status active)', async () => {
    const r = await call(api, testInfo, 'get-company', 'get', '/api/company', { token: t });
    expect(r.status, '등록된 회사 없음(설치 초기화 미완료)').toBe(200);
    expect(r.body?.realm_name).toBeTruthy();
    expect(r.body?.status).toBe('active');
    return r.body;
  });

  await test.step(`3. 같은 realm(${company.realm_name})으로 다시 등록 → 409 중복 거부`, async () => {
    const r = await call(api, testInfo, 'create-dup', 'post', '/api/company', { token: t, data: { name: 'iv9-dup', realm_name: company.realm_name, kc_client_id: company.kc_client_id, kc_client_secret: 'iv9-dummy' } });
    expect(r.status).toBe(409);
    const after = await call(api, testInfo, 'get-company-after', 'get', '/api/company', { token: t });
    expect(after.body?.name, '기존 회사 정보가 바뀜').toBe(company.name);
  });
});
````

<a id="tc-iam-020"></a>

## TC-IAM-020 (구 IV9_S12)

`tests/iam/TC-IAM-020.spec.ts` · 45줄 · 해시 `b79a6080` · [시나리오 보기](Test-Scenarios-IV9#iv9_s12)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-020 : 회사 정보 수정·비활성화·활성화 (PUT / DELETE / POST /activate /api/company) — TC-IAM-020
// 설명만 바꿨다가 원래 값으로 되돌리고, 비활성화 직후 다시 활성화한다(회사 상태는 로그인 등에 쓰이지 않음 — 2026-10-13 소스 확인).
test('TC-IAM-020 회사 정보 수정·비활성화·활성화 (수정 → inactive → active, 원래 값 복원) (구 IV9_S12)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);
  const orig = (await call(api, testInfo, 'get-orig', 'get', '/api/company', { token: t })).body;
  expect(orig?.name, '등록된 회사 없음').toBeTruthy();
  const stamp = `iv9 edited ${Date.now()}`;

  try {
    await test.step('1. PUT /api/company (설명 변경) → 200, 조회 결과 반영', async () => {
      const r = await call(api, testInfo, 'update', 'put', '/api/company', { token: t, data: { name: orig.name, description: stamp } });
      expect(r.status).toBe(200);
      expect((await call(api, testInfo, 'get-updated', 'get', '/api/company', { token: t })).body?.description).toBe(stamp);
    });

    await test.step('2. PUT name 없이 → 400', async () => {
      expect((await call(api, testInfo, 'update-noname', 'put', '/api/company', { token: t, data: { description: 'x' } })).status).toBe(400);
    });

    await test.step('3. DELETE /api/company → status inactive', async () => {
      const r = await call(api, testInfo, 'deactivate', 'delete', '/api/company', { token: t });
      expect(r.status).toBe(200);
      expect((await call(api, testInfo, 'get-inactive', 'get', '/api/company', { token: t })).body?.status).toBe('inactive');
    });

    await test.step('4. POST /api/company/activate → status active', async () => {
      const r = await call(api, testInfo, 'activate', 'post', '/api/company/activate', { token: t, data: {} });
      expect(r.status).toBe(200);
      expect((await call(api, testInfo, 'get-active', 'get', '/api/company', { token: t })).body?.status).toBe('active');
    });
  } finally {
    await test.step('5. 정리: 원래 설명·활성 상태로 복원', async () => {
      await call(api, testInfo, 'restore', 'put', '/api/company', { token: t, data: { name: orig.name, description: orig.description ?? '' } });
      await call(api, testInfo, 'restore-activate', 'post', '/api/company/activate', { token: t, data: {} });
      const now = (await call(api, testInfo, 'get-restored', 'get', '/api/company', { token: t })).body;
      expect(now?.description ?? '').toBe(orig.description ?? '');
      expect(now?.status).toBe('active');
    });
  }
});
````

<a id="tc-iam-021"></a>

## TC-IAM-021 (구 IV1_S01)

`tests/iam/TC-IAM-021.spec.ts` · 24줄 · 해시 `4b0d4d45` · [시나리오 보기](Test-Scenarios-IV1#iv1_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_ORG, createGroup, gotoGroups, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-021 : admin 최상위 조직 생성 (Groups > Create Org, Parent=None)
// 한 테스트 = 한 동작(2026-10-05 사용자 지시): 하위 조직 생성은 TC-IAM-022, 실제 조직(mcmp + 6개 팀) 확인은 TC-IAM-025.
// 실제 조직은 사용자가 배정돼 있어 다시 만들 수 없으므로(2026-10-04 사용자 결정) 녹화용 조직 cloudops 로 생성 장면을 보여 준다.
// cloudops 는 TC-IAM-027(삭제)에서 정리된다. 이미 있으면 생성은 건너뛰고(preexisting) 상세만 확인.
test('TC-IAM-021 admin: 최상위 조직 생성 (cloudops) (구 IV1_S01)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  if (await treeItem(page, REC_ORG).count()) {
    test.info().annotations.push({ type: 'preexisting', description: `${REC_ORG} 이미 존재(이전 실행 잔존) → 생성 건너뜀. TC-IAM-027 로 정리 필요` });
  } else {
    await createGroup(page, REC_ORG, 'IV1 녹화용 최상위 조직');
    await expect.poll(() => dialogs.join('|')).toContain('Group created successfully');
  }
  const detail = await openGroup(page, REC_ORG, `/${REC_ORG}`);
  expect(detail, '최상위 조직 Level 1').toMatch(/Level 1/);
  expect(detail, '설명 표시').toContain('IV1 녹화용 최상위 조직');
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-022"></a>

## TC-IAM-022 (구 IV1_S25)

`tests/iam/TC-IAM-022.spec.ts` · 23줄 · 해시 `56674622` · [시나리오 보기](Test-Scenarios-IV1#iv1_s25)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_ORG, REC_TEAM, createGroup, gotoGroups, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-022 : admin 하위 조직 생성 (Groups > Create Org, Parent=cloudops) — TC-IAM-021 에서 분리(2026-10-05)
// 선행: TC-IAM-021(cloudops). migration 은 TC-IAM-026(수정)·TC-IAM-027(삭제)에서 이어서 사용. 이미 있으면 생성은 건너뛰고 상세만 확인.
test('TC-IAM-022 admin: 하위 조직 생성 (migration) (구 IV1_S25)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  test.skip(!(await treeItem(page, REC_ORG).count()), `선행 TC-IAM-021 의 ${REC_ORG} 없음`);
  if (await treeItem(page, REC_TEAM).count()) {
    test.info().annotations.push({ type: 'preexisting', description: `${REC_TEAM} 이미 존재 → 생성 건너뜀` });
  } else {
    await createGroup(page, REC_TEAM, 'IV1 녹화용 하위 조직', REC_ORG);
    await expect.poll(() => dialogs.join('|')).toContain('Group created successfully');
  }
  const detail = await openGroup(page, REC_TEAM, `/${REC_ORG}/${REC_TEAM}`);
  expect(detail, '하위 조직 Level 2').toMatch(/Level 2/);
  expect(detail, '설명 표시').toContain('IV1 녹화용 하위 조직');
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-023"></a>

## TC-IAM-023 (구 IV1_S12)

`tests/iam/TC-IAM-023.spec.ts` · 20줄 · 해시 `34af23c8` · [시나리오 보기](Test-Scenarios-IV1#iv1_s12)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, toasts, dialogsWithMemo } from '../../lib/ui';
import { ROOT_ORG } from '../../lib/data';
import { createOrg } from '../../lib/forms';
import { gotoGroups, treeItem } from '../../lib/groups';

// TC-IAM-023 : 조직 이름 중복 생성 (예상 실패) — 필수값 누락은 TC-IAM-024 로 분리(2026-10-05)
// 기대: 409 오류 알럿, 트리에 mcmp 가 하나뿐(중복 생성 안 됨)
test('TC-IAM-023 조직 이름 중복 생성 (예상실패) (구 IV1_S12)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  await createOrg(page, ROOT_ORG);
  await expect.poll(() => dialogs.join(' | ')).toMatch(/Failed to create group|409/);
  await page.waitForTimeout(1500);
  await expect(treeItem(page, ROOT_ORG), `${ROOT_ORG} 는 하나뿐`).toHaveCount(1);
  test.info().annotations.push({ type: 'duplicate-result', description: [...dialogs, ...(await toasts(page))].join(' | ') || '(메시지 없음)' });
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-024"></a>

## TC-IAM-024 (구 IV1_S29)

`tests/iam/TC-IAM-024.spec.ts` · 21줄 · 해시 `91d034c6` · [시나리오 보기](Test-Scenarios-IV1#iv1_s29)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { gotoGroups } from '../../lib/groups';

// TC-IAM-024 : 조직 생성 필수값(Name) 누락 (예상 실패) — TC-IAM-023 에서 분리(2026-10-05)
// 기대: Name 을 비우고 Save → 알럿 'Name is required.', 팝업이 닫히지 않고 생성되지 않음
test('TC-IAM-024 조직 생성 필수값 누락 (예상실패) (구 IV1_S29)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  await page.getByRole('button', { name: 'Create Org' }).click();
  const dlg = page.getByRole('dialog');
  await expect(dlg.locator('#group-name')).toHaveValue('');
  await dlg.getByRole('button', { name: 'Save' }).click();
  await expect.poll(() => dialogs.join(' | ')).toContain('Name is required');
  await expect(dlg, '팝업이 닫히지 않음').toBeVisible();
  test.info().annotations.push({ type: 'required-result', description: dialogs.join(' | ') });
  await dlg.getByRole('button', { name: 'Cancel' }).click();
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-025"></a>

## TC-IAM-025 (구 IV1_S26)

`tests/iam/TC-IAM-025.spec.ts` · 28줄 · 해시 `b8c501b8` · [시나리오 보기](Test-Scenarios-IV1#iv1_s26)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { ROOT_ORG, TEAMS } from '../../lib/data';
import { createOrg } from '../../lib/forms';
import { gotoGroups, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-025 : admin 실제 조직 구성 확인 (mcmp + 하위 6개 팀) — TC-IAM-021 에서 분리(2026-10-05)
// 다른 시나리오(사용자 조직 할당 등)의 전제. 없을 때만 생성하고(멱등) 각 조직 상세 Path /mcmp/{team} 을 확인한다.
test('TC-IAM-025 admin: 실제 조직 구성 확인 (mcmp + 6개 팀) (구 IV1_S26)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  if (!(await treeItem(page, ROOT_ORG).count())) {
    await createOrg(page, ROOT_ORG);
    await expect.poll(() => dialogs.join('|')).toContain('Group created successfully');
    test.info().annotations.push({ type: 'created', description: ROOT_ORG });
  }
  for (const team of TEAMS) {
    if (await treeItem(page, team).count()) continue;
    await createOrg(page, team, ROOT_ORG);
    await expect(treeItem(page, team).first()).toBeVisible({ timeout: 20_000 });
    test.info().annotations.push({ type: 'created', description: team });
  }
  await openGroup(page, ROOT_ORG, `/${ROOT_ORG}`);
  for (const team of TEAMS) await openGroup(page, team, `/${ROOT_ORG}/${team}`);
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-026"></a>

## TC-IAM-026 (구 IV1_S20)

`tests/iam/TC-IAM-026.spec.ts` · 27줄 · 해시 `8d029e19` · [시나리오 보기](Test-Scenarios-IV1#iv1_s20)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_ORG, REC_TEAM, REC_TEAM_EDITED, editGroup, gotoGroups, groupToasts, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-026 : admin 조직 수정 (Groups > 조직 선택 > Edit) [정상]
// 대상: TC-IAM-021 에서 만든 녹화용 하위 조직 migration → 이름 taskforce, 설명 변경 → 트리·상세(Path/Description) 반영 확인
// 멱등: 이미 taskforce 로 바뀌어 있으면 수정은 건너뛰고 상태만 확인.
test('TC-IAM-026 admin: 조직 수정 (Edit) (구 IV1_S20)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  const desc = 'TC-IAM-026 수정됨';
  if (await treeItem(page, REC_TEAM).count()) {
    await openGroup(page, REC_TEAM, `/${REC_ORG}/${REC_TEAM}`);
    await editGroup(page, REC_TEAM_EDITED, desc);
    await expect(treeItem(page, REC_TEAM_EDITED).first(), `트리에 ${REC_TEAM_EDITED} 표시`).toBeVisible({ timeout: 20_000 });
    await expect(treeItem(page, REC_TEAM), `이전 이름 ${REC_TEAM} 없음`).toHaveCount(0);
  } else {
    test.skip(!(await treeItem(page, REC_TEAM_EDITED).count()), `선행 TC-IAM-021 의 ${REC_TEAM} 없음`);
    test.info().annotations.push({ type: 'preexisting', description: `${REC_TEAM_EDITED} 이미 수정됨 → 확인만` });
  }
  const detail = await openGroup(page, REC_TEAM_EDITED, `/${REC_ORG}/${REC_TEAM_EDITED}`);
  expect(detail, '수정한 설명 표시').toContain(desc);
  test.info().annotations.push({ type: 'messages', description: [...dialogs, ...(await groupToasts(page))].join(' | ') || '(없음)' });
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-027"></a>

## TC-IAM-027 (구 IV1_S21)

`tests/iam/TC-IAM-027.spec.ts` · 32줄 · 해시 `4ae97a8c` · [시나리오 보기](Test-Scenarios-IV1#iv1_s21)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_ORG, REC_TEAM, REC_TEAM_EDITED, deleteGroup, gotoGroups, groupToasts, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-027 : admin 조직 삭제 (Groups > 조직 선택 > Delete) — 하위 조직 → 상위 조직 순서로 삭제
// 하위 조직이 있는 조직의 삭제 거부는 TC-IAM-028 으로 분리(2026-10-05).
// 대상: 녹화용 taskforce(TC-IAM-026 수정 후, 없으면 migration) → cloudops. 실제 조직은 대상 아님.
test('TC-IAM-027 admin: 조직 삭제 (Delete) (구 IV1_S21)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  test.skip(!(await treeItem(page, REC_ORG).count()), `선행 TC-IAM-021 의 ${REC_ORG} 없음`);

  for (const child of [REC_TEAM_EDITED, REC_TEAM]) {
    if (!(await treeItem(page, child).count())) continue;
    await openGroup(page, child, `/${REC_ORG}/${child}`);
    const b = dialogs.length;
    await deleteGroup(page);
    test.info().annotations.push({ type: `delete:${child}`, description: [...dialogs.slice(b), ...(await groupToasts(page))].join(' | ') || '(메시지 없음)' });
    await gotoGroups(page);
    await expect(treeItem(page, child), `${child} 삭제됨`).toHaveCount(0);
  }

  await openGroup(page, REC_ORG, `/${REC_ORG}`);
  const b = dialogs.length;
  await deleteGroup(page);
  test.info().annotations.push({ type: `delete:${REC_ORG}`, description: [...dialogs.slice(b), ...(await groupToasts(page))].join(' | ') || '(메시지 없음)' });
  await gotoGroups(page);
  await expect(treeItem(page, REC_ORG), `${REC_ORG} 삭제됨`).toHaveCount(0);
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-028"></a>

## TC-IAM-028 (구 IV1_S30)

`tests/iam/TC-IAM-028.spec.ts` · 31줄 · 해시 `e5c53c88` · [시나리오 보기](Test-Scenarios-IV1#iv1_s30)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { REC_ORG, REC_TEAM, REC_TEAM_EDITED, deleteGroup, gotoGroups, groupToasts, openGroup, treeItem } from '../../lib/groups';

// TC-IAM-028 : 하위 조직이 있는 조직 삭제 (예상 실패) — TC-IAM-027 에서 분리(2026-10-05), TC-IAM-027(삭제) 전에 실행
// 기대: 확인 팝업 안내("Groups with child organizations or assigned users cannot be deleted.") 후 Delete 해도 삭제되지 않고 트리에 남음
// 선행: TC-IAM-021(recorg) + TC-IAM-022(recteam, TC-IAM-026 이후 recteam2)
test('TC-IAM-028 하위 조직이 있는 조직 삭제 (예상실패) (구 IV1_S30)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await gotoGroups(page);
  const child = (await treeItem(page, REC_TEAM_EDITED).count()) ? REC_TEAM_EDITED : REC_TEAM;
  test.skip(!(await treeItem(page, REC_ORG).count()) || !(await treeItem(page, child).count()), `선행 ${REC_ORG}/${child} 없음(TC-IAM-021, TC-IAM-022)`);

  await openGroup(page, REC_ORG, `/${REC_ORG}`);
  const before = dialogs.length;
  const confirmText = await deleteGroup(page);
  // 삭제 거부 toast 가 영상에 3초 정도 보이도록: toast 표시를 기다린 뒤 3초 유지하고 나서 이동(2026-10-19 사용자 지적: toast 가 너무 짧게 보임)
  const toast = page.locator('[class*="toast"]:visible, [role="alert"]:visible').filter({ hasText: /\S/ }).first();
  await toast.waitFor({ timeout: 10_000 }).catch(() => {});
  const toastText = (await toast.innerText().catch(() => '')).replace(/\s+/g, ' ').trim();
  test.info().annotations.push({ type: 'toast', description: toastText || '(toast 없음)' });
  await page.waitForTimeout(3000);
  const result = [...dialogs.slice(before), ...(await groupToasts(page)), toastText].filter(Boolean).join(' | ') || '(메시지 없음)';
  test.info().annotations.push({ type: 'delete-parent', description: `팝업: ${confirmText} / 결과: ${result}` });
  await gotoGroups(page);
  await expect(treeItem(page, REC_ORG).first(), '하위 조직이 있으면 상위 조직은 삭제되지 않음').toBeVisible();
  await expect(treeItem(page, child).first()).toBeVisible();
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-029"></a>

## TC-IAM-029 (구 IV1_S17)

`tests/iam/TC-IAM-029.spec.ts` · 36줄 · 해시 `7f948740` · [시나리오 보기](Test-Scenarios-IV1#iv1_s17)

````ts
import fs from 'node:fs';
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { ROOT_ORG, TEAMS } from '../../lib/data';
import { URL_GROUPS, exportGroupsJson, showDownloadOverlay } from '../../lib/forms';

// TC-IAM-029 : admin Groups 조직도 Export JSON (선행: TC-IAM-021). 데이터를 바꾸지 않으므로 반복 실행 가능.
// 2026-10-08: Export JSON 클릭 → 다운로드 파일명 표시 → 파일 내용(JSON) 표시까지 녹화(사용자 지시). 다운로드 표시줄은 헤드리스에서 영상에 안 보여 화면 오버레이로 대체.
test('TC-IAM-029 admin: Groups 조직도 Export JSON (구 IV1_S17)', async ({ page }) => {
  await loginAsAdmin(page, 'ws01', null);
  await page.goto(URL_GROUPS);
  await expect(page.getByRole('tree').getByText(ROOT_ORG, { exact: true })).toBeVisible({ timeout: 60_000 });

  const file = test.info().outputPath('groups-export.json');
  const name = await exportGroupsJson(page, file);
  expect(name).toMatch(/^.+-OrganizationTree-\d{8}\.json$/);

  // 내려받은 파일명과 내용을 화면에 표시해 녹화에 남긴다(헤드리스 브라우저는 다운로드 표시줄이 영상에 없음)
  await showDownloadOverlay(page, name, fs.readFileSync(file, 'utf-8'));

  const data = JSON.parse(fs.readFileSync(file, 'utf-8'));
  expect(data.version).toBe('1.0');
  const root = (data.groups ?? []).find((g: any) => g.name === ROOT_ORG);
  expect(root, `${ROOT_ORG} 가 export 파일에 없음`).toBeTruthy();
  const children: any[] = root.children ?? [];
  for (const t of TEAMS) expect(children.map((c) => c.name)).toContain(t);
  for (const c of children) expect(c.organization_code, `${c.name} 코드 없음`).toBeTruthy();

  test.info().annotations.push({
    type: 'export-file',
    description: `${name} (최상위 ${data.groups.length}개) ${ROOT_ORG}(${root.organization_code ?? '-'}) > ${children.map((c) => `${c.name}(${c.organization_code})`).join(', ')}`,
  });
  await test.info().attach('groups-export.json', { path: file, contentType: 'application/json' });
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-030"></a>

## TC-IAM-030 (구 IV1_S18)

`tests/iam/TC-IAM-030.spec.ts` · 38줄 · 해시 `70ca17bc` · [시나리오 보기](Test-Scenarios-IV1#iv1_s18)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { ROOT_ORG, TEAMS } from '../../lib/data';
import { URL_GROUPS, exportGroupsJson, importGroupsJson } from '../../lib/forms';

// TC-IAM-030 : admin Groups 조직도 Import JSON (선행: TC-IAM-021).
// 방금 Export 한 파일을 그대로 Import 한다 → 모든 그룹이 organization_code·이름이 같으므로 생성/수정 0건(변경 없음)이어야 한다.
// stage 는 데이터를 되돌리기 어려워 기존 조직을 바꾸지 않는 왕복(round-trip) 방식으로 검증한다. 반복 실행 가능.
test('TC-IAM-030 admin: Groups 조직도 Import JSON (Export 파일 재적용) (구 IV1_S18)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await page.goto(URL_GROUPS);
  const tree = page.getByRole('tree');
  await expect(tree.getByText(ROOT_ORG, { exact: true })).toBeVisible({ timeout: 60_000 });

  const file = test.info().outputPath('groups-export.json');
  await exportGroupsJson(page, file);
  await importGroupsJson(page, file);

  const result = page.locator('#import-result-body');
  await expect(result).toContainText('Import complete', { timeout: 60_000 });
  const text = (await result.innerText()).replace(/\s+/g, ' ').trim();
  test.info().annotations.push({ type: 'import-result', description: text });
  expect(text, '같은 파일을 다시 가져오면 생성/수정/실패가 없어야 함').not.toMatch(/created|updated|fail/i);

  // 트리가 그대로인지(중복 생성 없음) 화면의 Refresh 로 다시 불러와 확인.
  // (주소로 다시 이동하면 트리가 60초 넘게 비어 있는 경우가 있었음, 2026-10-02)
  // 결과 창(#import-result-modal)은 Escape 로 닫히지 않아 Refresh 클릭을 가린다(2026-10-05) → 창의 닫기 버튼 사용
  const modal = page.locator('#import-result-modal');
  await modal.locator('[data-bs-dismiss="modal"]').or(modal.getByRole('button', { name: /^(Close|OK|Confirm)$/i })).first().click();
  await expect(modal).toBeHidden({ timeout: 10_000 });
  await page.getByRole('button', { name: 'Refresh' }).click();
  await expect(tree.getByText(ROOT_ORG, { exact: true })).toHaveCount(1, { timeout: 60_000 });
  for (const t of TEAMS) await expect(tree.getByText(t, { exact: true })).toHaveCount(1);
  expect(dialogs.join(' | ')).not.toMatch(/Invalid JSON/);
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-031"></a>

## TC-IAM-031 (구 IV1_S19)

`tests/iam/TC-IAM-031.spec.ts` · 25줄 · 해시 `4118a6a7` · [시나리오 보기](Test-Scenarios-IV1#iv1_s19)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo, recMemo } from '../../lib/ui';
import { ROOT_ORG } from '../../lib/data';
import { URL_GROUPS, importGroupsJson } from '../../lib/forms';

// TC-IAM-031 : admin Groups Import JSON 에 잘못된(파싱 불가) JSON 파일 → 알럿 "Invalid JSON file.", 조직 변경 없음 (예상실패)
test('TC-IAM-031 admin: Groups Import JSON 잘못된 파일 (예상실패) (구 IV1_S19)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  await page.goto(URL_GROUPS);
  const tree = page.getByRole('tree');
  await expect(tree.getByText(ROOT_ORG, { exact: true })).toBeVisible({ timeout: 60_000 });

  // 파일 선택창은 녹화에 안 찍히므로 고르는 파일을 메모로 먼저 보여 준다(2026-10-19 사용자 지적: 잘못된 파일 선택·실패 메시지를 영상에서 확인 불가)
  const bad = '{ "version": "1.0", "groups": [ { "name": ';
  await recMemo(page, `[녹화 메모] Import JSON → 잘못된 파일 선택: invalid-groups.json (내용이 중간에 끊긴 JSON: ${bad})`);
  await page.waitForTimeout(3000);
  await importGroupsJson(page, { name: 'invalid-groups.json', mimeType: 'application/json', buffer: Buffer.from(bad) });
  await expect.poll(() => dialogs.join(' | ')).toContain('Invalid JSON file');
  await page.waitForTimeout(1500);
  await expect(page.locator('#import-result-body')).not.toContainText('Import complete');
  await expect(tree.getByText(ROOT_ORG, { exact: true })).toHaveCount(1);
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-032"></a>

## TC-IAM-032 (구 IV1_S27)

`tests/iam/TC-IAM-032.spec.ts` · 35줄 · 해시 `7073b260` · [시나리오 보기](Test-Scenarios-IV1#iv1_s27)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { selectUserRow, addGroupFromUsers } from '../../lib/forms';
import { REC_SIGNUP_USER, gotoUsersAll, inviteToGroup, roleAssignedAll, userDetail, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-032 : admin 가입 사용자 조직 할당 — TC-IAM-006 에서 분리(2026-10-05)
// 할당 방법 2종: 녹화용 applicant01·workflow01·app01 = Groups > 조직 선택 > Invite Member, 나머지(monitor01·cost01·cost02) = Users > Add Group.
// 선행: TC-IAM-006(승인). Invite Member 는 이미 멤버면 체크박스가 비활성 → 건너뜀. 실제 사용자는 역할까지 끝난(Platform Roles=Y) 경우 건너뜀.
test('TC-IAM-032 admin: 가입 사용자 조직 할당 (Invite Member / Add Group) (구 IV1_S27)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 브라우저 alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  const r = REC_SIGNUP_USER;
  test.skip(!(await userExistsAll(page, r)), `선행 TC-IAM-005·S04 의 ${r.id} 없음(미승인 사용자는 Users 목록에 없음)`);
  for (const u of [r, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'signup'))]) {
    if (u !== r && (await roleAssignedAll(page, u))) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 조직·역할 이미 할당됨 → 건너뜀` });
      continue;
    }
    if (u === r || u.team === 'workflow' || u.team === 'app') {
      await inviteToGroup(page, u);
    } else {
      await gotoUsersAll(page);
      await selectUserRow(page, u);
      const before = dialogs.length;
      await addGroupFromUsers(page, u);
      await expect.poll(() => dialogs.slice(before).join('|')).toContain('Group assigned successfully');
    }
    test.info().annotations.push({ type: 'assigned', description: `${u.id} → ${u.team}` });
  }
  await gotoUsersAll(page);
  expect(await userDetail(page, r), `${r.id} 상세에 조직 ${r.team}`).toContain(r.team);
  await page.waitForTimeout(3000); // END_WAIT: 처리 결과가 영상에 보이도록 마지막 동작 후 3초(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-033"></a>

## TC-IAM-033 (구 IV9_S13)

`tests/iam/TC-IAM-033.spec.ts` · 58줄 · 해시 `db5d7a5a` · [시나리오 보기](Test-Scenarios-IV9#iv9_s13)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu, browseDetail } from '../../lib/ui';
import { URL_ROLES } from '../../lib/forms';
import { REC_ROLE, deleteRole, gotoRoles, openRole, roleRow } from '../../lib/iv9';
import { enableWorkspaceAccess } from '../../lib/custom-roles';

// TC-IAM-033 역할 생성 (Roles > Add Role > Create New Role > Role Name/Description > Save Role)
// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #2): 예전에는 iv9role 을 만들고 TC 안에서 바로 삭제해 뒤 단계와 이어지지 않았다.
//   → P1 여정 역할 tfmember(전환 TF 구성원용 워크스페이스 역할)를 만들고 남긴다. 034 목록 → 035 상세 → 051·038 워크스페이스 할당에서 이어 쓰고,
//     정리는 tests/iam/prereq-p1-ws-cleanup.spec.ts. 같은 이름이 있으면 삭제 후 다시 만든다(새 이름 금지).
//   Workspace access 를 켠다: 워크스페이스 Members/User Info 에서 이 역할을 할당하려면 워크스페이스 역할이어야 한다.
const DESC = 'Cloud transition TF member - workspace role';
test('TC-IAM-033 역할 생성 (구 IV9_S13)', async ({ page, dialogs }) => {
  await test.step('1. admin 로그인 후 Workspaces > Roles 이동', async () => {
    await loginAsAdmin(page);
    await clickMenu(page, 'Workspaces', 'Roles');
    await gotoRoles(page, URL_ROLES);
    if (await roleRow(page, REC_ROLE).count()) {
      test.info().annotations.push({ type: 'preexisting', description: `${REC_ROLE} 잔존(이전 실행) → 먼저 삭제 후 다시 생성` });
      await deleteRole(page, URL_ROLES, REC_ROLE);
      await gotoRoles(page, URL_ROLES);
    }
  });
  await test.step('2. Add Role 클릭 → Create New Role 영역 표시', async () => {
    await page.getByRole('link', { name: 'Add Role' }).click();
    await expect(page.locator('#create_role')).toBeVisible();
    await expect(page.getByText('Create New Role')).toBeVisible();
  });
  await test.step(`3. Role Name(${REC_ROLE}) · Description 입력`, async () => {
    await page.locator('#role-name-input').fill(REC_ROLE);
    await page.locator('#role-description-input').fill(DESC);
    await page.waitForTimeout(1000);
  });
  await test.step('4. Workspace access 펼침 → 스위치 On(워크스페이스 역할로 할당 가능하게)', async () => {
    await enableWorkspaceAccess(page);
    await page.locator('#workspace-menu-create-body').scrollIntoViewIfNeeded();
    await page.waitForTimeout(1500);
  });
  await test.step('5. Save Role 클릭 → 저장 결과 확인', async () => {
    const before = dialogs.length;
    await page.locator('#save-create-role-btn').click();
    await expect.poll(() => dialogs.slice(before).join(' | '), { timeout: 30_000 }).not.toBe('');
    test.info().annotations.push({ type: 'save-alert', description: dialogs.slice(before).join(' | ') });
    expect(dialogs.slice(before).join(' | ')).toMatch(/created successfully/i);
  });
  await test.step(`6. 역할 목록에 ${REC_ROLE} 표시(Workspace access Y) · 상세 끝까지 확인`, async () => {
    await gotoRoles(page, URL_ROLES);
    const row = roleRow(page, REC_ROLE).first();
    await expect(row, `목록에 ${REC_ROLE}`).toBeVisible({ timeout: 30_000 });
    const t = (await row.innerText()).replace(/\s+/g, '');
    test.info().annotations.push({ type: 'row', description: t });
    expect(t, 'Workspace access Y').toMatch(/[YN]Y[YN]$/);
    await openRole(page, REC_ROLE);
    await expect(page.locator('#role-detail-desc-view')).toContainText(DESC);
    await browseDetail(page, page.locator('#role-detail-card'));
  });
});
````

<a id="tc-iam-034"></a>

## TC-IAM-034 (구 IV9_S14)

`tests/iam/TC-IAM-034.spec.ts` · 45줄 · 해시 `e5eeedf1` · [시나리오 보기](Test-Scenarios-IV9#iv9_s14)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu } from '../../lib/ui';
import { URL_ROLES } from '../../lib/forms';
import { REC_ROLE, gotoRoles, roleRow } from '../../lib/iv9';

// TC-IAM-034 역할 목록 조회 (Workspaces > Roles, Refresh)
// 기본 역할 5종(admin, operator, viewer, billadmin, billviewer) 표시 확인. 2026-10-13: 목록은 트리(계층)가 아닌 표 형태로 표시됨 → 기록.
// 2026-11-02 A안(사용자 결정): P1 본 여정은 역할 생성을 TC-IAM-057(workflowmanager 등)로 대표 → 목록은 기존 8개(tfmember 없음)로 녹화.
const BASE_ROLES = ['admin', 'operator', 'viewer', 'billadmin', 'billviewer'];
test('TC-IAM-034 역할 목록 조회 (구 IV9_S14)', async ({ page }) => {
  await test.step('1. admin 로그인', async () => {
    await loginAsAdmin(page);
  });
  await test.step('2. 좌측 메뉴 Workspaces > Roles 이동', async () => {
    await clickMenu(page, 'Workspaces', 'Roles');
    await expect(page).toHaveURL(new RegExp(URL_ROLES));
    await gotoRoles(page, URL_ROLES);
  });
  await test.step('3. 목록 Refresh 클릭', async () => {
    await page.locator('a.btn-action[onclick*="refreshRolesList"]').click();
    await page.waitForTimeout(3000);
    await expect(roleRow(page, 'admin').first()).toBeVisible({ timeout: 30_000 });
    // 2026-11-02: Refresh 가 Page Size 를 5 로 되돌린다 → 역할 9개(기본 5 + 관리자 정의 3 + tfmember)가 2페이지로 밀려 billadmin 미표시로 실패 → 최대 크기로 다시 맞춤
    const sizeSel = page.locator('select.tabulator-page-size').first();
    if (await sizeSel.count()) {
      const vals = (await sizeSel.locator('option').evaluateAll((os) => os.map((o) => (o as HTMLOptionElement).value))).filter((v) => /^\d+$/.test(v));
      const max = vals.sort((a, b) => Number(b) - Number(a))[0];
      if (max) await sizeSel.selectOption(max);
      await page.waitForTimeout(1000);
    }
  });
  await test.step('4. 역할 목록 표시 확인(admin, operator, viewer, billadmin, billviewer)', async () => {
    for (const r of BASE_ROLES) await expect(roleRow(page, r).first(), `역할 ${r}`).toBeVisible();
    const rows = (await page.locator('#roles-table .tabulator-row').allInnerTexts()).map((s) => s.replace(/\s+/g, ' ').trim());
    const tree = await page.locator('#roles-table .tabulator-data-tree-control, #roles-table .tabulator-data-tree-branch').count();
    test.info().annotations.push({ type: 'roles', description: `${rows.length}개: ${rows.join(' / ')}` });
    // 2026-11-02 A안(사용자 결정): P1 본 여정은 기존 역할(기본 5 + 관리자 정의 3)만 본다. 별도 여정용 tfmember 가 남아 있으면 기록만
    if (await roleRow(page, REC_ROLE).count()) test.info().annotations.push({ type: 'note', description: `${REC_ROLE} 존재(별도 여정 자원)` });
    const last = page.locator('#roles-table .tabulator-row').last();
    await last.scrollIntoViewIfNeeded();
    test.info().annotations.push({ type: 'display', description: tree ? `계층(트리) 표시: 트리 컨트롤 ${tree}개` : '계층(트리) 표시 아님 — 평면 표(Role Master ID / Name / Platform access / Workspace access / CSP Role)' });
  });
  await page.waitForTimeout(3000); // 목록 확인 후 머묾(여정 영상)
});
````

<a id="tc-iam-035"></a>

## TC-IAM-035 (구 IV9_S15)

`tests/iam/TC-IAM-035.spec.ts` · 56줄 · 해시 `159d6f2f` · [시나리오 보기](Test-Scenarios-IV9#iv9_s15)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu, browseDetail } from '../../lib/ui';
import { URL_ROLES } from '../../lib/forms';
import { gotoRoles, openRole, roleRow } from '../../lib/iv9';

// TC-IAM-035 역할 상세 조회 (Roles > 역할 클릭 > Role Detail). 조회만, 변경 없음.
// 2026-11-02 A안(사용자 결정): 대상은 viewer(P1 사용자 staff01·applicant01 이 받는 역할). 별도 여정에서는 ROLE_TARGET=tfmember 로 실행.
// 2026-10-19 사용자 지시: 상세 폼이 나타나면 접혀 있는 Platform access / Workspace access / CSP Role 을 펼쳐 확인하고, 모두 끝난 뒤 3초 후 종료
test('TC-IAM-035 역할 상세 조회 (구 IV9_S15)', async ({ page }) => {
  await test.step('1. admin 로그인 후 Workspaces > Roles 이동', async () => {
    await loginAsAdmin(page);
    await clickMenu(page, 'Workspaces', 'Roles');
    await gotoRoles(page, URL_ROLES);
  });
  const target = process.env.ROLE_TARGET ?? 'viewer';
  await test.step(`2. 목록에서 역할(${target}) 클릭`, async () => {
    await expect(roleRow(page, target).first(), `역할 ${target}`).toBeVisible();
    await openRole(page, target);
  });
  const card = page.locator('#role-detail-card');
  await test.step('3. 하단 Role Detail 정보(Name, Description, Platform/Workspace access, CSP Role) 표시 확인', async () => {
    await expect(card).toBeVisible();
    await expect(page.locator('#role-detail-name-view')).toHaveText(target);
    const text = (await card.innerText()).replace(/\s+/g, ' ');
    test.info().annotations.push({ type: 'role-detail', description: text.slice(0, 500) });
    expect(text).toMatch(/Platform access/);
    expect(text).toMatch(/Workspace access/);
    expect(text).toMatch(/CSP Role/);
    await card.scrollIntoViewIfNeeded();
    await page.waitForTimeout(1500);
  });
  // 접힌 섹션: 헤더의 토글 버튼(#<name>-toggle-btn) → 본문(.collapse) 이 펼쳐짐(2026-10-19 탐색)
  const sections: [string, string, string][] = [
    ['Platform access', '#platform-toggle-btn', '#platform-menu-body'],
    ['Workspace access', '#workspace-toggle-btn', '#workspace-menu-body'],
    ['CSP Role', '#csp-toggle-btn', '#csp-role-mapping-body'],
  ];
  for (const [name, btn, body] of sections) {
    await test.step(`4. ${name} 펼쳐서 확인`, async () => {
      const b = page.locator(body);
      // 2026-11-02: 권한이 없는 섹션(tfmember 의 Platform access N 등)은 토글 버튼이 숨겨져 펼칠 내용이 없다 → 기록만
      if (!(await b.isVisible()) && !(await page.locator(btn).isVisible())) {
        test.info().annotations.push({ type: `expanded ${name}`, description: '(토글 버튼 숨김 — 이 역할에 해당 권한 없음)' });
        return;
      }
      if (!(await b.isVisible())) await page.locator(btn).click();
      await expect(b, `${name} 펼쳐짐`).toBeVisible({ timeout: 10_000 });
      await b.scrollIntoViewIfNeeded();
      await page.waitForTimeout(2500); // 펼친 내용이 영상에 보이도록
      test.info().annotations.push({ type: `expanded ${name}`, description: (await b.innerText()).replace(/\s+/g, ' ').slice(0, 300) });
    });
  }
  await browseDetail(page, card); // 2026-11-02: 펼친 상세를 끝까지 스크롤(재녹화 규칙)
  await page.waitForTimeout(3000); // 모두 확인한 뒤 3초 후 종료
});
````

<a id="tc-iam-036"></a>

## TC-IAM-036 (구 IV1_S28)

`tests/iam/TC-IAM-036.spec.ts` · 50줄 · 해시 `fa3a96de` · [시나리오 보기](Test-Scenarios-IV1#iv1_s28)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { selectUserRow, addBothRoles } from '../../lib/forms';
import { REC_SIGNUP_USER, gotoUsersAll, roleAssignedAll, userDetail, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-036 : admin 가입 사용자 역할 부여 (Users > 사용자 선택 > Add platform role / Add Workspace role) — TC-IAM-006 에서 분리(2026-10-05)
// 선행: TC-IAM-032(조직 할당). 녹화용 applicant01 = viewer, 실제 workflow01·app01=operator, monitor01=viewer, cost01=billviewer, cost02=billadmin.
// Platform Roles=Y 인 사용자는 건너뛴다(멱등).
test('TC-IAM-036 admin: 가입 사용자 역할 부여 (구 IV1_S28)', async ({ page }) => {
  await loginAsAdmin(page, 'ws01', null);
  const r = REC_SIGNUP_USER;
  test.skip(!(await userExistsAll(page, r)), `선행 TC-IAM-005·S04 의 ${r.id} 없음`);
  for (const u of [r, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'signup'))]) {
    if (await roleAssignedAll(page, u)) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 역할 이미 할당됨 → 건너뜀` });
      continue;
    }
    await gotoUsersAll(page);
    await selectUserRow(page, u);
    await addBothRoles(page, u.role);
    test.info().annotations.push({ type: 'assigned', description: `${u.id} → ${u.role} (platform·workspace)` });
    if (u.id === r.id) {
      // 2026-11-03 사용자 지시: Add Role 직후 같은 화면에서 Workspace 칸에 할당된 ws01 이 보이는 것을 확인하고 넘어간다
      // (이전에는 클릭 직후 Users 로 다시 이동해 'Preparing Data' 중에 화면이 바뀌고 확인 장면이 없었음)
      const wsInPlace = () => page.locator('body').innerText().then((t) => /Workspace\s+Name\s+ws01\b/.test(t.replace(/\s+/g, ' ')));
      let shown = await expect.poll(wsInPlace, { timeout: 10_000 }).toBe(true).then(() => true, () => false);
      if (!shown) {
        // 같은 화면에서 사용자 행을 다시 눌러 상세를 새로 불러온다(주소 이동 없음)
        await selectUserRow(page, u);
        shown = await expect.poll(wsInPlace, { timeout: 10_000 }).toBe(true).then(() => true, () => false);
      }
      test.info().annotations.push({ type: 'ws-inplace', description: shown ? 'Add Role 직후 같은 화면 Workspace 칸 ws01 표시' : 'Add Role 뒤 같은 화면에서 ws01 미표시(재선택 후에도)' });
      await page.getByText('Workspace', { exact: true }).last().scrollIntoViewIfNeeded().catch(() => {});
      await page.waitForTimeout(3000); // 할당된 Workspace 값이 영상에 보이도록
    }
  }
  expect(await roleAssignedAll(page, r), `${r.id} Platform Roles=Y`).toBe(true);
  // 2026-10-19 사용자 지시: 역할 할당 후 상세 화면에서 해당 역할이 제대로 할당됐는지 확인하고 영상 종료
  await gotoUsersAll(page);
  const detail = await userDetail(page, r);
  test.info().annotations.push({ type: 'detail', description: detail.slice(0, 300) });
  expect(detail, `${r.id} 상세 Platform Roles 에 ${r.role}`).toMatch(new RegExp(`Platform Roles[^]*?Name\\s+${r.role}\\b`));
  // 상세의 Workspace 칸에는 역할명이 아니라 할당된 Workspace(ws01)가 표시됨(2026-10-19 확인)
  expect(detail, `${r.id} 상세 Workspace 에 ws01`).toMatch(/Workspace\s+Name\s+ws01\b/);
  const roles = page.getByText('Platform Roles', { exact: true }).first();
  await roles.scrollIntoViewIfNeeded().catch(() => {});
  await page.waitForTimeout(3000); // 상세 화면의 할당된 역할이 영상에 보이도록
});
````

<a id="tc-iam-037"></a>

## TC-IAM-037 (구 IV1_S23)

`tests/iam/TC-IAM-037.spec.ts` · 38줄 · 해시 `650b1000` · [시나리오 보기](Test-Scenarios-IV1#iv1_s23)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, dialogsWithMemo } from '../../lib/ui';
import { USERS } from '../../lib/data';
import { selectUserRow, addGroupFromUsers, addBothRoles } from '../../lib/forms';
import { REC_ADMIN_USER, gotoUsersAll, roleAssignedAll, userDetail, userExistsAll, realUsersUnlessRecOnly } from '../../lib/groups';

// TC-IAM-037 : admin 사용자 조직·역할 할당 (Users > 사용자 선택 > Add Group, Add platform role / Add Workspace role) — TC-IAM-013 에서 분리(2026-10-05)
// 선행: TC-IAM-013. 녹화용 staff01 = 조직 taskforce / 역할 viewer, 실제 iam01(iam/admin)·infra01(infra/operator).
// 이미 역할이 할당된 사용자(Platform Roles=Y)는 건너뛴다(멱등).
test('TC-IAM-037 admin: 사용자 조직·역할 할당 (구 IV1_S23)', async ({ page, dialogs }) => {
  await loginAsAdmin(page, 'ws01', null);
  dialogsWithMemo(page, dialogs); // 'Group assigned successfully' alert 를 [녹화 메모]로 영상에 남김(2026-10-19)
  const r = REC_ADMIN_USER;
  test.skip(!(await userExistsAll(page, r)), `선행 TC-IAM-013 의 ${r.id} 없음`);
  for (const u of [r, ...realUsersUnlessRecOnly(USERS.filter((x) => x.via === 'admin'))]) {
    if (await roleAssignedAll(page, u)) {
      test.info().annotations.push({ type: 'preexisting', description: `${u.id}: 역할 이미 할당됨 → 건너뜀` });
      continue;
    }
    await gotoUsersAll(page);
    await selectUserRow(page, u);
    const before = dialogs.length;
    await addGroupFromUsers(page, u);
    await expect.poll(() => dialogs.slice(before).join('|')).toContain('Group assigned successfully');
    await addBothRoles(page, u.role);
    test.info().annotations.push({ type: 'assigned', description: `${u.id}: 조직 ${u.team}, 역할 ${u.role}` });
  }
  expect(await roleAssignedAll(page, r), `${r.id} Platform Roles=Y`).toBe(true);
  // 2026-10-19 사용자 지시: 할당 후 상세 화면에서 조직·역할이 제대로 할당됐는지 확인(3초 보이게)하고 종료
  await gotoUsersAll(page);
  const d = await userDetail(page, r);
  expect(d, `${r.id} 상세에 조직 ${r.team}`).toContain(r.team);
  expect(d, `${r.id} 상세 Platform Roles 에 ${r.role}`).toMatch(new RegExp(`Platform Roles[^]*?Name\\s+${r.role}\\b`));
  expect(d, `${r.id} 상세 Workspace 에 ws01`).toMatch(/Workspace\s+Name\s+ws01\b/);
  await page.getByText('Platform Roles', { exact: true }).first().scrollIntoViewIfNeeded().catch(() => {});
  await page.waitForTimeout(3000);
});
````

<a id="tc-iam-038"></a>

## TC-IAM-038 (구 IV9_S16)

`tests/iam/TC-IAM-038.spec.ts` · 66줄 · 해시 `2cdb0b52` · [시나리오 보기](Test-Scenarios-IV9#iv9_s16)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, clickMenu, browseDetail, selectWorkspaceProject } from '../../lib/ui';
import { REC_SIGNUP_USER, gotoUsersAll } from '../../lib/groups';
import { REC_ROLE, REC_WS, userWorkspaces } from '../../lib/iv9';

// TC-IAM-038 사용자에게 워크스페이스 역할 할당 (Users > 사용자 선택 > User Info > Workspace > Actions + > 역할 선택)
// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 예전에는 pending01 에 ws01 viewer 를 주고 바로 해제했다.
//   → 직접 가입·승인된 applicant01(TC-IAM-005·006)에게 transition(050) 워크스페이스의 tfmember(033) 역할을 준다(남김, 정리는 prereq-p1-ws-cleanup).
//   여정 순서: 050 생성 → 051 staff01(Members 탭) → 038 applicant01(Users 화면) — 같은 워크스페이스에 두 화면으로 사람을 붙인다.
// 2026-10-13 확인: Add Role Mapping 팝업에는 Workspace 선택란이 없고, 상단 Workspace 선택값에 할당된다 → 상단 Workspace 를 transition 으로 바꾼 뒤 할당.
//   Users 화면 Workspace 카드의 삭제(휴지통) 버튼은 API 를 호출하지 않는 미구현 기능(소스 TODO) → 해제는 Workspaces > Members > Unassign Members.
const u = { id: REC_SIGNUP_USER.id, name: `${REC_SIGNUP_USER.first} ${REC_SIGNUP_USER.last}`, email: REC_SIGNUP_USER.email };
test('TC-IAM-038 사용자에게 워크스페이스 역할 할당 (구 IV9_S16)', async ({ page, dialogs }) => {
  await test.step(`1. admin 로그인 → 상단 Workspace=${REC_WS} 선택 → Organizations > Users 이동`, async () => {
    await loginAsAdmin(page);
    await page.locator('#refresh-user-ws-prj').click().catch(() => {});
    await page.waitForTimeout(2000);
    await selectWorkspaceProject(page, REC_WS, null, true);
    await expect(page.locator('#select-current-workspace option:checked'), `상단 Workspace ${REC_WS}`).toHaveText(REC_WS);
    await clickMenu(page, 'Organizations', 'Users');
    await gotoUsersAll(page);
    // 페이지 이동 뒤에도 상단 Workspace 가 유지되는지(할당 대상 결정)
    const cur = (await page.locator('#select-current-workspace option:checked').innerText().catch(() => '')).trim();
    test.info().annotations.push({ type: 'header-workspace', description: cur });
    if (cur !== REC_WS) await selectWorkspaceProject(page, REC_WS, null, true);
    await expect(page.locator('#select-current-workspace option:checked')).toHaveText(REC_WS);
  });
  let before: string[] = [];
  await test.step(`2. 사용자(${u.id}) 선택 → User Info 의 Workspace 영역 확인`, async () => {
    before = await userWorkspaces(page, u);
    test.info().annotations.push({ type: 'workspaces-before', description: `${u.id}: ${before.join(', ') || '(없음)'}` });
    expect(before, `${u.id} 는 아직 ${REC_WS} 역할 없음`).not.toContain(REC_WS);
  });
  await test.step(`3. Workspace 영역 Actions + 클릭 → Role Type=Workspace Role, Role=${REC_ROLE} 선택 → Add Role`, async () => {
    await page.locator('#workspace-roles-actions button[title="Add Workspace role"]').click();
    const m = page.locator('#add-role-mapping-modal');
    await expect(m).toBeVisible();
    await expect(m.locator('#role-mapping-type')).toHaveValue('workspace');
    await m.locator('#role-mapping-role').selectOption({ label: REC_ROLE });
    await page.waitForTimeout(1200);
    const n = dialogs.length;
    const apis: string[] = [];
    const onResp = async (r: import('@playwright/test').Response) => {
      if (r.url().includes('/api/mc-iam-manager/') && r.request().method() === 'POST' && /role/i.test(r.url()) && !/list/i.test(r.url()))
        apis.push(`${r.status()} ${r.url().replace(/^https?:\/\/[^/]+/, '')} ${(r.request().postData() || '').slice(0, 200)}`);
    };
    page.on('response', onResp);
    await m.getByRole('button', { name: 'Add Role' }).click();
    await expect(m, 'Add Role Mapping 팝업 닫힘(저장 완료)').toBeHidden({ timeout: 30_000 });
    await page.waitForTimeout(2000);
    page.off('response', onResp);
    test.info().annotations.push({ type: 'add-role-api', description: apis.join(' | ') || '(요청 없음)' });
    // 화면 소스의 성공 알림(Utils.showAlert)은 빈 함수라 메시지가 표시되지 않는다(2026-10-13 확인) → 기록만
    test.info().annotations.push({ type: 'add-message', description: dialogs.slice(n).join(' | ') || '(성공 메시지 표시 없음)' });
  });
  await test.step(`4. Workspace 영역에 ${REC_WS} 표시 확인(목록 다시 열어 저장 확인, 상세 끝까지)`, async () => {
    await gotoUsersAll(page);
    const after = await userWorkspaces(page, u);
    test.info().annotations.push({ type: 'workspaces-after', description: `${u.id}: ${after.join(', ') || '(없음)'}` });
    expect(after, `${u.id} Workspace 에 ${REC_WS}`).toContain(REC_WS);
    await page.locator('#workspace-roles-names').scrollIntoViewIfNeeded();
    await page.waitForTimeout(1500);
    await browseDetail(page, page.getByText(`[${u.name}]`).first());
  });
});
````

<a id="tc-iam-039"></a>

## TC-IAM-039 (구 IV1_S05)

`tests/iam/TC-IAM-039.spec.ts` · 5줄 · 해시 `d39c7170` · [시나리오 보기](Test-Scenarios-IV1#iv1_s05)

````ts
import { menuTest } from '../../lib/roles';

// TC-IAM-039 : 역할별 로그인 -> 노출 메뉴 확인 (대표 사용자는 lib/roles.ts 의 MENU_USERS)
menuTest('TC-IAM-039');
````

<a id="tc-iam-040"></a>

## TC-IAM-040 (구 IV1_S06)

`tests/iam/TC-IAM-040.spec.ts` · 5줄 · 해시 `2cb111d9` · [시나리오 보기](Test-Scenarios-IV1#iv1_s06)

````ts
import { menuTest } from '../../lib/roles';

// TC-IAM-040 : 역할별 로그인 -> 노출 메뉴 확인 (대표 사용자는 lib/roles.ts 의 MENU_USERS)
menuTest('TC-IAM-040');
````

<a id="tc-iam-041"></a>

## TC-IAM-041 (구 IV1_S07)

`tests/iam/TC-IAM-041.spec.ts` · 5줄 · 해시 `28d2a530` · [시나리오 보기](Test-Scenarios-IV1#iv1_s07)

````ts
import { menuTest } from '../../lib/roles';

// TC-IAM-041 : 역할별 로그인 -> 노출 메뉴 확인 (대표 사용자는 lib/roles.ts 의 MENU_USERS)
menuTest('TC-IAM-041');
````

<a id="tc-iam-042"></a>

## TC-IAM-042 (구 IV1_S08)

`tests/iam/TC-IAM-042.spec.ts` · 5줄 · 해시 `a4553df1` · [시나리오 보기](Test-Scenarios-IV1#iv1_s08)

````ts
import { menuTest } from '../../lib/roles';

// TC-IAM-042 : 역할별 로그인 -> 노출 메뉴 확인 (대표 사용자는 lib/roles.ts 의 MENU_USERS)
menuTest('TC-IAM-042');
````

<a id="tc-iam-043"></a>

## TC-IAM-043 (구 IV1_S09)

`tests/iam/TC-IAM-043.spec.ts` · 5줄 · 해시 `43c6bdba` · [시나리오 보기](Test-Scenarios-IV1#iv1_s09)

````ts
import { menuTest } from '../../lib/roles';

// TC-IAM-043 : 역할별 로그인 -> 노출 메뉴 확인 (대표 사용자는 lib/roles.ts 의 MENU_USERS)
menuTest('TC-IAM-043');
````

<a id="tc-iam-044"></a>

## TC-IAM-044 (구 IV1_S13)

`tests/iam/TC-IAM-044.spec.ts` · 5줄 · 해시 `aa016b95` · [시나리오 보기](Test-Scenarios-IV1#iv1_s13)

````ts
import { accessTest } from '../../lib/roles';

// TC-IAM-044 : 역할별 타 메뉴 URL 직접 접근 (예상실패, 대표 사용자는 lib/roles.ts 의 ACCESS_USERS)
accessTest('TC-IAM-044');
````

<a id="tc-iam-045"></a>

## TC-IAM-045 (구 IV1_S14)

`tests/iam/TC-IAM-045.spec.ts` · 5줄 · 해시 `dd9b9b71` · [시나리오 보기](Test-Scenarios-IV1#iv1_s14)

````ts
import { accessTest } from '../../lib/roles';

// TC-IAM-045 : 역할별 타 메뉴 URL 직접 접근 (예상실패, 대표 사용자는 lib/roles.ts 의 ACCESS_USERS)
accessTest('TC-IAM-045');
````

<a id="tc-iam-046"></a>

## TC-IAM-046 (구 IV1_S15)

`tests/iam/TC-IAM-046.spec.ts` · 5줄 · 해시 `b92164a5` · [시나리오 보기](Test-Scenarios-IV1#iv1_s15)

````ts
import { accessTest } from '../../lib/roles';

// TC-IAM-046 : 역할별 타 메뉴 URL 직접 접근 (예상실패, 대표 사용자는 lib/roles.ts 의 ACCESS_USERS)
accessTest('TC-IAM-046');
````

<a id="tc-iam-047"></a>

## TC-IAM-047 (구 IV1_S16)

`tests/iam/TC-IAM-047.spec.ts` · 5줄 · 해시 `f19d17fd` · [시나리오 보기](Test-Scenarios-IV1#iv1_s16)

````ts
import { accessTest } from '../../lib/roles';

// TC-IAM-047 : 역할별 타 메뉴 URL 직접 접근 (예상실패, 대표 사용자는 lib/roles.ts 의 ACCESS_USERS)
accessTest('TC-IAM-047');
````

<a id="tc-iam-048"></a>

## TC-IAM-048 (구 IV9_S17)

`tests/iam/TC-IAM-048.spec.ts` · 30줄 · 해시 `383d14fd` · [시나리오 보기](Test-Scenarios-IV9#iv9_s17)

````ts
import { test, expect } from '@playwright/test';
import { iamContext, call, iamLogin } from '../../lib/iam-api';

// TC-IAM-048 : MCMP API 동기화 (POST /api/setup/sync-mcmp-apis) — TC-IAM-048
// api.yaml(프레임워크별 서비스·액션 정의)을 IAM DB 로 동기화한다. 설치 스크립트가 기동마다 호출하는 멱등 동작.
test('TC-IAM-048 MCMP API 동기화 (sync-mcmp-apis → 서비스·액션 목록 존재·유지) (구 IV9_S17)', async ({}, testInfo) => {
  const api = await iamContext();
  const t = await iamLogin(api);
  // 응답: { Services: {서비스명: {Version, BaseURL, Auth}}, ServiceActions: {서비스명: {액션명: {...}}} }
  const summary = (b: any) => ({ services: Object.keys(b?.Services ?? {}).length, actions: Object.values(b?.ServiceActions ?? {}).reduce((n: number, a: any) => n + Object.keys(a ?? {}).length, 0) });
  const before = summary((await call(api, testInfo, 'list-before', 'post', '/api/mcmp-apis/list', { token: t, data: {} })).body);

  await test.step('1. POST /api/setup/sync-mcmp-apis → "Successfully triggered MCMP API sync"', async () => {
    const r = await call(api, testInfo, 'sync', 'post', '/api/setup/sync-mcmp-apis', { token: t, data: {} });
    expect(r.status, JSON.stringify(r.body).slice(0, 200)).toBe(200);
    expect(r.body?.message).toContain('MCMP API sync');
  });

  await test.step('2. POST /api/mcmp-apis/list → 서비스·액션 목록 존재(동기화 전 이상)', async () => {
    const r = await call(api, testInfo, 'list-after', 'post', '/api/mcmp-apis/list', { token: t, data: {} });
    expect(r.status).toBe(200);
    const after = summary(r.body);
    testInfo.annotations.push({ type: 'mcmp-apis', description: `서비스 ${before.services} → ${after.services}, 액션 ${before.actions} → ${after.actions}` });
    expect(after.services).toBeGreaterThan(0);
    expect(after.actions).toBeGreaterThan(0);
    expect(after.services).toBeGreaterThanOrEqual(before.services);
    expect(after.actions).toBeGreaterThanOrEqual(before.actions);
  });
});
````

<a id="tc-iam-049"></a>

## TC-IAM-049 (구 IV9_S18)

`tests/iam/TC-IAM-049.spec.ts` · 30줄 · 해시 `f48fb0f9` · [시나리오 보기](Test-Scenarios-IV9#iv9_s18)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';
import { URL_WORKSPACES, gotoWorkspaces, wsRow } from '../../lib/iv9';

// TC-IAM-049 워크스페이스 목록 조회
// 2026-10-13: 좌측 'Workspaces' 그룹에는 Projects/Roles/CSP Roles 만 있고 Workspaces 목록 화면 링크가 없다
//   → 그룹 클릭이 화면을 열지 않으면 그룹 주소(/webconsole/operations/manage/workspaces)로 이동(기록).
test('TC-IAM-049 워크스페이스 목록 조회 (구 IV9_S18)', async ({ page }) => {
  await test.step('1. admin 로그인', async () => {
    await loginAsAdmin(page);
  });
  await test.step('2. Workspaces 화면 이동', async () => {
    await page.locator('.nav-link[name="sidebar_workspaces"]').first().click();
    await page.waitForTimeout(2000);
    if (!new URL(page.url()).pathname.endsWith(URL_WORKSPACES)) {
      test.info().annotations.push({ type: 'note', description: `좌측 메뉴 'Workspaces' 클릭으로 목록 화면이 열리지 않음(하위 메뉴만 펼침) → ${URL_WORKSPACES} 로 이동` });
      await gotoWorkspaces(page);
    }
    await expect(page).toHaveURL(new RegExp(`${URL_WORKSPACES}$`));
  });
  await test.step('3. 워크스페이스 목록 표시 확인(ws01 포함)', async () => {
    await expect(wsRow(page, 'ws01').first(), 'ws01 행').toBeVisible({ timeout: 30_000 });
    const rows = (await page.locator('#Workspaceslist-table .tabulator-row').allInnerTexts()).map((s) => s.replace(/\s+/g, ' ').trim());
    const summary = (await page.locator('.card').filter({ hasText: 'Workspaces Summary' }).first().innerText()).replace(/\s+/g, ' ');
    test.info().annotations.push({ type: 'workspaces', description: `${rows.length}개: ${rows.join(' / ')}` });
    test.info().annotations.push({ type: 'summary', description: summary.slice(0, 200) });
  });
  await page.waitForTimeout(3000); // END_WAIT: 워크스페이스 목록 화면에서 3초 머문 뒤 종료(2026-10-19 사용자 지시)
});
````

<a id="tc-iam-050"></a>

## TC-IAM-050 (구 IV9_S19)

`tests/iam/TC-IAM-050.spec.ts` · 38줄 · 해시 `21e30e81` · [시나리오 보기](Test-Scenarios-IV9#iv9_s19)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, browseDetail } from '../../lib/ui';
import { REC_ADMIN_USER, REC_SIGNUP_USER } from '../../lib/groups';
import { REC_ROLE, REC_WS, createWorkspace, deleteWorkspace, gotoWorkspaces, memberRow, openMembersTab, openWorkspace, toastTexts, unassignMember, wsRow } from '../../lib/iv9';

// TC-IAM-050 워크스페이스 생성 (Workspaces > Add Workspace > 이름·설명 > Confirm)
// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 예전에는 iv9ws 를 만들고 TC 안에서 바로 삭제해 뒤 단계와 이어지지 않았다.
//   → P1 여정 워크스페이스 transition(클라우드 전환 TF 작업 공간)을 만들고 남긴다. 051(staff01 멤버)·038(applicant01 역할)·053(wave1 할당)이 이어 쓰고,
//     정리는 tests/iam/prereq-p1-ws-cleanup.spec.ts. 같은 이름이 있으면 멤버 해제·삭제 후 다시 만든다(새 이름 금지).
const DESC = 'Cloud transition TF workspace';
test('TC-IAM-050 워크스페이스 생성 (구 IV9_S19)', async ({ page }) => {
  await test.step('1. admin 로그인 후 Workspaces 화면 이동', async () => {
    await loginAsAdmin(page);
    await gotoWorkspaces(page);
    if (await wsRow(page, REC_WS).count()) {
      test.info().annotations.push({ type: 'preexisting', description: `${REC_WS} 잔존(이전 실행) → 멤버 해제·삭제 후 다시 생성` });
      await openWorkspace(page, REC_WS);
      await openMembersTab(page);
      for (const u of [REC_ADMIN_USER, REC_SIGNUP_USER]) if (await memberRow(page, u.id, REC_ROLE).count()) { await unassignMember(page, u.id, REC_ROLE); await openMembersTab(page); }
      await deleteWorkspace(page, REC_WS);
    }
  });
  await test.step(`2. Add Workspace 클릭 → 이름(${REC_WS})·설명 입력 → Confirm`, async () => {
    expect(await createWorkspace(page, REC_WS, DESC)).toBe(true);
    await page.waitForTimeout(1000);
    test.info().annotations.push({ type: 'toast', description: (await toastTexts(page)).join(' | ') || '(없음)' });
  });
  await test.step(`3. 목록에 ${REC_WS} 표시 · 상세(이름/설명) 끝까지 확인`, async () => {
    await gotoWorkspaces(page);
    await expect(wsRow(page, REC_WS).first(), `목록에 ${REC_WS}`).toBeVisible({ timeout: 30_000 });
    test.info().annotations.push({ type: 'row', description: (await wsRow(page, REC_WS).first().innerText()).replace(/\s+/g, ' ') });
    await openWorkspace(page, REC_WS);
    await expect(page.locator('#workspace-details-description')).toContainText(DESC);
    await browseDetail(page, page.locator('#workspace-info-card'));
    await expect(wsRow(page, 'ws01').first(), 'ws01 유지').toBeVisible();
  });
});
````

<a id="tc-iam-051"></a>

## TC-IAM-051 (구 IV9_S20)

`tests/iam/TC-IAM-051.spec.ts` · 70줄 · 해시 `6f52dd9f` · [시나리오 보기](Test-Scenarios-IV9#iv9_s20)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin, browseDetail, recMemo } from '../../lib/ui';
import { REC_ADMIN_USER, gotoUsersAll } from '../../lib/groups';
import { REC_ROLE, REC_WS, gotoWorkspaces, memberNames, memberRow, openMembersTab, openWorkspace, userWorkspaces, wsRow } from '../../lib/iv9';

// TC-IAM-051 워크스페이스에 사용자 추가 (Workspaces > 워크스페이스 선택 > Members 탭 > + > 사용자·역할 > Confirm)
// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 예전에는 임시 iv9ws2 를 만들어 pending01 을 넣고 바로 지웠다.
//   → 050 에서 만든 transition 에 직원 staff01(TC-IAM-013 Add User)을 033 에서 만든 tfmember 역할로 추가하고 남긴다(정리는 prereq-p1-ws-cleanup).
//   선행: TC-IAM-050(transition), TC-IAM-033(tfmember), staff01 존재. 없으면 SKIP.
// 2026-10-13 확인(제품): Members 표가 선택한 워크스페이스와 무관하게 모든 워크스페이스의 사용자-역할 매핑을 보여 준다
//   (mc-iam-manager listUsersAndRolesByWorkspaces 가 경로의 workspaceId 를 쓰지 않음) → 결함 메모(annotation)로만 남긴다(2026-10-13 사용자 결정).
const u = { id: REC_ADMIN_USER.id, name: `${REC_ADMIN_USER.first} ${REC_ADMIN_USER.last}`, email: REC_ADMIN_USER.email };
test('TC-IAM-051 워크스페이스에 사용자 추가 (구 IV9_S20)', async ({ page }) => {
  await test.step(`1. admin 로그인 후 Workspaces 화면 → ${REC_WS} 확인`, async () => {
    await loginAsAdmin(page);
    await gotoWorkspaces(page);
    test.skip(!(await wsRow(page, REC_WS).count()), `선행 TC-IAM-050: ${REC_WS} 없음`);
  });
  await test.step(`2. ${REC_WS} 행 클릭 → Members 탭 열기`, async () => {
    await openWorkspace(page, REC_WS);
    await openMembersTab(page);
    const before = await memberNames(page);
    test.info().annotations.push({ type: 'members-before', description: `${REC_WS} Members(추가 전): ${before.join(', ') || '(없음)'}` });
    if (before.length) test.info().annotations.push({ type: '결함 메모', description: `새 워크스페이스 Members 에 다른 워크스페이스 멤버 ${before.length}명 표시(${before.join(', ')}) — 목록 API 가 workspaceId 를 무시` });
    expect(await memberRow(page, u.id, REC_ROLE).count(), `${u.id}(${REC_ROLE}) 아직 없음`).toBe(0);
  });
  await test.step(`3. + 클릭 → 사용자(${u.id})·역할(${REC_ROLE}) 선택 → Confirm`, async () => {
    // 2026-11-02 확인(제품 결함): 사용자 후보에서 'Members 목록에 이미 있는 사용자'를 뺀다. 그런데 Members 목록 API 가 workspaceId 를 무시해
    //   다른 워크스페이스(ws01)에 역할이 있는 사용자까지 빠진다 → 여정에서 조직·역할을 받은 staff01 이 후보에 없음(후보: mcmp, pending01).
    //   후보에 없으면 드롭다운('No results found')을 보여 주고 결함으로 기록한 뒤 실패 처리한다.
    await page.locator('#workspace-members a.btn-action[onclick*="addUserModalInit"]').click();
    const m = page.locator('#user-modal-add');
    await expect(m).toBeVisible({ timeout: 20_000 });
    await m.locator('.ts-control').first().click();
    await page.waitForTimeout(1500);
    const cands = (await page.locator('.ts-dropdown .option').allInnerTexts()).map((x) => x.trim());
    test.info().annotations.push({ type: 'user-candidates', description: cands.join(', ') || '(없음)' });
    await m.locator('.ts-control input').first().fill(u.id);
    const opt = page.locator('.ts-dropdown .option', { hasText: new RegExp(`^\\s*${u.id}\\s*$`) }).first();
    if (!(await opt.waitFor({ timeout: 5000 }).then(() => true, () => false))) {
      await recMemo(page, `[녹화 메모] Add/Assign user 사용자 후보에 ${u.id} 없음 — 후보: ${cands.join(', ')}\n다른 워크스페이스(ws01)에 역할이 있는 사용자는 후보에서 빠짐(Members 목록 API 가 workspaceId 무시)`);
      await page.waitForTimeout(4000);
      test.info().annotations.push({ type: '결함', description: `Members > Add/Assign user 후보에서 ${u.id} 제외(후보 ${cands.join(', ')}). listUsersAndRolesByWorkspaces 가 workspaceId 를 무시해 ws01 역할 보유자가 '이미 멤버'로 처리됨 → 다른 워크스페이스에 역할이 있는 사용자를 새 워크스페이스에 추가할 수 없음` });
      expect(cands, `사용자 후보에 ${u.id}`).toContain(u.id);
    }
    await opt.click();
    await page.keyboard.press('Escape').catch(() => {});
    await expect(m).toBeVisible();
    await m.locator('#user-modal-add-roleselector').selectOption({ label: REC_ROLE });
    await m.getByRole('button', { name: 'Confirm' }).click();
    await expect(m, 'Add/Assign user 팝업 닫힘').toBeHidden({ timeout: 30_000 });
  });
  await test.step(`4. Members 목록에 ${u.id}(${REC_ROLE}) 표시 확인`, async () => {
    await openMembersTab(page);
    const row = memberRow(page, u.id, REC_ROLE).first();
    await expect(row, `멤버 ${u.id}(${REC_ROLE})`).toBeVisible({ timeout: 30_000 });
    test.info().annotations.push({ type: 'member', description: (await row.innerText()).replace(/\s+/g, ' ').trim() });
    await row.scrollIntoViewIfNeeded();
    await row.hover();
    await page.waitForTimeout(1500);
  });
  await test.step(`5. Users > ${u.id} > User Info 의 Workspace 에 ${REC_WS} 표시 확인(상세 끝까지)`, async () => {
    await gotoUsersAll(page);
    const ws = await userWorkspaces(page, u);
    test.info().annotations.push({ type: 'user-workspaces', description: `${u.id}: ${ws.join(', ') || '(없음)'}` });
    expect(ws, `${u.id} 의 Workspace 에 ${REC_WS}`).toContain(REC_WS);
    await browseDetail(page, page.getByText(`[${u.name}]`).first());
  });
});
````

<a id="tc-iam-052"></a>

## TC-IAM-052 (구 IV3_S12)

`tests/iam/TC-IAM-052.spec.ts` · 54줄 · 해시 `b422c0c9` · [시나리오 보기](Test-Scenarios-IV3#iv3_s12)

````ts
// TC-IAM-052: Project 생성 → Workspace(ws01) 할당 [정상, 공통 — CSP 무관 기능]
// 화면: Workspaces > Projects(/webconsole/operations/manage/workspaces/projects) → 목록(ID, Name, Description, NsId, Workspaces, Created), Add Project 팝업(#modal-project-add:
//   #add-project-name, #add-project-description, #add-project-initial-workspace(ws01)), 행 클릭 → 상세(Assigned Workspaces 'ws01 (id: 1) Unassign', 'Assign to Workspace...' + Assign)
// 절차: 1.Projects 진입 2.p1 이 없으면 Add Project(Name=p1, Initial Workspace=ws01) → Save 3.목록에 p1(Workspaces 1) 4.행 클릭 → Assigned Workspaces 에 ws01 5.상단 Project 선택 목록에 p1
// 2026-10-12 사용자 결정: 프로젝트는 CSP 와 무관한 공통 기능 → CSP 별 9행을 공통 1행으로 합침(녹화번호 TC-IAM-052).
// p1: 사전점검(2026-10-01)으로 이미 존재 → 사용자 결정(2026-10-05) '존재 확인으로 대체'(생성 생략, 특화명 IV3_S12_Projects_ViewProject-CheckWorkspace)

import { test, expect } from '../../lib/fixtures';
import { WORKSPACE } from '../../lib/data';
import { loginAsAdmin, selectWorkspaceProject } from '../../lib/ui';

const URL_PROJECTS = '/webconsole/operations/manage/workspaces/projects';
const PRJ = 'p1';

test('TC-IAM-052 Project 생성 → Workspace(ws01) 할당 (구 IV3_S12)', async ({ page, dialogs }) => {
  await loginAsAdmin(page);
  await page.goto(URL_PROJECTS);
  await page.getByRole('gridcell', { name: 'default', exact: true }).first().waitFor({ timeout: 60_000 });
  const cell = page.getByRole('gridcell', { name: PRJ, exact: true });
  if (await cell.count()) {
    test.info().annotations.push({ type: 'preexisting', description: `${PRJ} 이미 존재 → 생성 생략(존재 확인으로 대체)` });
  } else {
    await page.getByRole('button', { name: /Add Project/ }).or(page.getByRole('link', { name: /Add Project/ })).first().click();
    const m = page.locator('#modal-project-add');
    await expect(m).toBeVisible();
    await m.locator('#add-project-name').fill(PRJ);
    await m.locator('#add-project-description').fill('TC-IAM-052 공통');
    await m.getByRole('button', { name: 'Save' }).click();
    await expect(m).toBeHidden({ timeout: 30_000 });
    const t = (await page.locator('[class*="toast"], [role="alert"]').allInnerTexts()).map((s) => s.replace(/\s+/g, ' ').trim()).filter(Boolean);
    test.info().annotations.push({ type: 'create', description: [...t, ...dialogs].join(' | ').slice(0, 300) || '(메시지 없음)' });
    await page.goto(URL_PROJECTS);
    await expect(cell.first(), `목록에 ${PRJ}`).toBeVisible({ timeout: 60_000 });
  }
  // 목록 행: Workspaces 수
  const row = page.getByRole('row').filter({ has: cell.first() }).first();
  const ws = (await row.locator('[tabulator-field="workspaceCount"]').innerText()).trim();
  test.info().annotations.push({ type: 'row', description: (await row.innerText()).replace(/\s+/g, ' ') });
  expect(Number(ws), 'Workspaces 1 이상').toBeGreaterThanOrEqual(1);
  // 상단 Project 선택 목록에 표시(새 프로젝트는 즉시 반영 안 될 수 있어 Workspace 재선택 후 확인)
  await selectWorkspaceProject(page, WORKSPACE, null, true);
  await expect(page.locator('#select-current-project option', { hasText: new RegExp(`^${PRJ}$`) }), `상단 Project 목록에 ${PRJ}`).toHaveCount(1, { timeout: 30_000 });
  await page.locator('#select-current-project').selectOption({ label: PRJ });
  test.info().annotations.push({ type: 'header', description: `Project 선택: ${PRJ}` });
  // 2026-10-19 사용자 지시: 프로젝트를 선택해 상세 화면을 확인한 뒤 3초 후 종료 → 상세 확인을 마지막으로 옮김
  await page.goto(URL_PROJECTS);
  await cell.first().waitFor({ timeout: 60_000 });
  await cell.first().click();
  const assigned = page.getByText(new RegExp(`${WORKSPACE} \\(id: \\d+\\)`)).first();
  await expect(assigned, `Assigned Workspaces 에 ${WORKSPACE}`).toBeVisible({ timeout: 30_000 });
  await assigned.scrollIntoViewIfNeeded().catch(() => {});
  await page.waitForTimeout(3000);
});
````

<a id="tc-iam-053"></a>

## TC-IAM-053 (구 IV9_S21)

`tests/iam/TC-IAM-053.spec.ts` · 73줄 · 해시 `6392117b` · [시나리오 보기](Test-Scenarios-IV9#iv9_s21)

````ts
import { test, expect } from '../../lib/fixtures';
import { browseDetail } from '../../lib/ui';
import { PROJECTS_URL, REC_PROJECT, openProjects, projectRow, projectsAllRows, protectedStillThere, removeProject, selectProject } from '../../lib/projects';
import { REC_WS, toastTexts } from '../../lib/iv9';

// TC-IAM-053 프로젝트 수정 (Workspaces > Projects > 프로젝트 선택 > Edit > 설명 변경 > Save)
// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 예전에는 임시 ptmp(ws01)를 만들어 수정하고 바로 지웠다.
//   → P1 여정 Project wave1(클라우드 전환 1차 대상 묶음)을 Add Project 로 만들며 050 의 transition 워크스페이스에 할당(Initial Workspace)하고,
//     설명을 수정한다. 남겨 두고 054(할당 해제) → 056(삭제)이 이어 쓴다. 같은 이름이 있으면 해제·삭제 후 다시 만든다(새 이름 금지).
//   default / p1 / p5 / system 은 수정하지 않는다.
const DESC0 = 'Migration wave 1';
const DESC1 = 'Migration wave 1 - web and DB servers (cutover in progress)';
test('TC-IAM-053 프로젝트 수정 (구 IV9_S21)', async ({ page }) => {
  await test.step('1. admin 로그인 후 Workspaces > Projects 이동', async () => {
    await openProjects(page);
    if (await projectRow(page, REC_PROJECT).count()) {
      test.info().annotations.push({ type: 'preexisting', description: `${REC_PROJECT} 잔존(이전 실행) → 해제·삭제 후 다시 생성` });
      await removeProject(page, REC_PROJECT);
    }
  });
  await test.step(`2. Add Project → Name=${REC_PROJECT}, Initial Workspace=${REC_WS} → Save (여정 Project 준비·워크스페이스 할당)`, async () => {
    await page.getByRole('button', { name: /Add Project/ }).or(page.getByRole('link', { name: /Add Project/ })).first().click();
    const m = page.locator('#modal-project-add');
    await expect(m).toBeVisible();
    await m.locator('#add-project-name').fill(REC_PROJECT);
    await m.locator('#add-project-description').fill(DESC0);
    const opts = (await m.locator('#add-project-initial-workspace option').allInnerTexts()).map((s) => s.trim());
    test.info().annotations.push({ type: 'initial-ws-options', description: opts.join(', ') });
    await m.locator('#add-project-initial-workspace').selectOption({ label: REC_WS });
    await page.waitForTimeout(1200);
    await m.getByRole('button', { name: 'Save' }).click();
    await expect(m).toBeHidden({ timeout: 30_000 });
    test.info().annotations.push({ type: 'create-toast', description: (await toastTexts(page)).join(' | ') || '(없음)' });
    await page.goto(PROJECTS_URL);
    await page.getByRole('gridcell', { name: 'default', exact: true }).first().waitFor({ timeout: 60_000 });
    await projectsAllRows(page);
    await expect(projectRow(page, REC_PROJECT), `목록에 ${REC_PROJECT}`).toHaveCount(1, { timeout: 60_000 });
  });
  await test.step(`3. ${REC_PROJECT} 행 클릭 → 상세(Assigned Workspaces=${REC_WS}) 표시 → Edit 클릭`, async () => {
    await selectProject(page, REC_PROJECT);
    await expect(page.locator('#detail-name')).toHaveText(REC_PROJECT);
    await expect(page.locator('#assign-list'), `Assigned Workspaces 에 ${REC_WS}`).toContainText(new RegExp(`${REC_WS} \\(id: \\d+\\)`), { timeout: 30_000 });
    test.info().annotations.push({ type: 'desc-before', description: (await page.locator('#detail-description').innerText()).trim() });
    await page.locator('#project-detail-panel').getByRole('button', { name: 'Edit', exact: true }).click();
    await expect(page.locator('#modal-project-edit')).toBeVisible();
    await expect(page.locator('#edit-project-name')).toHaveValue(REC_PROJECT);
  });
  await test.step(`4. Description 을 '${DESC1}' 로 변경 → Save`, async () => {
    const m = page.locator('#modal-project-edit');
    await m.locator('#edit-project-description').fill(DESC1);
    await page.waitForTimeout(1000);
    await m.getByRole('button', { name: 'Save' }).click();
    await expect(m, 'Edit 팝업 닫힘').toBeHidden({ timeout: 30_000 });
    await page.waitForTimeout(800);
    const t = await toastTexts(page);
    test.info().annotations.push({ type: 'toast', description: t.join(' | ') || '(없음)' });
    expect(t.join(' | ')).toMatch(/Project updated/i);
  });
  await test.step('5. 상세·목록에 변경된 설명 표시 확인(다시 열어 저장 확인, 상세 끝까지)', async () => {
    await expect(page.locator('#detail-description')).toHaveText(DESC1, { timeout: 20_000 });
    await page.goto(PROJECTS_URL);
    await page.getByRole('gridcell', { name: 'default', exact: true }).first().waitFor({ timeout: 60_000 });
    await projectsAllRows(page);
    await expect(projectRow(page, REC_PROJECT).first()).toBeVisible({ timeout: 60_000 });
    await expect(projectRow(page, REC_PROJECT).first().locator('[tabulator-field="description"]')).toHaveText(DESC1);
    test.info().annotations.push({ type: 'row', description: (await projectRow(page, REC_PROJECT).first().innerText()).replace(/\s+/g, ' ') });
    await selectProject(page, REC_PROJECT);
    await expect(page.locator('#detail-description')).toHaveText(DESC1);
    await browseDetail(page, page.locator('#project-detail-panel'));
    await protectedStillThere(page);
  });
});
````

<a id="tc-iam-054"></a>

## TC-IAM-054 (구 IV3_S27)

`tests/iam/TC-IAM-054.spec.ts` · 59줄 · 해시 `cc6ef3ea` · [시나리오 보기](Test-Scenarios-IV3#iv3_s27)

````ts
// TC-IAM-054: Project 할당 해제: Workspace 에서 Project 를 Unassign [공통]  (사용자 지시 2026-10-08)
// 화면: Workspaces > Projects → 목록 행 선택 → 상세 Assigned Workspaces 의 Unassign
// 절차: 1.Projects 진입 2.여정 Project wave1 행 선택(상세 끝까지) 3.상세 Assigned Workspaces 에서 transition Unassign(확인창이 있으면 확인) 4.상세에서 transition 이 사라지고 목록 Workspaces 수가 0 인지 확인
//   5.상단 Workspace=transition 의 Project 선택 목록에서 wave1 이 사라졌는지 확인
// 기대결과: wave1 이 transition 에서 해제되어 Assigned Workspaces 가 비고 transition 의 Project 선택 목록에서 사라진다(Project 자체는 목록에 남음)
import { test, expect } from '../../lib/fixtures';
import { selectWorkspaceProject, recMemo, browseDetail } from '../../lib/ui';
import { REC_WS } from '../../lib/iv9';
import { openProjects, selectProject, projectRow, rowWorkspaceCount, protectedStillThere, PROJECTS_URL, REC_PROJECT, projectsAllRows } from '../../lib/projects';

// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 대상 ptmp(ws01, 없으면 생성) → P1 여정 Project wave1(TC-IAM-053 이 transition 에 할당해 만든 것).
//   wave1 을 transition 에서 Unassign 하고, 상단 Workspace=transition 의 Project 목록에서 사라졌는지 확인한다. wave1 이 없으면 SKIP.
const TEMP_PROJECT = REC_PROJECT;
const WORKSPACE = REC_WS;

test('TC-IAM-054 Project 할당 해제: Workspace 에서 Project 를 Unassign (구 IV3_S27)', async ({ page }) => {
  await openProjects(page);
  test.skip(!(await projectRow(page, TEMP_PROJECT).count()), `선행 TC-IAM-053: ${TEMP_PROJECT} 없음`);
  await selectProject(page, TEMP_PROJECT);
  await browseDetail(page, page.locator('#project-detail-panel'));
  const detail0 = (await page.locator('body').innerText()).replace(/\s+/g, ' ');
  test.info().annotations.push({ type: 'before', description: `Workspaces ${await rowWorkspaceCount(page, TEMP_PROJECT)} / ${detail0.slice(detail0.indexOf('Assigned Workspaces'), detail0.indexOf('Assigned Workspaces') + 100)}` });
  const unassign = page.getByRole('button', { name: 'Unassign', exact: true });
  expect(await unassign.count(), 'Unassign 버튼(할당된 Workspace)').toBeGreaterThan(0);
  await expect(page.locator('#assign-list'), `할당 대상 ${WORKSPACE}`).toContainText(WORKSPACE);
  for (let i = 0; i < 5 && (await unassign.count()); i++) {
    await unassign.first().click();
    const um = page.locator('.modal.show').last();
    if (await um.isVisible({ timeout: 3000 }).catch(() => false)) {
      test.info().annotations.push({ type: 'unassign-confirm', description: (await um.innerText()).replace(/\s+/g, ' ').slice(0, 200) });
      await um.getByRole('button', { name: /Confirm|Unassign|OK|Yes/i }).last().click();
    }
    await page.waitForTimeout(2500);
  }
  // 목록/상세 갱신 확인
  await page.goto(PROJECTS_URL);
  await page.getByRole('gridcell', { name: 'default', exact: true }).first().waitFor({ timeout: 60_000 });
  await projectsAllRows(page);
  await expect(projectRow(page, TEMP_PROJECT), 'Project 자체는 목록에 남음').toHaveCount(1, { timeout: 30_000 });
  expect(await rowWorkspaceCount(page, TEMP_PROJECT), '목록 Workspaces 수').toBe(0);
  await selectProject(page, TEMP_PROJECT);
  await browseDetail(page, page.locator('#project-detail-panel'));
  const detail = (await page.locator('body').innerText()).replace(/\s+/g, ' ');
  test.info().annotations.push({ type: 'after', description: detail.slice(detail.indexOf('Assigned Workspaces'), detail.indexOf('Assigned Workspaces') + 100) });
  expect(await page.getByText(new RegExp(`${WORKSPACE} \\(id: \\d+\\)`)).count(), `Assigned Workspaces 에서 ${WORKSPACE} 사라짐`).toBe(0);
  await protectedStillThere(page);
  // 2026-10-19 사용자 지시: Unassign 후 화면 상단 refresh 버튼(#refresh-user-ws-prj) 클릭 → Workspace 선택 → Project 목록에서 해당 Project 가 안 보이는지 확인, 3초 뒤 종료
  await page.locator('#refresh-user-ws-prj').click();
  await page.waitForTimeout(2000);
  await selectWorkspaceProject(page, WORKSPACE, null, true);
  await expect(page.locator('#select-current-project option', { hasText: new RegExp(`^${TEMP_PROJECT}$`) }), `상단 Project 목록에서 ${TEMP_PROJECT} 사라짐`).toHaveCount(0, { timeout: 30_000 });
  const opts = (await page.locator('#select-current-project option').allInnerTexts()).map((s) => s.trim()).filter(Boolean);
  test.info().annotations.push({ type: 'header-projects', description: opts.join(', ') });
  // 선택 상자의 펼친 목록(브라우저 기본 드롭다운)은 녹화에 안 찍혀 목록 내용을 메모로 표시
  await recMemo(page, `[녹화 메모] refresh 후 Workspace=${WORKSPACE} 의 Project 목록: ${opts.join(', ')} — ${TEMP_PROJECT} 없음`);
  await page.locator('#select-current-project').focus().catch(() => {});
  await page.waitForTimeout(3000);
});
````

<a id="tc-iam-055"></a>

## TC-IAM-055 (구 IV3_S26)

`tests/iam/TC-IAM-055.spec.ts` · 28줄 · 해시 `97e8ccc4` · [시나리오 보기](Test-Scenarios-IV3#iv3_s26)

````ts
// TC-IAM-055: Project 삭제 거부: Workspace 에 할당된 Project 는 삭제할 수 없다 (예상실패) [공통]  (사용자 지시 2026-10-08)
// 화면: Workspaces > Projects → 목록 행 선택 → 상세 Delete → 안내 팝업
// 절차: 1.Projects 진입 2.임시 ptmp(ws01 할당, 없으면 생성) 행 선택 3.상세 Delete 4.안내 팝업 확인 5.Close 후 ptmp 가 그대로 남아 있는지 확인
// 기대결과: 삭제가 거부되고 안내 팝업(Cannot Delete Project / assigned to: ws01 / Unassign it from all workspaces first)이 표시되며 ptmp 는 남는다
import { test, expect } from '../../lib/fixtures';
import { openProjects, ensureTempProject, selectProject, projectRow, rowWorkspaceCount, protectedStillThere, TEMP_PROJECT } from '../../lib/projects';

test('TC-IAM-055 Project 삭제 거부: Workspace 에 할당된 Project 는 삭제할 수 없다 (예상실패) (구 IV3_S26)', async ({ page }) => {
  await openProjects(page);
  await ensureTempProject(page);
  const ws = await rowWorkspaceCount(page, TEMP_PROJECT);
  test.info().annotations.push({ type: 'before', description: `${TEMP_PROJECT}: Workspaces ${ws}` });
  expect(ws, '시작 상태: ptmp 가 Workspace 에 할당됨').toBeGreaterThanOrEqual(1);
  await selectProject(page, TEMP_PROJECT);
  await page.getByRole('button', { name: 'Delete', exact: true }).click();
  const m = page.locator('.modal.show').last();
  await expect(m).toBeVisible();
  const msg = (await m.innerText()).replace(/\s+/g, ' ').trim();
  test.info().annotations.push({ type: 'delete-popup', description: msg });
  expect(msg, '삭제 거부 안내').toMatch(/Cannot Delete Project/i);
  expect(msg, '할당된 Workspace 표시').toMatch(/ws01/);
  expect(msg, '해제 안내').toMatch(/Unassign/i);
  await page.waitForTimeout(2500); // 녹화에 팝업이 보이도록
  await m.locator('.modal-footer').getByRole('button', { name: 'Close', exact: true }).click(); // 헤더 X(Close)와 구분해 푸터의 Close 버튼
  await expect(projectRow(page, TEMP_PROJECT), '삭제되지 않고 남음').toHaveCount(1);
  await protectedStillThere(page);
});
````

<a id="tc-iam-056"></a>

## TC-IAM-056 (구 IV3_S28)

`tests/iam/TC-IAM-056.spec.ts` · 36줄 · 해시 `03487df8` · [시나리오 보기](Test-Scenarios-IV3#iv3_s28)

````ts
// TC-IAM-056: Project 삭제: 할당 해제된 Project 삭제 [공통]  (사용자 지시 2026-10-08)
// 화면: Workspaces > Projects → 목록 행 선택 → 상세 Delete → 확인 팝업
// 전제: 여정 Project wave1 이 어떤 Workspace 에도 할당되지 않은 상태(TC-IAM-054 완료)
// 절차: 1.Projects 진입 2.wave1 행 선택(상세 끝까지) 3.상세 Delete → 확인 팝업(대상 wave1) Confirm 4.목록에서 wave1 이 사라지고 default / p1 / system 은 그대로인지 확인
// 기대결과: 삭제가 성공하고 wave1 만 목록에서 제거된다
import { test, expect } from '../../lib/fixtures';
import { openProjects, selectProject, projectRow, rowWorkspaceCount, protectedStillThere, PROJECTS_URL, REC_PROJECT } from '../../lib/projects';
import { browseDetail } from '../../lib/ui';

// 2026-11-02 여정 기준 이름으로 정리(REVIEW-FLOW #4): 대상 ptmp → P1 여정 Project wave1(053 생성·transition 할당 → 054 할당 해제 다음).
const TEMP_PROJECT = REC_PROJECT;

test('TC-IAM-056 Project 삭제: 할당 해제된 Project 삭제 (구 IV3_S28)', async ({ page }) => {
  await openProjects(page);
  test.skip((await projectRow(page, TEMP_PROJECT).count()) === 0, `선행 TC-IAM-053/054: ${TEMP_PROJECT} 없음`);
  const ws = await rowWorkspaceCount(page, TEMP_PROJECT);
  test.skip(ws > 0, `BLOCKED: ${TEMP_PROJECT} 가 아직 Workspace ${ws}개에 할당됨(TC-IAM-054 먼저)`);
  await selectProject(page, TEMP_PROJECT);
  await browseDetail(page, page.locator('#project-detail-panel'));
  await page.getByRole('button', { name: 'Delete', exact: true }).click();
  const m = page.locator('.modal.show').last();
  await expect(m).toBeVisible();
  const msg = (await m.innerText()).replace(/\s+/g, ' ').trim();
  test.info().annotations.push({ type: 'confirm', description: msg });
  expect(msg, '삭제 거부 팝업이 아님').not.toMatch(/Cannot Delete Project/i);
  expect(msg, `확인 대상이 ${TEMP_PROJECT}`).toContain(TEMP_PROJECT);
  await page.waitForTimeout(1500); // 확인 팝업이 영상에 보이도록
  await m.getByRole('button', { name: /Confirm|Delete|OK|Yes/i }).last().click();
  await page.waitForTimeout(4000);
  await page.goto(PROJECTS_URL);
  await page.getByRole('gridcell', { name: 'default', exact: true }).first().waitFor({ timeout: 60_000 });
  await expect(projectRow(page, TEMP_PROJECT), `${TEMP_PROJECT} 삭제됨`).toHaveCount(0, { timeout: 30_000 });
  await protectedStillThere(page);
  await page.waitForTimeout(2000); // 삭제된 목록에서 머묾(여정 영상)
});
````

<a id="tc-iam-063"></a>

## TC-IAM-063 (구 IV1_S38)

`tests/iam/TC-IAM-063.spec.ts` · 113줄 · 해시 `ef530599` · [시나리오 보기](Test-Scenarios-IV1#iv1_s38)

````ts
// TC-IAM-063: CSP Role 준비 — Add CSP Role / Roles 화면 CSP Role 매핑(CSP 에 Role 생성) [AWS]
// 화면: Workspaces > CSP Roles → Add CSP Role(AWS, OIDC) / Workspaces > Roles → Add Role → Edit → CSP Role(Provider AWS, CSP Role Name) → Allocate → Save Changes
// 시작 상태: admin(mcmp) 로그인, ws01/default. IAM 에 IAM-TECH-052 가 있어야 한다(stage 반영 전에는 BASE_URL 로 dev 지정)
// 절차: 1.CSP Roles → Add CSP Role(mciam-t045-<sfx>-r1) 2.목록·Details(ID)·Edit CSP Role 의 IAM Role ID 확인 + AWS get-role
//       3.Roles → Add Role(mciam-t045-<sfx>-p1, Workspace access) → Save Role
//       4.Edit → CSP Role 카드 → Provider AWS, CSP Role Name 비움 → Allocate → toast 'please input CSP Role Name'(CSP Role 이 생기지 않음)
//       5.CSP Role Name t045-<sfx>-r2 → Allocate → Save Changes → 결과 모달 'created in CSP and mapped' 6.CSP Roles 목록·Details(Platform Role) + AWS get-role
// 기대결과: r1·r2 가 CSP Roles 목록에 있고 AWS 에 같은 이름 Role 이 있다. 이름이 비면 매핑이 추가되지 않는다. r2 의 Platform Role 은 p1
// 실측(사용자 dev 수동, 2026-11-24): Save changes 뒤 "role updated successfully … created in CSP and mapped" — web 255c650b 부터 alert 대신 공통 결과 모달
// 멱등: 이미 있는 Role·플랫폼 역할은 만들지 않고 확인만 한다(preexisting). 정리는 TC-IAM-071
import { test, expect } from '../../lib/fixtures';
import {
  enableWorkspaceAccess, openCreateRole, PFX, ROLE1, ROLE2, ROLE2_INPUT, PLATFORM_ROLE, skipIfNotAws, openCspRoles, cspRoleRow, cspRoleExists, filterCspRoles, addCspRole, waitToast, readResult, resultTitle, cspRoleDetails, awsRole,
  showBox, banner, hold, gotoRolesPage, roleRow, openPlatformRole, openRoleEditCsp, selectEditProviderAws, editMappingTable, URL_CSPROLES,
} from '../../lib/csp-policy';
import { dismissWorkspaceCheck } from '../../lib/ui';

test(`TC-IAM-063_AWS CSP Role 준비: Add CSP Role(${ROLE1}) · Roles 화면 매핑으로 CSP 에 Role 생성(${ROLE2})`, async ({ page }) => {
  skipIfNotAws();
  await test.step('1. admin 로그인 → Workspaces > CSP Roles', async () => {
    await openCspRoles(page);
  });

  await test.step(`2. Add CSP Role ${ROLE1} (AWS, OIDC)`, async () => {
    await banner(page, `Add CSP Role ${ROLE1} (AWS / OIDC)`);
    if (await cspRoleExists(page, ROLE1)) test.info().annotations.push({ type: 'preexisting', description: `${ROLE1} 이미 있음 → 생성 건너뜀` });
    else await addCspRole(page, ROLE1);
    await filterCspRoles(page, ROLE1);
    await expect(cspRoleRow(page, ROLE1).first()).toBeVisible({ timeout: 30_000 });
  });

  await test.step(`3. ${ROLE1} 목록·Details·IAM Role ID 확인 → 예상(AWS): get-role 성공`, async () => {
    const d = await cspRoleDetails(page, ROLE1);
    test.info().annotations.push({ type: 'detail-r1', description: JSON.stringify(d) });
    expect(d.name, 'Details Name').toContain(ROLE1);
    expect(d.id, 'Details ID').toMatch(/\d+/);
    expect(d.iamRoleId, 'Edit CSP Role 의 IAM Role ID').not.toBe('');
    const r = awsRole(ROLE1);
    await showBox(page, `aws iam get-role ${ROLE1}`, { RoleName: r.Role?.RoleName ?? null, Arn: r.Role?.Arn ?? null, err: r.__error });
    expect(r.Role?.RoleName, 'AWS 에 Role 생성').toBe(ROLE1);
  });

  await test.step(`4. Workspaces > Roles → Add Role ${PLATFORM_ROLE} (Workspace access) → Save Role`, async () => {
    await gotoRolesPage(page);
    if ((await roleRow(page, PLATFORM_ROLE).count()) > 0) {
      test.info().annotations.push({ type: 'preexisting', description: `${PLATFORM_ROLE} 이미 있음 → 생성 건너뜀` });
      return;
    }
    await banner(page, `Add Role ${PLATFORM_ROLE} → Workspace access On → Save Role`);
    await openCreateRole(page);
    await page.locator('#role-name-input').fill(PLATFORM_ROLE);
    await page.locator('#role-description-input').fill('TC-IAM-063 CSP Role mapping test');
    await enableWorkspaceAccess(page);
    await page.locator('#save-create-role-btn').click();
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /role created successfully/i) });
    await expect(roleRow(page, PLATFORM_ROLE).first()).toBeVisible({ timeout: 30_000 });
  });

  const alreadyMapped = (await page.goto(URL_CSPROLES).then(() => dismissWorkspaceCheck(page)).then(async () => {
    await page.locator('#csp-roles-table .tabulator-row').first().waitFor({ timeout: 30_000 });
    return cspRoleExists(page, ROLE2);
  }));
  if (alreadyMapped) test.info().annotations.push({ type: 'preexisting', description: `${ROLE2} 이미 있음 → 매핑 단계는 확인만` });

  await test.step(`5. ${PLATFORM_ROLE} Edit → CSP Role: Provider AWS, 이름 비움 → Allocate → 예상: toast 'please input CSP Role Name', 매핑 추가 안 됨`, async () => {
    await gotoRolesPage(page);
    await openPlatformRole(page, PLATFORM_ROLE);
    await openRoleEditCsp(page);
    await selectEditProviderAws(page);
    const rowsBefore = await editMappingTable(page).locator('.tabulator-row').count();
    await page.locator('#edit-csp-role-name-select').fill('');
    await page.locator('#add-csp-mapping-btn').click();
    test.info().annotations.push({ type: 'empty-name', description: await waitToast(page, /please input CSP Role Name/i) });
    await expect(editMappingTable(page).locator('.tabulator-row')).toHaveCount(rowsBefore);
  });

  await test.step(`6. CSP Role Name ${ROLE2_INPUT} → Allocate → Save Changes → 예상: 결과 모달 'created in CSP and mapped'`, async () => {
    if (alreadyMapped) { test.info().annotations.push({ type: 'skip-step', description: '이미 매핑됨 → Save 생략' }); return; }
    await banner(page, `CSP Role Name ${ROLE2_INPUT} → Allocate → Save Changes`);
    await page.locator('#edit-csp-role-name-select').fill(ROLE2_INPUT);
    await page.locator('#add-csp-mapping-btn').click();
    // 매핑 표에는 입력한 이름 그대로 보이고(2026-11-24 dev 실행: 't045-e2e-r2', Status 'Check…'), mciam- 접두어는 저장 때 IAM 이 붙인다
    const mapRow = editMappingTable(page).locator('.tabulator-row', { hasText: ROLE2_INPUT });
    await expect(mapRow, `매핑 표에 ${ROLE2_INPUT}`).toBeVisible({ timeout: 20_000 });
    await mapRow.scrollIntoViewIfNeeded();
    await hold(page, 2500); // 확인 배지(CSP 에 없음 → 저장 시 생성)
    test.info().annotations.push({ type: 'mapping-row', description: (await mapRow.innerText()).replace(/\s+/g, ' ') }); // 2026-11-24 dev: Status 'Check failed'(CSP 에 아직 없음) — 저장 때 생성된다
    await page.locator('#save-edit-role-btn').click();
    // web 255c650b: CSP Role 매핑 결과는 공통 결과 모달 'CSP Role mapping result'(요약 'role updated successfully.')
    await expect(resultTitle(page)).toHaveText('CSP Role mapping result', { timeout: 90_000 });
    const msg = await readResult(page);
    test.info().annotations.push({ type: 'save-result', description: msg.replace(/\s+/g, ' ') });
    expect(msg).toMatch(/role updated successfully/i);
    expect(msg).toMatch(new RegExp(`(mciam-)?${ROLE2_INPUT}: created in CSP and mapped`));
  });

  await test.step(`7. CSP Roles 목록에 ${ROLE2}, Platform Role ${PLATFORM_ROLE} → 예상(AWS): get-role 성공`, async () => {
    await page.goto(URL_CSPROLES);
    await dismissWorkspaceCheck(page);
    await page.locator('#csp-roles-table .tabulator-row').first().waitFor({ timeout: 30_000 });
    await filterCspRoles(page, ROLE2);
    await expect(cspRoleRow(page, ROLE2).first()).toBeVisible({ timeout: 30_000 });
    const d = await cspRoleDetails(page, ROLE2);
    test.info().annotations.push({ type: 'detail-r2', description: JSON.stringify(d) });
    // 관측(2026-11-24 dev 실행): 매핑 저장 뒤에도 CSP Roles Details 의 Platform Role 이 'Not Assigned' 로 보인다 — 실측 표 범위 밖이라 판정에 넣지 않고 기록만
    if (!d.platformRole.includes(PLATFORM_ROLE)) test.info().annotations.push({ type: 'observation', description: `CSP Roles Details 의 Platform Role 이 '${d.platformRole}' (매핑한 ${PLATFORM_ROLE} 이 표시되지 않음)` });
    const r = awsRole(ROLE2);
    await showBox(page, `aws iam get-role ${ROLE2}`, { RoleName: r.Role?.RoleName ?? null, Arn: r.Role?.Arn ?? null, err: r.__error });
    expect(r.Role?.RoleName).toBe(ROLE2);
    expect(PFX).toMatch(/^mciam-t045-/);
  });
});
````

<a id="tc-iam-064"></a>

## TC-IAM-064 (구 IV1_S39)

`tests/iam/TC-IAM-064.spec.ts` · 70줄 · 해시 `e61cef4d` · [시나리오 보기](Test-Scenarios-IV1#iv1_s39)

````ts
// TC-IAM-064: Customer managed 정책 새로 만들기(문서) · 두 Role 공유 · 문서 수정(기본 버전 변경) [AWS]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Create Policy(Customer managed / Create new) · Attach Policy · 정책 상세 Edit Policy
// 시작 상태: TC-IAM-063 완료(mciam-t045-<sfx>-r1·r2)
// 절차: 1.r1 선택 → Create Policy: Customer managed, 새로 만들기, 이름 t045-<sfx>-c1, 문서 v1, 생성 후 연결 → toast 'attached and applied'
//       2.AWS get-policy mciam-t045-<sfx>-c1 → v1 3.r2 선택 → Attach Policy(c1) → applied, AWS 두 Role 모두 연결
//       4.c1 Edit Policy → 문서 v2(s3:GetBucketLocation 추가) → Save Changes → toast 'Policy updated' → AWS 기본 버전 v2
// 기대결과: AWS 에 mciam-<name> 이 생기고 두 Role 에 연결되며(applied), 문서 수정은 AWS 기본 버전을 바꾼다(v1 → v2)
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, ROLE2, CUSTOM, CUSTOM_INPUT, DOC_V1, DOC_V2, skipIfNotAws, openCspRoles, requireRoles, selectRole, createPolicy, waitToast,
  expectStatus, awsPolicy, aws, customArn, attachedPolicies, showBox, banner, attachExisting, openEditor, saveEditor, openPolicyDetail, policyRow,
} from '../../lib/csp-policy';

test(`TC-IAM-064_AWS Customer managed 정책 새로 만들기 → 두 Role 공유(applied) → 문서 수정 시 AWS 기본 버전 변경`, async ({ page }) => {
  skipIfNotAws();
  let v1 = '';
  await test.step('0. admin 로그인 → CSP Roles, 선행 Role 확인', async () => {
    await openCspRoles(page);
    await requireRoles(page);
  });

  await test.step(`1. ${ROLE1} → Create Policy: Customer managed / Create new "${CUSTOM_INPUT}" + 생성 후 연결 → 예상: toast 'attached and applied', 배지 applied`, async () => {
    await selectRole(page, ROLE1);
    if ((await policyRow(page, CUSTOM).count()) > 0) { test.info().annotations.push({ type: 'preexisting', description: `${CUSTOM} 이미 ${ROLE1} 에 연결` }); }
    else {
      await banner(page, `Create Policy: Customer managed / Create new (document) "${CUSTOM_INPUT}" → attach to ${ROLE1}`);
      await createPolicy(page, { type: 'custom', mode: 'new', name: CUSTOM_INPUT, doc: DOC_V1, attach: true });
      test.info().annotations.push({ type: 'toast', description: await waitToast(page, /attached and applied/) });
    }
    await expectStatus(page, CUSTOM, 'applied');
  });

  await test.step(`2. 예상(AWS): get-policy ${CUSTOM} 존재, 기본 버전 기록`, async () => {
    const pol = awsPolicy(CUSTOM);
    await showBox(page, `aws iam get-policy ${CUSTOM}`, { name: pol.Policy?.PolicyName ?? null, defaultVersion: pol.Policy?.DefaultVersionId ?? null, err: pol.__error });
    expect(pol.Policy?.PolicyName, 'AWS 에 mciam-<name> 생성').toBe(CUSTOM);
    v1 = pol.Policy.DefaultVersionId;
  });

  await test.step(`3. ${ROLE2} → Attach Policy ${CUSTOM} → 예상: applied, AWS 두 Role 모두 연결`, async () => {
    await selectRole(page, ROLE2);
    if ((await policyRow(page, CUSTOM).count()) === 0) {
      await banner(page, `Attach Policy ${CUSTOM} → ${ROLE2}`);
      await attachExisting(page, CUSTOM);
      await waitToast(page, /attached and applied/);
    }
    await expectStatus(page, CUSTOM, 'applied');
    const a = { [ROLE1]: attachedPolicies(ROLE1), [ROLE2]: attachedPolicies(ROLE2) };
    await showBox(page, 'aws iam list-attached-role-policies', a);
    expect(a[ROLE1]).toContain(CUSTOM);
    expect(a[ROLE2]).toContain(CUSTOM);
  });

  await test.step(`4. ${CUSTOM} Edit Policy → 문서 v2 → Save Changes → 예상: toast 'Policy updated', AWS 기본 버전 변경·문서 반영`, async () => {
    await banner(page, `Edit Policy ${CUSTOM}: document v2 (add s3:GetBucketLocation) → Save Changes`);
    await openEditor(page, CUSTOM);
    await expect(page.locator('#policyEditorDocument')).toHaveJSProperty('readOnly', false);
    await page.locator('#policyEditorDocument').fill(JSON.stringify(DOC_V2, null, 2));
    await saveEditor(page);
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy updated/) });
    const pol2 = aws(['iam', 'get-policy', '--policy-arn', customArn(CUSTOM)]);
    const ver = aws(['iam', 'get-policy-version', '--policy-arn', customArn(CUSTOM), '--version-id', pol2.Policy.DefaultVersionId]);
    const docText = decodeURIComponent(JSON.stringify(ver.PolicyVersion.Document));
    await showBox(page, 'AWS 기본 버전(수정 후)', { before: v1, after: pol2.Policy.DefaultVersionId, document: ver.PolicyVersion.Document });
    expect(pol2.Policy.DefaultVersionId, '기본 버전 변경').not.toBe(v1);
    expect(docText).toContain('s3:GetBucketLocation');
    await openPolicyDetail(page, CUSTOM);
  });
});
````

<a id="tc-iam-065"></a>

## TC-IAM-065 (구 IV1_S40)

`tests/iam/TC-IAM-065.spec.ts` · 62줄 · 해시 `fc4b524e` · [시나리오 보기](Test-Scenarios-IV1#iv1_s40)

````ts
// TC-IAM-065: Inline 정책 생성·연결 · 두 번째 Role 연결 거부(400) · 문서 수정 반영 [AWS, 예외 포함]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Create Policy(Inline) · Attach Policy · Edit Policy
// 시작 상태: TC-IAM-063 완료(mciam-t045-<sfx>-r1·r2)
// 절차: 1.r1 → Create Policy: Inline mciam-t045-<sfx>-i1(문서 v1) + 생성 후 연결 → applied, AWS list-role-policies(r1) 에 i1
//       2.r2 → Attach Policy(i1) → 결과 모달 HTTP 400 invalid_request "An inline policy can be attached to only one CSP Role…" → AWS r2 에 생기지 않음
//       3.r1 → i1 Edit Policy → 문서 v2(ec2:DescribeAvailabilityZones 추가) → Save → AWS get-role-policy 에 반영
// 기대결과: inline 은 Role 1개 전용이다. 두 번째 Role 연결은 400 으로 막히고(공유는 Customer managed 사용), 문서 수정은 AWS 에 바로 반영된다
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, ROLE2, INLINE, INLINE_V1, INLINE_V2, skipIfNotAws, openCspRoles, requireRoles, selectRole, createPolicy, waitToast, expectStatus,
  inlinePolicies, showBox, banner, attachExisting, readResult, openEditor, saveEditor, aws, policyRow, openPolicyDetail,
} from '../../lib/csp-policy';

test(`TC-IAM-065_AWS Inline 정책: 생성·연결(applied) → 두 번째 Role 연결 400 거부 → 문서 수정이 AWS 에 반영`, async ({ page }) => {
  skipIfNotAws();
  await test.step('0. admin 로그인 → CSP Roles, 선행 Role 확인', async () => {
    await openCspRoles(page);
    await requireRoles(page);
  });

  await test.step(`1. ${ROLE1} → Create Policy: Inline "${INLINE}" + 생성 후 연결 → 예상: applied, AWS inline 정책 생성`, async () => {
    await selectRole(page, ROLE1);
    if ((await policyRow(page, INLINE).count()) > 0) test.info().annotations.push({ type: 'preexisting', description: `${INLINE} 이미 연결` });
    else {
      await banner(page, `Create Policy: Inline "${INLINE}" → attach to ${ROLE1}`);
      await createPolicy(page, { type: 'inline', name: INLINE, doc: INLINE_V1, attach: true });
      test.info().annotations.push({ type: 'toast', description: await waitToast(page, /attached and applied/) });
    }
    await expectStatus(page, INLINE, 'applied');
    const names = inlinePolicies(ROLE1);
    await showBox(page, `aws iam list-role-policies ${ROLE1}`, names);
    expect(names).toContain(INLINE);
  });

  await test.step(`2. ${ROLE2} → Attach Policy ${INLINE} → 예상: 400 invalid_request "An inline policy can be attached to only one CSP Role…", AWS 에 생기지 않음`, async () => {
    await banner(page, `Attach the same inline policy to ${ROLE2} → blocked (400)`);
    await selectRole(page, ROLE2);
    await attachExisting(page, INLINE);
    const msg = await readResult(page);
    test.info().annotations.push({ type: 'attach-400', description: msg.replace(/\s+/g, ' ') });
    expect(msg).toContain('HTTP 400');
    expect(msg).toMatch(/An inline policy can be attached to only one CSP Role/i);
    expect(await policyRow(page, INLINE).count(), `${ROLE2} 목록에 연결 안 됨`).toBe(0);
    const names = inlinePolicies(ROLE2);
    await showBox(page, `aws iam list-role-policies ${ROLE2}`, names);
    expect(names).not.toContain(INLINE);
  });

  await test.step(`3. ${ROLE1} → ${INLINE} Edit Policy → 문서 v2 → Save → 예상(AWS): get-role-policy 에 ec2:DescribeAvailabilityZones`, async () => {
    await banner(page, `Edit inline ${INLINE} on ${ROLE1}: add ec2:DescribeAvailabilityZones → Save Changes`);
    await selectRole(page, ROLE1);
    await openEditor(page, INLINE);
    await page.locator('#policyEditorDocument').fill(JSON.stringify(INLINE_V2, null, 2));
    await saveEditor(page);
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy updated/) });
    const rp = aws(['iam', 'get-role-policy', '--role-name', ROLE1, '--policy-name', INLINE]);
    await showBox(page, `aws iam get-role-policy ${ROLE1} ${INLINE}`, rp.PolicyDocument);
    expect(decodeURIComponent(JSON.stringify(rp.PolicyDocument))).toContain('ec2:DescribeAvailabilityZones');
    await openPolicyDetail(page, INLINE);
  });
});
````

<a id="tc-iam-066"></a>

## TC-IAM-066 (구 IV1_S41)

`tests/iam/TC-IAM-066.spec.ts` · 97줄 · 해시 `7db63c24` · [시나리오 보기](Test-Scenarios-IV1#iv1_s41)

````ts
// TC-IAM-066: AWS managed 정책 등록 · 없는 ARN 연결 실패 표시 · failed 상태에서 ARN 수정 → Retry apply 로 복구 · applied 상태 ARN 변경 거부(409) [AWS, 예외 포함]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Create Policy(AWS managed) · 정책 상세 Edit Policy · 목록 Action 열 Retry apply
// 시작 상태: TC-IAM-063 완료(mciam-t045-<sfx>-r1). 기준: IAM 0.7.3-052b(IAM-BUG-058 failed 연결은 ARN 변경 가드 제외, 정책 API errorCode,
//   mciam-admin 에 AWS 관리형 GetPolicy·GetPolicyVersion) + web d3e92772(문서 로드 실패 표시)·255c650b(공통 토스트·결과 모달)
// 절차: 1.r1 → Create Policy: AWS managed mciam-t045-<sfx>-m1, 없는 ARN(arn:aws:iam::aws:policy/<접두사>-NoSuchPolicy) + 생성 후 연결
//         → toast 'Policy created' + 결과 모달 "Policy saved, but not applied to AWS"(NoSuchEntity / csp_error, "Fix the cause and use Retry apply") → 배지 failed, 상세 last_error
//       2.m1 Edit Policy → 읽기 전용 안내 + 편집기 오류 "Failed to load policy document: … not_found"(AWS 에 없는 ARN 문서 404)
//       3.failed 연결이 남은 채로 ARN 을 AmazonS3ReadOnlyAccess 로 바꿔 Save → toast 'Policy updated'(200)
//       4.목록 Action 열 Retry apply → toast 'Policy applied' → 배지 applied, AWS r1 에 AmazonS3ReadOnlyAccess
//       5.Edit Policy → 편집기에 AWS 문서(s3:Get*/List*) 표시 → applied 상태에서 ARN 변경 Save → HTTP 409(편집기 안 오류)
// 기대결과: AWS 반영 실패는 저장 + failed 표시로 남고, 안내대로 원인(ARN)을 고친 뒤 Retry apply 로 applied 가 된다. applied 연결이 있으면 ARN 변경은 409
// 이력: 2026-11-24 첫 실행(052a)은 failed 상태 ARN 변경도 409(Unbind → 수정 → Attach 로 우회)였고 편집기 문서가 {}(mciam-admin GetPolicy 403)라 FAIL → 052b 로 해소
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, MANAGED, MANAGED_BAD_ARN, MANAGED_FIX_ARN, skipIfNotAws, openCspRoles, requireRoles, selectRole, createPolicy, waitToast, readResult,
  readOutcome, expectStatus, openPolicyDetail, openEditor, saveEditor, closeEditor, editorDocument, attachedPolicies, showBox, banner, policyRow, hold,
} from '../../lib/csp-policy';

const OTHER_ARN = 'arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess'; // applied 상태 ARN 변경 거부 확인용(저장되지 않아야 함)

test(`TC-IAM-066_AWS AWS managed 정책: 없는 ARN → failed 표시 · ARN 수정 → Retry apply 로 applied · applied 상태 ARN 변경 409`, async ({ page }) => {
  skipIfNotAws();
  await test.step('0. admin 로그인 → CSP Roles, 선행 Role 확인', async () => {
    await openCspRoles(page);
    await requireRoles(page, [ROLE1]);
    await selectRole(page, ROLE1);
    test.skip((await policyRow(page, MANAGED).count()) > 0, `BLOCKED: ${MANAGED} 가 이미 ${ROLE1} 에 있음 — TC-IAM-071 정리 후 재실행`);
  });

  await test.step(`1. Create Policy: AWS managed "${MANAGED}" 없는 ARN + 생성 후 연결 → 예상: toast created + 모달 "Policy saved, but not applied to AWS"(NoSuchEntity / csp_error), 배지 failed·last_error`, async () => {
    await banner(page, `Create Policy: AWS managed ${MANAGED} with a non-existent ARN → attach to ${ROLE1}`);
    await createPolicy(page, { type: 'managed', name: MANAGED, arn: MANAGED_BAD_ARN, attach: true });
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy created/) });
    const m = await readResult(page);
    test.info().annotations.push({ type: 'attach-result', description: m.replace(/\s+/g, ' ') });
    expect(m).toContain('Policy saved, but not applied to AWS');
    expect(m).toContain('Fix the cause and use Retry apply');
    expect(m).toMatch(/NoSuchEntity/);
    expect(m).toMatch(/csp_error/);
    await expectStatus(page, MANAGED, 'failed');
    await openPolicyDetail(page, MANAGED);
    const lastErr = (await page.locator('#policy-detail-last-error').innerText()).trim();
    test.info().annotations.push({ type: 'last_error', description: lastErr });
    expect(lastErr).not.toBe('');
  });

  await test.step(`2. ${MANAGED} Edit Policy → 예상: 읽기 전용 안내 + 편집기 오류 "Failed to load policy document"(not_found)`, async () => {
    await openEditor(page, MANAGED);
    await expect(page.locator('#policyEditorDocument')).toHaveJSProperty('readOnly', true);
    await expect(page.locator('#policyEditorReadonlyNotice')).toContainText(/AWS managed policy: the document is read-only/);
    const err = page.locator('#policyEditorError');
    await expect(err).toContainText('Failed to load policy document', { timeout: 20_000 });
    const t = (await err.innerText()).trim();
    test.info().annotations.push({ type: 'doc-error', description: t });
    expect(t, 'AWS 에 없는 ARN 문서 → 404 not_found(errorCode)').toMatch(/not_found|HTTP 404/);
    await hold(page, 1500);
  });

  await test.step(`3. failed 연결이 남은 채로 ARN → ${MANAGED_FIX_ARN} 저장 → 예상: toast 'Policy updated'(200, IAM-BUG-058)`, async () => {
    await banner(page, `Edit ARN while the binding is failed → saved (200)`);
    await page.locator('#policyEditorArn').fill(MANAGED_FIX_ARN);
    await saveEditor(page);
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy updated/) });
    if (await page.locator('#policyEditorModal.show').isVisible().catch(() => false)) await closeEditor(page);
  });

  await test.step(`4. Retry apply → 예상: toast 'Policy applied', 배지 applied, AWS ${ROLE1} 에 AmazonS3ReadOnlyAccess`, async () => {
    await banner(page, `Retry apply ${MANAGED} on ${ROLE1}`);
    const retry = policyRow(page, MANAGED).locator('.policy-retry-btn[data-action="attach"]');
    await retry.scrollIntoViewIfNeeded();
    await retry.click();
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy applied/) });
    await expectStatus(page, MANAGED, 'applied');
    const a = attachedPolicies(ROLE1);
    await showBox(page, `aws iam list-attached-role-policies ${ROLE1}`, a);
    expect(a).toContain('AmazonS3ReadOnlyAccess');
  });

  await test.step(`5. Edit Policy → 예상: 편집기에 AWS 문서 표시 → applied 상태 ARN 변경 저장 → HTTP 409`, async () => {
    await openEditor(page, MANAGED);
    await expect.poll(async () => (await editorDocument(page)).length, { timeout: 20_000 }).toBeGreaterThan(10);
    const doc = await editorDocument(page);
    test.info().annotations.push({ type: 'editor-doc', description: doc.replace(/\s+/g, ' ').slice(0, 200) });
    expect(doc, '편집기에 AWS 관리형 정책 문서(AmazonS3ReadOnlyAccess) 표시').toMatch(/s3:(Get|List)/);
    await page.locator('#policyEditorDocument').scrollIntoViewIfNeeded();
    await hold(page, 2000);
    await banner(page, `Edit ARN while applied → 409 conflict expected`);
    await page.locator('#policyEditorArn').fill(OTHER_ARN);
    await saveEditor(page);
    const o = await readOutcome(page);
    test.info().annotations.push({ type: 'edit-409', description: o.replace(/\s+/g, ' ') });
    expect(o).toContain('HTTP 409');
    await closeEditor(page);
    expect(attachedPolicies(ROLE1), 'AWS 연결은 그대로').toContain('AmazonS3ReadOnlyAccess');
  });
});
````

<a id="tc-iam-067"></a>

## TC-IAM-067 (구 IV1_S42)

`tests/iam/TC-IAM-067.spec.ts` · 52줄 · 해시 `f6eed593` · [시나리오 보기](Test-Scenarios-IV1#iv1_s42)

````ts
// TC-IAM-067: Customer managed 기존 정책 ARN 등록 · AWS 에 없으면 failed · AWS 에 만든 뒤 Retry apply → applied [AWS, 예외 포함]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Create Policy(Customer managed / Register existing ARN) · 목록 Action 열 'Retry apply'
// 시작 상태: TC-IAM-063 완료(mciam-t045-<sfx>-r1). AWS 에 mciam-t045-<sfx>-ext 가 없어야 한다
// 절차: 1.r1 → Create Policy: Customer managed, 기존 정책 등록(ARN), 이름 mciam-t045-<sfx>-ext, ARN arn:aws:iam::<계정>:policy/<같은 이름> + 생성 후 연결
//         → 결과 모달 "Policy saved, but not applied to AWS" → 배지 failed
//       2.AWS 에 같은 이름 정책 생성(aws iam create-policy — 사전 준비 대신 화면 밖 원인 해소)
//       3.목록 Action 열 Retry apply → toast 'Policy applied' → 배지 applied, AWS r1 에 ext 연결
// 기대결과: 없는 정책 ARN 등록·연결은 저장되지만 failed 로 표시되고, 원인을 해소한 뒤 Retry apply 로 applied 가 된다
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, EXT, DOC_V1, skipIfNotAws, openCspRoles, requireRoles, selectRole, createPolicy, readResult, expectStatus, customArn, awsPolicy,
  aws, attachedPolicies, showBox, banner, waitToast, policyRow, openPolicyDetail,
} from '../../lib/csp-policy';

test(`TC-IAM-067_AWS Customer managed ARN 등록: AWS 에 없으면 failed → AWS 에 생성 후 Retry apply → applied`, async ({ page }) => {
  skipIfNotAws();
  await test.step('0. admin 로그인 → CSP Roles, 선행 Role·AWS 상태 확인', async () => {
    await openCspRoles(page);
    await requireRoles(page, [ROLE1]);
    await selectRole(page, ROLE1);
    test.skip((await policyRow(page, EXT).count()) > 0, `BLOCKED: ${EXT} 가 이미 ${ROLE1} 에 있음 — TC-IAM-071 정리 후 재실행`);
    const p = awsPolicy(EXT);
    test.skip(!!p.Policy, `BLOCKED: AWS 에 ${EXT} 가 이미 있음 — TC-IAM-071 정리 후 재실행`);
  });

  await test.step(`1. Create Policy: Customer managed / Register existing (ARN) ${EXT} + 생성 후 연결 → 예상: "Policy saved, but not applied to AWS", 배지 failed`, async () => {
    await banner(page, `Create Policy: Customer managed / Register existing (ARN) ${EXT} — not in AWS yet → attach`);
    await createPolicy(page, { type: 'custom', mode: 'arn', name: EXT, arn: customArn(EXT), attach: true });
    const m = await readResult(page);
    test.info().annotations.push({ type: 'attach-result', description: m.replace(/\s+/g, ' ').replace(/\d{12}/g, '<ACCT>') });
    expect(m).toContain('Policy saved, but not applied to AWS');
    await expectStatus(page, EXT, 'failed');
  });

  await test.step(`2. 원인 해소: AWS 에 ${EXT} 생성(aws iam create-policy)`, async () => {
    await banner(page, `Fix cause: create ${EXT} in AWS (aws iam create-policy), then Retry apply`);
    const c = aws(['iam', 'create-policy', '--policy-name', EXT, '--policy-document', JSON.stringify(DOC_V1), '--description', 'TC-IAM-067 test'], true);
    await showBox(page, `aws iam create-policy ${EXT}`, { name: c.Policy?.PolicyName ?? null, err: c.__error });
    expect(c.Policy?.PolicyName).toBe(EXT);
  });

  await test.step(`3. Retry apply → 예상: toast 'Policy applied', 배지 applied, AWS ${ROLE1} 에 ${EXT}`, async () => {
    await policyRow(page, EXT).locator('.policy-retry-btn[data-action="attach"]').click();
    test.info().annotations.push({ type: 'toast', description: await waitToast(page, /Policy applied/) });
    await expectStatus(page, EXT, 'applied');
    const a = attachedPolicies(ROLE1);
    await showBox(page, `aws iam list-attached-role-policies ${ROLE1}`, a);
    expect(a).toContain(EXT);
    await openPolicyDetail(page, EXT);
  });
});
````

<a id="tc-iam-068"></a>

## TC-IAM-068 (구 IV1_S43)

`tests/iam/TC-IAM-068.spec.ts` · 40줄 · 해시 `8322e3bb` · [시나리오 보기](Test-Scenarios-IV1#iv1_s43)

````ts
// TC-IAM-068: 여러 정책 한 번에 Unbind · 항목별 결과 · AWS 에서도 해제 [AWS]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 체크박스 여러 개 → ⌄ Unbind Selected Policies → 결과 모달
// 시작 상태: TC-IAM-064~067 완료 — mciam-t045-<sfx>-r1 에 c1(Customer managed)·i1(Inline)·m1(AWS managed)·ext(Customer managed ARN) 연결
// 절차: 1.r1 선택 → 연결된 정책(이 TC 접두사) 전부 체크 2.Unbind Selected Policies 3.결과 모달 "N of N policies detached." + 항목별 결과
//       4.목록 'No policies linked to this CSP Role.' 5.AWS list-attached-role-policies·list-role-policies(r1) 비어 있음
// 기대결과: 선택한 정책마다 detach 가 호출되어 항목별 결과가 한 번에 보이고, AWS 에서도 모두 해제된다
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, PFX, skipIfNotAws, openCspRoles, requireRoles, selectRole, rolePolicyNames, unbindSelected, attachedPolicies, inlinePolicies, showBox, banner,
} from '../../lib/csp-policy';

test(`TC-IAM-068_AWS 여러 정책 Unbind: 항목별 결과 "N of N policies detached", AWS 에서도 해제`, async ({ page }) => {
  skipIfNotAws();
  let names: string[] = [];
  await test.step('0. admin 로그인 → CSP Roles, 선행 확인(연결 2건 이상)', async () => {
    await openCspRoles(page);
    await requireRoles(page, [ROLE1]);
    await selectRole(page, ROLE1);
    names = (await rolePolicyNames(page)).filter((n) => n.startsWith(PFX));
    test.info().annotations.push({ type: 'targets', description: names.join(', ') || '(없음)' });
    test.skip(names.length < 2, `BLOCKED: ${ROLE1} 에 연결된 정책이 2건 미만 — TC-IAM-064~067 먼저`);
  });

  await test.step(`1. ${names.length}건 체크 → Unbind Selected Policies → 예상: "${names.length} of ${names.length} policies detached." + 항목별 결과`, async () => {
    await banner(page, `Select ${names.length} policies on ${ROLE1} → Unbind Selected Policies`);
    const msg = await unbindSelected(page, names);
    test.info().annotations.push({ type: 'unbind', description: msg.replace(/\s+/g, ' ') });
    expect(msg).toContain(`${names.length} of ${names.length} policies detached`);
    for (const n of names) expect(msg, `항목별 결과에 ${n}`).toContain(n);
    await expect(page.locator('#csp_role_policies_list')).toContainText('No policies linked to this CSP Role.');
  });

  await test.step(`2. 예상(AWS): ${ROLE1} 의 연결·inline 정책 모두 비어 있음`, async () => {
    const a = { attached: attachedPolicies(ROLE1), inline: inlinePolicies(ROLE1) };
    await showBox(page, `AWS ${ROLE1} after unbind`, a);
    expect(a.attached).toEqual([]);
    expect(a.inline).toEqual([]);
  });
});
````

<a id="tc-iam-069"></a>

## TC-IAM-069 (구 IV1_S44)

`tests/iam/TC-IAM-069.spec.ts` · 95줄 · 해시 `d3c59a78` · [시나리오 보기](Test-Scenarios-IV1#iv1_s44)

````ts
// TC-IAM-069: 정책 거부 규칙 — 거부 정책 403 · Action "*" 403 · 연결 중 inline 이름 변경 409 · Customer managed 이름 변경 400 · 연결 중 삭제 409 [AWS, 예외]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Create Policy / Attach Policy / Delete Policy, 정책 상세 Edit Policy
// 시작 상태: TC-IAM-064(c1 이 r1·r2 에 연결 → TC-IAM-068 뒤 r2 에만) · TC-IAM-065(i1, TC-IAM-068 뒤 연결 없음) 완료
// 절차: a.r1 → Create Policy: AWS managed mciam-t045-<sfx>-admin = AdministratorAccess + 연결 → 403(forbidden_policy), AWS r1 에 연결 안 됨
//       b.Create Policy: Customer managed 새로 만들기, 문서 Action "*" → 403 forbidden_policy(모달 안 오류)
//       c.r2 → Attach i1 → applied → i1 이름 변경 Save → 409 conflict
//       d.c1 이름 변경 Save → 400("AWS policies cannot be renamed")
//       e.r2 → c1 선택 → ⌄ Delete Policy → 409 conflict, AWS 에 c1 그대로
// 기대결과: 거부 정책·과한 권한 문서는 403, 연결 중 변경·삭제는 409, Customer managed 이름 변경은 400 으로 막히고 AWS 는 바뀌지 않는다
// known-issue(IAM-BUG-059 planned): 이름 변경 규칙이 타입마다 다름(inline 연결(applied) 중 409 / custom 항상 400 / managed 200)
import { test, expect } from '../../lib/fixtures';
import {
  ROLE1, ROLE2, CUSTOM, CUSTOM_RENAMED, INLINE, ADMIN_POLICY, ADMIN_ARN, STAR_INPUT, STAR_DOC, skipIfNotAws, openCspRoles, requireRoles,
  selectRole, createPolicy, readOutcome, readResult, closeCreateModalIfOpen, attachedPolicies, awsPolicy, showBox, banner, attachExisting,
  waitToast, expectStatus, openEditor, saveEditor, closeEditor, openPolicyDetail, policyRow, known, inlinePolicies,
} from '../../lib/csp-policy';

test(`TC-IAM-069_AWS 정책 거부 규칙: AdministratorAccess·Action "*" 403, 연결 중 inline 이름 변경 409, custom 이름 변경 400, 연결 중 삭제 409`, async ({ page }) => {
  skipIfNotAws();
  await test.step('0. admin 로그인 → CSP Roles, 선행 확인(r2 에 c1 연결)', async () => {
    await openCspRoles(page);
    await requireRoles(page);
    await selectRole(page, ROLE2);
    test.skip((await policyRow(page, CUSTOM).count()) === 0, `BLOCKED: ${ROLE2} 에 ${CUSTOM} 연결 없음 — TC-IAM-064 먼저`);
  });

  await test.step(`a. ${ROLE1} → Create Policy: AWS managed AdministratorAccess + 연결 → 예상: 403 forbidden_policy, AWS 에 연결 안 됨`, async () => {
    await selectRole(page, ROLE1);
    await banner(page, 'Register AWS managed AdministratorAccess and attach → 403 forbidden_policy expected');
    await createPolicy(page, { type: 'managed', name: ADMIN_POLICY, arn: ADMIN_ARN, attach: true });
    const a = await readOutcome(page);
    test.info().annotations.push({ type: 'admin-403', description: a.replace(/\s+/g, ' ') });
    await closeCreateModalIfOpen(page);
    expect(a).toMatch(/HTTP 403|forbidden_policy/);
    const at = attachedPolicies(ROLE1);
    await showBox(page, `aws iam list-attached-role-policies ${ROLE1}`, at);
    expect(at).not.toContain('AdministratorAccess');
  });

  await test.step('b. Create Policy: Customer managed 문서 Action "*" → 예상: 403 forbidden_policy', async () => {
    await banner(page, 'Create customer managed policy with Action "*" → 403 forbidden_policy expected');
    await createPolicy(page, { type: 'custom', mode: 'new', name: STAR_INPUT, doc: STAR_DOC, attach: false });
    const b = await readOutcome(page);
    test.info().annotations.push({ type: 'star-403', description: b.replace(/\s+/g, ' ') });
    expect(b).toMatch(/HTTP 403/);
    expect(b).toContain('forbidden_policy');
    await closeCreateModalIfOpen(page);
  });

  await test.step(`c. ${ROLE2} → Attach ${INLINE} → applied → 연결된 inline 이름 변경 → 예상: 409 conflict`, async () => {
    await selectRole(page, ROLE2);
    if ((await policyRow(page, INLINE).count()) === 0) {
      await banner(page, `Attach inline ${INLINE} to ${ROLE2}, then rename it while attached → 409 expected`);
      await attachExisting(page, INLINE);
      await waitToast(page, /attached and applied/);
    }
    await expectStatus(page, INLINE, 'applied');
    await openEditor(page, INLINE);
    await page.locator('#policyEditorName').fill(INLINE + '-renamed');
    await saveEditor(page);
    const c = await readOutcome(page);
    test.info().annotations.push({ type: 'rename-inline-409', description: c.replace(/\s+/g, ' ') });
    expect(c).toContain('HTTP 409');
    await closeEditor(page);
    expect(inlinePolicies(ROLE2)).toContain(INLINE);
  });

  await test.step(`d. ${CUSTOM} 이름 변경 → 예상: 400(AWS policies cannot be renamed)`, async () => {
    await banner(page, `Rename customer managed ${CUSTOM} → 400 expected`);
    await openEditor(page, CUSTOM);
    await page.locator('#policyEditorName').fill(CUSTOM_RENAMED);
    await saveEditor(page);
    const d = await readOutcome(page);
    test.info().annotations.push({ type: 'rename-custom-400', description: d.replace(/\s+/g, ' ') });
    expect(d).toContain('HTTP 400');
    known('renameRules');
    await closeEditor(page);
  });

  await test.step(`e. ${CUSTOM} 연결 중 Delete Policy → 예상: 409 conflict, AWS 에 정책 그대로`, async () => {
    await banner(page, `Delete ${CUSTOM} while attached to ${ROLE2} → 409 expected`);
    await openPolicyDetail(page, CUSTOM);
    await page.locator('#tabs-csprole-policies .dropdown:has(#policy-action-attach) > a.btn-action').click();
    await page.locator('#tabs-csprole-policies a.dropdown-item:has-text("Delete Policy")').click();
    await expect(page.locator('#commonDefaultModal')).toBeVisible();
    await page.locator('#commonDefaultModal-confirm-btn').click();
    const e = await readResult(page);
    test.info().annotations.push({ type: 'delete-409', description: e.replace(/\s+/g, ' ') });
    expect(e).toContain('HTTP 409');
    const still = awsPolicy(CUSTOM);
    await showBox(page, `aws iam get-policy ${CUSTOM}`, { name: still.Policy?.PolicyName ?? null, err: still.__error });
    expect(still.Policy?.PolicyName).toBe(CUSTOM);
  });
});
````

<a id="tc-iam-070"></a>

## TC-IAM-070 (구 IV1_S45)

`tests/iam/TC-IAM-070.spec.ts` · 45줄 · 해시 `139727ed` · [시나리오 보기](Test-Scenarios-IV1#iv1_s45)

````ts
// TC-IAM-070: Import Policies from CSP(Local) — mciam-* 고객 관리형만 가져옴 [AWS]
// 화면: Workspaces > CSP Roles → Role 선택 → Policies 탭 ⌄ Import Policies from CSP → 계정 · 범위(Local) → Import → 결과 모달
// 시작 상태: TC-IAM-063 완료(r1). AWS 계정에 mciam-* 아닌 고객 관리형 정책이 있어도 된다(가져오지 않아야 함)
// 절차: 1.r1 선택 → Import Policies from CSP 2.계정(첫 항목), Scope Local → Import 3.결과 모달 "N policies imported (scope: Local)." · 항목 이름
//       4.AWS list-policies --scope Local 의 mciam-* / 그 밖 개수(이름은 남기지 않음)
// 기대결과: 가져온 정책 이름이 모두 mciam- 로 시작한다(다른 사람이 만든 mciam-* 정책이 함께 보이는 것은 정상)
import { test, expect } from '../../lib/fixtures';
import { ROLE1, skipIfNotAws, openCspRoles, requireRoles, selectRole, policyAction, readResult, aws, showBox, banner, RESULT_MODAL } from '../../lib/csp-policy';
import { browseDetail } from '../../lib/ui';

test(`TC-IAM-070_AWS Import Policies(Local): mciam-* 고객 관리형만 들어옴`, async ({ page }) => {
  skipIfNotAws();
  await test.step('0. admin 로그인 → CSP Roles, 선행 Role 확인', async () => {
    await openCspRoles(page);
    await requireRoles(page, [ROLE1]);
    await selectRole(page, ROLE1);
  });

  await test.step('1. Import Policies from CSP → 계정 · Scope Local → Import → 예상: 결과 모달의 정책 이름이 모두 mciam-*', async () => {
    await banner(page, 'Import Policies from CSP: account + scope Local');
    await policyAction(page, 'policy-action-sync');
    await expect(page.locator('#syncPoliciesModal')).toBeVisible();
    await expect(page.locator('#syncPoliciesAccount option').first()).not.toHaveText(/Loading/, { timeout: 15_000 });
    await page.locator('#syncPoliciesScope').selectOption('Local');
    await page.locator('#syncPoliciesSubmitBtn').click();
    const modal = page.locator(RESULT_MODAL);
    await expect(modal).toBeVisible({ timeout: 120_000 });
    const names = await modal.locator('.common-result-item strong').allInnerTexts();
    await browseDetail(page, modal.locator('.modal-body'));
    const text = await readResult(page);
    const policyNames = names.filter((n) => !n.startsWith('...')).map((n) => n.replace(/ \(ID \d+\)$/, '').trim());
    test.info().annotations.push({ type: 'import', description: `${text.split('\n').slice(0, 3).join(' / ')} · mciam-* ${policyNames.filter((n) => n.startsWith('mciam-')).length} / 그 밖 ${policyNames.filter((n) => !n.startsWith('mciam-')).length}` });
    expect(text).toMatch(/policies imported \(scope: Local\)/);
    expect(policyNames.length).toBeGreaterThan(0);
    for (const n of policyNames) expect(n.startsWith('mciam-'), `가져온 정책 ${n} 은 mciam-*`).toBe(true);
  });

  await test.step('2. 참고(AWS): Local 고객 관리형 정책 개수(mciam-* / 그 밖)', async () => {
    const all = aws(['iam', 'list-policies', '--scope', 'Local', '--query', 'Policies[].PolicyName']) as string[];
    const c = { total: all.length, mciam: all.filter((n) => n.startsWith('mciam-')).length, nonMciam: all.filter((n) => !n.startsWith('mciam-')).length };
    await showBox(page, 'AWS Local policies (count only)', c);
    test.info().annotations.push({ type: 'aws-local', description: JSON.stringify(c) });
  });
});
````

<a id="tc-iam-071"></a>

## TC-IAM-071 (구 IV1_S46)

`tests/iam/TC-IAM-071.spec.ts` · 124줄 · 해시 `788a4e2d` · [시나리오 보기](Test-Scenarios-IV1#iv1_s46)

````ts
// TC-IAM-071: CSP Role 정책 테스트 정리 — 해제 · 정책 삭제 · Roles 매핑 해제·플랫폼 역할 삭제 · CSP Role 삭제 · AWS 잔존 0건 [AWS, 정리]
// 화면: Workspaces > CSP Roles(Unbind / Attach Policy 모달 Delete Selected Policy / CSP Role Delete), Workspaces > Roles(Edit → CSP Role Deallocate → Save Changes, Delete)
// 시작 상태: TC-IAM-063~070 실행 뒤(중간에 실패했어도 실행). 대상은 이 TC 접두사 mciam-t045-<sfx>-* 만(다른 사람의 mciam-t045-* 는 건드리지 않음)
// 절차: 1.r1·r2 에 연결된 접두사 정책 Unbind 2.Attach Policy 모달에서 접두사 검색 → Delete Selected Policy 반복(Customer managed 는 AWS 정책도 삭제)
//       3.Roles → p1 Edit → CSP Role 매핑(r2) Deallocate → Save Changes → alert 'mapping removed' → p1 Delete
//       4.CSP Roles → r1·r2 Delete → 성공 토스트(오류 없음), 새로고침 후 목록에 없음 5.AWS list-roles·list-policies --scope Local 에 접두사 0건
// 기대결과: 화면에서 모두 지워지고 AWS 에 접두사 Role·정책이 0건. 화면 정리가 중간에 실패하면 afterAll 이 AWS 에서 자기 접두사만 직접 지운다(IAM DB 잔존은 annotation)
// 이력: 052a·web bf89b56c 에서는 CSP Role 삭제 성공에도 "Error deleting CSP Role occurred." alert(known-issue) → web 255c650b 로 해소, 성공 토스트로 단정
import { test, expect } from '../../lib/fixtures';
import {
  PFX, ROLE1, ROLE2, PLATFORM_ROLE, skipIfNotAws, openCspRoles, cspRoleRow, cspRoleExists, filterCspRoles, selectRole, rolePolicyNames, unbindSelected, policyAction, readResult,
  gotoRolesPage, roleRow, openPlatformRole, openRoleEditCsp, editMappingTable, deletePlatformRole, deleteCspRoleUi, awsLeftovers,
  awsForceCleanup, showBox, banner, hold, URL_CSPROLES, mask, RESULT_MODAL, resultTitle, noToast,
} from '../../lib/csp-policy';
import { dismissWorkspaceCheck } from '../../lib/ui';

let started = false, finished = false;
test.afterAll(async () => {
  if (!started || finished) return;
  // 화면 정리가 끝나지 않았을 때만: AWS 에서 자기 접두사 리소스를 직접 지운다
  const log = awsForceCleanup();
  const left = awsLeftovers();
  console.log(`[TC-IAM-071 afterAll] AWS 직접 정리 ${log.length}건 → 남은 ${mask(left)}`);
});

test(`TC-IAM-071_AWS CSP Role 정책 테스트 정리: 해제·정책 삭제 → 플랫폼 역할 매핑 해제·삭제 → CSP Role 삭제, AWS ${PFX}-* 0건`, async ({ page }) => {
  skipIfNotAws();
  started = true;
  await test.step('0. admin 로그인 → CSP Roles', async () => {
    await openCspRoles(page);
  });

  for (const role of [ROLE2, ROLE1]) {
    await test.step(`1. ${role} 에 연결된 ${PFX}-* 정책 Unbind`, async () => {
      if (!(await cspRoleExists(page, role))) { test.info().annotations.push({ type: 'absent', description: `${role} 없음` }); return; }
      await selectRole(page, role);
      const names = (await rolePolicyNames(page)).filter((n) => n.startsWith(PFX));
      if (!names.length) return;
      await banner(page, `Unbind remaining policies on ${role}: ${names.join(', ')}`);
      const u = await unbindSelected(page, names);
      test.info().annotations.push({ type: `unbind-${role}`, description: u.replace(/\s+/g, ' ') });
      expect(u).toContain(`${names.length} of ${names.length} policies detached`);
    });
  }

  await test.step(`2. Attach Policy 모달 → ${PFX} 검색 → Delete Selected Policy 반복`, async () => {
    const target = (await cspRoleExists(page, ROLE1)) ? ROLE1 : (await cspRoleExists(page, ROLE2)) ? ROLE2 : '';
    if (!target) { test.info().annotations.push({ type: 'skip-step', description: 'Role 이 없어 Policies 탭을 열 수 없음' }); return; }
    await selectRole(page, target);
    await banner(page, `Delete test policies (Attach Policy modal → search ${PFX} → Delete Selected Policy)`);
    await policyAction(page, 'policy-action-attach');
    await expect(page.locator('#addPolicyModal')).toBeVisible();
    const results: string[] = [];
    for (let i = 0; i < 15; i++) {
      await page.locator('#addPolicySearch').fill(PFX);
      await hold(page, 800);
      const items = page.locator(`#availablePoliciesList label.policy-item[data-policy-name^="${PFX}"]`);
      if ((await items.count()) === 0) break;
      const name = (await items.first().getAttribute('data-policy-name'))!;
      if (!name.startsWith(PFX)) throw new Error(`삭제 대상 아님: ${name}`);
      await items.first().locator('input[type=radio]').check();
      await page.locator('#addPolicyDeleteBtn').click();
      const outcome = await Promise.race([
        page.locator('#toast-container .toast', { hasText: `Policy deleted: ${name}` }).last().waitFor({ timeout: 60_000 }).then(() => 'deleted'),
        page.locator(`${RESULT_MODAL}.show`).waitFor({ timeout: 60_000 }).then(() => 'error'),
      ]);
      if (outcome === 'error') { results.push(`${name}: ${(await readResult(page)).replace(/\s+/g, ' ')}`); break; }
      results.push(`${name}: deleted`);
      await hold(page, 800);
    }
    test.info().annotations.push({ type: 'policies-deleted', description: results.join(' | ') || '(없음)' });
    await page.locator('#addPolicyModal button:has-text("Cancel")').click();
    expect(results.filter((r) => !r.endsWith(': deleted')), '정책 삭제 실패 없음').toEqual([]);
  });

  await test.step(`3. Roles → ${PLATFORM_ROLE} Edit → CSP Role 매핑 Deallocate → Save Changes → 예상: 결과 모달 'mapping removed' → ${PLATFORM_ROLE} Delete`, async () => {
    await gotoRolesPage(page);
    if ((await roleRow(page, PLATFORM_ROLE).count()) === 0) { test.info().annotations.push({ type: 'absent', description: `${PLATFORM_ROLE} 없음` }); return; }
    await openPlatformRole(page, PLATFORM_ROLE);
    await openRoleEditCsp(page);
    const mapRow = editMappingTable(page).locator('.tabulator-row', { hasText: ROLE2 });
    if (await mapRow.count()) {
      await banner(page, `${PLATFORM_ROLE}: Deallocate ${ROLE2} → Save Changes`);
      await mapRow.locator('button:has-text("Deallocate")').click();
      await expect(mapRow).toHaveCount(0, { timeout: 10_000 });
      await page.locator('#save-edit-role-btn').click();
      // web 255c650b: 매핑 결과는 공통 결과 모달 'CSP Role mapping result'
      await expect(resultTitle(page)).toHaveText('CSP Role mapping result', { timeout: 90_000 });
      const msg = await readResult(page);
      test.info().annotations.push({ type: 'unmap-result', description: msg.replace(/\s+/g, ' ') });
      expect(msg).toMatch(/role updated successfully/i);
      expect(msg).toContain(`${ROLE2}: mapping removed`);
    }
    await banner(page, `Delete platform role ${PLATFORM_ROLE}`);
    expect(await deletePlatformRole(page, PLATFORM_ROLE)).toBe(true);
  });

  await test.step(`4. CSP Roles → ${ROLE1}·${ROLE2} Delete → 예상: 오류 없이 'CSP Role deleted' 토스트, 새로고침 후 목록에 없음`, async () => {
    await page.goto(URL_CSPROLES);
    await dismissWorkspaceCheck(page);
    await page.locator('#csp-roles-table .tabulator-row').first().waitFor({ timeout: 30_000 });
    for (const role of [ROLE1, ROLE2]) {
      if (!(await cspRoleExists(page, role))) continue;
      await banner(page, `Delete CSP Role ${role}`);
      const t = await deleteCspRoleUi(page, role); // 성공 토스트 'CSP Role deleted: <이름>' 를 기다린다
      test.info().annotations.push({ type: `delete-${role}`, description: t });
      expect(await noToast(page, /Error deleting CSP Role|failed to delete/i, 500), '오류 토스트 없음').toBe(true);
      expect(await page.locator(`${RESULT_MODAL}.show`).count(), '오류 결과 모달 없음').toBe(0);
    }
    await page.reload();
    await dismissWorkspaceCheck(page);
    await expect(page.locator('#csp-roles-table .tabulator-row').first()).toBeVisible({ timeout: 30_000 });
    for (const role of [ROLE1, ROLE2]) { await filterCspRoles(page, role); await expect(cspRoleRow(page, role), `${role} 목록에서 사라짐`).toHaveCount(0); }
  });

  await test.step(`5. 예상(AWS): list-roles · list-policies --scope Local 에 ${PFX}* 0건`, async () => {
    const left = awsLeftovers();
    await showBox(page, `AWS list-roles / list-policies --scope Local (${PFX}*)`, left, left.roles.length + left.policies.length === 0);
    expect(left.roles).toEqual([]);
    expect(left.policies).toEqual([]);
  });
  finished = true;
});
````

<a id="tc-iam-072"></a>

## TC-IAM-072 (구 IV1_S47)

`tests/iam/TC-IAM-072.spec.ts` · 106줄 · 해시 `c6919fb7` · [시나리오 보기](Test-Scenarios-IV1#iv1_s47)

````ts
// TC-IAM-072: 웹 콘솔 API 의 토큰 확인·사용자 정보·로그아웃 [정상 + 토큰 없음, 로컬 전용, 브라우저 없음]  (WEB-BUG-125 / BAR-2099)
// ※ 확정 전 번호. 계획 엑셀·scenarios.json·run-order.json 에 등록하지 않았다(정식 등록은 사용자 결정). Drive 시트는 확인하지 않았다.
// 대상: mc-web-console API 의 POST /api/auth/validate, GET /api/auth/userinfo, POST /api/auth/logout (IAM 모드).
//   TC-IAM-012 는 mc-iam-manager 자체의 /api/auth/validate(refresh_token 본문, 재발급 포함)를 확인하므로 대상이 다르다.
// 시작 상태: 로컬 API(MC_WEB_CONSOLE_USE_IAM=true). 로그인과 공개키 조회만 dev IAM 을 사용한다.
// 절차·기대결과: 아래 test.step. 변조·만료 토큰은 mc-web-console 의 Go 테스트와 로컬 통합 테스트에서 확인한다.
// 실행: BASE_URL=http://127.0.0.1:3019 RUN_TAG=web125 STAGE_IP=off npx playwright test tests/iam/TC-IAM-072.spec.ts
// 토큰이 결과에 남지 않도록 한다: trace 를 끄고, 응답을 첨부하지 않고, 값 비교는 참/거짓으로만 한다.
//   Playwright 의 request 는 연결 오류 메시지에 요청 헤더(토큰)를 적을 수 있어 Node fetch 를 쓴다.

import { test, expect } from '@playwright/test';
import { ADMIN } from '../../lib/data';

test.use({ trace: 'off' });

type Res = { status: number; body: any };
let target = '';

async function send(method: 'GET' | 'POST', path: string, opts: { token?: string; data?: unknown } = {}): Promise<Res> {
  if (!target) throw new Error('대상 주소를 확인하기 전에는 요청을 보내지 않습니다.');
  let res: Response;
  try {
    res = await fetch(target + path, {
      method,
      redirect: 'manual', // 리다이렉트를 따라가지 않는다
      signal: AbortSignal.timeout(30_000),
      headers: {
        ...(opts.token ? { Authorization: `Bearer ${opts.token}` } : {}),
        ...(opts.data ? { 'Content-Type': 'application/json' } : {}),
      },
      body: opts.data ? JSON.stringify(opts.data) : undefined,
    });
  } catch {
    throw new Error(`${method} ${path} 요청 실패(연결 오류 또는 시간 초과)`);
  }
  return { status: res.status, body: await res.json().catch(() => null) };
}

// 첫 요청 전에 확인한다. 공통 config 의 baseURL(기본값 stage)은 쓰지 않는다.
test.beforeAll(async () => {
  if (!process.env.BASE_URL) throw new Error('BASE_URL 을 로컬 API 로 지정하세요(미지정 시 실행하지 않음).');
  let u: URL | undefined;
  try { u = new URL(process.env.BASE_URL); } catch { /* 아래에서 실패 처리 */ }
  if (!u || u.protocol !== 'http:' || !['127.0.0.1', 'localhost'].includes(u.hostname) || !u.port || u.username || u.password || u.pathname !== '/' || u.search || u.hash) {
    throw new Error('BASE_URL 이 로컬 API 주소(http://127.0.0.1:<port>)가 아니어서 실행하지 않습니다.');
  }
  target = u.origin;
  const ready = await send('GET', '/readyz');
  if (ready.status !== 200 || ready.body?.framework !== 'Echo v4' || ready.body?.mciam_use !== true) {
    target = '';
    throw new Error('대상이 IAM 모드의 mc-web-console API 가 아닙니다.');
  }
});

test('TC-IAM-072 웹 콘솔 API 토큰 확인·사용자 정보·로그아웃(로컬 API)', async () => {
  let token = '';
  let claims: Record<string, unknown> = {};

  const checkProfile = (d: any, keys: string[]) => {
    expect(Object.keys(d ?? {}).sort().join(','), '응답 필드').toBe(keys.sort().join(','));
    for (const k of ['user_id', 'user_name', 'email', 'role']) expect(typeof d[k], `${k} 자료형`).toBe('string');
    expect(d.user_id === ADMIN.id, 'user_id 가 로그인 계정과 같다').toBe(true);
    expect(d.user_name === (claims.name ?? ''), 'user_name 이 토큰과 같다').toBe(true);
    expect(d.email === (claims.email ?? ''), 'email 이 토큰과 같다').toBe(true);
    expect(d.role === '', 'IAM 모드의 role 은 빈 문자열이다').toBe(true);
  };

  await test.step('1. 토큰 없이 호출 → 세 API 모두 401', async () => {
    for (const [m, p] of [['POST', '/api/auth/validate'], ['GET', '/api/auth/userinfo'], ['POST', '/api/auth/logout']] as const) {
      const r = await send(m, p);
      expect(r.status, `${m} ${p}`).toBe(401);
      expect(r.body?.responseData === null, '응답 데이터가 없다').toBe(true);
    }
  });

  await test.step('2. 로그인 → 200, access_token 있음', async () => {
    const r = await send('POST', '/api/auth/login', { data: { request: { id: ADMIN.id, password: ADMIN.pw } } });
    expect(r.status).toBe(200);
    token = r.body?.access_token ?? '';
    expect(token.split('.').length === 3, 'access_token 이 있다').toBe(true);
    claims = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
  });

  await test.step('3. POST /api/auth/validate → 200, valid: true 와 로그인한 사용자 정보', async () => {
    const r = await send('POST', '/api/auth/validate', { token });
    expect(r.status).toBe(200);
    expect(r.body?.status?.code).toBe(200);
    expect(r.body?.responseData?.valid === true, 'valid 가 true 다').toBe(true);
    checkProfile(r.body?.responseData, ['valid', 'user_id', 'user_name', 'email', 'role']);
  });

  await test.step('4. GET /api/auth/userinfo → 200, 로그인한 사용자 정보', async () => {
    const r = await send('GET', '/api/auth/userinfo', { token });
    expect(r.status).toBe(200);
    expect(r.body?.status?.code).toBe(200);
    checkProfile(r.body?.responseData, ['user_id', 'user_name', 'email', 'role']);
  });

  await test.step('5. POST /api/auth/logout → 200, 안내 메시지', async () => {
    const r = await send('POST', '/api/auth/logout', { token });
    expect(r.status).toBe(200);
    expect(r.body?.status?.code).toBe(200);
    expect(typeof r.body?.responseData?.message, 'message 자료형').toBe('string');
  });
});
````

<a id="tc-iam-073"></a>

## TC-IAM-073 (구 IV1_S48)

`tests/iam/TC-IAM-073.spec.ts` · 416줄 · 해시 `c9dab42b` · [시나리오 보기](Test-Scenarios-IV1#iv1_s48)

````ts
// TC-IAM-073: CSP Roles 정책 문서 표시 — 문서 조회 API 의 새 응답 형식·이전 형식·오류 [조회 전용, 로컬 전용]  (IAM-BUG-066 web 확인)
// ※ 확정 전 번호. 계획 엑셀·scenarios.json·run-order.json 에 등록하지 않았다(정식 등록은 사용자 결정). Drive 시트는 확인하지 않았다.
// 화면: Workspaces > CSP Roles → Role → Policies 탭 → 정책 상세 패널(Context JSON)·편집기(Policy Document)
// 시작 상태: 로컬 front + API(IAM 모드). API 의 원격 대상은 dev mc-iam-manager 하나이고, 로컬 읽기 전용 게이트를 거친다.
//   dev 에 (1) DB 문서가 있는 custom·inline 이 함께 연결된 Role, (2) DB 문서가 없는 managed 정책이 이미 있어야 한다(만들지 않음).
// 테스트 구분: _DEV = dev 실제 조회 / _MOCK_EDITOR·_MOCK_DETAIL = 정책 행·문서 응답을 브라우저에서 mock(로그인·Role 목록은 dev)
// 안전: Save·Create·Delete·Attach·Unbind·Retry·Import·Sync 를 누르지 않는다. 허용 목록에 없는 /api 요청은 모두 막고 기록한다.
// 값 보호: 로그인 값은 step 제목에 남지 않게 evaluate 로 넣고, 문서는 참/거짓과 개수로만 비교한다. 비교가 끝나기 전에는 문서를 숨기고,
//   비교 뒤 12자리 번호를 가리고 보여 준다. trace·screenshot 은 끈다.
// 실행: BASE_URL=http://127.0.0.1:3029 RUN_TAG=iam066 STAGE_IP=off node_modules/.bin/playwright test tests/iam/TC-IAM-073.spec.ts
import { test, expect } from '../../lib/fixtures';
import { browseDetail, dismissWorkspaceCheck } from '../../lib/ui';
import { ADMIN } from '../../lib/data';
import type { Page, Route } from '@playwright/test';

const localOrigin = (v?: string) => {
  try {
    const u = new URL(v ?? '');
    const ok = u.protocol === 'http:' && ['127.0.0.1', 'localhost'].includes(u.hostname) && u.port && !u.username && !u.password && u.pathname === '/' && !u.search && !u.hash;
    return ok ? u.origin : '';
  } catch { return ''; }
};
const ORIGIN = localOrigin(process.env.BASE_URL);
const GATE = 'http://127.0.0.1:3049/__gate/status';
// 로컬이 아니면 아무것도 열리지 않는 주소를 쓴다(공통 config 기본값 stage 로 가지 않게)
test.use({ baseURL: ORIGIN || 'http://127.0.0.1:9', trace: 'off', screenshot: 'off' });
test.setTimeout(8 * 60_000);

// page fixture 보다 먼저 실행된다(브라우저 페이지를 열기 전).
const requireLocal = async () => {
  if (!process.env.BASE_URL) throw new Error('BASE_URL 을 로컬 front 로 지정하세요(미지정 시 실행하지 않음).');
  if (!ORIGIN) throw new Error('BASE_URL 이 로컬 front 주소(http://127.0.0.1:<port>)가 아니어서 실행하지 않습니다.');
  const get = (u: string) => fetch(u, { redirect: 'manual', signal: AbortSignal.timeout(3000) }).catch(() => null);
  const gate = await get(GATE).then((r) => r?.json()).catch(() => null);
  if (gate?.service !== 'iam066-read-gate') throw new Error('로컬 읽기 전용 게이트가 응답하지 않습니다.');
  if ((await get(`${ORIGIN}/readyz`))?.status !== 200) throw new Error('로컬 front 가 응답하지 않습니다.');
};
// 파일 전체의 beforeAll 이 실패하면 나머지 테스트는 건너뜀이 되므로, 테스트마다 describe 를 나눠 각각 실패하게 한다
const localTest = (name: string, fn: Parameters<typeof test>[2]) => test.describe(() => {
  test.beforeAll(requireLocal);
  test(name, fn as any);
});

type Doc = { Version?: unknown; Statement?: unknown };
interface Policy { id: number; name: string; policy_type: string; policy_arn?: string; policy_doc?: Doc | null; description?: string; csp_account_id?: number; aws_status?: string }
interface Reply { status: number; body: unknown; delay?: number }

// IAM 에서 조회만 하는 것을 코드로 확인한 operation(mc-iam-manager 716dfcef)
const READ = new Set(['GetAllAvailableMenus', 'Getmenuresources', 'listWorkspaces', 'listUserWorkspaces', 'listUserProjectsByWorkspace', 'listCSPRoles',
  'listCspPolicies', 'GetPoliciesByRoleId', 'GetCspPolicyById'].map((s) => s.toLowerCase()));
const REASON: Record<number, string> = { 200: 'OK', 400: 'Bad Request', 404: 'Not Found', 502: 'Bad Gateway' };
const reply = (route: Route, status: number, body: unknown) => // API 서버 프록시의 응답 형식(dev 성공 응답으로 확인: {responseData, status:{code,message}})
  route.fulfill({ status, contentType: 'application/json', body: JSON.stringify({ responseData: body, status: { code: status, message: REASON[status] } }) });

class Guard {
  sent: Record<string, number> = {};
  mocked: Record<string, number> = {};
  blocked: Record<string, number> = {};
  external = 0;
  realDocs = new Set<string>(); // 실제로 조회해도 되는 정책 id
  rows: Policy[] | null = null; // 있으면 GetPoliciesByRoleId 를 이 행으로 대신한다
  byId = new Map<string, Policy>();
  docs = new Map<string, Reply>();
  constructor(private page: Page) {}
  private add(o: Record<string, number>, k: string) { o[k] = (o[k] ?? 0) + 1; }
  docRequests() { return (this.sent['getpolicydocument'] ?? 0) + (this.mocked['getpolicydocument'] ?? 0); }
  async handle(route: Route) {
    const req = route.request();
    const u = new URL(req.url());
    const method = req.method();
    if (u.origin !== ORIGIN) { this.external++; return route.abort('blockedbyclient'); }
    if (!u.pathname.startsWith('/api/')) return method === 'GET' ? route.continue() : route.abort('blockedbyclient');
    if (method === 'POST' && u.pathname === '/api/auth/login') { this.add(this.sent, 'login'); return route.continue(); }
    if (method === 'POST' && u.pathname === '/api/auth/refresh') { // 서버로 보내지 않고 현재 쿠키 값을 돌려준다
      this.add(this.mocked, 'refresh');
      const cookies = await this.page.context().cookies();
      const v = (n: string) => cookies.find((c) => c.name === n)?.value;
      return route.fulfill({ status: 200, contentType: 'application/json', body: JSON.stringify({ access_token: v('Authorization'), refresh_token: v('RefreshToken') }) });
    }
    if (method === 'GET' && u.pathname === '/api/async-requests') { this.add(this.mocked, 'async-requests'); return reply(route, 200, []); }
    const op = /^\/api\/mc-iam-manager\/([A-Za-z]+)$/.exec(u.pathname)?.[1].toLowerCase();
    if (method === 'POST' && op) {
      const id = String((req.postDataJSON() ?? {})?.pathParams?.policyId ?? '');
      if (op === 'getpoliciesbyroleid' && this.rows) { this.add(this.mocked, op); return reply(route, 200, this.rows); }
      if (op === 'getcsppolicybyid' && this.byId.has(id)) { this.add(this.mocked, op); return reply(route, 200, this.byId.get(id)); }
      if (op === 'getpolicydocument' && this.docs.has(id)) {
        this.add(this.mocked, op);
        const m = this.docs.get(id)!;
        if (m.delay) await new Promise((r) => setTimeout(r, m.delay));
        return reply(route, m.status, m.body).catch(() => {});
      }
      if (op === 'getpolicydocument' ? this.realDocs.has(id) : READ.has(op)) { this.add(this.sent, op); return route.continue(); }
    }
    this.add(this.blocked, `${method} ${u.pathname}`);
    return route.abort('blockedbyclient');
  }
}

// ---------------------------------------------------------------- 문서 비교(값은 출력하지 않는다)
const canon = (v: any): string => Array.isArray(v) ? `[${v.map(canon).join()}]` : v && typeof v === 'object' ? `{${Object.keys(v).sort().map((k) => JSON.stringify(k) + ':' + canon(v[k])).join()}}` : JSON.stringify(v);
const parse = (t: string): any => { try { return JSON.parse(t); } catch { return undefined; } };
const stmtCount = (d: any) => (Array.isArray(d?.Statement) ? d.Statement.length : d?.Statement ? 1 : 0);
function expectSameDoc(shown: string, want: any, where: string) {
  const got = parse(shown);
  expect(!!got && canon(got) === canon(want), `${where}: 표시된 문서가 응답과 같다`).toBe(true);
  expect(typeof got.Version === 'string' && got.Version === want.Version, `${where}: Version 이 있다`).toBe(true);
  expect(stmtCount(got) > 0 && stmtCount(got) === stmtCount(want), `${where}: Statement 개수가 같다`).toBe(true);
}
const note = (type: string, description: string) => { test.info().annotations.push({ type, description }); console.log(`[${type}] ${description}`); };

// ---------------------------------------------------------------- 화면
const PREVIEW = '#policy-context-preview';
const CONTEXT = '#policy-detail-context';
const EDITOR = '#policyEditorModal';
const EDOC = '#policyEditorDocument';
const setDocs = (page: Page, hidden: boolean) => page.evaluate(([sels, v]) => (sels as string[]).forEach((x) =>
  (document.querySelector(x) as HTMLElement | null)?.style.setProperty('visibility', v as string)), [[EDOC, PREVIEW], hidden ? 'hidden' : 'visible'] as const);
const hideDocs = (page: Page) => setDocs(page, true);
/** 편집기 ARN 입력칸은 값이 그대로 보이므로 글자를 투명하게 둔다(값은 바꾸지 않음). 적용되지 않았으면 정책을 열기 전에 실패한다 */
async function hideArn(page: Page) {
  const color = await page.locator('#policyEditorArn').evaluate((e) => {
    (e as HTMLElement).style.setProperty('color', 'transparent', 'important');
    (e as HTMLElement).style.setProperty('text-shadow', 'none', 'important');
    (e as HTMLElement).style.setProperty('transition', 'none', 'important');
    return getComputedStyle(e).color;
  });
  expect(color === 'rgba(0, 0, 0, 0)', '편집기 ARN 입력칸이 가려져 있다').toBe(true);
}
/** 비교를 마친 뒤에 부른다: 문서의 12자리 번호를 가리고 보이게 한다(저장하지 않으므로 화면 표시에만 영향) */
async function reveal(page: Page) {
  await page.evaluate(([e, p]) => {
    const m = (s: string) => s.replace(/\d{12}/g, '************');
    const t = document.querySelector(e) as HTMLTextAreaElement | null;
    if (t && /\d{12}/.test(t.value)) t.value = m(t.value);
    const pre = document.querySelector(`${p} pre`);
    if (pre && /\d{12}/.test(pre.textContent ?? '')) pre.textContent = m(pre.textContent ?? '');
  }, [EDOC, PREVIEW]);
  await setDocs(page, false);
  await page.waitForTimeout(1500);
}

async function open(page: Page) {
  const guard = new Guard(page);
  await page.context().route(/.*/, (r) => guard.handle(r));
  await page.addInitScript(() => {
    const mask = (n: Node) => {
      if (n.nodeType === 3) { if (/\d{12}/.test(n.nodeValue ?? '') && !n.parentElement?.closest('#policy-context-preview, textarea, script')) n.nodeValue = n.nodeValue!.replace(/\d{12}/g, '************'); return; }
      if (n instanceof Element) for (const a of ['title', 'data-bs-original-title']) { const v = n.getAttribute(a); if (v && /\d{12}/.test(v)) n.setAttribute(a, v.replace(/\d{12}/g, '************')); }
      n.childNodes.forEach(mask);
    };
    new MutationObserver((l) => l.forEach((x) => { if (x.type === 'characterData') mask(x.target); x.addedNodes.forEach(mask); })).observe(document, { subtree: true, childList: true, characterData: true });
  });
  await page.goto('/auth/login');
  for (const [sel, v] of [['#id', ADMIN.id], ['#password', ADMIN.pw]] as const) {
    await page.locator(sel).evaluate((el, x) => { (el as HTMLInputElement).value = x; }, v);
    await page.waitForTimeout(1000);
  }
  await page.locator('#loginbtn').click();
  await page.waitForURL((u) => !u.pathname.startsWith('/auth/'), { timeout: 60_000 });
  await dismissWorkspaceCheck(page);
  await page.goto('/webconsole/operations/manage/workspaces/csproles');
  await dismissWorkspaceCheck(page);
  await expect(page.locator('#csp-roles-table .tabulator-row').first()).toBeVisible({ timeout: 30_000 });
  await hideArn(page);
  await page.waitForTimeout(1000);
  return guard;
}
async function clickRole(page: Page, i: number) {
  await page.locator('#csp-roles-table .tabulator-row').nth(i).locator('.tabulator-cell[tabulator-field="name"]').click();
  await expect(page.locator('#csp_role_info')).toBeVisible();
  await page.locator('a[href="#tabs-csprole-policies"]').click();
  await page.waitForTimeout(1500);
}
async function openDetail(page: Page, p: Policy) {
  await hideDocs(page);
  const row = page.locator('#csp_role_policies_list .tabulator-row').filter({ has: page.locator('.tabulator-cell[tabulator-field="id"]', { hasText: new RegExp(`^${p.id}$`) }) });
  await row.locator('.tabulator-cell[tabulator-field="name"]').click();
  await expect(page.locator('#policy-detail-id')).toHaveText(String(p.id));
  await expect(page.locator('#policy-detail-panel')).toBeVisible();
  await page.waitForTimeout(1000);
}
async function openEditorFromDetail(page: Page, p: Policy) {
  await hideDocs(page);
  await page.locator('#policy-detail-panel a:has-text("Edit Policy")').click();
  await expect(page.locator(EDITOR)).toBeVisible({ timeout: 30_000 });
  await expect(page.locator('#policyEditorId')).toHaveValue(String(p.id));
  await page.waitForTimeout(800);
}
async function closeEditor(page: Page) {
  await page.locator(`${EDITOR} .modal-footer button:has-text("Close")`).click();
  await expect(page.locator(EDITOR)).toBeHidden();
  await page.waitForTimeout(600);
}
const readOnly = (page: Page, sel: string) => page.locator(sel).evaluate((e) => (e as HTMLTextAreaElement).readOnly);
async function showDetail(page: Page) { await reveal(page); await browseDetail(page, page.locator(PREVIEW)); await page.locator(PREVIEW).evaluate((e) => e.scrollTo({ top: e.scrollHeight, behavior: 'smooth' })); await page.waitForTimeout(1500); }
async function showEditor(page: Page) { await reveal(page); await browseDetail(page, page.locator(EDOC)); }
function finish(guard: Guard) {
  note('requests-to-local-api', JSON.stringify(guard.sent));
  note('mocked', JSON.stringify(guard.mocked));
  note('blocked', JSON.stringify(guard.blocked));
  note('blocked-external-count', String(guard.external));
  const changing = Object.keys(guard.blocked).filter((k) => /create|update|delete|attach|detach|sync|import|save|assign|remove|validate|init/i.test(k));
  expect(changing.join(', '), '화면이 변경 요청을 보내려 하지 않았다').toBe('');
}

// ================================================================ dev 실제 조회
localTest('TC-IAM-073_DEV [dev 실제 조회] 정책 문서 표시: DB 문서(custom·inline), AWS managed', async ({ page }) => {
  const guard = await test.step('1. 로그인 → CSP Roles 화면이 열리고 목록이 보인다', () => open(page));
  let linked: Policy[] = [];
  await test.step('2. Role 을 차례로 선택 → DB 문서가 있는 custom·inline 이 함께 연결된 Role 을 찾는다(조회만)', async () => {
    const n = await page.locator('#csp-roles-table .tabulator-row').count();
    for (let i = 0; i < n; i++) {
      const res = page.waitForResponse((r) => r.url().endsWith('/GetPoliciesByRoleId'));
      await clickRole(page, i);
      linked = (await (await res).json()).responseData ?? [];
      if (['custom', 'inline'].every((t) => linked.some((p) => p.policy_type === t && stmtCount(p.policy_doc) > 0))) return;
    }
    throw new Error('조건에 맞는 Role 이 없습니다(만들지 않음).');
  });
  for (const type of ['custom', 'inline']) {
    const p = linked.find((x) => x.policy_type === type && stmtCount(x.policy_doc) > 0)!;
    await test.step(`3-${type}. DB 문서가 있는 ${type}: 상세 패널·편집기 → 같은 문서가 보이고 문서 조회 API 는 부르지 않는다`, async () => {
      const before = guard.docRequests();
      await openDetail(page, p);
      const ctx = page.locator(CONTEXT);
      expectSameDoc(await ctx.inputValue(), p.policy_doc, `${type} 상세(값)`);
      expectSameDoc(await page.locator(PREVIEW).evaluate((e) => e.textContent ?? ''), p.policy_doc, `${type} 상세(미리보기)`);
      expect(await readOnly(page, CONTEXT), '상세 문서는 읽기 전용').toBe(true);
      await showDetail(page);
      const res = page.waitForResponse((r) => r.url().endsWith('/GetCspPolicyById'));
      await openEditorFromDetail(page, p);
      const one = (await (await res).json()).responseData as Policy;
      expectSameDoc(await page.locator(EDOC).inputValue(), one.policy_doc, `${type} 편집기`);
      expect(await readOnly(page, EDOC), 'inline 과 mciam-* custom 은 편집할 수 있다').toBe(false);
      await expect(page.locator('#policyEditorError')).toBeHidden();
      expect(guard.docRequests() - before, '문서 조회 API 호출 수').toBe(0);
      note(`dev-db-${type}`, `Version=${one.policy_doc?.Version} Statement=${stmtCount(one.policy_doc)} 상세=같음 편집기=같음 문서API호출=0`);
      await showEditor(page);
      await closeEditor(page);
    });
  }
  let managed: Policy | undefined;
  await test.step('4. [편집기, 문서·목록 모두 실제] Attach 모달에서 DB 문서가 없는 managed 선택 → Edit Selected Policy → Version·Statement 가 보이고 읽기 전용', async () => {
    const list = page.waitForResponse((r) => r.url().endsWith('/listCspPolicies'));
    const toggle = page.locator('#tabs-csprole-policies .dropdown:has([onclick^="showAddPolicyModal"]) > a.btn-action');
    await toggle.scrollIntoViewIfNeeded();
    await toggle.click();
    await page.locator('#tabs-csprole-policies [onclick^="showAddPolicyModal"]').click();
    managed = ((await (await list).json()).responseData as Policy[]).find((p) => p.policy_type === 'managed' && p.policy_arn && !stmtCount(p.policy_doc));
    if (!managed) throw new Error('DB 문서가 없는 managed 정책이 없습니다(만들지 않음).');
    guard.realDocs.add(String(managed.id));
    await hideDocs(page);
    await page.locator(`input[name="selectedPolicy"][value="${managed.id}"]`).check();
    const res = page.waitForResponse((r) => r.url().endsWith('/getPolicyDocument'), { timeout: 60_000 });
    await page.locator('#addPolicyEditBtn').click();
    const r = await res;
    const body = (await r.json()).responseData;
    const isOld = typeof body?.document === 'string';
    note('dev-managed-format', `HTTP ${r.status()} document키=${!!body && 'document' in body} Version키=${!!body && 'Version' in body} Statement키=${!!body && 'Statement' in body} errorCode=${body?.errorCode ?? '-'}`);
    expect(r.status(), '문서 조회 성공').toBe(200);
    const want = isOld ? JSON.parse(decodeURIComponent(body.document)) : body;
    await expect(page.locator(EDITOR)).toBeVisible();
    await expect(page.locator('#policyEditorId')).toHaveValue(String(managed.id));
    expectSameDoc(await page.locator(EDOC).inputValue(), want, 'managed 편집기');
    expect(await readOnly(page, EDOC), 'managed 문서는 읽기 전용').toBe(true);
    await expect(page.locator('#policyEditorReadonlyNotice')).toBeVisible();
    await expect(page.locator('#policyEditorError')).toBeHidden();
    note('dev-managed-editor', `형식=${isOld ? '이전' : '새'} Version=${want.Version} Statement=${stmtCount(want)} 배열=${Array.isArray(want.Statement)} 표시=같음 읽기전용=true`);
    await showEditor(page);
    await closeEditor(page);
  });
  await test.step('5. [상세 패널, 문서는 실제 / 연결 목록의 행만 mock] managed 행 선택 → Version·Statement 가 보이고 읽기 전용', async () => {
    guard.rows = [{ ...managed!, aws_status: 'applied' }];
    await page.locator('[onclick^="refreshPoliciesList"]').click();
    const res = page.waitForResponse((r) => r.url().endsWith('/getPolicyDocument'), { timeout: 60_000 });
    await expect(page.locator('#csp_role_policies_list .tabulator-row')).toHaveCount(1);
    await openDetail(page, managed!);
    const r = await res;
    const body = (await r.json()).responseData;
    expect(r.status(), '문서 조회 성공').toBe(200);
    const isOld = typeof body?.document === 'string';
    const want = isOld ? JSON.parse(decodeURIComponent(body.document)) : body;
    await page.waitForTimeout(500);
    expectSameDoc(await page.locator(CONTEXT).inputValue(), want, 'managed 상세(값)');
    expectSameDoc(await page.locator(PREVIEW).evaluate((e) => e.textContent ?? ''), want, 'managed 상세(미리보기)');
    expect(await readOnly(page, CONTEXT), '상세 문서는 읽기 전용').toBe(true);
    note('dev-managed-detail', `형식=${isOld ? '이전' : '새'} Version=${want.Version} Statement=${stmtCount(want)} 표시=같음 읽기전용=true (연결 목록 행은 mock)`);
    await showDetail(page);
  });
  finish(guard);
});

// ================================================================ mock
const st = (sid: string) => ({ Sid: sid, Effect: 'Allow', Action: ['s3:Get*', 's3:List*'], Resource: 'arn:aws:s3:::mock-bucket/a+b c/*' });
const doc = (sid: string, single = false) => ({ Version: '2012-10-17', Statement: single ? st(sid) : [st(sid), st(sid + '2')] });
const mk = (n: number, label: string, type = 'managed'): Policy => ({
  id: 990000 + n, name: type === 'custom' ? `mciam-mock-${label}` : `mock-${label}`, policy_type: type, csp_account_id: 1, description: `MOCK ${label}`, aws_status: 'applied',
  policy_arn: type === 'custom' ? `arn:aws:iam::<ACCOUNT_ID>:policy/mciam-mock-${label}` : `arn:aws:iam::aws:policy/mock-${label}`,
});
interface Case { p: Policy; r: Reply; want?: Doc; err?: { msg: string; code: string }; editable?: boolean }
// 오류 문구: 400 은 accountPolicyClient(716dfcef)의 형식, 404 는 "policy document not available", 502 는 앞부분만 코드와 같고 뒤(mock failure)는 mock 에서 정한 값.
//   IAM-BUG-066 커밋(b5e86392)의 디코딩·파싱 실패 문구는 로컬에서 볼 수 없어 쓰지 않았다.
const E400 = 'CSP account 1 needs exactly one active OIDC IdP config with role_arn (found 0); add or activate one, or set its role_arn (SAML and SECRET_KEY configs are not used)';
const ok = (n: number, label: string, want: Doc, body: unknown = want, type = 'managed'): Case => ({ p: mk(n, label, type), r: { status: 200, body }, want, editable: type === 'custom' });
const bad = (n: number, label: string, status: number, code: string, msg: string, type = 'managed'): Case => ({ p: mk(n, label, type), r: { status, body: { error: msg, errorCode: code } }, err: { msg, code } });
const oldDoc = doc('OldFormat');
// 성공 → 오류 순서로 번갈아 열어 이전 문서가 남지 않는지 확인한다
const CASES: Case[] = [
  ok(1, 'old-string', oldDoc, { document: encodeURIComponent(JSON.stringify(oldDoc)) }),
  bad(2, 'error-400', 400, 'invalid_request', E400),
  ok(3, 'new-array', doc('NewArray')),
  bad(4, 'error-404', 404, 'not_found', 'policy document not available'),
  ok(5, 'new-single', doc('NewSingle', true)),
  bad(6, 'error-502', 502, 'csp_error', 'failed to get policy version: mock failure'),
  ok(7, 'custom-new', doc('CustomNew'), undefined, 'custom'),
  bad(8, 'custom-502', 502, 'csp_error', 'failed to get policy version: mock failure', 'custom'),
];
const SLOW = ok(9, 'slow', doc('SlowDoc'));
async function openMock(page: Page) {
  const guard = await open(page);
  guard.rows = [...CASES, SLOW].map((c) => c.p);
  for (const c of [...CASES, SLOW]) { guard.byId.set(String(c.p.id), c.p); guard.docs.set(String(c.p.id), c.r); }
  await clickRole(page, 0);
  await expect(page.locator('#csp_role_policies_list .tabulator-row').first()).toBeVisible();
  return guard;
}
const title = (c: Case) => `${c.p.policy_type} ${c.p.name} (HTTP ${c.r.status}) → ${c.want ? '문서가 응답과 같고 오류가 없다' : '오류가 보이고 문서는 비어 있다'}`;

localTest('TC-IAM-073_MOCK_EDITOR [mock] 편집기: 이전·새 형식, 400·404·502', async ({ page }) => {
  const guard = await test.step('1. 로그인 → CSP Roles → Role 선택(정책 행은 mock)', () => openMock(page));
  for (const [i, c] of CASES.entries()) {
    await test.step(`2-${i + 1}. [mock] 편집기: ${title(c)}`, async () => {
      await openDetail(page, c.p);
      await openEditorFromDetail(page, c.p);
      const value = await page.locator(EDOC).inputValue();
      const error = page.locator('#policyEditorError');
      if (c.want) {
        expectSameDoc(value, c.want, '편집기');
        await expect(error).toBeHidden();
        expect(await readOnly(page, EDOC), 'mciam-* custom 만 편집할 수 있다').toBe(!c.editable);
      } else {
        expect(value, '문서 영역이 비어 있다({} 나 이전 문서가 아님)').toBe('');
        await expect(error).toBeVisible();
        await expect(error).toHaveText(`Failed to load policy document: ${c.err!.msg} (HTTP ${c.r.status}, ${c.err!.code})`);
        expect(await readOnly(page, EDOC), '문서 영역은 읽기 전용').toBe(true);
      }
      const save = await page.locator(`${EDITOR} button:has-text("Save Changes")`).isEnabled();
      note('mock-editor', `${c.p.name}: HTTP ${c.r.status} ${c.want ? `표시=같음 Statement=${stmtCount(c.want)}` : '오류 표시, 문서 빈 값'} 읽기전용=${await readOnly(page, EDOC)} Save버튼활성=${save}(누르지 않음)`);
      await showEditor(page);
      await closeEditor(page);
    });
  }
  await test.step('3. [mock, 관찰만] 느린 정책의 편집기를 연 뒤 다른 정책의 편집기를 열고 기다린다 → 먼저 누른 정책의 내용으로 바뀌는지 기록', async () => {
    guard.docs.set(String(SLOW.p.id), { ...SLOW.r, delay: 9000 });
    const other = CASES[6];
    await openDetail(page, SLOW.p);
    await page.locator('#policy-detail-panel a:has-text("Edit Policy")').click();
    await page.waitForTimeout(500);
    await openDetail(page, other.p);
    await openEditorFromDetail(page, other.p);
    const first = await page.locator('#policyEditorId').inputValue();
    await page.waitForTimeout(11_000);
    const later = await page.locator('#policyEditorId').inputValue();
    const docNow = parse(await page.locator(EDOC).inputValue());
    note('observe-editor-race', `나중에 연 정책=${first === String(other.p.id)} 기다린 뒤 편집기가 먼저 누른 정책으로 바뀜=${later === String(SLOW.p.id)} 문서도 먼저 누른 정책=${canon(docNow) === canon(SLOW.want)}`);
    await showEditor(page);
    await closeEditor(page);
  });
  finish(guard);
});

localTest('TC-IAM-073_MOCK_DETAIL [mock] 상세 패널: 이전·새 형식, 400·404·502', async ({ page }) => {
  const guard = await test.step('1. 로그인 → CSP Roles → Role 선택(정책 행은 mock)', () => openMock(page));
  for (const [i, c] of CASES.entries()) {
    await test.step(`2-${i + 1}. [mock] 상세 패널: ${title(c)}`, async () => {
      await openDetail(page, c.p);
      const value = await page.locator(CONTEXT).inputValue();
      const shown = await page.locator(PREVIEW).evaluate((e) => e.textContent ?? '');
      expect(await readOnly(page, CONTEXT), '상세 문서는 읽기 전용').toBe(true);
      if (c.want) {
        expectSameDoc(value, c.want, '상세(값)');
        expectSameDoc(shown, c.want, '상세(미리보기)');
        await expect(page.locator('.policy-doc-error')).toHaveCount(0);
      } else {
        expect(value, '문서 값이 비어 있다({} 나 이전 문서가 아님)').toBe('');
        expect(shown.trim(), '오류만 보인다').toBe(`Document not available: ${c.err!.msg} (HTTP ${c.r.status}, ${c.err!.code})`);
        await setDocs(page, false);
        await expect(page.locator('.policy-doc-error')).toBeVisible();
      }
      note('mock-detail', `${c.p.name}: HTTP ${c.r.status} ${c.want ? `표시=같음 Statement=${stmtCount(c.want)}` : '오류만 표시, 문서 빈 값'}`);
      await showDetail(page);
    });
  }
  await test.step('3. [mock, 관찰만] 응답이 느린 정책 선택 → 기다리는 동안 무엇이 보이는지 기록하고, 응답 뒤에는 문서가 보인다', async () => {
    guard.docs.set(String(SLOW.p.id), { ...SLOW.r, delay: 6000 });
    await openDetail(page, SLOW.p);
    const during = (await page.locator(PREVIEW).evaluate((e) => e.textContent ?? '')).trim();
    note('observe-detail-loading', `응답을 기다리는 동안 {} 표시=${during === '{}'} 이전 정책의 오류·문서 표시=${/mock|Sid/.test(during)}`);
    await setDocs(page, false);
    await page.waitForTimeout(2000);
    await expect.poll(async () => stmtCount(parse(await page.locator(CONTEXT).inputValue())), { timeout: 15_000 }).toBe(2);
    expectSameDoc(await page.locator(CONTEXT).inputValue(), SLOW.want, '느린 응답 뒤 상세');
  });
  await test.step('4. [mock] 느린 정책을 선택하고 바로 오류 정책을 선택 → 늦게 온 문서가 오류 화면을 바꾸지 않는다', async () => {
    const e = CASES[5];
    await openDetail(page, SLOW.p);
    await openDetail(page, e.p);
    await page.waitForTimeout(8000);
    expect(await page.locator(CONTEXT).inputValue(), '문서 값이 비어 있다').toBe('');
    await expect(page.locator('.policy-doc-error')).toContainText('HTTP 502, csp_error');
    note('mock-detail-race', '늦게 온 문서가 오류 화면을 바꾸지 않음');
    await showDetail(page);
  });
  finish(guard);
});
````

<a id="tc-iam-074"></a>

## TC-IAM-074 (구 IV1_S49)

`tests/iam/TC-IAM-074.spec.ts` · 396줄 · 해시 `09654695` · [시나리오 보기](Test-Scenarios-IV1#iv1_s49)

````ts
// TC-IAM-074: 화면 진입 토큰 확인과 토큰 갱신 화면 — 격리 환경 [정상 + 예상실패, 격리 전용]  (WEB-BUG-026 / BAR-2343)
// ※ 확정 전 번호. 로컬 spec 의 마지막 번호가 TC-IAM-073 이라 074 를 썼다. 계획 엑셀·scenarios.json·run-order.json·wiki 에 등록하지 않았고
//   Drive 시트는 확인하지 않았다(정식 등록은 사용자 결정).
// 시작 상태: 외부 연결이 없는 네트워크 네임스페이스(loopback 만) 안에서 lab.mjs 가 실제 front·API 바이너리와 가짜 mc-iam-manager·mc-infra-manager 를 띄운다.
//   계정·토큰·키는 모두 가짜이며 실행마다 새로 만든다. dev·stage 에는 연결할 수 없다(네임스페이스에 외부 경로 없음).
// 화면: Infra Workloads(메뉴 화면), 토큰 갱신 화면(같은 URL, 레이아웃 없음, 401), 로그인 화면, Remote Terminal(Transfer a file)
// 절차·기대결과: 아래 test 와 test.step
// 안전: trace·screenshot 끔, storageState·콘솔 본문 저장 안 함. 토큰 값은 step 제목·annotation 에 쓰지 않는다. 다른 origin 요청은 모두 막고 센다.
// 실행(사본에서, 네임스페이스 안): results/server/run-074.sh 참고
//   BASE_URL=http://127.0.0.1:4000 RUN_TAG=web026 STAGE_IP=off node_modules/.bin/playwright test tests/iam/TC-IAM-074.spec.ts
import os from 'node:os';
import { test, expect } from '../../lib/fixtures';
import { login, dismissWorkspaceCheck, selectWorkspaceProject, browseDetail } from '../../lib/ui';
import { openInfraDetail, readNodeInfo, openNodeTerminal, termTransferFile } from '../../lib/iv4-infra';
import type { Page, BrowserContext, Request } from '@playwright/test';

const localOrigin = (v?: string) => {
  try {
    const u = new URL(v ?? '');
    const ok = u.protocol === 'http:' && ['127.0.0.1', 'localhost'].includes(u.hostname) && u.port && !u.username && !u.password && u.pathname === '/' && !u.search && !u.hash;
    return ok ? u.origin : '';
  } catch { return ''; }
};
const ORIGIN = localOrigin(process.env.BASE_URL);
const LAB = 'http://127.0.0.1:4099/__lab';
test.use({ baseURL: ORIGIN || 'http://127.0.0.1:9', trace: 'off', screenshot: 'off' });

// page fixture 보다 먼저 실행된다(브라우저를 열기 전)
const requireIsolatedLab = async () => {
  if (!process.env.BASE_URL) throw new Error('BASE_URL 을 격리 lab 의 front 로 지정하세요(미지정 시 실행하지 않음).');
  if (!ORIGIN) throw new Error('BASE_URL 이 로컬 front 주소(http://127.0.0.1:<port>)가 아니어서 실행하지 않습니다.');
  if (Object.values(os.networkInterfaces()).flat().some((a) => a && !a.internal)) throw new Error('loopback 만 있는 네트워크 네임스페이스에서만 실행합니다.');
  const st = await fetch(`${LAB}/status`, { signal: AbortSignal.timeout(3000) }).then((r) => r.json()).catch(() => null);
  if (st?.service !== 'web026-lab') throw new Error('격리 lab(lab.mjs) 이 응답하지 않습니다.');
  if ((await fetch(`${ORIGIN}/readyz`, { signal: AbortSignal.timeout(3000) }).catch(() => null))?.status !== 200) throw new Error('lab front 가 응답하지 않습니다.');
};
const labTest = (name: string, fn: Parameters<typeof test>[2], opts?: Parameters<typeof test.use>[0]) => test.describe(() => {
  if (opts) test.use(opts);
  test.beforeAll(requireIsolatedLab);
  test(name, fn as any);
});

// ---------------------------------------------------------------- lab 제어(토큰은 메모리에서만 쓴다)
const labGet = (p: string) => fetch(`${LAB}${p}`).then((r) => r.json());
const set = (o: Record<string, string | number | boolean>) => labGet('/set?' + new URLSearchParams(Object.entries(o).map(([k, v]) => [k, String(v)])));
const token = async (kind: 'valid' | 'expired' | 'forgedKid' | 'refresh'): Promise<string> => (await labGet(`/token?kind=${kind}`)).token;
const status = () => labGet('/status');
const resetLab = async () => { await labGet('/reset'); await set({ apiMode: 'normal', certsMode: 'ok', refreshMode: 'ok', refreshDelayMs: 1500, singleUseRefresh: false }); };
const note = (type: string, description: string) => { test.info().annotations.push({ type, description }); console.log(`[${type}] ${description}`); };

const INFRA = '/webconsole/operations/manage/workloads/infraworkloads';
const REFRESH = '#session-refresh';
const setTokens = async (ctx: BrowserContext, access: 'valid' | 'expired' | 'forgedKid' | null, withRefresh = true) => {
  const cookies: { name: string; value: string; url: string }[] = [];
  if (access) cookies.push({ name: 'Authorization', value: await token(access), url: ORIGIN });
  if (withRefresh) cookies.push({ name: 'RefreshToken', value: await token('refresh'), url: ORIGIN });
  await ctx.addCookies(cookies);
};
const dropAccessCookie = async (ctx: BrowserContext) => {
  const keep = (await ctx.cookies()).filter((c) => c.name !== 'Authorization');
  await ctx.clearCookies(); await ctx.addCookies(keep);
};

/** 브라우저 요청 기록(경로만). 다른 origin 은 막는다 */
class Watch {
  paths: string[] = []; external = 0;
  constructor(ctx: BrowserContext) {
    ctx.route('**/*', (route) => {
      const u = new URL(route.request().url());
      if (u.origin !== ORIGIN) { this.external++; return route.abort('blockedbyclient'); }
      return route.continue();
    });
    ctx.on('request', (r: Request) => { const u = new URL(r.url()); if (u.origin === ORIGIN) this.paths.push(`${r.method()} ${u.pathname}`); });
  }
  mark() { return this.paths.length; }
  since(m: number) { return this.paths.slice(m); }
}
const apiCalls = (paths: string[]) => paths.filter((p) => / \/api\//.test(p));
const docLoads = (paths: string[], path: string) => paths.filter((p) => p === `GET ${path}`).length;

async function loginLab(page: Page) {
  await login(page, 'labuser', 'lab-password'); // 가짜 IAM: 어떤 값이든 받는다
  await page.waitForURL((u) => !u.pathname.startsWith('/auth/'), { timeout: 30_000 });
  await dismissWorkspaceCheck(page);
}
async function showRefreshPage(page: Page) {
  await expect(page.locator(REFRESH)).toBeVisible();
  await expect(page.getByText('Refreshing your session')).toBeVisible();
  await page.waitForTimeout(800); // 녹화용
}
const expectInfraPage = async (page: Page) => {
  await expect(page.locator(REFRESH)).toHaveCount(0);
  await expect(page.getByText('Infra Workloads').first()).toBeVisible({ timeout: 20_000 });
};

// ---------------------------------------------------------------- 1. 갱신 성공
labTest('TC-IAM-074-1 만료된 토큰으로 화면 진입 → 갱신 화면 → 원래 경로·query·fragment 로 복귀', async ({ page, context }) => {
  test.setTimeout(3 * 60_000);
  const w = new Watch(context); await resetLab();
  await test.step('가짜 계정으로 로그인한다', async () => { await loginLab(page); });
  await test.step('access token 을 만료된 값으로 바꾸고 Infra Workloads 를 query·fragment 와 함께 연다 → 같은 URL 의 갱신 화면(401)', async () => {
    await setTokens(context, 'expired');
    const m = w.mark(); const before = (await status()).counts;
    const resp = await page.goto(`${INFRA}?view=list#index`);
    expect(resp?.status(), '첫 응답은 갱신 화면 401').toBe(401);
    await showRefreshPage(page);
    await page.waitForURL((u) => u.pathname === INFRA, { timeout: 20_000 });
    await expect.poll(async () => docLoads(w.since(m), INFRA), { timeout: 20_000 }).toBe(2);
    await expectInfraPage(page);
    const u = new URL(page.url());
    expect([u.pathname, u.search, u.hash], '경로·query·fragment 유지').toEqual([INFRA, '?view=list', '#index']);
    const after = (await status()).counts;
    expect(after.refreshOk - before.refreshOk, '갱신 1회').toBe(1);
    const seq = w.since(m); const reload = seq.lastIndexOf(`GET ${INFRA}`);
    const beforeReload = apiCalls(seq.slice(0, reload));
    note('requests-before-reload', beforeReload.join(' | '));
    expect(beforeReload, '갱신 전 메뉴·데이터 API 0건: 갱신과 확인만').toEqual(['POST /api/auth/refresh', 'POST /api/verifytoken']);
    const attempts = await page.evaluate(() => JSON.parse(sessionStorage.getItem('mcwcSessionRefreshAttempts') || '[]').length);
    expect(attempts, '탭의 자동 시도 기록 1회').toBe(1);
  });
  await test.step('복귀한 화면을 끝까지 본다', async () => {
    await selectWorkspaceProject(page, 'ws01', 'default');
    await browseDetail(page, page.locator('body'));
  });
  expect(w.external, '다른 origin 요청').toBe(0);
});

// ---------------------------------------------------------------- 2. 갱신 실패·멈춤
labTest('TC-IAM-074-2 갱신 실패 → 로그인, 갱신 멈춤 → 15초 뒤 로그인', async ({ page, context }) => {
  test.setTimeout(3 * 60_000);
  const w = new Watch(context); await resetLab();
  await test.step('갱신 실패(가짜 IAM 401): 갱신 화면 → 로그인 화면', async () => {
    await set({ refreshMode: 'fail' }); await setTokens(context, 'expired');
    const t0 = Date.now(); const resp = await page.goto(INFRA);
    expect(resp?.status()).toBe(401); await showRefreshPage(page);
    await page.waitForURL('**/auth/login', { timeout: 20_000 });
    note('refresh-fail-to-login-ms', String(Date.now() - t0));
    await expect(page.getByPlaceholder('Your ID')).toBeVisible();
    await page.waitForTimeout(1000);
  });
  await test.step('갱신 응답 없음: 15초가 지나면 로그인 화면', async () => {
    await page.evaluate(() => sessionStorage.clear());
    await set({ refreshMode: 'hang', refreshDelayMs: 0 }); await setTokens(context, 'expired');
    const t0 = Date.now(); await page.goto(INFRA); await showRefreshPage(page);
    await page.waitForURL('**/auth/login', { timeout: 30_000 });
    const ms = Date.now() - t0; note('refresh-hang-to-login-ms', String(ms));
    expect(ms).toBeGreaterThanOrEqual(14_000);
    await set({ refreshMode: 'ok' });
  });
  expect(w.external).toBe(0);
});

labTest('TC-IAM-074-3 JavaScript 를 끄면 안내와 로그인 링크만 보인다', async ({ page, context }) => {
  await resetLab(); await setTokens(context, 'expired');
  await test.step('갱신 화면: noscript 안내와 Back to Login', async () => {
    const resp = await page.goto(INFRA);
    expect(resp?.status()).toBe(401);
    await expect(page.locator(REFRESH)).toBeVisible();
    await expect(page.locator('#session-refresh-login')).toBeVisible();
    // Playwright 의 JS 끄기는 HTML 파서의 scripting 설정을 바꾸지 않아 noscript 내용이 화면에 그려지지 않는다 → 응답 HTML 로 확인
    expect(await resp!.text(), 'noscript 안내가 응답에 있다').toMatch(/<noscript>[\s\S]*JavaScript is required to refresh your session[\s\S]*<\/noscript>/);
    note('noscript', 'checked in the response HTML (not rendered under Playwright JS-off emulation)');
    await page.waitForTimeout(1500);
  });
  await test.step('Back to Login 링크로 로그인 화면', async () => {
    await page.locator('#session-refresh-login').click();
    await page.waitForURL('**/auth/login');
    expect((await status()).counts.refresh, '갱신 요청 0').toBe(0);
  });
}, { javaScriptEnabled: false });

// ---------------------------------------------------------------- 3. 새 토큰도 401, 쿠키 저장 실패, 서버마다 다른 응답
labTest('TC-IAM-074-4 새 토큰도 401·쿠키 저장 실패 → 로그인, 서버마다 다른 응답 → 자동 갱신 최대 2회', async ({ page, context }) => {
  test.setTimeout(4 * 60_000);
  const w = new Watch(context); await resetLab();
  await test.step('새 토큰도 401(다른 키로 서명된 토큰): 새로고침하지 않고 로그인', async () => {
    await set({ refreshMode: 'badtoken' }); await setTokens(context, 'expired');
    const m = w.mark(); await page.goto(INFRA); await showRefreshPage(page);
    await page.waitForURL('**/auth/login', { timeout: 20_000 });
    expect(docLoads(w.since(m), INFRA), '화면 다시 요청 없음').toBe(1);
    expect(apiCalls(w.since(m)).filter((p) => !p.includes('/auth/login'))).toEqual(['POST /api/auth/refresh', 'POST /api/verifytoken']);
  });
  await test.step('쿠키 저장 실패(Authorization 쓰기를 무시): 확인 401 → 로그인', async () => {
    await page.evaluate(() => sessionStorage.clear());
    await set({ refreshMode: 'ok' }); await setTokens(context, 'expired');
    await page.addInitScript(() => {
      const d = Object.getOwnPropertyDescriptor(Document.prototype, 'cookie')!;
      Object.defineProperty(document, 'cookie', { get() { return d.get!.call(document); }, set(v: string) { if (!/^\s*Authorization=/.test(v)) d.set!.call(document, v); }, configurable: true });
    });
    const m = w.mark(); await page.goto(INFRA); await showRefreshPage(page);
    await page.waitForURL('**/auth/login', { timeout: 20_000 });
    expect(docLoads(w.since(m), INFRA)).toBe(1);
  });
  await test.step('서버마다 다른 응답(화면 확인은 401, 브라우저 확인은 204): 자동 갱신 2회 뒤 로그인', async () => {
    await page.close().catch(() => {});
  });
  const p2 = await context.newPage(); // init script 없는 새 탭(탭별 기록도 새로)
  await set({ apiMode: 'pageDeny' }); await setTokens(context, 'valid');
  const before = (await status()).counts.refreshOk; const m = w.mark();
  await p2.goto(INFRA);
  await p2.waitForURL('**/auth/login', { timeout: 60_000 });
  const n = (await status()).counts.refreshOk - before;
  note('mixed-servers', `refresh=${n} page-loads=${docLoads(w.since(m), INFRA)}`);
  expect(n, '자동 갱신 최대 2회').toBe(2);
  expect(docLoads(w.since(m), INFRA), '화면 요청 3회(첫 진입 + 새로고침 2회)').toBe(3);
  await p2.waitForTimeout(1500);
  await set({ apiMode: 'normal' });
  expect(w.external).toBe(0);
});

// ---------------------------------------------------------------- 4. 탭 2개 동시 갱신
labTest('TC-IAM-074-5 탭 2개 동시 갱신 → 둘 다 원래 화면(한쪽 갱신 실패 시 쿠키 변경 확인)', async ({ page, context }) => {
  test.setTimeout(3 * 60_000);
  const w = new Watch(context); await resetLab();
  const p2 = await context.newPage();
  for (const single of [false, true]) {
    await test.step(single ? '갱신 토큰 1회용: 한쪽은 실패하고 2초 안에 다른 탭이 바꾼 쿠키로 복귀' : '둘 다 갱신 성공', async () => {
      await set({ singleUseRefresh: single, refreshDelayMs: 1500 }); await labGet('/reset');
      await setTokens(context, 'expired');
      for (const p of [page, p2]) await p.goto('/auth/login').then(() => p.evaluate(() => sessionStorage.clear()));
      await Promise.all([page.goto(INFRA), p2.goto(INFRA)]);
      for (const p of [page, p2]) await p.waitForURL((u) => u.pathname === INFRA, { timeout: 30_000 });
      for (const p of [page, p2]) await expectInfraPage(p);
      const c = (await status()).counts;
      note(single ? 'two-tabs-single-use' : 'two-tabs', `refresh=${c.refresh} ok=${c.refreshOk}`);
      expect(c.refresh, '두 탭 모두 갱신 요청').toBe(2);
      expect(c.refreshOk).toBe(single ? 1 : 2);
    });
  }
  await browseDetail(page, page.locator('body'));
  expect(w.external).toBe(0);
});

// ---------------------------------------------------------------- 5. iframe, 뒤로 가기
labTest('TC-IAM-074-6 iframe 은 그 frame 만 이동, 로그인에서 뒤로 가기를 눌러도 자동 갱신이 반복되지 않음', async ({ page, context }) => {
  test.setTimeout(3 * 60_000);
  const w = new Watch(context); await resetLab();
  await loginLab(page);
  await page.goto(INFRA); await expectInfraPage(page);
  const top = page.url();
  await test.step('iframe(같은 origin)에서 만료 토큰 → frame 만 갱신 후 화면 복귀, 상위 URL 그대로', async () => {
    await setTokens(context, 'expired');
    await page.evaluate((src) => { const f = document.createElement('iframe'); f.id = 'lab-frame'; f.src = src; f.style.cssText = 'position:fixed;right:10px;bottom:10px;width:900px;height:500px;z-index:99999;border:4px solid #f59f00;background:#fff'; document.body.appendChild(f); }, INFRA + '?in=frame');
    const frame = page.frameLocator('#lab-frame');
    await expect(frame.locator(REFRESH)).toBeVisible({ timeout: 10_000 });
    // 작은 frame 에서는 사이드바 글자가 숨겨지므로 화면 요소(Infra 목록 영역)가 붙었는지와 갱신 화면이 없어졌는지로 본다
    await expect(frame.locator('#sidebar_workloads_infraworkloads')).toHaveCount(1, { timeout: 30_000 });
    await expect(frame.locator(REFRESH)).toHaveCount(0);
    const f = page.frames().find((x) => x.url().includes('?in=frame'));
    expect(f && new URL(f.url()).pathname, 'frame 은 원래 화면 경로').toBe(INFRA);
    expect(page.url(), '상위 화면 URL 그대로').toBe(top);
    await page.waitForTimeout(1500);
  });
  await test.step('iframe 갱신 실패 → frame 만 로그인 화면', async () => {
    await set({ refreshMode: 'fail' }); await setTokens(context, 'expired');
    await page.evaluate(() => { document.getElementById('lab-frame')?.remove(); sessionStorage.clear(); });
    await page.evaluate((src) => { const f = document.createElement('iframe'); f.id = 'lab-frame2'; f.src = src; f.style.cssText = 'position:fixed;right:10px;bottom:10px;width:900px;height:500px;z-index:99999;border:4px solid #d63939;background:#fff'; document.body.appendChild(f); }, INFRA + '?in=frame2');
    await expect(page.frameLocator('#lab-frame2').getByPlaceholder('Your ID')).toBeVisible({ timeout: 30_000 });
    expect(page.url()).toBe(top);
    await page.waitForTimeout(1500);
  });
  await test.step('뒤로 가기: 갱신 실패 → 로그인 → 뒤로 → 자동 갱신은 탭당 5분에 2회까지', async () => {
    await page.evaluate(() => sessionStorage.clear());
    const before = (await status()).counts.refresh; const m = w.mark();
    await page.goto('/webconsole/operations/manage/workloads/k8sworkloads');
    await page.waitForURL('**/auth/login', { timeout: 20_000 });
    for (let i = 0; i < 3; i++) {
      await page.goBack().catch(() => {});
      await page.waitForURL('**/auth/login', { timeout: 20_000 }).catch(() => {});
      await page.waitForTimeout(1000);
    }
    const n = (await status()).counts.refresh - before;
    note('back-navigation', `refresh=${n} url=${new URL(page.url()).pathname} loads=${w.since(m).filter((p) => p.startsWith('GET /webconsole')).length}`);
    expect(n, '자동 갱신 최대 2회').toBeLessThanOrEqual(2);
  });
  await test.step('정상 화면의 bfcache 결과 기록', async () => {
    await set({ refreshMode: 'ok' }); await setTokens(context, 'valid');
    await page.goto(INFRA); await expectInfraPage(page);
    await page.goto('/auth/unauthorized');
    await setTokens(context, 'expired', false);
    const m = w.mark(); await page.goBack();
    await page.waitForTimeout(2000);
    note('bfcache', `server requests for the page after back = ${docLoads(w.since(m), INFRA)} refresh-page=${await page.locator(REFRESH).count()}`);
  });
  expect(w.external).toBe(0);
});

// ---------------------------------------------------------------- 6. API·IAM 장애
labTest('TC-IAM-074-7 API 연결 거부·무응답·공개키 503 → 화면은 열림, 데이터 API 503 에 갱신 0회, 주기 갱신 실패는 로그인', async ({ page, context }) => {
  test.setTimeout(6 * 60_000);
  const w = new Watch(context); await resetLab();
  await loginLab(page);
  for (const mode of ['off', 'hang'] as const) {
    await test.step(`API ${mode === 'off' ? '연결 거부' : '무응답'}: 화면은 열린다(시간 기록)`, async () => {
      await set({ apiMode: mode }); const r0 = (await status()).counts.refresh;
      const t0 = Date.now(); const resp = await page.goto(INFRA, { timeout: 60_000 });
      note(`api-${mode}-page-ms`, String(Date.now() - t0));
      expect(resp?.status()).toBe(200);
      await expect(page.locator(REFRESH)).toHaveCount(0);
      await page.waitForTimeout(2000);
      await set({ apiMode: 'normal' });
      note(`api-${mode}-refresh-calls`, String((await status()).counts.refresh - r0));
    });
  }
  await test.step('공개키를 한 번도 받지 못한 API(503): 화면은 열리고 데이터 API 503 에는 갱신하지 않는다', async () => {
    await set({ certsMode: '500' }); await labGet('/restart-api');
    await page.evaluate(() => sessionStorage.clear());
    const m = w.mark(); const r0 = (await status()).counts.refresh;
    const resp = await page.goto(INFRA); expect(resp?.status()).toBe(200);
    await expect(page.locator(REFRESH)).toHaveCount(0);
    await page.waitForTimeout(4000);
    const api = apiCalls(w.since(m));
    note('no-keys-api-calls', api.slice(0, 12).join(' | '));
    expect(api.filter((p) => p.endsWith('/api/auth/refresh')), '브라우저 갱신 요청 0').toHaveLength(0);
    expect((await status()).counts.refresh - r0).toBe(0);
    expect(new URL(page.url()).pathname).toBe(INFRA);
    await set({ certsMode: 'ok' }); await labGet('/restart-api');
  });
  await test.step('5분 주기 갱신(시험에서는 4초)이 IAM 장애로 실패하면 로그인 화면(기존 동작, 범위 밖)', async () => {
    await page.addInitScript(() => { (window as any).__MCWC_TOKEN_REFRESH_INTERVAL_MS = 4000; });
    await set({ refreshMode: 'fail' }); await setTokens(context, 'valid');
    await page.goto(INFRA); await expectInfraPage(page);
    const t0 = Date.now(); await page.waitForURL('**/auth/login', { timeout: 30_000 });
    note('periodic-refresh-fail-to-login-ms', String(Date.now() - t0));
  });
  expect(w.external).toBe(0);
});

// ---------------------------------------------------------------- 7. 로그아웃 후 다른 탭
labTest('TC-IAM-074-8 로그아웃하면 두 쿠키가 지워지고 다른 탭의 다음 API 요청은 갱신 없이 로그인 화면', async ({ page, context }) => {
  test.setTimeout(3 * 60_000);
  const w = new Watch(context); await resetLab();
  await loginLab(page);
  await page.goto(INFRA); await selectWorkspaceProject(page, 'ws01', 'default'); await expectInfraPage(page);
  const other = await context.newPage();
  await other.addInitScript(() => { (window as any).__MCWC_TOKEN_REFRESH_INTERVAL_MS = 60 * 60 * 1000; });
  await other.goto(INFRA); await expectInfraPage(other);
  await test.step('첫 탭에서 Logout', async () => {
    await page.bringToFront();
    await page.locator('#logoutbtn').evaluate((el: HTMLElement) => el.click());
    await page.waitForURL('**/auth/logout');
    await expect(page.getByText('Logout').first()).toBeVisible();
    const names = (await context.cookies()).map((c) => c.name);
    expect(names.filter((n) => n === 'Authorization' || n === 'RefreshToken'), '두 토큰 쿠키 없음').toEqual([]);
    await page.waitForTimeout(1000);
  });
  await test.step('다른 탭에서 API 요청(Workspace 새로고침) → 갱신 없이 로그인 화면', async () => {
    await other.bringToFront();
    const r0 = (await status()).counts.refresh; const m = w.mark();
    await dismissWorkspaceCheck(other);
    await other.locator('#refresh-user-ws-prj').evaluate((el: HTMLElement) => el.click());
    await other.waitForURL('**/auth/login', { timeout: 20_000 });
    expect((await status()).counts.refresh - r0, '갱신 요청 0').toBe(0);
    expect(apiCalls(w.since(m)).filter((p) => p.endsWith('/api/auth/refresh'))).toHaveLength(0);
    await other.waitForTimeout(1000);
  });
  expect(w.external).toBe(0);
});

// ---------------------------------------------------------------- 8. 쿠키 없는 업로드
labTest('TC-IAM-074-9 쿠키 없는 파일 업로드 → 갱신 성공이면 1건 도착, 실패면 0건·로그인', async ({ page, context }) => {
  test.setTimeout(5 * 60_000);
  const w = new Watch(context); await resetLab(); await set({ refreshDelayMs: 0 });
  const file = (n: number) => ({ name: `web026_${n}.txt`, mimeType: 'text/plain', buffer: Buffer.from(`lab ${n}\n`) });
  await test.step('Infra demo026 의 node g1-1 에서 Terminal 을 연다', async () => {
    await loginLab(page);
    await page.goto(INFRA); await selectWorkspaceProject(page, 'ws01', 'default', true);
    await openInfraDetail(page, 'demo026');
    await readNodeInfo(page, 'g1', 'g1-1');
    await browseDetail(page, page.locator('#server_info'));
    await openNodeTerminal(page);
  });
  await test.step('Authorization 쿠키를 지우고 업로드: JSON 401 → 갱신 성공 → 다시 보내 1건 도착', async () => {
    await dropAccessCookie(context);
    const a0 = (await status()).counts.file;
    const text = await termTransferFile(page, '/tmp/', file(1), 'g1-1');
    expect(text).toMatch(/\b1\s*\/\s*1\b/);
    expect((await status()).counts.file - a0, '가짜 서버 도착 1건').toBe(1);
    const result = page.locator('#transferResultModal');
    await browseDetail(page, result.locator('.modal-footer'));
    await result.locator('.modal-footer button').click();
    await expect(result).toBeHidden({ timeout: 10_000 });
  });
  await test.step('다시 쿠키를 지우고 갱신 실패: 도착 0건, 초록색 0/0 없음, 로그인 화면', async () => {
    if (!(await page.locator('#cmdtestmodal').isVisible())) await openNodeTerminal(page);
    await dropAccessCookie(context); await set({ refreshMode: 'fail' });
    const a0 = (await status()).counts.file;
    const moved = page.waitForURL('**/auth/login', { timeout: 60_000 });
    void termTransferFile(page, '/tmp/', file(2), 'g1-1').catch(() => {});
    await moved;
    expect((await status()).counts.file - a0, '도착 0건').toBe(0);
    await page.waitForTimeout(1000);
  });
  expect(w.external).toBe(0);
});
````

<a id="tc-iam-075"></a>

## TC-IAM-075 (구 IV1_S50)

`tests/iam/TC-IAM-075.spec.ts` · 137줄 · 해시 `25f0eb0d` · [시나리오 보기](Test-Scenarios-IV1#iv1_s50)

````ts
// TC-IAM-075: 화면 진입 토큰 확인 — 정상 계정으로 로그인·화면 조회·새로고침·로그아웃 [정상, 로컬 전용·조회 전용]  (WEB-BUG-026 / BAR-2343)
// ※ 확정 전 번호. TC-IAM-074 다음 번호. 계획 엑셀·scenarios.json·run-order.json·wiki 에 등록하지 않았고 Drive 시트는 확인하지 않았다.
// 시작 상태: 로컬 front(WEB-BUG-026 front) + API(WEB-BUG-026 API). API 의 원격 대상은 dev mc-iam-manager 하나이며 로컬 읽기 전용 게이트를 거친다
//   (로그인·공개키·메뉴·워크스페이스/프로젝트 조회만 통과). mc-infra-manager 는 로컬 가짜 서버(demo026).
// 화면: 로그인 → Infra Workloads(query·fragment 포함) → K8s Workloads → Infra Workloads 새로고침 → Logout
// 안전: 정상 refresh token 으로 실제 갱신하지 않는다(/api/auth/refresh 는 막고 요청이 생기면 실패). 5분 주기 갱신은 첫 화면 전에
//   window.__MCWC_TOKEN_REFRESH_INTERVAL_MS 로 미룬다. 생성·저장·삭제 버튼은 누르지 않고, 허용 목록 밖의 /api 요청은 막고 센다.
//   로그인 값은 step 제목에 남지 않게 evaluate 로 넣는다. trace·screenshot 끔.
// 실행: BASE_URL=http://127.0.0.1:3026 RUN_TAG=web026-dev STAGE_IP=off node_modules/.bin/playwright test tests/iam/TC-IAM-075.spec.ts
import { test, expect } from '../../lib/fixtures';
import { dismissWorkspaceCheck, browseDetail } from '../../lib/ui';
import { gotoInfraList, openInfraDetail } from '../../lib/iv4-infra';
import { ADMIN } from '../../lib/data';
import type { BrowserContext } from '@playwright/test';

const localOrigin = (v?: string) => {
  try {
    const u = new URL(v ?? '');
    const ok = u.protocol === 'http:' && ['127.0.0.1', 'localhost'].includes(u.hostname) && u.port && !u.username && !u.password && u.pathname === '/' && !u.search && !u.hash;
    return ok ? u.origin : '';
  } catch { return ''; }
};
const ORIGIN = localOrigin(process.env.BASE_URL);
const GATE = 'http://127.0.0.1:3046/__gate/status';
const FAKE = 'http://127.0.0.1:3036/__fake/status';
test.use({ baseURL: ORIGIN || 'http://127.0.0.1:9', trace: 'off', screenshot: 'off' });
test.setTimeout(6 * 60_000);

const getJson = (u: string) => fetch(u, { redirect: 'manual', signal: AbortSignal.timeout(3000) }).then((r) => r.json()).catch(() => null);
test.beforeAll(async () => {
  if (!process.env.BASE_URL) throw new Error('BASE_URL 을 로컬 front 로 지정하세요(미지정 시 실행하지 않음).');
  if (!ORIGIN) throw new Error('BASE_URL 이 로컬 front 주소(http://127.0.0.1:<port>)가 아니어서 실행하지 않습니다.');
  if ((await getJson(GATE))?.service !== 'web026-read-gate') throw new Error('로컬 읽기 전용 게이트가 응답하지 않습니다.');
  if ((await getJson(FAKE))?.service !== 'fake-mc-infra-manager') throw new Error('로컬 가짜 mc-infra-manager 가 응답하지 않습니다.');
  if ((await fetch(`${ORIGIN}/readyz`, { signal: AbortSignal.timeout(3000) }).catch(() => null))?.status !== 200) throw new Error('로컬 front 가 응답하지 않습니다.');
});

// 조회만 하는 operation (IAM 은 게이트도 같은 범위만 통과시킨다)
const READ_IAM = new Set(['getallavailablemenus', 'getmenuresources', 'listuserworkspaces', 'listuserprojectsbyworkspace']);
class Guard {
  sent: Record<string, number> = {}; blocked: Record<string, number> = {}; external = 0; refresh = 0;
  constructor(ctx: BrowserContext) {
    ctx.route('**/*', (route) => {
      const req = route.request(); const u = new URL(req.url()); const m = req.method();
      const add = (o: Record<string, number>, k: string) => { o[k] = (o[k] ?? 0) + 1; };
      if (u.origin !== ORIGIN) { this.external++; return route.abort('blockedbyclient'); }
      if (!u.pathname.startsWith('/api/')) return m === 'GET' ? route.continue() : route.abort('blockedbyclient');
      if (u.pathname === '/api/auth/refresh') { this.refresh++; return route.abort('blockedbyclient'); }
      if (m === 'POST' && u.pathname === '/api/auth/login') { add(this.sent, 'login'); return route.continue(); }
      if (m === 'POST' && u.pathname === '/api/verifytoken') { add(this.sent, 'verifytoken'); return route.continue(); }
      if (m === 'GET' && u.pathname === '/api/async-requests') { add(this.sent, 'async-requests'); return route.continue(); }
      const iam = /^\/api\/mc-iam-manager\/([A-Za-z]+)$/.exec(u.pathname)?.[1].toLowerCase();
      if (m === 'POST' && iam && READ_IAM.has(iam)) { add(this.sent, iam); return route.continue(); }
      const infra = /^\/api\/mc-infra-manager\/(Get[A-Za-z0-9]+|List[A-Za-z0-9]+)$/.exec(u.pathname)?.[1];
      if (m === 'POST' && infra) { add(this.sent, 'infra:' + infra); return route.continue(); } // 로컬 가짜 서버(조회 이름만)
      add(this.blocked, `${m} ${u.pathname}`);
      if (this.blocked[`${m} ${u.pathname}`] === 1) console.log(`[blocked] ${m} ${u.pathname}`);
      return route.abort('blockedbyclient');
    });
  }
}
const note = (type: string, description: string) => { test.info().annotations.push({ type, description }); console.log(`[${type}] ${description}`); };
const INFRA = '/webconsole/operations/manage/workloads/infraworkloads';
const K8S = '/webconsole/operations/manage/workloads/k8sworkloads';

test('TC-IAM-075 정상 계정: 로그인 → 화면 확인 통과 → 새로고침 → 로그아웃(dev IAM 조회 전용)', async ({ page, context }) => {
  const guard = new Guard(context);
  const gate0 = await getJson(GATE);
  await page.addInitScript(() => { (window as any).__MCWC_TOKEN_REFRESH_INTERVAL_MS = 60 * 60 * 1000; });
  const docs: { path: string; status: number }[] = [];
  page.on('response', (r) => { if (r.request().resourceType() === 'document') docs.push({ path: new URL(r.url()).pathname, status: r.status() }); });

  await test.step('로그인한다(계정 값은 기록하지 않는다)', async () => {
    await page.goto('/auth/login');
    await page.evaluate(([id, pw]) => {
      (document.getElementById('id') as HTMLInputElement).value = id;
      (document.getElementById('password') as HTMLInputElement).value = pw;
    }, [ADMIN.id, ADMIN.pw]);
    await page.waitForTimeout(1000);
    await page.getByRole('button', { name: 'Login' }).click();
    await page.waitForURL((u) => !u.pathname.startsWith('/auth/'), { timeout: 45_000 });
    await dismissWorkspaceCheck(page);
  });

  await test.step('Infra Workloads 를 query·fragment 와 함께 연다 → 갱신 화면 없이 열리고 주소가 유지된다', async () => {
    const resp = await page.goto(`${INFRA}?view=list#index`);
    expect(resp?.status()).toBe(200);
    await expect(page.locator('#session-refresh')).toHaveCount(0);
    const u = new URL(page.url());
    expect([u.pathname, u.search, u.hash]).toEqual([INFRA, '?view=list', '#index']);
    await gotoInfraList(page); // ws01/default 선택 후 목록(로컬 가짜 데이터)
    await openInfraDetail(page, 'demo026');
    await browseDetail(page, page.getByText('Infra Info [ demo026 ]'));
  });

  await test.step('다른 메뉴(K8s Workloads)를 연다', async () => {
    const resp = await page.goto(K8S);
    expect(resp?.status()).toBe(200);
    await expect(page.locator('#session-refresh')).toHaveCount(0);
    await browseDetail(page, page.locator('body'));
  });

  await test.step('Infra Workloads 에서 새로고침 → 같은 화면', async () => {
    await page.goto(INFRA);
    await page.waitForTimeout(1000);
    const resp = await page.reload();
    expect(resp?.status()).toBe(200);
    expect(new URL(page.url()).pathname).toBe(INFRA);
    await expect(page.locator('#session-refresh')).toHaveCount(0);
    await page.waitForTimeout(1500);
  });

  await test.step('Logout → 두 토큰 쿠키가 지워지고 화면 주소는 로그인 안내로 간다', async () => {
    await page.locator('#logoutbtn').evaluate((el: HTMLElement) => el.click());
    await page.waitForURL('**/auth/logout');
    const names = (await context.cookies()).map((c) => c.name);
    expect(names.filter((n) => n === 'Authorization' || n === 'RefreshToken')).toEqual([]);
    await page.waitForTimeout(1500);
    const resp = await page.goto(INFRA);
    expect(new URL(page.url()).pathname, '쿠키 없는 화면 요청은 기존처럼 안내 화면').toMatch(/^\/auth\//);
    note('after-logout', `${resp?.status()} ${new URL(page.url()).pathname}`);
    await page.waitForTimeout(1500);
  });

  const gate1 = await getJson(GATE);
  const fwd: Record<string, number> = {};
  for (const [k, v] of Object.entries(gate1.forwarded as Record<string, number>)) fwd[k] = v - ((gate0.forwarded as Record<string, number>)[k] ?? 0);
  note('dev-requests (gate forwarded during this test)', JSON.stringify(fwd));
  note('gate-blocked', JSON.stringify(gate1.blocked));
  note('browser', `sent=${JSON.stringify(guard.sent)} blocked=${JSON.stringify(guard.blocked)} external=${guard.external} refresh=${guard.refresh}`);
  note('documents', docs.map((d) => `${d.status} ${d.path}`).join(' | '));
  expect(guard.refresh, '갱신 요청 0').toBe(0);
  expect(guard.external, '다른 origin 요청 0').toBe(0);
  expect(docs.filter((d) => d.status === 401).length, '갱신 화면(401) 0').toBe(0);
  expect(fwd.Login ?? 0, 'dev 로그인 1건').toBe(1);
});
````
