# Test Specs — IV6 Cost Analysis

> 생성: 2026-10-12 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [IV6_S01](#iv6_s01) | `tests/iv6/IV6_S01.spec.ts` | 16 | 257582cd |
| [IV6_S02](#iv6_s02) | `tests/iv6/IV6_S02.spec.ts` | 26 | 12a46328 |
| [IV6_S03](#iv6_s03) | `tests/iv6/IV6_S03.spec.ts` | 21 | bcde7f09 |
| [IV6_S04](#iv6_s04) | `tests/iv6/IV6_S04.spec.ts` | 11 | b923b7d1 |
| [IV6_S05](#iv6_s05) | `tests/iv6/IV6_S05.spec.ts` | 12 | 48c5d3fd |
| [IV6_S06](#iv6_s06) | `tests/iv6/IV6_S06.spec.ts` | 14 | 19fc48fb |

## IV6_S01

`tests/iv6/IV6_S01.spec.ts` · 16줄 · 해시 `257582cd` · [시나리오 보기](Test-Scenarios-IV6#iv6_s01)

> 미구현(stub) — 시나리오 설명만 있고 테스트 코드는 아직 없습니다.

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
