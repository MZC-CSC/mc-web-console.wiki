# Test Scenarios — IV8 Data Migrations

> 생성: 2026-10-12 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV)

## 요약

| 시나리오 | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|
| [IV8_S01](#iv8_s01) | Data Migrations 진입 (iframe 핸드셰이크) | 정상 | ✅ 공통 | [IV8_S01](Test-Specs-IV8#iv8_s01) |
| [IV8_S02](#iv8_s02) | 미로그인 상태에서 Data Migrations 직접 접근 | 예상실패 | ✅ 공통 | [IV8_S02](Test-Specs-IV8#iv8_s02) |
| [IV8_S03](#iv8_s03) | Object Storage: Bucket 생성 → Bucket List 표시 | 정상 | ✅ AWS, Alibaba, GCP · 🚧 KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S03](Test-Specs-IV8#iv8_s03) |
| [IV8_S04](#iv8_s04) | Object Storage: 샘플 데이터 생성 (Generate) | 정상 | ✅ AWS, Alibaba, GCP · 🚧 KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S04](Test-Specs-IV8#iv8_s04) |
| [IV8_S05](#iv8_s05) | Object Storage 마이그레이션 (Migration) | 정상 | ✅ AWS, Alibaba, GCP · 🚧 KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S05](Test-Specs-IV8#iv8_s05) |
| [IV8_S06](#iv8_s06) | Object Storage 백업 (Back Up) | 정상 | ✅ AWS, Alibaba, GCP · 🚧 KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S06](Test-Specs-IV8#iv8_s06) |
| [IV8_S07](#iv8_s07) | Object Storage 복구 (Restore) | 정상 | ✅ AWS, Alibaba, GCP · 🚧 KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S07](Test-Specs-IV8#iv8_s07) |
| [IV8_S08](#iv8_s08) | Object Storage: Bucket 삭제 (테스트 자원 정리) | 정상 | ✅ AWS, Alibaba, GCP, KT · ⏭️ Azure · ⬜ Tencent, NHN Cloud, NCP, IBM | [IV8_S08](Test-Specs-IV8#iv8_s08) |

## 상세

### IV8_S01

**Data Migrations 진입 (iframe 핸드셰이크)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations(iframe) |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV8_S01](Test-Specs-IV8#iv8_s01) |

**절차**

1.Data Migrations 진입 2.iframe 내부 root 렌더 확인

**기대결과**

토큰/workspace 핸드셰이크 수신, 콘텐츠 표시

**결과 (v07)**

- **공통** ✅ PASS (2026-10-07) — v07 PASS(16s): [login-ms] 11647 / [iframe-src] https://<STAGE_HOST>/migrate/objectstorage · 녹화 `v07_IV8_S01.webm`

### IV8_S02

**미로그인 상태에서 Data Migrations 직접 접근**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations URL 직접 접근 → 로그인 |
| 구분 | 예상실패 · 공통 |
| 사전 조건 | 로그아웃 상태에서 시작 |
| 자동화 | [IV8_S02](Test-Specs-IV8#iv8_s02) |

**절차**

1.로그아웃 2.Data Migrations URL 직접 접근

**기대결과**

로그인 화면으로 리다이렉트, 콘텐츠 미노출

**결과 (v07)**

- **공통** ✅ PASS (2026-10-07) — v07 PASS(7s): [landed] 200 https://<STAGE_HOST>/auth/unauthorized#cookieError · 녹화 `v07_IV8_S02.webm`

### IV8_S03

**Object Storage: Bucket 생성 → Bucket List 표시**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Generate > Object Storage (+ Bucket) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [IV8_S03](Test-Specs-IV8#iv8_s03) |

**절차**

1.Data Migrations > Generate > Object Storage 탭 2.Target credential 'AWS - aws' 선택 → Region 'ap-northeast-2' 지정(자동 선택값 af-south-1 그대로 두지 않음) 3.+ Bucket → Bucket Name 'mcmp-e2e-v07-os1' 입력 → Create 4.Bucket List 에 표시 확인(Name/Region=ap-northeast-2/Status)

**기대결과**

Bucket 이 생성되어 Bucket List 와 Target Bucket 드롭다운에 표시된다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(23s, 재실행 13:50): Generate > Object Storage, Target 'AWS - aws' → Region 자동 선택값 af-south-1 → ap-northeast-2 지정 → + Bucket 'mcmp-e2e-v07-os1' → Create → PUT /objectstorage/buckets 200 'Successfully created bucket'(약 1초), Bucket List 'tb32uhfeo4enqs7o6mbc mcmp-e2e-v07-os1 … · 녹화 `v07_IV8_S03_OS_BucketCreate_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(20s, 14:33): Target 'ALIBABA - alibaba' → Region 자동 선택값 ap-northeast-1 → ap-northeast-2 지정 → + Bucket mcmp-e2e-v07-os3 → PUT 200 'Successfully created bucket'(약 1s), Bucket List 'tb733vfrtp6oedkn16pc mcmp-e2e-v07-os3 ap-northeast-2 available' · 녹화 `v07_IV8_S03_OS_BucketCreate_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(26s, 14:25): Target 'GCP - gcp' → Region 자동 선택값 africa-south1 → asia-northeast3 지정 → + Bucket mcmp-e2e-v07-os4 → PUT /objectstorage/buckets 200 'Successfully created bucket'(약 3s), Bucket List 'tb01krricncsq4mvindk mcmp-e2e-v07-os4 asia-northeast3 available', Target Buc… · 녹화 `v07_IV8_S03_OS_BucketCreate_GCP.webm`
- **KT** 🚧 BLOCKED (2026-10-12) — v07 BLOCKED(177s): Generate > Object Storage, Target 'KT - kt'(Region kr1 자동) → + Bucket 'mcmp-e2e-v07-os9' → Create → PUT /objectstorage/buckets 500, alert 'Failed to create bucket: … INF create bucket'(로그만 표시, 사유 없음). Bucket List 에는 Status Failed 로 등록되고 systemMessage 'Code:Int… · 녹화 `v07_IV8_S03_OS_BucketCreate_KT.webm`

### IV8_S04

**Object Storage: 샘플 데이터 생성 (Generate)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Generate > Object Storage |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV8_S03_AWS 로 bucket mcmp-e2e-v07-os1 생성됨 |
| 자동화 | [IV8_S04](Test-Specs-IV8#iv8_s04) |

**절차**

1.Generate > Object Storage 2.Target 'AWS - aws' / Target Bucket 'mcmp-e2e-v07-os1' 선택 3.unstructured data TXT 체크, 크기 1 GB(최소값) 4.Submit 5.완료 후 Bucket 의 Objects 목록·Log Management(Object Storage / Generate) 이력 확인

**기대결과**

Generate 가 완료되고 bucket 에 샘플 객체가 생성된다. Log Management 에 Generate 성공 이력이 남는다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(87s, 13:57): Generate > Object Storage, Target 'AWS - aws' / Region ap-northeast-2 / Target Bucket mcmp-e2e-v07-os1 → TXT 만 체크 1GB → Submit → POST /generate/objectstorage 200(화면 대기 약 49초), Result 로그 'Start creating TXT dummy(04:57:32) → Successfully generated TXT dummy(… · 녹화 `v07_IV8_S04_OS_Generate_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(90s, 14:33): Target ALIBABA / ap-northeast-2 / os3, TXT 만 1GB → Submit → POST /generate/objectstorage 200(화면 대기 49s). Objects 10 — datamold-dummy558915045/ 10 items. Log 'generate · alibaba · ap-northeast-2 · os3 · 3.5 s · success' · 녹화 `v07_IV8_S04_OS_Generate_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(126s, 14:26): Target 'GCP - gcp' / asia-northeast3 / mcmp-e2e-v07-os4, TXT 만 1GB → Submit → POST /generate/objectstorage 200(화면 대기 79s). Browse objects 'Objects 10' — datamold-dummy3377754944/ 10 items. Log Management 최신 'generate · gcp · asia-northeast3 · mcmp-e2e-v07-… · 녹화 `v07_IV8_S04_OS_Generate_GCP.webm`
- **KT** 🚧 BLOCKED — BLOCKED(미실행): 선행 IV8_S03_KT bucket 생성 불가 — KT credential 에 Object Storage(S3) accessKey 없음('accessKey is empty for provider KT'). credential 보완 후 진행

### IV8_S05

**Object Storage 마이그레이션 (Migration)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Migration > Object Storage (1 Source → 2 Diagnose → 3 Target → 4 Diagnose) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV8_S04_AWS 로 mcmp-e2e-v07-os1 에 샘플 데이터 있음. 대상 bucket mcmp-e2e-v07-os4m(GCP) 준비(없으면 + Bucket 으로 생성) |
| 자동화 | [IV8_S05](Test-Specs-IV8#iv8_s05) |

**절차**

1.Migration > Object Storage 2.Source 'AWS - aws' / Source Bucket 'mcmp-e2e-v07-os1' → Next 3.Diagnose Source(Duration/Object/Count 표시) → Next 4.Target 'GCP - gcp' / Target Bucket 'mcmp-e2e-v07-os4m' → Next 5.Diagnose Target → 실행 6.완료 후 대상 bucket 객체 수 = 원본 객체 수 확인, Log Management(Migrate) 이력 확인

**기대결과**

원본 bucket 의 객체가 대상 bucket 으로 복사되고 객체 수·크기가 일치한다. Log Management 에 Migrate 성공 이력이 남는다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(77s, 14:06): Migration > Object Storage 1 Source 'AWS - aws' / ap-northeast-2 / mcmp-e2e-v07-os1 → Next → 2 Diagnose(Duration 5 / Object 1024 / Count 10) → Next → 3 Target 'GCP - gcp' / Region asia-northeast3(자동 선택값 africa-south1 → 지정) / + Bucket mcmp-e2e-v07-os4m 생성(ui… · 녹화 `v07_IV8_S05_OS_Migration_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(64s, 14:35): Source ALIBABA / ap-northeast-2 / os3 → Diagnose → Target AWS / ap-northeast-2 / + Bucket mcmp-e2e-v07-os1m(uid tbhe3imgidum64itkbsq) → Diagnose → Submit → POST /migrate/objectstorage 200(10s) 'Successfully migrated data'. Log 'migrate · aws · ap-northeast-… · 녹화 `v07_IV8_S05_OS_Migration_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(74s, 14:28): 1 Source 'GCP - gcp' / asia-northeast3 / os4 → 2 Diagnose(5 / 1024 / 10) → 3 Target 'AWS - aws' / ap-northeast-2 / + Bucket mcmp-e2e-v07-os1m(uid tbpq4jke89hephdtft6h) → 4 Diagnose → Submit → POST /migrate/objectstorage 200(19s) 'Successfully migrated data'… · 녹화 `v07_IV8_S05_OS_Migration_GCP.webm`
- **KT** 🚧 BLOCKED — BLOCKED(미실행): 선행 IV8_S03_KT bucket 생성 불가 — KT credential 에 Object Storage(S3) accessKey 없음('accessKey is empty for provider KT'). credential 보완 후 진행

### IV8_S06

**Object Storage 백업 (Back Up)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Back Up > Object Storage |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV8_S04_AWS 로 mcmp-e2e-v07-os1 에 샘플 데이터 있음 |
| 자동화 | [IV8_S06](Test-Specs-IV8#iv8_s06) |

**절차**

1.Back Up > Object Storage 2.Source 'AWS - aws' / Region 'ap-northeast-2' 지정 / Source Bucket 'mcmp-e2e-v07-os1' 선택(Filter 없음) 3.Backup Name 'mcmp-e2e-v07-bk1' 입력 4.Submit 5.완료 후 Back Up·Restore 화면 Backup List 에 표시 확인, Log Management(Backup) 이력 확인

**기대결과**

백업이 완료되어 Backup List 에 표시되고 Log Management 에 Backup 성공 이력이 남는다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(86s, 14:10): Back Up > Object Storage, Source 'AWS - aws' / ap-northeast-2 / mcmp-e2e-v07-os1, Backup Name mcmp-e2e-v07-bk1 → Submit → POST /backup/objectstorage 200(화면 대기 49s), Result 'Backup Objectstorage → Successfully Backup data'(05:10:46→05:11:03). Backup List(Bac… · 녹화 `v07_IV8_S06_OS_Backup_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(40s, 14:36): Source ALIBABA / ap-northeast-2 / os3, Backup Name mcmp-e2e-v07-bk3 → Submit → POST /backup/objectstorage 200 'Successfully Backup data'(약 3s). Backup List(Back Up·Restore) 'bk3 · alibaba · ap-northeast-2 · tb733vfrtp6oedkn16pc · os3 · completed'(id e25019e… · 녹화 `v07_IV8_S06_OS_Backup_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(39s, 14:29): Source GCP / asia-northeast3 / os4, Backup Name mcmp-e2e-v07-bk4 → Submit → POST /backup/objectstorage 200 'Successfully Backup data'(약 5s). Backup List(Back Up·Restore) 'mcmp-e2e-v07-bk4 · gcp · asia-northeast3 · tb01krricncsq4mvindk · os4 · completed'(id … · 녹화 `v07_IV8_S06_OS_Backup_GCP.webm`
- **KT** 🚧 BLOCKED — BLOCKED(미실행): 선행 IV8_S03_KT bucket 생성 불가 — KT credential 에 Object Storage(S3) accessKey 없음('accessKey is empty for provider KT'). credential 보완 후 진행

### IV8_S07

**Object Storage 복구 (Restore)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Restore > Object Storage |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV8_S06_AWS 백업 있음 |
| 자동화 | [IV8_S07](Test-Specs-IV8#iv8_s07) |

**절차**

1.Restore > Object Storage 2.Source Backup List 에서 'mcmp-e2e-v07-bk1' 행 클릭(선택 표시 table-active·체크) 3.Target 'AWS - aws' / Region 'ap-northeast-2' 지정 / + Bucket 'mcmp-e2e-v07-os1r' 생성 → Target Bucket 선택 4.Submit 5.완료 후 os1r 의 Browse objects 에서 '{백업 id}/' 폴더 안 datamold 폴더(이름·항목 수) = 원본 os1 확인, Log Management(Restore) 이력 확인

**기대결과**

백업 데이터가 대상 bucket 으로 복구되고 객체 수가 원본과 일치한다. Log Management 에 Restore 성공 이력이 남는다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(62s, 14:17 재실행): Backup List 'mcmp-e2e-v07-bk1 · aws · ap-northeast-2 · os1 · completed' 행 클릭 → 선택(table-active, 체크) → Target 'AWS - aws' / ap-northeast-2 / + Bucket(#res-bkt-createBtn) mcmp-e2e-v07-os1r(uid tbd9113968c789f70uv7, 14:15 생성) → Submit → POST /restore/objec… · 녹화 `v07_IV8_S07_OS_Restore_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(59s, 14:36): bk3 선택 → Target ALIBABA / ap-northeast-2 / + Bucket mcmp-e2e-v07-os3r(uid tbn653nqapa5vea7kvcd) → Submit → POST /restore/objectstorage 200 'Successfully Restore data'(약 3s). Objects 120 = 원본 120, 복구 위치 'e25019ed-…/'(백업 id) 접두 폴더 아래 datamold-dummy558915045/ … · 녹화 `v07_IV8_S07_OS_Restore_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(72s, 14:30): bk4 행 선택 → Target GCP / asia-northeast3 / + Bucket mcmp-e2e-v07-os4r(uid tbhc651f7slc2j5v183j) → Submit → POST /restore/objectstorage 200 'Successfully Restore data'(약 7s). 복구 bucket Objects 53 = 원본 53. 복구 위치 'e8f5154c-289d-42ff-82ae-6c8ce44303db/'(백업 id) 접… · 녹화 `v07_IV8_S07_OS_Restore_GCP.webm`
- **KT** 🚧 BLOCKED — BLOCKED(미실행): 선행 IV8_S03_KT/S06_KT 불가 — KT credential 에 Object Storage(S3) accessKey 없음('accessKey is empty for provider KT'). credential 보완 후 진행

### IV8_S08

**Object Storage: Bucket 삭제 (테스트 자원 정리)**

| 항목 | 내용 |
|---|---|
| 화면 | Data Migrations > Generate > Object Storage (Bucket List Delete) |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV8_S03~S07_AWS 에서 만든 bucket·백업 있음 |
| 자동화 | [IV8_S08](Test-Specs-IV8#iv8_s08) |

**절차**

1.Restore > Object Storage → Backup List 에서 'mcmp-e2e-v07-bk1' 체크 → Delete → 확인 팝업에 백업 이름 입력 → Delete 2.Generate > Object Storage → Target 'AWS - aws' 선택 → Bucket List 에서 mcmp-e2e-v07-os1, mcmp-e2e-v07-os1r 각각 체크 → Delete → 이름 입력 → Delete 3.Target 'GCP - gcp' 선택 → S05 대상 bucket mcmp-e2e-v07-os4m 삭제(같은 방법) 4.Bucket List·Backup List 에서 모두 사라짐 확인

**기대결과**

백업과 Bucket(객체 포함)이 삭제되어 Backup List·Bucket List 에 표시되지 않는다

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) — v07 PASS(71s, 14:19): ①Restore > Backup List 'mcmp-e2e-v07-bk1'(id a50f323a-…) 체크 → Delete → 'Delete Backup — … enter its Backup Name' 에 이름 입력 → Delete → 목록에서 제거 ②Generate > 'AWS - aws'(ap-northeast-2) Bucket List: mcmp-e2e-v07-os1(tb32uhfeo4enqs7o6mbc), os1r(tbd9113968c789f70uv… · 녹화 `v07_IV8_S08_OS_BucketDelete_AWS.webm`
- **Azure** ⏭️ SKIP — SKIP: Data Migrations(Generate/Migration/Back Up/Restore) credential 목록에 Azure 없음(ALIBABA, AWS, GCP, IBM, KT, NCP, NHN, TENCENT) — 2026-10-12 화면 점검
- **Alibaba** ✅ PASS (2026-10-12) — v07 PASS(79s, 14:37): ①Backup List mcmp-e2e-v07-bk3 삭제 ②ALIBABA(ap-northeast-2) os3, os3r 삭제 → DELETE 200 'Successfully deleted bucket'(객체 포함) ③AWS S05 대상 os1m 삭제 200 ④최종 확인: Alibaba Bucket List [], Backup List 에 bk3 없음 · 녹화 `v07_IV8_S08_OS_BucketDelete_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) — v07 PASS(77s, 14:31): ①Restore > Backup List mcmp-e2e-v07-bk4 삭제(이름 입력 확인) ②Generate > 'GCP - gcp'(asia-northeast3) mcmp-e2e-v07-os4, os4r 삭제 → DELETE 200 'Successfully deleted bucket'(객체 포함, warp_diag 잔여도 함께 삭제) ③'AWS - aws' S05 대상 mcmp-e2e-v07-os1m 삭제 200 ④최종 확인: GCP Bucket Li… · 녹화 `v07_IV8_S08_OS_BucketDelete_GCP.webm`
- **KT** ✅ PASS (2026-10-12) — v07 PASS(14s): Generate > Object Storage, Target 'KT - kt' → Bucket List 의 mcmp-e2e-v07-os9(Status Failed, IV8_S03_KT 생성 실패 레코드) 체크 → Delete → 'Delete Bucket — You are about to permanently delete mcmp-e2e-v07-os9 … enter its name' 에 이름 입력 → Delete → DELETE /objectstorage/buckets… · 녹화 `v07_IV8_S08_OS_BucketDelete_KT.webm`
