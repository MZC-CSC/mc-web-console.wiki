# Test Specs — IV8 Data Migrations

> 생성: 2026-10-13 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV8_S01](#iv8_s01) | `tests/iv8/IV8_S01.spec.ts` | 18 | 4ea3ecd6 |
| [IV8_S02](#iv8_s02) | `tests/iv8/IV8_S02.spec.ts` | 15 | 8f0d208d |
| [IV8_S03](#iv8_s03) | `tests/iv8/IV8_S03.spec.ts` | 29 | 68f09f08 |
| [IV8_S04](#iv8_s04) | `tests/iv8/IV8_S04.spec.ts` | 70 | 0053808b |
| [IV8_S05](#iv8_s05) | `tests/iv8/IV8_S05.spec.ts` | 77 | c0646226 |
| [IV8_S06](#iv8_s06) | `tests/iv8/IV8_S06.spec.ts` | 67 | 7e508888 |
| [IV8_S07](#iv8_s07) | `tests/iv8/IV8_S07.spec.ts` | 81 | 36d69f1e |
| [IV8_S08](#iv8_s08) | `tests/iv8/IV8_S08.spec.ts` | 51 | 4f16b484 |
| [IV8_S09](#iv8_s09) | `tests/iv8/IV8_S09.spec.ts` | 34 | 07f95dc0 |
| [IV8_S10](#iv8_s10) | `tests/iv8/IV8_S10.spec.ts` | 31 | 76aa1e55 |

## IV8_S01

`tests/iv8/IV8_S01.spec.ts` · 18줄 · 해시 `4ea3ecd6` · [시나리오 보기](Test-Scenarios-IV8#iv8_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { loginAsAdmin } from '../../lib/ui';

// IV8_S01 : Data Migrations 진입 (iframe 핸드셰이크). 링크: /webconsole/_view/mcdatamigration
test('IV8_S01 Data Migrations 진입 (iframe 핸드셰이크)', async ({ page }) => {
  const t0 = Date.now();
  await loginAsAdmin(page);
  test.info().annotations.push({ type: 'login-ms', description: String(Date.now() - t0) });
  await page.getByText('Data Migrations', { exact: true }).first().click();
  await page.getByRole('link', { name: 'Migration', exact: true }).first().click();
  // stage 동시 부하 시 메뉴 클릭 후 15초 넘게 빈 화면이 유지된 적 있음(2026-10-02) → URL 전환 확인 후 iframe 을 넉넉히 대기
  await page.waitForURL(/mcdatamigration/, { timeout: 60_000 });
  await expect(page.locator('iframe').first()).toBeVisible({ timeout: 60_000 });
  const frame = page.frameLocator('iframe').first();
  await expect(frame.locator('#root, body').first()).toBeVisible({ timeout: 60_000 });
  test.info().annotations.push({ type: 'iframe-src', description: (await page.locator('iframe').first().getAttribute('src')) ?? '' });
});
````

## IV8_S02

`tests/iv8/IV8_S02.spec.ts` · 15줄 · 해시 `8f0d208d` · [시나리오 보기](Test-Scenarios-IV8#iv8_s02)

````ts
import { test, expect } from '../../lib/fixtures';
import { logout } from '../../lib/ui';

// IV8_S02 : 미로그인 상태에서 Data Migrations 직접 접근 (예상 실패)
test('IV8_S02 미로그인 상태에서 Data Migrations 직접 접근 (예상실패)', async ({ page }) => {
  await logout(page);
  const res = await page.goto('/webconsole/_view/mcdatamigration');
  test.info().annotations.push({ type: 'landed', description: `${res?.status()} ${page.url()}` });
  // 기대: 로그인/Unauthorized 화면으로 이동하고 콘텐츠(iframe) 미노출.
  // 2026-10-01 Playwright 실행: 1회차 /auth/unauthorized#cookieError, 이후 3회 '502 Bad Gateway'(같은 URL) → 현재 이 단언은 실패한다(제품 확인 필요).
  await expect(page).toHaveURL(/\/auth\/(login|unauthorized)/);
  await expect(page.getByRole('heading', { name: 'Unauthorized' }).or(page.getByPlaceholder('Your ID'))).toBeVisible();
  await expect(page.locator('iframe')).toHaveCount(0);
});
````

## IV8_S03

`tests/iv8/IV8_S03.spec.ts` · 29줄 · 해시 `68f09f08` · [시나리오 보기](Test-Scenarios-IV8#iv8_s03)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { apiRecorder, openDm, selectCred, ensureBucket, bucketName, dmBlocker, dmRegion } from '../../lib/iv8-os';

// IV8_S03 : Object Storage: Bucket 생성 → Bucket List 표시 [정상, CSP별]
// Data Migrations > Generate > Object Storage → Target credential 선택 → + Bucket(mcmp-e2e-v07-os{n}) → Bucket List·Target Bucket 드롭다운 확인
// 재실행 가능: 이미 있으면 생성은 건너뛰고 목록 표시만 확인한다.
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S03', c)} Object Storage: Bucket 생성 → Bucket List 표시`, async ({ page }) => {
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    const f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    api();
    const name = bucketName(c);
    const row = await ensureBucket(page, f, name, api);
    expect(row, 'Bucket List 행').toContain(name);
    // 목록에 올라와도 Status 가 Failed 면 CSP 생성 실패(2026-10-12 KT: MCMP 에 Failed 로 등록, cspResourceId 빈 값)
    expect(row, 'Bucket Status').not.toMatch(/\bFailed\b/i);
    // Region 지정 CSP 는 지정 리전에 생성됐는지 확인(2026-10-12: 자동 선택 af-south-1 로 생성된 이력)
    if (dmRegion(c)) expect(row, 'Bucket Region').toContain(dmRegion(c));
    // Target Bucket 드롭다운에도 표시
    await expect.poll(() => f.locator('select#newBucket option').allTextContents().then((o) => o.join(',')), { timeout: 30_000 }).toContain(name);
  });
}
````

## IV8_S04

`tests/iv8/IV8_S04.spec.ts` · 70줄 · 해시 `0053808b` · [시나리오 보기](Test-Scenarios-IV8#iv8_s04)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { apiRecorder, openDm, selectCred, selectBucket, bucketName, bucketRowText, readObjects, logHistory, dmBlocker, dmRegion } from '../../lib/iv8-os';

// IV8_S04 : Object Storage: 샘플 데이터 생성 (Generate) [정상, CSP별]
// Generate > Object Storage → Target credential·Region → Target Bucket(mcmp-e2e-v07-os{n}, IV8_S03) → TXT 만 1GB → Submit
// → 결과(Result)·API 응답, bucket Objects, Log Management(Object Storage / Generate) 확인
const TYPES = ['SQL', 'CSV', 'TXT', 'PNG', 'GIF', 'ZIP', 'JSON', 'XML', 'ServerJSON', 'ServerSQL'];
const SIZE_GB = '1'; // 기본 10GB → 1GB(시간·전송 비용)

for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S04', c)} Object Storage: 샘플 데이터 생성 (Generate)`, async ({ page }) => {
    test.setTimeout(45 * 60_000);
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    let f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    const name = bucketName(c);
    const row = await bucketRowText(f, name);
    test.skip(!row || /Failed/i.test(row), `선행 IV8_S03_${c.code} bucket ${name} 없음/실패: ${row || '(없음)'}`);
    if (dmRegion(c)) expect(row, 'bucket Region').toContain(dmRegion(c));
    await selectBucket(f, name);

    // TXT 만 체크, 크기 1GB
    for (const t of TYPES) {
      const cb = f.locator(`#check${t}`);
      if (await cb.count()) await cb.setChecked(t === 'TXT', { force: true });
    }
    await f.locator('#sizeTXT').fill(SIZE_GB);
    const checked = await f.evaluate((ts) => ts.filter((t) => (document.getElementById(`check${t}`) as HTMLInputElement | null)?.checked), TYPES);
    test.info().annotations.push({ type: 'generate-input', description: `bucket=${name}, checked=${checked.join(',')}, TXT=${SIZE_GB}GB` });
    expect(checked).toEqual(['TXT']);

    api();
    let genResp = '';
    page.on('response', async (r) => {
      if (/:3300\/generate\//i.test(r.url()) && r.request().method() !== 'GET') genResp = `${r.status()} ${r.url().replace(/^https?:\/\/[^/]+/, '')}`;
    });
    const t0 = Date.now();
    await f.locator('#submitBtn').click();
    // 완료 판단: generate API(POST) 응답 또는 Result 영역의 완료/실패 문구. 1GB 생성·업로드는 수 분 걸릴 수 있음
    const result = f.locator('#resultText');
    await expect.poll(async () => {
      const v = await result.inputValue().catch(() => '');
      return genResp || /(success|fail|error|complete|finished|done)/i.test(v) ? 'done' : '';
    }, { timeout: 40 * 60_000, intervals: [5000, 10_000, 30_000] }).toBe('done');
    await page.waitForTimeout(3000); // 응답 후 Result 갱신
    test.info().annotations.push({ type: 'generate-response', description: genResp || '(POST 응답 미확인, Result 문구로 판단)' });
    const text = (await result.inputValue()).trim();
    test.info().annotations.push({ type: 'generate-sec', description: String(Math.round((Date.now() - t0) / 1000)) });
    test.info().annotations.push({ type: 'generate-result', description: text.slice(-1200) });
    test.info().annotations.push({ type: 'generate-api', description: api().slice(0, 1500) || '(API 기록 없음)' });
    expect(text, 'Generate 결과').not.toMatch(/\b(fail(ed)?|error)\b/i);

    // bucket 객체 확인
    f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    const objs = await readObjects(page, f, name);
    if (objs) expect(objs.length, 'bucket 객체 수').toBeGreaterThan(0);

    // Log Management 이력
    const logs = await logHistory(page, 'Object Storage', 'Generate');
    // 최신 이력(첫 행)이 이 bucket 의 generate success 여야 한다
    expect(logs[0] ?? '', 'Log Management 최신 Generate 이력').toMatch(new RegExp(`generate .*${dmRegion(c) ? dmRegion(c) + ' ' : ''}${name} .*success`, 'i'));
  });
}
````

## IV8_S05

`tests/iv8/IV8_S05.spec.ts` · 77줄 · 해시 `c0646226` · [시나리오 보기](Test-Scenarios-IV8#iv8_s05)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, CSPS } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import {
  apiRecorder, openDm, selectCred, selectBucket, ensureBucket, bucketName, bucketRowText, readObjects, logHistory,
  nextStep, diagnose, dmBlocker, dmRegion,
} from '../../lib/iv8-os';

// IV8_S05 : Object Storage 마이그레이션 (Migration) [정상, CSP별]
// Migration > Object Storage 4단계: 1 Source(해당 CSP, mcmp-e2e-v07-os{n}) → 2 Diagnose → 3 Target(AWS os1m, AWS 행은 GCP os4m. 없으면 + Bucket) → 4 Diagnose → Submit
// → Result·API, 대상 bucket 객체 수 = 원본 Diagnose Object Count, Log Management(Migrate) 확인
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S05', c)} Object Storage 마이그레이션 (Migration)`, async ({ page }) => {
    test.setTimeout(60 * 60_000);
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const tc = CSPS.find((x) => x.code === (c.code === 'AWS' ? 'GCP' : 'AWS'))!; // 대상 CSP
    const src = bucketName(c);
    const dst = bucketName(tc, 'm');
    test.info().annotations.push({ type: 'route', description: `${c.code} ${src} → ${tc.code} ${dst}` });
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    let f = await openDm(page, 'Migration');

    // 1. Source
    await selectCred(page, f, c, 'sourceCredentialSelect');
    const srow = await bucketRowText(f, src);
    test.skip(!srow || /Failed/i.test(srow), `선행 IV8_S03/S04_${c.code} 원본 bucket ${src} 없음/실패: ${srow || '(없음)'}`);
    await selectBucket(f, src, 'sourceBucket');
    await nextStep(page, f, '#collapseOne');
    // 2. Diagnose Source
    const sd = await diagnose(page, f, 'src');
    expect(Number(sd.count), '원본 객체 수(IV8_S04 선행)').toBeGreaterThan(0);
    await nextStep(page, f, '#collapseTwo');
    // 3. Target (없으면 + Bucket 으로 생성)
    await selectCred(page, f, tc, 'targetCredentialSelect');
    api();
    const trow = await ensureBucket(page, f, dst, api, '#tgt-bkt-createBtn');
    expect(trow, '대상 bucket').not.toMatch(/\bFailed\b/i);
    if (dmRegion(tc)) expect(trow, '대상 bucket Region').toContain(dmRegion(tc));
    await selectBucket(f, dst, 'targetBucket');
    await nextStep(page, f, '#collapseThree');
    // 4. Diagnose Target (실행 전)
    const td = await diagnose(page, f, 'tgt');

    // Submit
    api();
    let migResp = '';
    page.on('response', (r) => { if (/:3300\/migrat/i.test(r.url()) && r.request().method() !== 'GET') migResp = `${r.status()} ${r.url().replace(/^https?:\/\/[^/]+/, '')}`; });
    const t0 = Date.now();
    await f.locator('#submitBtn').click();
    const result = f.locator('#resultText');
    await expect.poll(async () => {
      const v = await result.inputValue().catch(() => '');
      return migResp || /(success|fail|error|complete|finished)/i.test(v) ? 'done' : '';
    }, { timeout: 55 * 60_000, intervals: [5000, 10_000, 30_000] }).toBe('done');
    await page.waitForTimeout(3000);
    const text = (await result.inputValue()).trim();
    test.info().annotations.push({ type: 'migrate-sec', description: String(Math.round((Date.now() - t0) / 1000)) });
    test.info().annotations.push({ type: 'migrate-response', description: migResp || '(POST 응답 미확인)' });
    test.info().annotations.push({ type: 'migrate-result', description: text.slice(-1500) });
    test.info().annotations.push({ type: 'migrate-api', description: api().slice(0, 1500) || '(API 기록 없음)' });
    expect(text, 'Migration 결과').not.toMatch(/\b(fail(ed)?|error)\b/i);

    // 대상 bucket 객체 확인 (Generate 화면 Browse objects)
    f = await openDm(page, 'Generate');
    await selectCred(page, f, tc);
    const objs = await readObjects(page, f, dst);
    if (objs) expect(objs.length, '대상 bucket 객체(폴더) 수').toBeGreaterThan(0);
    test.info().annotations.push({ type: 'count-compare', description: `원본 Diagnose count=${sd.count}, 대상 Diagnose(실행 전) count=${td.count}` });

    // Log Management 최신 Migrate 이력
    const logs = await logHistory(page, 'Object Storage', 'Migrate');
    expect(logs[0] ?? '', 'Log Management 최신 Migrate 이력').toMatch(/migrat.*success/i);
  });
}
````

## IV8_S06

`tests/iv8/IV8_S06.spec.ts` · 67줄 · 해시 `7e508888` · [시나리오 보기](Test-Scenarios-IV8#iv8_s06)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import {
  apiRecorder, openDm, selectCred, selectBucket, bucketName, bucketRowText, backupName, backupRowText, logHistory, dmBlocker, dmRegion,
} from '../../lib/iv8-os';

// IV8_S06 : Object Storage 백업 (Back Up) [정상, CSP별]
// Back Up > Object Storage → Source credential·Region·Bucket(mcmp-e2e-v07-os{n}) → Backup Name(mcmp-e2e-v07-bk{n}) → Submit
// → Result·API, Backup List(Back Up·Restore 화면) 표시, Log Management(Backup) 확인
// 재실행 가능: 같은 이름의 백업이 이미 있으면 생성은 건너뛰고 목록 표시만 확인한다.
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S06', c)} Object Storage 백업 (Back Up)`, async ({ page }) => {
    test.setTimeout(60 * 60_000);
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const src = bucketName(c);
    const bk = backupName(c);
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    let f = await openDm(page, 'Back Up');
    await selectCred(page, f, c, 'sourceCredentialSelect');
    const srow = await bucketRowText(f, src);
    test.skip(!srow || /Failed/i.test(srow), `선행 IV8_S03/S04_${c.code} 원본 bucket ${src} 없음/실패: ${srow || '(없음)'}`);
    if (dmRegion(c)) expect(srow, '원본 bucket Region').toContain(dmRegion(c));

    const before = await backupRowText(f, bk);
    if (before) {
      test.info().annotations.push({ type: 'backup-exists', description: `${bk} 이미 있음 → 생성 건너뜀: ${before}` });
    } else {
      await selectBucket(f, src, 'sourceBucket');
      await f.locator('#backup-name').fill(bk);
      api();
      let bkResp = '';
      page.on('response', (r) => { if (/:3300\/backup/i.test(r.url()) && r.request().method() === 'POST') bkResp = `${r.status()} ${r.url().replace(/^https?:\/\/[^/]+/, '')}`; });
      const t0 = Date.now();
      await f.locator('#submitBtn').click();
      const result = f.locator('#resultText');
      await expect.poll(async () => {
        const v = await result.inputValue().catch(() => '');
        return bkResp || /(success|fail|error|complete|finished)/i.test(v) ? 'done' : '';
      }, { timeout: 55 * 60_000, intervals: [5000, 10_000, 30_000] }).toBe('done');
      await page.waitForTimeout(3000);
      const text = (await result.inputValue()).trim();
      test.info().annotations.push({ type: 'backup-sec', description: String(Math.round((Date.now() - t0) / 1000)) });
      test.info().annotations.push({ type: 'backup-response', description: bkResp || '(POST 응답 미확인)' });
      test.info().annotations.push({ type: 'backup-result', description: text.slice(-1500) });
      test.info().annotations.push({ type: 'backup-api', description: api().slice(0, 1500) || '(API 기록 없음)' });
      expect(text, 'Back Up 결과').not.toMatch(/\b(fail(ed)?|error)\b/i);
    }

    // Backup List: Back Up 화면(새로 열기) / Restore 화면
    f = await openDm(page, 'Back Up');
    await expect.poll(() => backupRowText(f, bk), { timeout: 60_000 }).not.toBe('');
    const r1 = await backupRowText(f, bk);
    test.info().annotations.push({ type: 'backup-list(backup)', description: r1 });
    expect(r1, '백업 상태').not.toMatch(/\bFailed\b/i);
    f = await openDm(page, 'Restore');
    await expect.poll(() => backupRowText(f, bk), { timeout: 60_000 }).not.toBe('');
    test.info().annotations.push({ type: 'backup-list(restore)', description: await backupRowText(f, bk) });

    // Log Management 최신 Backup 이력
    const logs = await logHistory(page, 'Object Storage', 'Backup');
    expect(logs[0] ?? '', 'Log Management 최신 Backup 이력').toMatch(/backup.*success/i);
  });
}
````

## IV8_S07

`tests/iv8/IV8_S07.spec.ts` · 81줄 · 해시 `36d69f1e` · [시나리오 보기](Test-Scenarios-IV8#iv8_s07)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import {
  apiRecorder, openDm, selectCred, selectBucket, ensureBucket, bucketName, backupName, backupRowText, readObjects, listFolder, logHistory, dmBlocker, dmRegion,
} from '../../lib/iv8-os';

// IV8_S07 : Object Storage 복구 (Restore) [정상, CSP별]
// Restore > Object Storage → Source Backup List 에서 mcmp-e2e-v07-bk{n}(IV8_S06) 행 선택 → Target credential·Region → + Bucket mcmp-e2e-v07-os{n}r → Submit
// → Result·API, 대상 bucket 객체(원본 os{n} 과 같은 datamold 폴더), Log Management(Restore) 확인
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S07', c)} Object Storage 복구 (Restore)`, async ({ page }) => {
    test.setTimeout(60 * 60_000);
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const bk = backupName(c);
    const dst = bucketName(c, 'r');
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    let f = await openDm(page, 'Restore');

    // Source: Backup List 행 선택
    await expect.poll(() => backupRowText(f, bk), { timeout: 60_000 }).not.toBe('');
    const brow = await backupRowText(f, bk);
    test.skip(!/completed/i.test(brow), `선행 IV8_S06_${c.code} 백업 ${bk} 없음/미완료: ${brow}`);
    const row = f.locator(`tr.backup-row[data-name="${bk}"]`).first();
    await row.locator('td', { hasText: bk }).first().click();
    await page.waitForTimeout(1500);
    const sel = await row.evaluate((r) => ({ cls: r.className, checked: (r.querySelector('input[type=checkbox]') as HTMLInputElement | null)?.checked ?? null, id: (r as HTMLElement).dataset.id ?? '' }));
    const label = await f.locator('#sourcePointLabel').inputValue().catch(() => '');
    test.info().annotations.push({ type: 'backup-select', description: `${brow} | row class=${sel.cls} checked=${sel.checked} | Source label=${label}` });

    // Target: credential·Region → + Bucket(res) → Target Bucket
    await selectCred(page, f, c, 'targetCredentialSelect');
    api();
    const trow = await ensureBucket(page, f, dst, api, '#res-bkt-createBtn');
    expect(trow, '대상 bucket').not.toMatch(/\bFailed\b/i);
    if (dmRegion(c)) expect(trow, '대상 bucket Region').toContain(dmRegion(c));
    await selectBucket(f, dst, 'targetBucket');

    // Submit
    api();
    let rsResp = '';
    page.on('response', (r) => { if (/:3300\/restore/i.test(r.url()) && r.request().method() === 'POST') rsResp = `${r.status()} ${r.url().replace(/^https?:\/\/[^/]+/, '')}`; });
    const t0 = Date.now();
    await f.locator('#submitBtn').click();
    const result = f.locator('#resultText');
    await expect.poll(async () => {
      const v = await result.inputValue().catch(() => '');
      return rsResp || /(success|fail|error|complete|finished)/i.test(v) ? 'done' : '';
    }, { timeout: 55 * 60_000, intervals: [5000, 10_000, 30_000] }).toBe('done');
    await page.waitForTimeout(3000);
    const text = (await result.inputValue()).trim();
    test.info().annotations.push({ type: 'restore-sec', description: String(Math.round((Date.now() - t0) / 1000)) });
    test.info().annotations.push({ type: 'restore-response', description: rsResp || '(POST 응답 미확인)' });
    test.info().annotations.push({ type: 'restore-result', description: text.slice(-1500) });
    test.info().annotations.push({ type: 'restore-api', description: api().slice(0, 1500) || '(API 기록 없음)' });
    expect(text, 'Restore 결과').not.toMatch(/\b(fail(ed)?|error)\b/i);

    // 대상 bucket 객체: 원본(os{n})과 같은 datamold 폴더가 있어야 한다.
    // 2026-10-12 AWS 확인: 복구 데이터는 원래 경로가 아니라 '{백업 id}/' 접두 폴더 아래에 원본 구조 그대로 들어간다 → 접두 폴더가 있으면 그 안을 비교
    f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    const srcObjs = await readObjects(page, f, bucketName(c));
    let dstObjs = await readObjects(page, f, dst);
    const top = (dstObjs ?? []).map((t) => t.split(' ')[0]);
    if (sel.id && top.some((k) => k.startsWith(sel.id))) {
      test.info().annotations.push({ type: 'restore-prefix', description: `복구 위치: ${dst}/${sel.id}/ (원래 경로 아님)` });
      dstObjs = await listFolder(page, f, dst, sel.id);
    }
    const folders = (o: string[] | null) => (o ?? []).filter((t) => /datamold/.test(t)).sort();
    test.info().annotations.push({ type: 'compare', description: `원본 ${folders(srcObjs).join(', ')} / 복구 ${folders(dstObjs).join(', ')}` });
    expect(folders(dstObjs), '복구된 datamold 폴더(이름·항목 수) = 원본').toEqual(folders(srcObjs));
    expect(folders(dstObjs).length, '복구된 폴더 수').toBeGreaterThan(0);

    // Log Management 최신 Restore 이력
    const logs = await logHistory(page, 'Object Storage', 'Restore');
    expect(logs[0] ?? '', 'Log Management 최신 Restore 이력').toMatch(/restore.*success/i);
  });
}
````

## IV8_S08

`tests/iv8/IV8_S08.spec.ts` · 51줄 · 해시 `4f16b484` · [시나리오 보기](Test-Scenarios-IV8#iv8_s08)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, CSPS } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { apiRecorder, openDm, selectCred, deleteBucket, deleteBackup, bucketName, backupName, bucketRowText, backupRowText, dmBlocker } from '../../lib/iv8-os';

// IV8_S08 : Object Storage: 테스트 자원 정리 — Bucket·백업 삭제 [정상, CSP별]
// 삭제 대상(이 행이 S03~S07 에서 만든 것):
//   ① 자기 CSP bucket mcmp-e2e-v07-os{n}(S03), os{n}r(S07)
//   ② S05 Migration 대상 bucket: AWS 행 → GCP os4m, 다른 행 → AWS os1m (2026-10-12 사용자 지시로 정리 범위 확장)
//   ③ S06 백업 mcmp-e2e-v07-bk{n} (Restore 화면 Backup List)
// Generate > Object Storage 의 Bucket List 에서 체크 → Delete → 이름 입력 확인. 없는 자원은 건너뛴다(최소 1개는 삭제돼야 PASS).
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV8_S08', c)} Object Storage: Bucket 삭제 (테스트 자원 정리)`, async ({ page }) => {
    const why = dmBlocker(c);
    test.skip(!!why, why);
    const tc = CSPS.find((x) => x.code === (c.code === 'AWS' ? 'GCP' : 'AWS'))!; // S05 대상 CSP
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    const deleted: string[] = [];

    // ③ 백업 먼저(원본 bucket 정보를 참조하므로 bucket 보다 먼저 지운다)
    let f = await openDm(page, 'Restore');
    await page.waitForTimeout(3000);
    const bk = backupName(c);
    if (await deleteBackup(page, f, bk, api)) deleted.push(`backup ${bk}`);

    // ① 자기 CSP bucket
    f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    api();
    for (const n of [bucketName(c), bucketName(c, 'r')]) if (await deleteBucket(page, f, n, api)) deleted.push(`${c.code} ${n}`);
    // ② S05 대상 bucket(다른 CSP)
    f = await openDm(page, 'Generate');
    await selectCred(page, f, tc);
    api();
    const mig = bucketName(tc, 'm');
    if (await deleteBucket(page, f, mig, api)) deleted.push(`${tc.code} ${mig}`);

    test.info().annotations.push({ type: 'deleted', description: deleted.join(', ') || '(없음)' });
    expect(deleted.length, '삭제한 자원 수(하나도 없으면 IV8_S03~S07 선행 필요)').toBeGreaterThan(0);
    expect(await bucketRowText(f, mig), `${mig} 목록에서 제거`).toBe('');
    // 최종 확인: 남은 자원 없음
    f = await openDm(page, 'Generate');
    await selectCred(page, f, c);
    for (const n of [bucketName(c), bucketName(c, 'r')]) expect(await bucketRowText(f, n), `${n} 목록에서 제거`).toBe('');
    f = await openDm(page, 'Restore');
    await page.waitForTimeout(3000);
    expect(await backupRowText(f, bk), `${bk} Backup List 에서 제거`).toBe('');
  });
}
````

## IV8_S09

`tests/iv8/IV8_S09.spec.ts` · 34줄 · 해시 `07f95dc0` · [시나리오 보기](Test-Scenarios-IV8#iv8_s09)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { apiRecorder } from '../../lib/iv8-os';
import { openSql, ensureRdb, rdbOf, refreshRow, PENDING } from '../../lib/iv8-rdb';

// IV8_S09 : SQL Database: RDBMS 인스턴스 생성 → Instance List 표시 [정상, CSP별 AWS·GCP] (TC-DATA-018)
// Data Migrations > Generate > SQL Database 탭 → credential 선택(Region 지정) → + Instance → 엔진/버전/Class/ID/계정 입력 → Create → Instance List 에 표시
// AWS: mysql 8.4.11 / db.m5.large / mcmp. GCP: MYSQL 8_4 / db-n1-standard-1 / root(화면에서 root 만 허용). 재실행 가능(이미 있으면 생성 생략).
for (const c of activeCsps(['AWS', 'GCP'])) {
  test(`${tid('IV8_S09', c)} SQL Database: RDBMS 인스턴스 생성 → Instance List 표시`, async ({ page }) => {
    test.setTimeout(40 * 60_000);
    const r = rdbOf(c);
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    const f = await openSql(page, c);
    api();
    const row = await ensureRdb(page, f, c, r, api);
    expect(row, 'Instance List 행').toContain(r.id);
    expect(row, 'Instance Class 표시').toContain(r.classText);
    // 생성 진행 상태(creating 등)가 끝날 때까지 갱신하며 대기(최대 25분) — 삭제 시나리오(S10)가 안정적으로 지울 수 있게 한다
    let cur = row;
    const t0 = Date.now();
    while ((!cur || PENDING.test(cur)) && Date.now() - t0 < 25 * 60_000) { // 빈 값(목록 재조회 중)은 완료로 보지 않는다
      await page.waitForTimeout(30_000);
      cur = (await refreshRow(page, c, r.id)).text || cur;
    }
    test.info().annotations.push({ type: 'rdb-final', description: `${Math.round((Date.now() - t0) / 1000)}s 대기 후: ${cur}` });
    expect(cur, '최종 Instance List 행').toContain(r.id);
    expect(cur, '인스턴스 상태').not.toMatch(/fail|error/i);
    expect(cur, '생성 완료 상태(creating 종료)').not.toMatch(PENDING);
  });
}
````

## IV8_S10

`tests/iv8/IV8_S10.spec.ts` · 31줄 · 해시 `76aa1e55` · [시나리오 보기](Test-Scenarios-IV8#iv8_s10)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { loginAsAdmin } from '../../lib/ui';
import { apiRecorder } from '../../lib/iv8-os';
import { openSql, deleteRdb, rdbOf, rdbRowText, refreshRow } from '../../lib/iv8-rdb';

// IV8_S10 : SQL Database: RDBMS 인스턴스 삭제 (테스트 자원 정리) [정상, CSP별 AWS·GCP] (TC-DATA-019)
// Data Migrations > Generate > SQL Database 탭 → credential 선택 → Instance List 에서 S09 인스턴스 체크 → Delete → 확인 팝업에 인스턴스 이름 입력 → Delete → 목록에서 사라짐 확인
// 가이드의 Restore > SQL Database 백업(bk2) 삭제는 백업을 만드는 시나리오가 없어 이번 범위에서 제외(2026-10-13).
for (const c of activeCsps(['AWS', 'GCP'])) {
  test(`${tid('IV8_S10', c)} SQL Database: RDBMS 인스턴스 삭제 (테스트 자원 정리)`, async ({ page }) => {
    test.setTimeout(40 * 60_000);
    const r = rdbOf(c);
    const api = apiRecorder(page);
    await loginAsAdmin(page);
    const f = await openSql(page, c);
    api();
    const deleted = await deleteRdb(page, f, r, api);
    expect(deleted, `${r.id} 가 Instance List 에 있어야 한다(IV8_S09 선행)`).toBe(true);
    // 삭제는 CSP 에서 수 분 걸린다: 목록을 갱신하며 행이 사라질 때까지 대기(최대 30분)
    const t0 = Date.now();
    let cur = await rdbRowText(f, r.id);
    while (cur && Date.now() - t0 < 30 * 60_000) {
      await page.waitForTimeout(30_000);
      cur = (await refreshRow(page, c, r.id)).text;
      test.info().annotations.push({ type: 'rdb-poll', description: `${Math.round((Date.now() - t0) / 1000)}s: ${cur || '(행 없음)'}` });
    }
    expect(cur, `${r.id} 목록에서 제거`).toBe('');
  });
}
````
