# Test Specs — COST (mc-cost-optimizer)

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

mc-cost-optimizer 기능 TC 의 Playwright(TypeScript) spec 소스입니다. 절마다 앵커는 `#<TC-ID 소문자>`(예: `#tc-cost-001`)이고, 제목 끝 `(구 …)` 는 이전 시나리오 번호입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| TC | 구 번호 | 파일 | 줄 | 해시 |
|---|---|---|---|---|
| [TC-COST-001](#tc-cost-001) | IV6_S02 | `tests/cost/TC-COST-001.spec.ts` | 26 | f7912c9b |
| [TC-COST-002](#tc-cost-002) | IV6_S07 | `tests/cost/TC-COST-002.spec.ts` | 13 | 6b25d95e |
| [TC-COST-003](#tc-cost-003) | IV6_S08 | `tests/cost/TC-COST-003.spec.ts` | 13 | 018b4066 |
| [TC-COST-004](#tc-cost-004) | IV6_S09 | `tests/cost/TC-COST-004.spec.ts` | 13 | 5b74bc49 |
| [TC-COST-005](#tc-cost-005) | IV6_S10 | `tests/cost/TC-COST-005.spec.ts` | 20 | 1f3aca20 |
| [TC-COST-006](#tc-cost-006) | IV6_S11 | `tests/cost/TC-COST-006.spec.ts` | 104 | 70c2c6aa |
| [TC-COST-007](#tc-cost-007) | IV6_S01 | `tests/cost/TC-COST-007.spec.ts` | 26 | 2f8138a3 |
| [TC-COST-008](#tc-cost-008) | IV6_S03 | `tests/cost/TC-COST-008.spec.ts` | 21 | 96736857 |
| [TC-COST-009](#tc-cost-009) | IV6_S04 | `tests/cost/TC-COST-009.spec.ts` | 11 | 8f983924 |
| [TC-COST-010](#tc-cost-010) | IV6_S05 | `tests/cost/TC-COST-010.spec.ts` | 12 | ea11dc02 |
| [TC-COST-011](#tc-cost-011) | IV6_S06 | `tests/cost/TC-COST-011.spec.ts` | 14 | 49f8e4ab |
| [TC-COST-012](#tc-cost-012) | IV6_S12 | `tests/cost/TC-COST-012.spec.ts` | 13 | 0c09f6b6 |
| [TC-COST-013](#tc-cost-013) | IV6_S13 | `tests/cost/TC-COST-013.spec.ts` | 63 | 839625b4 |
| [TC-COST-014](#tc-cost-014) | IV6_S14 | `tests/cost/TC-COST-014.spec.ts` | 48 | 7d408dc1 |
| [TC-COST-015](#tc-cost-015) | IV6_S15 | `tests/cost/TC-COST-015.spec.ts` | 87 | aee6a31e |
| [TC-COST-016](#tc-cost-016) | IV6_S16 | `tests/cost/TC-COST-016.spec.ts` | 37 | 8b0303cf |
| [TC-COST-017](#tc-cost-017) | IV6_S17 | `tests/cost/TC-COST-017.spec.ts` | 57 | dab34164 |
| [TC-COST-018](#tc-cost-018) | IV6_S18 | `tests/cost/TC-COST-018.spec.ts` | 29 | ec9c64f2 |
| [TC-COST-019](#tc-cost-019) | IV6_S19 | `tests/cost/TC-COST-019.spec.ts` | 36 | 511d79c3 |
| [TC-COST-020](#tc-cost-020) | IV6_S20 | `tests/cost/TC-COST-020.spec.ts` | 40 | 23a84918 |

<a id="tc-cost-001"></a>

## TC-COST-001 (구 IV6_S02)

`tests/cost/TC-COST-001.spec.ts` · 26줄 · 해시 `f7912c9b` · [시나리오 보기](Test-Scenarios-IV6#iv6_s02)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { openCostSetupTab, closeModal } from '../../lib/cost';

// TC-COST-001 : Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) [CSP별]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Billing Report > Cost Setup 모달 > CSP 탭 (현재 AWS·GCP 탭만 제공 → 탭 없는 CSP 는 SKIP)
// 판정: AWS — 설정 완료(Configured / CUR setup is complete / S3 BUCKET / CUR REPORT) 또는 설정 단계 화면,
//       GCP — Dataset / Billing Export / Table Detection 단계 표시(완료 전 Waiting for Table). 조회만(Reconfigure·Change·Check Now 안 누름)
for (const c of activeCsps()) {
  test(`${tid('TC-COST-001', c)} Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) (구 IV6_S02)`, async ({ page }) => {
    const { modal, tabs, has } = await openCostSetupTab(page, c);
    test.skip(!has, `Cost Setup 탭 없음(현재 탭: ${tabs.join(', ')}) - SKIP`);
    const text = (await modal.innerText()).replace(/\s+/g, ' ');
    test.info().annotations.push({ type: 'cost-setup-state', description: text.slice(0, 500) });
    if (c.code === 'AWS') {
      expect(text, 'AWS 탭 설정 상태').toMatch(/Configured|CUR setup|S3 BUCKET|Setup/i);
    } else if (c.code === 'GCP') {
      expect(text, 'GCP 설정 단계').toMatch(/Dataset/);
      expect(text, 'GCP 설정 단계').toMatch(/Billing Export/);
      expect(text, 'GCP 설정 단계').toMatch(/Table Detection/);
    } else {
      expect(text.length, `${c.name} 탭 내용`).toBeGreaterThan(30);
    }
    await closeModal(modal);
  });
}
````

<a id="tc-cost-002"></a>

## TC-COST-002 (구 IV6_S07)

`tests/cost/TC-COST-002.spec.ts` · 13줄 · 해시 `6b25d95e` · [시나리오 보기](Test-Scenarios-IV6#iv6_s07)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// TC-COST-002 : 비용 수집 결과 화면 반영: NCP (TC-COST-002)
// 시트 절차(NCP 청구 API 배치 :8094)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 NCP 금액 > 0, Invoices 에 NCP 행, Dash Board Top 5 에 NCP 서비스.
// 금액이 없으면 수집 사전 설정(NCP API 인증키·Billing 조회 권한) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['NCP'])) {
  test(`${tid('TC-COST-002', c)} 비용 수집 결과 화면 반영: NCP (구 IV6_S07)`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

<a id="tc-cost-003"></a>

## TC-COST-003 (구 IV6_S08)

`tests/cost/TC-COST-003.spec.ts` · 13줄 · 해시 `018b4066` · [시나리오 보기](Test-Scenarios-IV6#iv6_s08)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// TC-COST-003 : 비용 수집 결과 화면 반영: Azure (TC-COST-003)
// 시트 절차(Azure Cost Management 배치 :8093)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 Azure 금액 > 0, Invoices 에 Azure 행, Dash Board Top 5 에 Azure 서비스.
// 금액이 없으면 수집 사전 설정(Entra ID 앱·Cost Management Reader 역할) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['Azure'])) {
  test(`${tid('TC-COST-003', c)} 비용 수집 결과 화면 반영: Azure (구 IV6_S08)`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

<a id="tc-cost-004"></a>

## TC-COST-004 (구 IV6_S09)

`tests/cost/TC-COST-004.spec.ts` · 13줄 · 해시 `5b74bc49` · [시나리오 보기](Test-Scenarios-IV6#iv6_s09)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// TC-COST-004 : 비용 수집 결과 화면 반영: GCP (TC-COST-004)
// 시트 절차(GCP BigQuery 비용 수집 :8095)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 GCP 금액 > 0, Invoices 에 GCP 행, Dash Board Top 5 에 GCP 서비스.
// 금액이 없으면 수집 사전 설정(BigQuery 비용 내보내기·서비스 계정) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['GCP'])) {
  test(`${tid('TC-COST-004', c)} 비용 수집 결과 화면 반영: GCP (구 IV6_S09)`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

<a id="tc-cost-005"></a>

## TC-COST-005 (구 IV6_S10)

`tests/cost/TC-COST-005.spec.ts` · 20줄 · 해시 `1f3aca20` · [시나리오 보기](Test-Scenarios-IV6#iv6_s10)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame } from '../../lib/cost';

// TC-COST-005 : Alarm: 알림 채널 설정 (Gmail / Slack) [공통] (TC-COST-005)
// 시트 절차: Alarm 페이지 'Mailing Apply/Guide'·'Slack Apply/Guide' → 계정·토큰 입력 → Save → Mail/Slack Test 수신
// mc-web-console 의 Cost Analysis > Alarm 화면에서 해당 기능을 찾고(조회만), 없거나 사전 설정(Gmail 앱 비밀번호·Slack 토큰)이 없으면 SKIP(사용자 지시 2026-10-14)
// 사전 설정이 있으면 COST_MAIL_USER·COST_MAIL_APP_PW·COST_SLACK_TOKEN·COST_SLACK_CHANNEL 환경변수로 넘긴다(값은 리포트에 남기지 않음)
test('TC-COST-005 Alarm: 알림 채널 설정 (Gmail / Slack) (구 IV6_S10)', async ({ page }) => {
  const text = await openCost(page, 'alarm');
  const f = costFrame(page);
  const controls = await f.evaluate(() => [...document.querySelectorAll('button, a, [role=tab]')].map((e) => (e.textContent || '').trim().replace(/\s+/g, ' ')).filter((t) => t && t.length < 60));
  const mailSlack = controls.filter((t) => /mail|slack|gmail/i.test(t));
  test.info().annotations.push({ type: 'alarm-controls', description: controls.join(' | ').slice(0, 600) });
  test.info().annotations.push({ type: 'mail-slack', description: mailSlack.length ? mailSlack.join(', ') : 'Alarm 화면에 Gmail/Slack 채널 설정 버튼 없음' });
  test.skip(!mailSlack.length, 'Alarm 화면에 Gmail/Slack 채널 설정(Mailing/Slack Apply·Guide) 기능 없음 — 현 화면 미제공(SKIP)');
  const hasKeys = !!(process.env.COST_MAIL_USER && process.env.COST_MAIL_APP_PW) || !!(process.env.COST_SLACK_TOKEN && process.env.COST_SLACK_CHANNEL);
  test.skip(!hasKeys, 'Gmail 앱 비밀번호 / Slack 토큰 사전 설정 없음(SKIP)');
  expect(text).toBeTruthy(); // 채널 설정 UI 가 생기면 저장·테스트 발송 단계를 추가한다
});
````

<a id="tc-cost-006"></a>

## TC-COST-006 (구 IV6_S11)

`tests/cost/TC-COST-006.spec.ts` · 104줄 · 해시 `70c2c6aa` · [시나리오 보기](Test-Scenarios-IV6#iv6_s11)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, llmKeyStatus } from '../../lib/cost';

// TC-COST-006 : LLM API 키 등록과 자원 추천 실행 [정상, 공통] (TC-COST-006)
// 시트 절차: ① Alarm > Resource Recommendation 진입 ② API Key Management → 해당 Provider 행에 키 입력 → Save
//            ③ 모달 재오픈 시 ✓ + 입력칸 마스킹/비활성 ④ Provider 선택 → 인스턴스 선택 → Recommend → 결과 카드(recommendation/reasoning/confidence)
// 테스트 데이터: "Claude, GPT, Gemini 각 항목에 맞는 api 키 등록" → Provider 는 COST_LLM_PROVIDER(기본 anthropic, 2026-10-29 Claude 키로 진행)
// 키 값은 env(ANTHROPIC_API_KEY / OPENAI_API_KEY / GEMINI_API_KEY)로만 받고 어노테이션·trace 에 남기지 않는다(trace off)
// 메트릭 없는 인스턴스는 백엔드가 LLM 호출 없이 INSUFFICIENT DATA 로 끝냄 → 실제 LLM 응답(confidence 카드) 1건 이상을 PASS 기준으로 둔다
// Provider/Model 은 <select> 가 아니라 Bootstrap Dropdown(.dropdown-item) 이다
const PROVIDER = process.env.COST_LLM_PROVIDER || 'anthropic';
const LABEL: Record<string, string> = { openai: 'OpenAI (GPT)', anthropic: 'Anthropic (Claude)', google: 'Google (Gemini)' };
const KEY_ENV: Record<string, string> = { openai: 'OPENAI_API_KEY', anthropic: 'ANTHROPIC_API_KEY', google: 'GEMINI_API_KEY' };
test.use({ trace: 'off' });

test('TC-COST-006 LLM API 키 등록과 자원 추천 실행 (구 IV6_S11)', async ({ page }) => {
  test.setTimeout(15 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const label = LABEL[PROVIDER];
  const apiKey = process.env[KEY_ENV[PROVIDER]] || '';
  note('provider', `${PROVIDER} (${label}) key-env=${KEY_ENV[PROVIDER]} len=${apiKey.length}`);
  const st = llmKeyStatus(page);
  const recs: string[] = [];
  page.on('response', async (r) => {
    if (/llm_recommender\/recommend/.test(r.url()) && r.request().method() === 'POST') {
      const j = await r.json().catch(() => null);
      const d = j?.Data ?? j;
      recs.push(`${r.status()} ${d?.status ?? ''} ${d?.recommendation ?? ''} ${d?.errorCode ?? ''} ${String(d?.error ?? '').slice(0, 120)}`.trim());
    }
  });
  await openCost(page, 'alarm');
  await expect.poll(() => Object.keys(st).length, { timeout: 30_000 }).toBeGreaterThanOrEqual(3).catch(() => {});
  note('key-status(before)', JSON.stringify(st));
  const f = costFrame(page);
  const modal = f.locator('.modal.show').filter({ hasText: 'API Key Management' }).first();
  const row = modal.locator('div.row').filter({ hasText: label });

  // ② 키 등록
  await f.getByRole('button', { name: /API Key Management/i }).click();
  await expect(modal, 'API Key Management 모달').toBeVisible({ timeout: 15_000 });
  if (st[PROVIDER]) {
    note('register', `${label} 이미 등록됨 — 입력 생략`);
    await modal.getByRole('button', { name: /^Close$/ }).last().click();
  } else {
    expect(apiKey.length, `${KEY_ENV[PROVIDER]} env 필요`).toBeGreaterThan(20);
    await row.locator('input').fill(apiKey);
    await modal.getByRole('button', { name: /^Save$/ }).click();
    await expect(f.locator('body'), '저장 성공 토스트').toContainText(/API key has been saved successfully/i, { timeout: 60_000 });
    await expect(modal).toBeHidden({ timeout: 15_000 });
  }

  // ③ 등록 확인: ✓ + 마스킹/비활성
  await f.getByRole('button', { name: /API Key Management/i }).click();
  await expect(modal).toBeVisible({ timeout: 15_000 });
  await expect(row, `${label} ✓ 표시`).toContainText('✓', { timeout: 15_000 });
  const input = row.locator('input');
  await expect(input, '입력칸 비활성').toBeDisabled();
  await expect(input, '입력칸 마스킹').toHaveAttribute('placeholder', /•+/);
  await expect(input, '원래 값 미노출').toHaveValue('');
  await expect(row.getByRole('button', { name: /^Delete$/ }), 'Delete 버튼').toBeVisible();
  await page.waitForTimeout(1500);
  await modal.getByRole('button', { name: /^Close$/ }).last().click();
  await expect(modal).toBeHidden();

  // ④ Provider/Model 선택 → 인스턴스 선택 → Recommend
  const dd = (name: string) => f.locator('div').filter({ has: f.locator('> label.form-label', { hasText: new RegExp(`^${name}$`) }) }).locator('.dropdown').first();
  const provDd = dd('Provider');
  await expect(provDd, 'Provider 드롭다운').toBeVisible({ timeout: 30_000 });
  await provDd.locator('button.dropdown-toggle').click();
  await provDd.locator('.dropdown-item', { hasText: label }).click();
  await expect(provDd.locator('button.dropdown-toggle'), 'Provider 선택').toHaveText(label);
  const modelDd = dd('Model');
  const model = (await modelDd.locator('button.dropdown-toggle').innerText()).trim();
  const models = (await modelDd.locator('.dropdown-item').allTextContents()).map((s) => s.trim());
  note('model', `selected=${model} | options=${models.join(',')}`);

  const boxes = f.locator('table tbody tr input[type=checkbox]');
  await expect(boxes.first(), '인스턴스 목록').toBeVisible({ timeout: 60_000 });
  // COST_REC_INSTANCES(콤마) — 메트릭(asset_compute_metric cpu 최근 30일)이 있는 인스턴스를 지정. 없으면 앞에서 5개
  const want = (process.env.COST_REC_INSTANCES || '').split(',').map((s) => s.trim()).filter(Boolean);
  let n = 0;
  if (want.length) {
    for (const id of want) {
      const box = f.locator('table tbody tr').filter({ hasText: id }).locator('input[type=checkbox]');
      if (await box.count()) { await box.first().check({ force: true }); n++; }
    }
    expect(n, `지정 인스턴스(${want.join(',')}) 목록에 있음`).toBeGreaterThan(0);
  } else {
    n = Math.min(await boxes.count(), 5);
    for (let i = 0; i < n; i++) await boxes.nth(i).check({ force: true });
  }
  const rec = f.getByRole('button', { name: /^Recommend/ });
  await expect(rec, 'Recommend 활성').toBeEnabled();
  await rec.click();
  await expect(rec, '추천 완료').toHaveText(/^\s*Recommend\s*$/, { timeout: 10 * 60_000 });
  await page.waitForTimeout(2000);
  await f.getByText('Recommendation Result', { exact: true }).scrollIntoViewIfNeeded().catch(() => {});
  const rtext = (await f.locator('body').innerText()).replace(/\s+/g, ' ');
  note('recommend-api', `instances=${n} | ${recs.join(' || ')}`);
  note('result', rtext.match(/Recommendation Result.{0,1200}/)?.[0] ?? '(결과 영역 없음)');
  await page.waitForTimeout(3000);
  expect(rtext, 'LLM 추천 결과 카드(confidence) 1건 이상').toMatch(/confidence:\s*\S+/i);
});
````

<a id="tc-cost-007"></a>

## TC-COST-007 (구 IV6_S01)

`tests/cost/TC-COST-007.spec.ts` · 26줄 · 해시 `2f8138a3` · [시나리오 보기](Test-Scenarios-IV6#iv6_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { readCosts, costCspOf } from '../../lib/cost';

// TC-COST-007 : Cost Analysis: Infra/K8s 비용 항목 확인 [정상, CSP별] (TC-COST-007)
// 화면: Cost Analysis > Billing Report(Base Info·Invoices) / Dash Board(Top 5 Services). Project=default, Workspace=ws01
// cost-optimizer 는 인프라를 직접 만들지 않는다 — 다른 여정(IV3·IV4)에서 만든 Infra·K8s 로 비용이 수집된다고 보고 그 시점 화면 값으로 판정(사용자 지시 2026-10-14)
// 판정: 대상 CSP 비용 > 0, Top 5 에 그 CSP 서비스 표시, CSP 별 합계 = Billing Report Base Info Total(시트 절차 4, 화면 표시는 소수 2자리).
// Dash Board Billing Summary 당월 합계와의 차이는 판정에 넣지 않고 기록만 한다(2026-10-14: GCP 신규 수집 뒤 Base Info 3.39 / Dash Board 당월 0.83 으로 어긋남 관찰).
// Cost Analysis 대상이 아닌 CSP(AWS·Azure·GCP·NCP 외)는 SKIP
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('TC-COST-007', c)} Cost Analysis: Infra/K8s 비용 항목 확인 (구 IV6_S01)`, async ({ page }) => {
    const csp = costCspOf(c);
    test.skip(!csp, `${c.name}: Cost Analysis 대상 CSP 아님(화면 CSP: AWS·Azure·GCP·NCP)`);
    const { base, top5, invoice, cur, total } = await readCosts(page);
    const mine = base.find((b) => b.csp === csp);
    const sum = base.reduce((s, b) => s + b.cost, 0);
    test.info().annotations.push({ type: 'judge', description: `${csp} ${mine?.cost ?? '없음'} USD, Top5 ${top5.some((t) => t.csp === csp) ? '포함' : '없음'}, Invoice ${invoice.filter((i) => i.csp === csp).length}건, CSP 합계 ${sum.toFixed(4)} = Base Info Total ${total}` });
    if (Math.abs(sum - cur) >= 0.01) test.info().annotations.push({ type: 'dashboard-mismatch', description: `참고: Dash Board Billing Summary 당월 ${cur.toFixed(4)} USD ≠ CSP 합계 ${sum.toFixed(4)} USD` });
    expect(mine, `Base Info 에 ${csp} 항목`).toBeTruthy();
    expect(Math.abs(sum - total), 'CSP 별 합계 = Base Info Total').toBeLessThan(0.01);
    expect(mine!.cost, `${csp} 비용 > 0 (다른 여정 Infra·K8s 비용 수집)`).toBeGreaterThan(0);
    expect(top5.map((t) => t.csp), `Top 5 Services 에 ${csp} 서비스`).toContain(csp);
  });
}
````

<a id="tc-cost-008"></a>

## TC-COST-008 (구 IV6_S03)

`tests/cost/TC-COST-008.spec.ts` · 21줄 · 해시 `96736857` · [시나리오 보기](Test-Scenarios-IV6#iv6_s03)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { openCostSetupTab, closeModal, frameText } from '../../lib/cost';

// TC-COST-008 : Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 [CSP별]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Billing Report. Cost Setup 탭이 없는 CSP 는 SKIP. 설정 후 24시간~3일은 금액 0 / No invoice 허용
for (const c of activeCsps()) {
  test(`${tid('TC-COST-008', c)} Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 (구 IV6_S03)`, async ({ page }) => {
    const { modal, tabs, has } = await openCostSetupTab(page, c);
    test.skip(!has, `Cost Setup 탭 없음(현재 탭: ${tabs.join(', ')}) - SKIP`);
    await closeModal(modal);
    await page.waitForTimeout(1000);
    const text = await frameText(page);
    for (const h of ['Base Info', 'Monthly Overview', 'Invoices', 'Archive Status']) expect.soft(text, `${h} 영역`).toContain(h);
    const re = new RegExp(`${c.code}\\s*([\\d.,]+)\\s*USD`, 'i');
    const m = text.match(re);
    test.info().annotations.push({ type: 'base-info', description: `${c.code} 금액: ${m ? m[1] + ' USD' : '(Base Info 에 항목 없음)'} / Total: ${text.match(/Total Amount\s*([\d.,]+)\s*USD/i)?.[1] ?? '?'} USD` });
    expect(text, `Base Info 에 ${c.code} 항목`).toMatch(re);
    test.info().annotations.push({ type: 'invoices', description: /No invoice/i.test(text) ? 'No invoice data (설정 직후 지연 허용)' : 'Invoice 데이터 있음' });
  });
}
````

<a id="tc-cost-009"></a>

## TC-COST-009 (구 IV6_S04)

`tests/cost/TC-COST-009.spec.ts` · 11줄 · 해시 `8f983924` · [시나리오 보기](Test-Scenarios-IV6#iv6_s04)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// TC-COST-009 : Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Dash Board 메뉴. 데이터가 없으면 0 표시 허용
test('TC-COST-009 Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 (구 IV6_S04)', async ({ page }) => {
  const text = await openCost(page, 'dashboard');
  expect(text, 'Billing Summary').toMatch(/Billing Summary/);
  expect(text, 'Top 5 Services by Cost').toMatch(/Top 5 Services/);
  test.info().annotations.push({ type: 'summary', description: text.match(/Billing Summary[^]{0,120}/)?.[0] ?? '' });
});
````

<a id="tc-cost-010"></a>

## TC-COST-010 (구 IV6_S05)

`tests/cost/TC-COST-010.spec.ts` · 12줄 · 해시 `ea11dc02` · [시나리오 보기](Test-Scenarios-IV6#iv6_s05)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// TC-COST-010 : Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Budget. 조회만(Save Budget / Reset 안 누름)
test('TC-COST-010 Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 (구 IV6_S05)', async ({ page }) => {
  const text = await openCost(page, 'budget');
  expect(text, 'Budget vs Usage').toMatch(/Budget vs Usage/);
  expect(text, 'Monthly Summary').toMatch(/Monthly Summary/);
  expect(text, 'CSP Budget Setting').toMatch(/CSP Budget Setting/);
  for (const k of ['AWS', 'Azure', 'NCP', 'GCP']) expect.soft(text, `CSP 예산 표 ${k} 행`).toContain(k);
});
````

<a id="tc-cost-011"></a>

## TC-COST-011 (구 IV6_S06)

`tests/cost/TC-COST-011.spec.ts` · 14줄 · 해시 `49f8e4ab` · [시나리오 보기](Test-Scenarios-IV6#iv6_s06)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// TC-COST-011 : Alarm: Resource Recommendation 인스턴스 목록 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Cost Alarm 메뉴. 조회만(Recommend 요청 안 함). API Key 미등록 안내 허용
test('TC-COST-011 Alarm: Resource Recommendation 인스턴스 목록 표시 확인 (구 IV6_S06)', async ({ page }) => {
  const text = await openCost(page, 'alarm');
  expect(text, 'Resource Recommendation').toMatch(/Resource Recommendation/);
  expect(text, '인스턴스 목록 헤더').toMatch(/INSTANCE ID/);
  const rows = text.match(/\b(i-[0-9a-f]{8,}|tb[a-z0-9]{10,})\s+\S+\s+(AWS|GCP|Azure|NCP)\b/g) ?? [];
  test.info().annotations.push({ type: 'instances', description: `${rows.length}건: ${rows.join(' | ').slice(0, 300)}` });
  expect(rows.length, '인스턴스 1건 이상').toBeGreaterThan(0);
  test.info().annotations.push({ type: 'api-key', description: /No API key registered/i.test(text) ? 'API Key 미등록 안내 표시' : 'API Key 있음' });
});
````

<a id="tc-cost-012"></a>

## TC-COST-012 (구 IV6_S12)

`tests/cost/TC-COST-012.spec.ts` · 13줄 · 해시 `0c09f6b6` · [시나리오 보기](Test-Scenarios-IV6#iv6_s12)

````ts
import { test } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// TC-COST-012 : 덤프 데이터로 화면 확인 및 최적화 알람 수신 [공통] (TC-COST-012)
// 시트 절차: cost DB 에 7일치 테스트 데이터(test_data.sql + test_*.csv) 수동 적재 → 예산 설정 → 4화면 확인 + 알람(Gmail/Slack) 수신
// 덤프 적재는 DB 직접 작업이라 mc-web-console 밖의 사전 설정이다 → 적재 여부를 화면으로 확인할 수 없고 알람 채널(TC-COST-005)도 화면에 없으므로 SKIP(사용자 지시 2026-10-14).
// 4개 화면(Dash Board·Billing Report·Budget·Alarm) 렌더는 TC-COST-008~S06 에서 확인한다. 여기서는 현재 화면 상태만 기록한다.
test('TC-COST-012 덤프 데이터로 화면 확인 및 최적화 알람 수신 (구 IV6_S12)', async ({ page }) => {
  const dash = await openCost(page, 'dashboard');
  test.info().annotations.push({ type: 'dashboard', description: dash.match(/Billing Summary[^]{0,160}/)?.[0] ?? dash.slice(0, 160) });
  test.skip(true, '덤프 데이터 적재(cost DB 직접 import)·알람 채널 설정은 화면 밖 사전 설정 — 미적재로 SKIP');
});
````

<a id="tc-cost-013"></a>

## TC-COST-013 (구 IV6_S13)

`tests/cost/TC-COST-013.spec.ts` · 63줄 · 해시 `839625b4` · [시나리오 보기](Test-Scenarios-IV6#iv6_s13)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, costApi, xlsxStrings } from '../../lib/cost';

// TC-COST-013 : Invoice 내보내기 (CSV/XLSX) [정상, 공통] (TC-COST-013)
// 시트 절차: 1.Billing Report > Invoices 에서 서비스 그룹 1개 이상 펼침 2.CSV 아이콘 3.XLSX 아이콘 4.다운로드 파일 확인
// 입력값: 펼친 그룹 AmazonEC2, Object Storage (화면에 있는 그룹만 — 없는 그룹은 기록)
// 기대: invoice_YYYY-MM-DD.csv / .xlsx, 헤더(CSP, Account ID, Product, Resource, Amount (USD)) + 펼친 그룹 행이 원본(화면 API getInvoice) 값으로 들어 있음
// 선행: TC-COST-012 덤프 적재(또는 수집된 비용). Invoices 가 비어 있으면(No invoice data available) 사전 조건 없음 → SKIP
// 내보내기 버튼은 아이콘만 있어 svg 클래스(tabler-icon-file-type-csv / -xls)로 찾는다(2026-10-16 탐색)
const HEAD = ['CSP', 'Account ID', 'Product', 'Resource', 'Amount (USD)'];
test('TC-COST-013 Invoice 내보내기 (CSV/XLSX) (구 IV6_S13)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const get = costApi(page);
  const text = await openCost(page, 'billing');
  test.skip(/No invoice data available/i.test(text), 'Invoices 데이터 없음 — 사전 조건(TC-COST-012 덤프 적재 또는 수집 비용) 없음');
  const f = costFrame(page);
  const invoice: { csp: string; productID: string; bill: number; resourceID: string }[] = get('getInvoice')?.invoice ?? [];
  note('invoice-api', invoice.map((i) => `${i.csp} ${i.productID} ${i.resourceID} ${i.bill}`).join(' / ').slice(0, 800));
  // Invoices 는 Tabulator 그룹 2단(level-0 'AWS — N items' → level-1 'Service: AmazonEC2 — N items'). 기본: level-0 펼침, level-1 접힘.
  // 그룹 행의 .tabulator-group-toggle 을 눌러 펼치고, 펼침 여부는 행 class 'tabulator-group-visible' 로 본다(2026-10-16 탐색)
  const group = (lvl: number, re: RegExp) => f.locator(`.tabulator-group.tabulator-group-level-${lvl}`).filter({ hasText: re }).first();
  const open = async (g: ReturnType<typeof group>) => {
    for (let i = 0; i < 2 && !/tabulator-group-visible/.test((await g.getAttribute('class')) ?? ''); i++) { await g.locator('.tabulator-group-toggle').first().click(); await page.waitForTimeout(800); }
    return /tabulator-group-visible/.test((await g.getAttribute('class')) ?? '');
  };
  for (const g of ['AmazonEC2', 'Object Storage']) {
    const mine = invoice.filter((i) => i.productID === g || i.productID.includes(g));
    if (!mine.length) { note(`group ${g}`, '데이터 없음(화면에 그룹 없음)'); continue; }
    const okCsp = await open(group(0, new RegExp(`^\\s*${mine[0].csp}\\s*—`)));
    const okSvc = await open(group(1, new RegExp(`Service:\\s*${g}\\s*—`)));
    const shown = await f.locator('.tabulator-row:not(.tabulator-group)').filter({ hasText: mine[0].resourceID }).count();
    note(`group ${g}`, `CSP 펼침 ${okCsp} / Service 펼침 ${okSvc} / 리소스 행 표시 ${shown ? '예' : '아니오'} (데이터 ${mine.length}행)`);
    expect(okSvc && shown > 0, `${g} 그룹 펼침 → 리소스 행 표시`).toBe(true);
  }

  await test.step('CSV', async () => {
    const [d] = await Promise.all([page.waitForEvent('download', { timeout: 30_000 }), f.locator('button:has(svg.tabler-icon-file-type-csv)').first().click()]);
    const p = test.info().outputPath(d.suggestedFilename());
    await d.saveAs(p);
    const body = require('fs').readFileSync(p, 'utf8').replace(/^﻿/, '');
    const lines = body.split(/\r?\n/).filter(Boolean);
    note('csv', `${d.suggestedFilename()} ${lines.length}줄 | ${lines.slice(0, 4).join(' ⏎ ').slice(0, 600)}`);
    expect(d.suggestedFilename(), 'CSV 파일 이름').toMatch(/^invoice_\d{4}-\d{2}-\d{2}\.csv$/);
    for (const h of HEAD) expect(lines[0], `CSV 헤더 ${h}`).toContain(h);
    expect(lines.length, 'CSV 데이터 행').toBeGreaterThan(1);
    for (const i of invoice.slice(0, 5)) expect(body, `CSV 에 리소스 ${i.resourceID}`).toContain(i.resourceID);
  });

  await test.step('XLSX', async () => {
    const [d] = await Promise.all([page.waitForEvent('download', { timeout: 30_000 }), f.locator('button:has(svg.tabler-icon-file-type-xls)').first().click()]);
    const p = test.info().outputPath(d.suggestedFilename());
    await d.saveAs(p);
    const buf: Buffer = require('fs').readFileSync(p);
    const strs = xlsxStrings(buf);
    note('xlsx', `${d.suggestedFilename()} ${buf.length}B | 문자열 ${strs.length}개: ${strs.slice(0, 20).join(' | ').slice(0, 600)}`);
    expect(d.suggestedFilename(), 'XLSX 파일 이름').toMatch(/^invoice_\d{4}-\d{2}-\d{2}\.xlsx$/);
    expect(buf.subarray(0, 2).toString(), 'xlsx(zip) 형식').toBe('PK');
    for (const h of HEAD) expect(strs, `XLSX 헤더 ${h}`).toContain(h);
    for (const i of invoice.slice(0, 5)) expect(strs.join('\n'), `XLSX 에 리소스 ${i.resourceID}`).toContain(i.resourceID);
  });
});
````

<a id="tc-cost-014"></a>

## TC-COST-014 (구 IV6_S14)

`tests/cost/TC-COST-014.spec.ts` · 48줄 · 해시 `7d408dc1` · [시나리오 보기](Test-Scenarios-IV6#iv6_s14)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame } from '../../lib/cost';

// TC-COST-014 : 비용 아카이브 (Archive) [정상, 공통] (TC-COST-014)
// 시트 절차: 1.Billing Report > Invoices 의 Archive 2.Target month 선택, CSP 체크 조정 3.Archive 4.결과 확인 5.Close 후 Archive Status 카드 확인
// 입력값: Target month 2026-09 / CSP AWS, NCP (환경변수 COST_ARCHIVE_MONTH 로 바꿀 수 있음)
// 기대: 월·CSP 미선택 시 Archive 비활성, 실행 후 CSP 별 VERIFIED (N rows)/SKIPPED, Archive Status 에 해당 월 Archived 행 추가
// 선행: 해당 월 raw 데이터와 아카이브 저장소(S3) 설정 — Target month 목록(archive/months)에 그 월이 없으면 사전 조건 없음 → 비활성 확인까지만 하고 SKIP
// 2026-10-16 탐색: Target month 목록이 'Select…' 하나뿐(대상 월 없음)
const MONTH = process.env.COST_ARCHIVE_MONTH ?? '2026-09';
test('TC-COST-014 비용 아카이브 (Archive) (구 IV6_S14)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  await openCost(page, 'billing');
  const f = costFrame(page);
  await f.getByRole('button', { name: /Archive/ }).first().click();
  const m = f.locator('.modal.show').filter({ hasText: 'Cost Archive' }).first();
  await expect(m, 'Cost Archive 모달').toBeVisible({ timeout: 15_000 });
  const run = m.locator('.modal-footer').getByRole('button', { name: /^Archive$/ });
  const close = m.locator('.modal-footer').getByRole('button', { name: /^Close$/ }); // 머리글 × 도 aria-label Close 라 footer 버튼으로 한정
  const month = m.locator('select').first();
  const cb = (csp: string) => m.locator('label.form-check').filter({ hasText: new RegExp(`^\\s*${csp}\\s*$`) }).locator('input');
  const opts = await month.locator('option').evaluateAll((os) => os.map((o) => (o as HTMLOptionElement).value).filter(Boolean));
  note('months', opts.join(', ') || '(대상 월 없음)');
  await expect(run, '월 미선택 시 Archive 비활성').toBeDisabled();
  if (!opts.includes(MONTH)) {
    await close.click();
    test.skip(true, `Target month 목록에 ${MONTH} 없음 — 해당 월 raw 데이터·아카이브 저장소(S3) 사전 설정 없음(목록: ${opts.join(', ') || '없음'})`);
  }
  await month.selectOption(MONTH);
  for (const c of ['AWS', 'GCP', 'NCP', 'AZURE']) await cb(c).uncheck();
  await expect(run, 'CSP 미선택 시 Archive 비활성').toBeDisabled();
  for (const c of ['AWS', 'NCP']) await cb(c).check();
  await expect(run, '월·CSP 선택 후 Archive 활성').toBeEnabled();
  await run.click();
  await expect.poll(async () => (await m.innerText()).replace(/\s+/g, ' '), { timeout: 5 * 60_000, intervals: [3000] }).toMatch(/VERIFIED|SKIPPED|fail|error/i);
  const res = (await m.innerText()).replace(/\s+/g, ' ');
  note('archive-result', res);
  expect(res, 'AWS 결과').toMatch(/AWS[^]*?(VERIFIED \(\d+ rows?\)|SKIPPED)/);
  expect(res, 'NCP 결과').toMatch(/NCP[^]*?(VERIFIED \(\d+ rows?\)|SKIPPED)/);
  expect(res, '실패 없음').not.toMatch(/\bfail|\berror/i);
  await close.click();
  await page.waitForTimeout(3000);
  const status = (await f.locator('body').innerText()).replace(/\s+/g, ' ').match(/Archive Status[^]*/)?.[0] ?? '';
  note('archive-status', status.slice(0, 600));
  expect(status, `Archive Status 에 ${MONTH} Archived 행`).toMatch(new RegExp(`${MONTH}[^]*Archived`, 'i'));
});
````

<a id="tc-cost-015"></a>

## TC-COST-015 (구 IV6_S15)

`tests/cost/TC-COST-015.spec.ts` · 87줄 · 해시 `aee6a31e` · [시나리오 보기](Test-Scenarios-IV6#iv6_s15)

````ts
import { test, expect } from '../../lib/fixtures';
import type { Frame, Page } from '@playwright/test';
import { openCost, costFrame } from '../../lib/cost';

// TC-COST-015 : Budget 예산 설정 저장 [정상, 공통] (TC-COST-015)
// 시트 절차: 1.Budget > CSP Budget Setting 에서 AWS 1월 셀 클릭 2.문자 입력 시도 후 숫자 입력, Enter 3.NCP 2월 셀에 KRW 금액 입력 4.Save Budget 5.새로고침 후 값·비교 차트 확인
// 입력값: AWS Jan 900 / NCP Feb 700000(KRW)
// 기대: 문자는 입력되지 않고 숫자만 반영, Total 즉시 갱신(KRW ÷1400 USD), 저장 시 Success 토스트, 새로고침 후 값 유지, Budget vs Usage 차트 예산 변경
// 환경 보호: 시작 전 두 셀의 원래 값을 기록하고, 끝나면(실패해도) 원래 값으로 되돌려 다시 저장한다.
// 2026-10-16 탐색: 셀은 div(클릭하면 편집), 비교 API budget/comparison/{year} 가 500 을 돌려줌(차트 'No data available')
const KRW_PER_USD = 1400;
const rowOf = (f: Frame, csp: string) => f.locator('table tbody tr').filter({ has: f.locator('td:first-child', { hasText: new RegExp(`^\\s*${csp}\\s*$`) }) }).first();
const COL: Record<string, number> = { Jan: 2, Feb: 3 }; // td 순서: CSP, Total, Jan, Feb, …
// 셀은 큰 값을 줄여 표시한다(700000 → '700K', 2026-10-16) — K·M 접미를 숫자로 풀어 비교
const unabbr = (s: string) => { const m = s.match(/^([\d.]+)([KM])$/i); return m ? String(Math.round(Number(m[1]) * (m[2].toUpperCase() === 'K' ? 1e3 : 1e6))) : s; };
const cellText = async (f: Frame, csp: string, mon: string) => unabbr((await rowOf(f, csp).locator('td').nth(COL[mon]).innerText()).replace(/[\s,$]/g, ''));
const totalText = async (f: Frame, csp: string) => (await rowOf(f, csp).locator('td').nth(1).innerText()).replace(/\s+/g, '');

/** 셀 편집: 클릭 → 입력란(있으면 input, 없으면 키보드) → 값 → Enter. 입력 후 편집기에 남은 값을 돌려준다 */
async function editCell(page: Page, f: Frame, csp: string, mon: string, typed: string[]) {
  const td = rowOf(f, csp).locator('td').nth(COL[mon]);
  await td.locator('div').first().click();
  await page.waitForTimeout(500);
  const inp = td.locator('input').first();
  const has = (await inp.count()) > 0;
  let seen = '';
  for (const t of typed) {
    if (has) { await inp.fill(''); await inp.pressSequentially(t); seen += `[${t}→${await inp.inputValue()}]`; }
    else { await page.keyboard.press('Control+A'); await page.keyboard.type(t); }
  }
  if (has) await inp.press('Enter'); else await page.keyboard.press('Enter');
  await page.waitForTimeout(800);
  return { editor: has ? 'input' : 'keyboard', seen };
}

test('TC-COST-015 Budget 예산 설정 저장 (구 IV6_S15)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const comp: string[] = [];
  page.on('response', (r) => { if (/budget\/comparison\//.test(r.url())) comp.push(`${r.status()}`); });
  await openCost(page, 'budget');
  let f = costFrame(page);
  const orig = { awsJan: await cellText(f, 'AWS', 'Jan'), ncpFeb: await cellText(f, 'NCP', 'Feb') };
  note('original', JSON.stringify(orig));
  const save = async () => {
    await f.getByRole('button', { name: /^Save Budget$/ }).click();
    await expect(f.locator('body'), 'Success 토스트').toContainText(/success/i, { timeout: 15_000 });
  };
  try {
    await test.step('AWS Jan: 문자 입력 차단 → 900', async () => {
      const r = await editCell(page, f, 'AWS', 'Jan', ['abc', '900']);
      note('aws-jan-edit', JSON.stringify(r));
      if (r.editor === 'input') expect(r.seen, '문자는 입력되지 않음').toContain('[abc→]');
      expect(await cellText(f, 'AWS', 'Jan'), 'AWS Jan 900').toBe('900');
      expect(await totalText(f, 'AWS'), 'AWS Total 즉시 갱신').toMatch(/\$?900/);
    });
    await test.step('NCP Feb: 700000 KRW → Total USD 환산', async () => {
      await editCell(page, f, 'NCP', 'Feb', ['700000']);
      expect(await cellText(f, 'NCP', 'Feb'), 'NCP Feb 700000').toBe('700000');
      const usd = 700000 / KRW_PER_USD; // 500
      expect(await totalText(f, 'NCP'), `NCP Total ≈ $${usd}`).toMatch(new RegExp(`\\$?${usd}`));
    });
    await test.step('Save Budget → 새로고침 후 유지 · 비교 차트', async () => {
      await save();
      await openCost(page, 'budget');
      f = costFrame(page);
      // 2026-10-16: NCP 는 KRW 로 입력했는데 새로고침 후 USD 환산값(500)으로 보임 — 시트 기대('값 유지')와 다름. 차트 확인까지 이어가도록 soft
      note('reloaded', `AWS Jan=${await cellText(f, 'AWS', 'Jan')} NCP Feb=${await cellText(f, 'NCP', 'Feb')} | NCP Total=${await totalText(f, 'NCP')}`);
      expect.soft(await cellText(f, 'AWS', 'Jan'), '새로고침 후 AWS Jan').toBe('900');
      expect.soft(await cellText(f, 'NCP', 'Feb'), '새로고침 후 NCP Feb(입력한 KRW 700000 유지)').toBe('700000');
      const chart = (await f.locator('body').innerText()).replace(/\s+/g, ' ').match(/Budget vs Usage Comparison[^]{0,120}/)?.[0] ?? '';
      note('comparison', `API ${comp.join(',') || '(호출 없음)'} | ${chart}`);
      expect(comp.at(-1), 'Budget vs Usage 비교 API(budget/comparison) 응답').toBe('200');
      expect(chart, 'Budget vs Usage 차트에 예산 반영').not.toMatch(/No data available/);
    });
  } finally {
    // 원래 값으로 되돌림
    await openCost(page, 'budget').catch(() => {});
    f = costFrame(page);
    await editCell(page, f, 'AWS', 'Jan', [orig.awsJan || '0']).catch(() => {});
    await editCell(page, f, 'NCP', 'Feb', [orig.ncpFeb || '0']).catch(() => {});
    await f.getByRole('button', { name: /^Save Budget$/ }).click().catch(() => {});
    await page.waitForTimeout(3000);
    note('restored', `AWS Jan=${await cellText(f, 'AWS', 'Jan').catch(() => '?')} NCP Feb=${await cellText(f, 'NCP', 'Feb').catch(() => '?')} (원래 ${JSON.stringify(orig)})`);
  }
});
````

<a id="tc-cost-016"></a>

## TC-COST-016 (구 IV6_S16)

`tests/cost/TC-COST-016.spec.ts` · 37줄 · 해시 `8b0303cf` · [시나리오 보기](Test-Scenarios-IV6#iv6_s16)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, llmKeyStatus } from '../../lib/cost';

// TC-COST-016 : 리소스 추천 요청 (LLM Recommend) [정상, 공통] (TC-COST-016)
// 시트 절차: 1.Alarm > Resource Recommendation 2.Provider/Model 선택 3.인스턴스 최대 5개 체크(6번째 비활성) 4.빠른 질문 칩 5.Recommend → 결과 카드
// 입력값: Provider Google (Gemini) / Model gemini-flash-latest / 인스턴스 3개 / 문의 "Why this recommendation?"
// 기대: 진행률(n/N) 후 인스턴스별 카드에 UPSIZE/DOWNSIZE/KEEP/TERMINATE 배지·confidence·근거·Answer, 데이터 부족 자원은 INSUFFICIENT DATA 카드
// 선행: API Key 등록(TC-COST-006)·인스턴스 목록(TC-COST-011), 모니터링 데이터 있는 자원. Google 키가 없으면 사전 설정 없음 → SKIP
// 비고(시트): 실제 LLM 호출(과금)
test('TC-COST-016 리소스 추천 요청 (LLM Recommend) (구 IV6_S16)', async ({ page }) => {
  test.setTimeout(15 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const st = llmKeyStatus(page);
  const text = await openCost(page, 'alarm');
  await expect.poll(() => Object.keys(st).length, { timeout: 30_000 }).toBeGreaterThan(0).catch(() => {});
  note('key-status', JSON.stringify(st));
  test.skip(!st.google, `Google(Gemini) API 키 미등록 — 사전 설정(TC-COST-006 키 등록) 없음(SKIP). 화면: ${/No API key registered/i.test(text) ? '"No API key registered yet…"' : '키 있음(다른 Provider)'}`);
  const f = costFrame(page);
  const sel = f.locator('select');
  await sel.filter({ hasText: /Google|Gemini/i }).first().selectOption({ label: (await sel.filter({ hasText: /Google|Gemini/i }).first().locator('option', { hasText: /Google|Gemini/i }).first().innerText()).trim() });
  await page.waitForTimeout(1000);
  const model = sel.filter({ hasText: /gemini/i }).last();
  await model.selectOption({ label: 'gemini-flash-latest' }).catch(async () => note('model', `gemini-flash-latest 없음: ${(await model.innerText()).replace(/\s+/g, ' ')}`));
  const boxes = f.locator('table tbody tr input[type=checkbox]');
  const n = await boxes.count();
  note('instances', `${n}개`);
  for (let i = 0; i < Math.min(5, n); i++) await boxes.nth(i).check({ force: true });
  if (n >= 6) await expect(boxes.nth(5), '6번째 인스턴스 체크 비활성').toBeDisabled();
  for (let i = 3; i < Math.min(5, n); i++) await boxes.nth(i).uncheck({ force: true }); // 시트 입력값: 3개
  await f.getByRole('button', { name: 'Why this recommendation?' }).click();
  await f.getByRole('button', { name: /^Recommend/ }).click();
  await expect(f.locator('body'), '결과 카드').toContainText(/UPSIZE|DOWNSIZE|KEEP|TERMINATE|INSUFFICIENT DATA/, { timeout: 10 * 60_000 });
  const cards = (await f.locator('body').innerText()).replace(/\s+/g, ' ');
  note('cards', cards.match(/(UPSIZE|DOWNSIZE|KEEP|TERMINATE|INSUFFICIENT DATA)[^]{0,200}/g)?.join(' || ').slice(0, 1200) ?? '');
  expect(cards, 'confidence 표시').toMatch(/confidence/i);
});
````

<a id="tc-cost-017"></a>

## TC-COST-017 (구 IV6_S17)

`tests/cost/TC-COST-017.spec.ts` · 57줄 · 해시 `dab34164` · [시나리오 보기](Test-Scenarios-IV6#iv6_s17)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, llmKeyStatus } from '../../lib/cost';

// TC-COST-017 : API Key 삭제 [정상, 공통] (TC-COST-017)
// 시트 절차: 1.Alarm > API Key Management 2.등록된 Provider 행 Delete 3.확인 모달 Cancel 4.다시 Delete → 확인 모달 Delete 5.Close 후 Provider 드롭다운 확인
// 기대: Cancel 시 변화 없음, 확인 시 Success 토스트·입력란 재활성·Provider 드롭다운에서 빠짐(마지막 키였다면 미등록 안내로 전환)
// 선행: TC-COST-006 으로 키 등록 상태. Provider 는 COST_LLM_PROVIDER(기본 anthropic, 2026-10-29 Claude 키로 진행). 키가 없으면 SKIP
// 키 값은 다루지 않는다(삭제만). 등록·마스킹 확인은 TC-COST-006. Provider/Model 은 <select> 가 아니라 Bootstrap Dropdown(.dropdown-item)
const PROVIDER = process.env.COST_LLM_PROVIDER || 'anthropic';
const LABEL: Record<string, string> = { openai: 'OpenAI (GPT)', anthropic: 'Anthropic (Claude)', google: 'Google (Gemini)' };

test('TC-COST-017 API Key 삭제 (구 IV6_S17)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const label = LABEL[PROVIDER];
  const st = llmKeyStatus(page);
  await openCost(page, 'alarm');
  await expect.poll(() => Object.keys(st).length, { timeout: 30_000 }).toBeGreaterThanOrEqual(3).catch(() => {});
  note('key-status', JSON.stringify(st));
  const f = costFrame(page);
  await f.getByRole('button', { name: /API Key Management/i }).click();
  const modal = f.locator('.modal.show').filter({ hasText: 'API Key Management' }).first();
  await expect(modal, 'API Key Management 모달').toBeVisible({ timeout: 15_000 });
  const row = modal.locator('div.row').filter({ hasText: label });
  note('modal', (await modal.innerText()).replace(/\s+/g, ' ').slice(0, 500));
  if (!st[PROVIDER]) {
    await modal.getByRole('button', { name: /^Close$/ }).last().click().catch(() => page.keyboard.press('Escape'));
    test.skip(true, `${label} API 키 미등록 — 사전 설정(TC-COST-006 키 등록) 없음(SKIP)`);
  }
  const del = row.getByRole('button', { name: /^Delete$/ });
  const confirm = f.locator('.modal.show').filter({ hasText: 'Delete API Key' });
  await del.click();
  await expect(confirm, '삭제 확인 모달').toBeVisible();
  await expect(confirm, '확인 모달에 Provider 명').toContainText(label);
  await page.waitForTimeout(1000);
  await confirm.getByRole('button', { name: /^Cancel$/ }).click();
  await expect(confirm).toBeHidden();
  await page.waitForTimeout(1000);
  await expect(del, 'Cancel 후 변화 없음(Delete 그대로)').toBeVisible();
  await expect(row, 'Cancel 후 ✓ 유지').toContainText('✓');
  await del.click();
  await confirm.getByRole('button', { name: /^Delete$/ }).click();
  await expect(f.locator('body'), 'Success 토스트').toContainText(/success/i, { timeout: 15_000 });
  await expect(row.locator('input').first(), '입력란 재활성').toBeEnabled();
  await expect(row, '✓ 사라짐').not.toContainText('✓');
  await page.waitForTimeout(1500);
  await modal.getByRole('button', { name: /^Close$/ }).last().click().catch(() => page.keyboard.press('Escape'));
  await page.waitForTimeout(1500);
  const body = (await f.locator('body').innerText()).replace(/\s+/g, ' ');
  const provDd = f.locator('div').filter({ has: f.locator('> label.form-label', { hasText: /^Provider$/ }) }).locator('.dropdown').first();
  const providers = (await provDd.count()) ? (await provDd.locator('.dropdown-item').allTextContents()).map((s) => s.trim()) : [];
  note('after', `providers=${providers.join('|') || '(드롭다운 없음)'} | ${body.match(/Provider.{0,140}/)?.[0] ?? ''}`);
  const others = Object.entries(st).filter(([k, v]) => k !== PROVIDER && v).length;
  if (others) expect(providers.join('|'), `Provider 드롭다운에서 ${label} 제외`).not.toContain(label);
  else expect(body, '마지막 키 삭제 → 미등록 안내').toMatch(/No API key registered yet/i);
});
````

<a id="tc-cost-018"></a>

## TC-COST-018 (구 IV6_S18)

`tests/cost/TC-COST-018.spec.ts` · 29줄 · 해시 `ec9c64f2` · [시나리오 보기](Test-Scenarios-IV6#iv6_s18)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, llmKeyStatus } from '../../lib/cost';

// TC-COST-018 : API Key 미등록 상태 추천 요청 [예외, 공통] (TC-COST-018)
// 시트 절차: 1.API Key 가 하나도 없는 프로젝트로 Alarm 진입 2.Provider 영역 확인 3.인스턴스 선택 후 Recommend 버튼 확인
// 기대: "No API key registered yet…" 안내, Provider/Model 드롭다운 없음, 인스턴스를 선택해도 Recommend 비활성
// 선행: 모든 Provider 의 키 삭제 상태(Project=default). 키가 하나라도 있으면 사전 조건 아님 → SKIP
test('TC-COST-018 API Key 미등록 상태 추천 요청 (구 IV6_S18)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const st = llmKeyStatus(page);
  const text = await openCost(page, 'alarm');
  await expect.poll(() => Object.keys(st).length, { timeout: 30_000 }).toBeGreaterThanOrEqual(3).catch(() => {});
  note('key-status', JSON.stringify(st));
  test.skip(Object.values(st).some(Boolean), `등록된 API 키 있음(${Object.entries(st).filter(([, v]) => v).map(([k]) => k).join(',')}) — 미등록 사전 조건 아님(SKIP)`);
  const f = costFrame(page);
  expect(text, '미등록 안내 문구').toMatch(/No API key registered yet/i);
  const provider = (await f.locator('body').innerText()).replace(/\s+/g, ' ').match(/Provider[^]{0,160}/)?.[0] ?? '';
  note('provider-area', provider);
  const selects = await f.locator('select:visible').count();
  expect(selects, 'Provider/Model 드롭다운 없음').toBe(0);
  const box = f.locator('table tbody tr input[type=checkbox]').first();
  await expect(box, '인스턴스 목록').toBeVisible({ timeout: 30_000 });
  await box.check({ force: true });
  const rec = f.getByRole('button', { name: /^Recommend/ });
  note('recommend', (await rec.innerText()).replace(/\s+/g, ' '));
  await expect(rec, '인스턴스 선택 후에도 Recommend 비활성').toBeDisabled();
});
````

<a id="tc-cost-019"></a>

## TC-COST-019 (구 IV6_S19)

`tests/cost/TC-COST-019.spec.ts` · 36줄 · 해시 `511d79c3` · [시나리오 보기](Test-Scenarios-IV6#iv6_s19)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame } from '../../lib/cost';

// TC-COST-019 : 추천 이력 조회 (History) [정상, 공통] (TC-COST-019)
// 시트 절차: 1.Alarm > History 탭 2.컬럼·행 확인 3.페이지 2, » 클릭
// 기대: Date/CSP/Resource ID/Resource Type/Alarm Type/Alarm Message/Recommendation Type 7컬럼에 ML 알람(mail)과 LLM 추천이 함께 표시, 10행 단위 페이지
// 선행: TC-COST-012 알람 수신·TC-COST-016 추천 실행 이후. 이력이 없으면(0행) 컬럼만 확인하고 사전 조건 없음으로 SKIP
const COLS = ['DATE', 'CSP', 'RESOURCE ID', 'RESOURCE TYPE', 'ALARM TYPE', 'ALARM MESSAGE', 'RECOMMENDATION TYPE'];
test('TC-COST-019 추천 이력 조회 (History) (구 IV6_S19)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  await openCost(page, 'alarm');
  const f = costFrame(page);
  await f.getByRole('link', { name: /^History$/ }).or(f.getByText(/^History$/)).first().click();
  await page.waitForTimeout(4000);
  const table = f.locator('table').filter({ hasText: 'RECOMMENDATION TYPE' }).first();
  const heads = (await table.locator('thead th').allInnerTexts()).map((s) => s.trim().toUpperCase());
  note('columns', heads.join(' | '));
  expect(heads, '7컬럼').toEqual(COLS);
  const rows = table.locator('tbody tr').filter({ hasNot: f.locator('td[colspan]') });
  const n = await rows.count();
  note('rows', `${n}행 | ${(await rows.allInnerTexts()).slice(0, 3).map((s) => s.replace(/\s+/g, ' ')).join(' || ').slice(0, 600)}`);
  test.skip(n === 0, '이력 0행 — 사전 조건(TC-COST-012 알람 수신·TC-COST-016 추천 실행) 없음(SKIP). 7컬럼은 확인');
  expect(n, '한 페이지 10행 이하').toBeLessThanOrEqual(10);
  const text = (await table.innerText()).replace(/\s+/g, ' ');
  note('kinds', `mail: ${/mail/i.test(text)} / LLM 추천: ${/UPSIZE|DOWNSIZE|KEEP|TERMINATE|LLM/i.test(text)}`);
  const p2 = f.locator('button.page-link', { hasText: /^2$/ }).last();
  if (await p2.isVisible().catch(() => false)) {
    const first = await rows.first().innerText();
    await p2.click(); await page.waitForTimeout(2000);
    expect(await rows.first().innerText(), '페이지 2 로 이동').not.toBe(first);
    await f.locator('button.page-link', { hasText: '»' }).last().click(); await page.waitForTimeout(2000);
    note('paging', '2 · » 이동 확인');
  } else note('paging', '10행 이하라 페이지 2 없음');
});
````

<a id="tc-cost-020"></a>

## TC-COST-020 (구 IV6_S20)

`tests/cost/TC-COST-020.spec.ts` · 40줄 · 해시 `23a84918` · [시나리오 보기](Test-Scenarios-IV6#iv6_s20)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame, costApi } from '../../lib/cost';

// TC-COST-020 : 비용 데이터 없는 프로젝트 조회 [예외, 공통] (TC-COST-020)
// 시트 절차: 1.비용 데이터가 없는 Project 선택 2.Home·Billing Report·Alarm(History) 진입 3.각 카드 문구 확인
// 기대: 오류 없이 Billing Summary "No billing data available", Invoices "No invoice data available" 등 빈 상태 문구, History 는 빈 테이블
// 선행(시트): 비용·이력이 없는 Project 생성 → 2026-10-16 탐색에서 기존 p3·p5·p6·p7·p8 이 비용 없음(getBillingBaseInfo []) → p5 사용(COST_EMPTY_PROJECT 로 변경)
// 화면 진입 시 그 Project 의 Base Info 가 비어 있지 않으면 사전 조건 아님 → SKIP
const PROJECT = process.env.COST_EMPTY_PROJECT ?? 'p5';
test('TC-COST-020 비용 데이터 없는 프로젝트 조회 (구 IV6_S20)', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const note = (t: string, d: string) => test.info().annotations.push({ type: t, description: d.slice(0, 1500) });
  const errs: string[] = [];
  page.on('response', (r) => { if (/costopti\/be/.test(r.url()) && r.status() >= 500) errs.push(`${r.status()} ${r.url().split('/be/')[1]}`); });
  page.on('dialog', (d) => { errs.push(`dialog: ${d.message()}`); d.dismiss().catch(() => {}); });
  const get = costApi(page);

  const billing = await openCost(page, 'billing', PROJECT);
  await expect.poll(() => get('getBillingBaseInfo') !== undefined, { timeout: 30_000 }).toBe(true).catch(() => {});
  note('base-info', JSON.stringify(get('getBillingBaseInfo')));
  test.skip((get('getBillingBaseInfo') ?? []).length > 0, `${PROJECT} 에 비용 데이터 있음 — 비용 없는 Project 사전 조건 아님(SKIP)`);
  note('billing', billing.slice(0, 400));
  expect(billing, 'Invoices 빈 상태 문구').toMatch(/No invoice data available/i);

  const home = await openCost(page, 'dashboard', PROJECT);
  note('home', home.slice(0, 400));
  expect(home, 'Billing Summary 빈 상태 문구').toMatch(/No billing data available/i);

  await openCost(page, 'alarm', PROJECT);
  const f = costFrame(page);
  await f.getByRole('link', { name: /^History$/ }).or(f.getByText(/^History$/)).first().click();
  await page.waitForTimeout(4000);
  const table = f.locator('table').filter({ hasText: 'RECOMMENDATION TYPE' }).first();
  const rows = await table.locator('tbody tr').filter({ hasNot: f.locator('td[colspan]') }).count();
  note('history', `${rows}행 | ${(await table.innerText()).replace(/\s+/g, ' ').slice(0, 300)}`);
  expect(rows, 'History 빈 테이블').toBe(0);
  note('errors', errs.join(' / ') || '(없음)');
  expect(errs, '오류 응답·alert 없음').toEqual([]);
});
````
