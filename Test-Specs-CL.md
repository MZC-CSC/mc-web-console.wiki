# Test Specs — CL 정리 (자원 삭제)

> 생성: 2026-10-12 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

Playwright(TypeScript) spec 소스입니다. 시나리오마다 `## <시나리오번호>` 섹션이 있고 앵커는 `#<시나리오번호 소문자>` 입니다. 공용 헬퍼는 [Test-Specs-Common](Test-Specs-Common). 비밀번호 등은 마스킹했습니다.

| 시나리오 | 파일 | 줄 | 해시 |
|---|---|---|---|
| [CL_S01](#cl_s01) | `tests/cl/CL_S01.spec.ts` | 49 | c3e26c64 |
| [CL_S02](#cl_s02) | `tests/cl/CL_S02.spec.ts` | 13 | cfc16f2d |

## CL_S01

`tests/cl/CL_S01.spec.ts` · 49줄 · 해시 `c3e26c64` · [시나리오 보기](Test-Scenarios-CL#cl_s01)

````ts
import { test, expect } from '../../lib/fixtures';
import { activeCsps, tid, k8sName, k8sProject } from '../../lib/data';
import { openK8sList, deleteClusterFromList, clusterRow, waitList } from '../../lib/k8s';

// CL_S01 : CSP 테스트 자원 전체 삭제 (비용 방지, 녹화 선택) [CSP별]
// **현재는 5번(Project p{n} 의 K8s 삭제)만 구현**: 다른 단계(NLB/MyImages/Disks/Infra/Projects/SSH Key/SG/vNet)는 미구현.
// K8s 삭제: K8s Workloads 클러스터 목록 → 행의 action item → Delete (사용자 안내 2026-10-05).
// 대상 클러스터는 환경변수 CL_K8S(쉼표 구분)로 지정, 없으면 k{n}d. 예) CL_K8S=k1d,k1f
for (const c of activeCsps()) {
  test(`${tid('CL_S01', c)} CSP 테스트 자원 전체 삭제 (K8s 단계만 구현)`, async ({ page }) => {
    test.skip(c.code === 'KT', 'KT Credential 없음');
    const project = k8sProject(c);
    const targets = (process.env.CL_K8S ?? `${k8sName(c)}d`).split(',').map((s) => s.trim()).filter(Boolean);
    test.info().annotations.push({ type: 'scope', description: `ws01 / ${project} / K8s=${targets.join(',')} (CL_S01 5번만)` });

    await openK8sList(page, project);
    for (const name of targets) {
      // 목록은 자동 갱신되지 않고 로딩 중 일시적으로 비어 보일 수 있다(직전 삭제 직후 'k1d 없음'으로 오판, 2026-10-08) →
      // 메뉴로 다시 진입해 행이 나타나는지 최대 ~60초 재확인한 뒤에도 없을 때만 '없음'으로 본다
      let found = (await clusterRow(page, name).count()) > 0;
      for (let i = 0; i < 4 && !found; i++) {
        await page.waitForTimeout(10_000);
        await page.getByRole('link', { name: 'K8s Workloads' }).first().click();
        await waitList(page);
        found = (await clusterRow(page, name).count()) > 0;
      }
      if (!found) {
        test.info().annotations.push({ type: 'skip-not-found', description: `${name} 목록에 없음 → 건너뜀(존재하는 것만 삭제)` });
        continue;
      }
      await deleteClusterFromList(page, name); // action item → Delete → 확인 팝업 Confirm (요청 직후 상태는 어노테이션)
      // 삭제 요청 후 행이 사라지거나 삭제 진행 상태(Deleting 등)로 바뀔 때까지 최대 ~2분 확인.
      // 목록은 자동 갱신되지 않아 사이드 메뉴로 다시 진입(Workspace/Project 선택 유지)해서 본다.
      const started = Date.now();
      let state = '';
      for (let i = 0; i < 8; i++) {
        await page.getByRole('link', { name: 'K8s Workloads' }).first().click();
        await waitList(page);
        const row = clusterRow(page, name);
        state = (await row.count()) ? (await row.first().innerText()).replace(/\s+/g, ' ') : '(행 없음)';
        if (/\(행 없음\)|Delet|Terminat/i.test(state)) break;
        await page.waitForTimeout(12_000);
      }
      test.info().annotations.push({ type: 'k8s-state-after', description: `${name}: ${state} (요청 후 ${Math.round((Date.now() - started) / 1000)}s)` });
      expect(state, `${name} 삭제 요청 후 상태(제거 또는 Deleting)`).toMatch(/\(행 없음\)|Delet|Terminat/i);
    }
  });
}
````

## CL_S02

`tests/cl/CL_S02.spec.ts` · 13줄 · 해시 `cfc16f2d` · [시나리오 보기](Test-Scenarios-CL#cl_s02)

> 미구현(stub) — 시나리오 설명만 있고 테스트 코드는 아직 없습니다.
