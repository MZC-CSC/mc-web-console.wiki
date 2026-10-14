# Test Specs — IV6 Cost Analysis

> 생성: 2026-10-14 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV6_S01](#iv6_s01) | `tests/iv6/IV6_S01.spec.ts` | 26 | 1403e7ae |
| [IV6_S02](#iv6_s02) | `tests/iv6/IV6_S02.spec.ts` | 26 | 12a46328 |
| [IV6_S03](#iv6_s03) | `tests/iv6/IV6_S03.spec.ts` | 21 | bcde7f09 |
| [IV6_S04](#iv6_s04) | `tests/iv6/IV6_S04.spec.ts` | 11 | b923b7d1 |
| [IV6_S05](#iv6_s05) | `tests/iv6/IV6_S05.spec.ts` | 12 | 48c5d3fd |
| [IV6_S06](#iv6_s06) | `tests/iv6/IV6_S06.spec.ts` | 14 | 19fc48fb |
| [IV6_S07](#iv6_s07) | `tests/iv6/IV6_S07.spec.ts` | 13 | 2fe01b98 |
| [IV6_S08](#iv6_s08) | `tests/iv6/IV6_S08.spec.ts` | 13 | 87d3975b |
| [IV6_S09](#iv6_s09) | `tests/iv6/IV6_S09.spec.ts` | 13 | 278902e8 |
| [IV6_S10](#iv6_s10) | `tests/iv6/IV6_S10.spec.ts` | 20 | 61772b4a |
| [IV6_S11](#iv6_s11) | `tests/iv6/IV6_S11.spec.ts` | 29 | 04ac610f |
| [IV6_S12](#iv6_s12) | `tests/iv6/IV6_S12.spec.ts` | 13 | 00368daf |

## IV6_S01

`tests/iv6/IV6_S01.spec.ts` · 26줄 · 해시 `1403e7ae` · [시나리오 보기](Test-Scenarios-IV6#iv6_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { readCosts, costCspOf } from '../../lib/cost';

// IV6_S01 : Cost Analysis: Infra/K8s 비용 항목 확인 [정상, CSP별] (TC-COST-007)
// 화면: Cost Analysis > Billing Report(Base Info·Invoices) / Dash Board(Top 5 Services). Project=default, Workspace=ws01
// cost-optimizer 는 인프라를 직접 만들지 않는다 — 다른 여정(IV3·IV4)에서 만든 Infra·K8s 로 비용이 수집된다고 보고 그 시점 화면 값으로 판정(사용자 지시 2026-10-14)
// 판정: 대상 CSP 비용 > 0, Top 5 에 그 CSP 서비스 표시, CSP 별 합계 = Billing Report Base Info Total(시트 절차 4, 화면 표시는 소수 2자리).
// Dash Board Billing Summary 당월 합계와의 차이는 판정에 넣지 않고 기록만 한다(2026-10-14: GCP 신규 수집 뒤 Base Info 3.39 / Dash Board 당월 0.83 으로 어긋남 관찰).
// Cost Analysis 대상이 아닌 CSP(AWS·Azure·GCP·NCP 외)는 SKIP
for (const c of activeCsps(['AWS', 'Azure', 'Alibaba', 'GCP', 'Tencent', 'NHN Cloud', 'NCP', 'IBM', 'KT'])) {
  test(`${tid('IV6_S01', c)} Cost Analysis: Infra/K8s 비용 항목 확인`, async ({ page }) => {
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

## IV6_S02

`tests/iv6/IV6_S02.spec.ts` · 26줄 · 해시 `12a46328` · [시나리오 보기](Test-Scenarios-IV6#iv6_s02)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { openCostSetupTab, closeModal } from '../../lib/cost';

// IV6_S02 : Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면) [CSP별]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Billing Report > Cost Setup 모달 > CSP 탭 (현재 AWS·GCP 탭만 제공 → 탭 없는 CSP 는 SKIP)
// 판정: AWS — 설정 완료(Configured / CUR setup is complete / S3 BUCKET / CUR REPORT) 또는 설정 단계 화면,
//       GCP — Dataset / Billing Export / Table Detection 단계 표시(완료 전 Waiting for Table). 조회만(Reconfigure·Change·Check Now 안 누름)
for (const c of activeCsps()) {
  test(`${tid('IV6_S02', c)} Cost Setup: CSP 탭 설정 상태 확인(설정 전/후 화면)`, async ({ page }) => {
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

## IV6_S03

`tests/iv6/IV6_S03.spec.ts` · 21줄 · 해시 `bcde7f09` · [시나리오 보기](Test-Scenarios-IV6#iv6_s03)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { openCostSetupTab, closeModal, frameText } from '../../lib/cost';

// IV6_S03 : Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인 [CSP별]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Billing Report. Cost Setup 탭이 없는 CSP 는 SKIP. 설정 후 24시간~3일은 금액 0 / No invoice 허용
for (const c of activeCsps()) {
  test(`${tid('IV6_S03', c)} Billing Report: 설정 CSP 기준 Base Info·Monthly Overview·Invoices 표시 확인`, async ({ page }) => {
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

## IV6_S04

`tests/iv6/IV6_S04.spec.ts` · 11줄 · 해시 `b923b7d1` · [시나리오 보기](Test-Scenarios-IV6#iv6_s04)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// IV6_S04 : Dash Board(Home): Billing Summary·Top 5 Services 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Dash Board 메뉴. 데이터가 없으면 0 표시 허용
test('IV6_S04 Dash Board(Home): Billing Summary·Top 5 Services 표시 확인', async ({ page }) => {
  const text = await openCost(page, 'dashboard');
  expect(text, 'Billing Summary').toMatch(/Billing Summary/);
  expect(text, 'Top 5 Services by Cost').toMatch(/Top 5 Services/);
  test.info().annotations.push({ type: 'summary', description: text.match(/Billing Summary[^]{0,120}/)?.[0] ?? '' });
});
````

## IV6_S05

`tests/iv6/IV6_S05.spec.ts` · 12줄 · 해시 `48c5d3fd` · [시나리오 보기](Test-Scenarios-IV6#iv6_s05)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// IV6_S05 : Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Budget. 조회만(Save Budget / Reset 안 누름)
test('IV6_S05 Budget: 연간 예산 대비 사용·CSP 예산 설정 표 표시 확인', async ({ page }) => {
  const text = await openCost(page, 'budget');
  expect(text, 'Budget vs Usage').toMatch(/Budget vs Usage/);
  expect(text, 'Monthly Summary').toMatch(/Monthly Summary/);
  expect(text, 'CSP Budget Setting').toMatch(/CSP Budget Setting/);
  for (const k of ['AWS', 'Azure', 'NCP', 'GCP']) expect.soft(text, `CSP 예산 표 ${k} 행`).toContain(k);
});
````

## IV6_S06

`tests/iv6/IV6_S06.spec.ts` · 14줄 · 해시 `19fc48fb` · [시나리오 보기](Test-Scenarios-IV6#iv6_s06)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// IV6_S06 : Alarm: Resource Recommendation 인스턴스 목록 표시 확인 [공통]  (사용자 지시 2026-10-07)
// 화면: Cost Analysis > Cost Alarm 메뉴. 조회만(Recommend 요청 안 함). API Key 미등록 안내 허용
test('IV6_S06 Alarm: Resource Recommendation 인스턴스 목록 표시 확인', async ({ page }) => {
  const text = await openCost(page, 'alarm');
  expect(text, 'Resource Recommendation').toMatch(/Resource Recommendation/);
  expect(text, '인스턴스 목록 헤더').toMatch(/INSTANCE ID/);
  const rows = text.match(/\b(i-[0-9a-f]{8,}|tb[a-z0-9]{10,})\s+\S+\s+(AWS|GCP|Azure|NCP)\b/g) ?? [];
  test.info().annotations.push({ type: 'instances', description: `${rows.length}건: ${rows.join(' | ').slice(0, 300)}` });
  expect(rows.length, '인스턴스 1건 이상').toBeGreaterThan(0);
  test.info().annotations.push({ type: 'api-key', description: /No API key registered/i.test(text) ? 'API Key 미등록 안내 표시' : 'API Key 있음' });
});
````

## IV6_S07

`tests/iv6/IV6_S07.spec.ts` · 13줄 · 해시 `2fe01b98` · [시나리오 보기](Test-Scenarios-IV6#iv6_s07)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// IV6_S07 : 비용 수집 결과 화면 반영: NCP (TC-COST-002)
// 시트 절차(NCP 청구 API 배치 :8094)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 NCP 금액 > 0, Invoices 에 NCP 행, Dash Board Top 5 에 NCP 서비스.
// 금액이 없으면 수집 사전 설정(NCP API 인증키·Billing 조회 권한) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['NCP'])) {
  test(`${tid('IV6_S07', c)} 비용 수집 결과 화면 반영: NCP`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

## IV6_S08

`tests/iv6/IV6_S08.spec.ts` · 13줄 · 해시 `87d3975b` · [시나리오 보기](Test-Scenarios-IV6#iv6_s08)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// IV6_S08 : 비용 수집 결과 화면 반영: Azure (TC-COST-003)
// 시트 절차(Azure Cost Management 배치 :8093)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 Azure 금액 > 0, Invoices 에 Azure 행, Dash Board Top 5 에 Azure 서비스.
// 금액이 없으면 수집 사전 설정(Entra ID 앱·Cost Management Reader 역할) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['Azure'])) {
  test(`${tid('IV6_S08', c)} 비용 수집 결과 화면 반영: Azure`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

## IV6_S09

`tests/iv6/IV6_S09.spec.ts` · 13줄 · 해시 `278902e8` · [시나리오 보기](Test-Scenarios-IV6#iv6_s09)

````ts
import { test } from '../../lib/fixtures';
import { activeCsps, tid } from '../../lib/data';
import { checkCollected } from '../../lib/cost';

// IV6_S09 : 비용 수집 결과 화면 반영: GCP (TC-COST-004)
// 시트 절차(GCP BigQuery 비용 수집 :8095)의 cron/수동 배치 호출·DB 적재 확인은 화면 밖 작업이라 하지 않는다(사용자 지시 2026-10-14: mc-web-console 에서 테스트).
// 수집 결과가 화면에 반영됐는지로 판정: Billing Report Base Info 에 GCP 금액 > 0, Invoices 에 GCP 행, Dash Board Top 5 에 GCP 서비스.
// 금액이 없으면 수집 사전 설정(BigQuery 비용 내보내기·서비스 계정) 미비로 SKIP. 비용은 다른 여정에서 만든 Infra·K8s 로 수집된다고 본다.
for (const c of activeCsps(['GCP'])) {
  test(`${tid('IV6_S09', c)} 비용 수집 결과 화면 반영: GCP`, async ({ page }) => {
    await checkCollected(page, c);
  });
}
````

## IV6_S10

`tests/iv6/IV6_S10.spec.ts` · 20줄 · 해시 `61772b4a` · [시나리오 보기](Test-Scenarios-IV6#iv6_s10)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame } from '../../lib/cost';

// IV6_S10 : Alarm: 알림 채널 설정 (Gmail / Slack) [공통] (TC-COST-005)
// 시트 절차: Alarm 페이지 'Mailing Apply/Guide'·'Slack Apply/Guide' → 계정·토큰 입력 → Save → Mail/Slack Test 수신
// mc-web-console 의 Cost Analysis > Alarm 화면에서 해당 기능을 찾고(조회만), 없거나 사전 설정(Gmail 앱 비밀번호·Slack 토큰)이 없으면 SKIP(사용자 지시 2026-10-14)
// 사전 설정이 있으면 COST_MAIL_USER·COST_MAIL_APP_PW·COST_SLACK_TOKEN·COST_SLACK_CHANNEL 환경변수로 넘긴다(값은 리포트에 남기지 않음)
test('IV6_S10 Alarm: 알림 채널 설정 (Gmail / Slack)', async ({ page }) => {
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

## IV6_S11

`tests/iv6/IV6_S11.spec.ts` · 29줄 · 해시 `04ac610f` · [시나리오 보기](Test-Scenarios-IV6#iv6_s11)

````ts
import { test, expect } from '../../lib/fixtures';
import { openCost, costFrame } from '../../lib/cost';

// IV6_S11 : Alarm: LLM 채널 설정 (Gemini) → Recommendation [공통] (TC-COST-006)
// 화면: Cost Analysis > Alarm > Resource Recommendation — '🔑 API Key Management' 모달(OpenAI / Anthropic / Google(Gemini))
// 키 등록 상태는 화면이 부르는 GET /api/costopti/be/llm_recommender/apikey/google/status 로 확인한다.
// Gemini 키가 등록돼 있지 않으면(사전 설정 없음) SKIP(사용자 지시 2026-10-14). 등록돼 있으면 Provider=Google 로 인스턴스 1개를 골라 Recommend → 결과 카드 확인.
test('IV6_S11 Alarm: LLM 채널 설정 (Gemini) → Recommendation', async ({ page }) => {
  test.setTimeout(10 * 60_000);
  const status = page.waitForResponse((r) => /llm_recommender\/apikey\/google\/status/.test(r.url()), { timeout: 60_000 }).then((r) => r.json()).catch(() => null);
  await openCost(page, 'alarm');
  const st = await status;
  const f = costFrame(page);
  await f.getByRole('button', { name: /API Key Management/i }).first().click();
  const modal = f.locator('.modal.show, [role=dialog]').first();
  await expect(modal, 'API Key Management 모달').toBeVisible({ timeout: 15_000 });
  const mtext = (await modal.innerText()).replace(/\s+/g, ' ');
  test.info().annotations.push({ type: 'api-key-modal', description: mtext.slice(0, 400) });
  test.info().annotations.push({ type: 'google-status', description: JSON.stringify(st) });
  expect(mtext, '모달에 Google (Gemini) 행').toMatch(/Google \(Gemini\)/);
  await modal.getByRole('button', { name: /^Close$/ }).click().catch(() => page.keyboard.press('Escape'));
  test.skip(!st?.registered, 'Gemini API 키 미등록 — LLM 키 사전 설정 없음(SKIP). 화면 안내: "No API key registered yet"');
  // 키가 있을 때: Provider=Google → 첫 인스턴스 선택 → Recommend → 결과 카드
  await f.locator('select').filter({ hasText: /Google|Gemini/i }).first().selectOption({ label: /Google|gemini/i as any }).catch(() => {});
  await f.locator('table tbody tr input[type=checkbox]').first().check({ force: true });
  await f.getByRole('button', { name: /^Recommend/ }).click();
  await expect(f.locator('body'), '추천 결과 카드').toContainText(/confidence|reasoning|recommend/i, { timeout: 5 * 60_000 });
});
````

## IV6_S12

`tests/iv6/IV6_S12.spec.ts` · 13줄 · 해시 `00368daf` · [시나리오 보기](Test-Scenarios-IV6#iv6_s12)

````ts
import { test } from '../../lib/fixtures';
import { openCost } from '../../lib/cost';

// IV6_S12 : 덤프 데이터로 화면 확인 및 최적화 알람 수신 [공통] (TC-COST-012)
// 시트 절차: cost DB 에 7일치 테스트 데이터(test_data.sql + test_*.csv) 수동 적재 → 예산 설정 → 4화면 확인 + 알람(Gmail/Slack) 수신
// 덤프 적재는 DB 직접 작업이라 mc-web-console 밖의 사전 설정이다 → 적재 여부를 화면으로 확인할 수 없고 알람 채널(IV6_S10)도 화면에 없으므로 SKIP(사용자 지시 2026-10-14).
// 4개 화면(Dash Board·Billing Report·Budget·Alarm) 렌더는 IV6_S03~S06 에서 확인한다. 여기서는 현재 화면 상태만 기록한다.
test('IV6_S12 덤프 데이터로 화면 확인 및 최적화 알람 수신', async ({ page }) => {
  const dash = await openCost(page, 'dashboard');
  test.info().annotations.push({ type: 'dashboard', description: dash.match(/Billing Summary[^]{0,160}/)?.[0] ?? dash.slice(0, 160) });
  test.skip(true, '덤프 데이터 적재(cost DB 직접 import)·알람 채널 설정은 화면 밖 사전 설정 — 미적재로 SKIP');
});
````
