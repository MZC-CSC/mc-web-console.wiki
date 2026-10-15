# Test Cases — mc-data-manager (TC-DATA)

> 생성: 2026-10-15 · 기준: v07 · 원본: 매칭표 `docs/plans/tc_v07_master.json` + 여정별 계획서(Excel) 판정
> [← Test Scenarios](Test-Scenarios) · [기능 TC 허브](Test-Cases) · [IV 허브](Test-Scenarios-IV)

TC 21개 · 테스트 시나리오 있음 20 · ✅ PASS 20 · 📝 미작성 1

## 목록

| TC-ID | 기능명 | 유형 | 분류 | 테스트 시나리오 | 판정 | 커버리지 | Provider 결과 |
|---|---|---|---|---|---|---|---|
| TC-DATA-001 | 클라우드별 Object Storage·RDBMS·NRDBMS 사전 준비 | 정상 | C8 Data Manager Service / 사전 작업 | 미작성 | 📝 미작성 | — |  |
| [TC-DATA-002](#tc-data-002) | Data Migrations 메뉴 진입 (iframe 핸드셰이크) | 정상 | C8 Data Manager Service / 콘솔 연동 | [IV8_S01](Test-Scenarios-IV8#iv8_s01) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-DATA-003](#tc-data-003) | 미로그인 상태 Data Migrations 직접 접근 차단 | 예외 | C8 Data Manager Service / 콘솔 연동 | [IV8_S02](Test-Scenarios-IV8#iv8_s02) | ✅ PASS | 1/1 | ✅ 공통 |
| [TC-DATA-004](#tc-data-004) | Object Storage 샘플 데이터 생성 (Generate) | 정상 | C8 Data Manager Service / Object Storage | [IV8_S04](Test-Scenarios-IV8#iv8_s04) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-005](#tc-data-005) | Object Storage 마이그레이션 | 정상 | C8 Data Manager Service / Object Storage | [IV8_S05](Test-Scenarios-IV8#iv8_s05) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-006](#tc-data-006) | Object Storage 백업 | 정상 | C8 Data Manager Service / Object Storage | [IV8_S06](Test-Scenarios-IV8#iv8_s06) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-007](#tc-data-007) | Object Storage 복구 | 정상 | C8 Data Manager Service / Object Storage | [IV8_S07](Test-Scenarios-IV8#iv8_s07) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-008](#tc-data-008) | RDBMS 샘플 데이터 생성 (Generate) | 정상 | C8 Data Manager Service / RDBMS | [IV8_S11](Test-Scenarios-IV8#iv8_s11) | ✅ PASS | 4/4 | ✅ AWS, GCP, NCP, Alibaba |
| [TC-DATA-009](#tc-data-009) | RDBMS 마이그레이션 | 정상 | C8 Data Manager Service / RDBMS | [IV8_S12](Test-Scenarios-IV8#iv8_s12) | ✅ PASS | 4/4 | ✅ AWS, GCP, NCP, Alibaba |
| [TC-DATA-010](#tc-data-010) | RDBMS 백업 | 정상 | C8 Data Manager Service / RDBMS | [IV8_S13](Test-Scenarios-IV8#iv8_s13) | ✅ PASS | 4/4 | ✅ AWS, GCP, NCP, Alibaba |
| [TC-DATA-011](#tc-data-011) | RDBMS 복구 | 정상 | C8 Data Manager Service / RDBMS | [IV8_S14](Test-Scenarios-IV8#iv8_s14) | ✅ PASS | 5/5 | ✅ 5건 |
| [TC-DATA-012](#tc-data-012) | NRDBMS 샘플 데이터 생성 (Generate) | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S16](Test-Scenarios-IV8#iv8_s16) | ✅ PASS | 4/4 | ✅ GCP, AWS, Alibaba, NCP |
| [TC-DATA-013](#tc-data-013) | NRDBMS 마이그레이션 | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S17](Test-Scenarios-IV8#iv8_s17) | ✅ PASS | 4/4 | ✅ GCP, AWS, Alibaba, NCP |
| [TC-DATA-014](#tc-data-014) | NRDBMS 백업 | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S18](Test-Scenarios-IV8#iv8_s18) | ✅ PASS | 4/4 | ✅ GCP, AWS, Alibaba, NCP |
| [TC-DATA-015](#tc-data-015) | NRDBMS 복구 | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S19](Test-Scenarios-IV8#iv8_s19) | ✅ PASS | 5/5 | ✅ 5건 |
| [TC-DATA-016](#tc-data-016) | Object Storage Bucket 생성 → Bucket List 표시 | 정상 | C8 Data Manager Service / Object Storage | [IV8_S03](Test-Scenarios-IV8#iv8_s03) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-017](#tc-data-017) | Object Storage Bucket 삭제 (테스트 자원 정리) | 정상 | C8 Data Manager Service / Object Storage | [IV8_S08](Test-Scenarios-IV8#iv8_s08) | ✅ PASS | 8/9 | ✅ 8건 · ⏭️ Azure |
| [TC-DATA-018](#tc-data-018) | RDBMS 인스턴스 생성 | 정상 | C8 Data Manager Service / RDBMS | [IV8_S09](Test-Scenarios-IV8#iv8_s09) | ✅ PASS | 4/4 | ✅ AWS, GCP, NCP, Alibaba |
| [TC-DATA-019](#tc-data-019) | RDBMS 인스턴스 삭제 (테스트 자원 정리) | 정상 | C8 Data Manager Service / RDBMS | [IV8_S10](Test-Scenarios-IV8#iv8_s10) | ✅ PASS | 4/4 | ✅ AWS, GCP, NCP, Alibaba |
| [TC-DATA-020](#tc-data-020) | NRDB 인스턴스 생성 | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S15](Test-Scenarios-IV8#iv8_s15) | ✅ PASS | 3/3 | ✅ GCP, Alibaba, NCP |
| [TC-DATA-021](#tc-data-021) | NRDB 인스턴스 삭제 (테스트 자원 정리) | 정상 | C8 Data Manager Service / NRDBMS | [IV8_S20](Test-Scenarios-IV8#iv8_s20) | ✅ PASS | 3/3 | ✅ GCP, Alibaba, NCP |

## 상세 (테스트 시나리오가 있는 TC)

### TC-DATA-002

**Data Migrations 메뉴 진입 (iframe 핸드셰이크)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / 콘솔 연동 |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S01](Test-Scenarios-IV8#iv8_s01) Data Migrations 진입 (iframe 핸드셰이크) |
| spec | [IV8_S01](Test-Specs-IV8#iv8_s01) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-07) · 녹화 `v07_IV8_S01.webm`

### TC-DATA-003

**미로그인 상태 Data Migrations 직접 접근 차단**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / 콘솔 연동 |
| 유형 | 예외 |
| 테스트 시나리오 | [IV8_S02](Test-Scenarios-IV8#iv8_s02) 미로그인 상태에서 Data Migrations 직접 접근 |
| spec | [IV8_S02](Test-Specs-IV8#iv8_s02) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 1/1 |

**Provider 결과 (v07)**

- **공통** ✅ PASS (2026-10-07) · 녹화 `v07_IV8_S02.webm`

### TC-DATA-004

**Object Storage 샘플 데이터 생성 (Generate)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S04](Test-Scenarios-IV8#iv8_s04) Object Storage: 샘플 데이터 생성 (Generate) |
| spec | [IV8_S04](Test-Specs-IV8#iv8_s04) |
| v0.6 TC-ID | TC-DATA-OS-01 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_NCP.webm`
- **IBM** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S04_OS_Generate_KT.webm`

### TC-DATA-005

**Object Storage 마이그레이션**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S05](Test-Scenarios-IV8#iv8_s05) Object Storage 마이그레이션 (Migration) |
| spec | [IV8_S05](Test-Specs-IV8#iv8_s05) |
| v0.6 TC-ID | TC-DATA-OS-02 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_NCP.webm`
- **IBM** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S05_OS_Migration_KT.webm`

### TC-DATA-006

**Object Storage 백업**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S06](Test-Scenarios-IV8#iv8_s06) Object Storage 백업 (Back Up) |
| spec | [IV8_S06](Test-Specs-IV8#iv8_s06) |
| v0.6 TC-ID | TC-DATA-OS-03 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_NCP.webm`
- **IBM** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S06_OS_Backup_KT.webm`

### TC-DATA-007

**Object Storage 복구**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S07](Test-Scenarios-IV8#iv8_s07) Object Storage 복구 (Restore) |
| spec | [IV8_S07](Test-Specs-IV8#iv8_s07) |
| v0.6 TC-ID | TC-DATA-OS-04 |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_NCP.webm`
- **IBM** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S07_OS_Restore_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S07_OS_Restore_KT.webm`

### TC-DATA-008

**RDBMS 샘플 데이터 생성 (Generate)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S11](Test-Scenarios-IV8#iv8_s11) SQL Database: RDBMS 샘플 데이터 생성 (Generate) |
| spec | [IV8_S11](Test-Specs-IV8#iv8_s11) |
| v0.6 TC-ID | TC-DATA-RDB-01 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S11_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S11_GCP.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S11_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S11_Alibaba.webm`

### TC-DATA-009

**RDBMS 마이그레이션**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S12](Test-Scenarios-IV8#iv8_s12) SQL Database: RDBMS 마이그레이션 (Migration) |
| spec | [IV8_S12](Test-Specs-IV8#iv8_s12) |
| v0.6 TC-ID | TC-DATA-RDB-02 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S12_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S12_GCP.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S12_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S12_Alibaba.webm`

### TC-DATA-010

**RDBMS 백업**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S13](Test-Scenarios-IV8#iv8_s13) SQL Database: RDBMS 백업 (Back Up) |
| spec | [IV8_S13](Test-Specs-IV8#iv8_s13) |
| v0.6 TC-ID | TC-DATA-RDB-03 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S13_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S13_GCP.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S13_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S13_Alibaba.webm`

### TC-DATA-011

**RDBMS 복구**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S14](Test-Scenarios-IV8#iv8_s14) SQL Database: RDBMS 복구 (Restore, AWS 백업 → GCP) |
| spec | [IV8_S14](Test-Specs-IV8#iv8_s14) |
| v0.6 TC-ID | TC-DATA-RDB-04 |
| 판정 · 커버리지 | ✅ PASS · 5/5 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S14_GCP.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S14_GCP.webm`
- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S14_AWS.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S14_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S14_Alibaba.webm`

### TC-DATA-012

**NRDBMS 샘플 데이터 생성 (Generate)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S16](Test-Scenarios-IV8#iv8_s16) No-SQL: NRDBMS 샘플 데이터 생성 (Generate) |
| spec | [IV8_S16](Test-Specs-IV8#iv8_s16) |
| v0.6 TC-ID | TC-DATA-NRDB-01 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S16_GCP.webm`
- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S16_AWS.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S16_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S16_NCP.webm`

### TC-DATA-013

**NRDBMS 마이그레이션**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S17](Test-Scenarios-IV8#iv8_s17) No-SQL: NRDBMS 마이그레이션 (Migration) |
| spec | [IV8_S17](Test-Specs-IV8#iv8_s17) |
| v0.6 TC-ID | TC-DATA-NRDB-02 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S17_GCP.webm`
- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S17_AWS.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S17_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S17_NCP.webm`

### TC-DATA-014

**NRDBMS 백업**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S18](Test-Scenarios-IV8#iv8_s18) No-SQL: NRDBMS 백업 (Back Up) |
| spec | [IV8_S18](Test-Specs-IV8#iv8_s18) |
| v0.6 TC-ID | TC-DATA-NRDB-03 |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S18_GCP.webm`
- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S18_AWS.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S18_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S18_NCP.webm`

### TC-DATA-015

**NRDBMS 복구**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S19](Test-Scenarios-IV8#iv8_s19) No-SQL: NRDBMS 복구 (Restore, GCP 백업 → AWS) |
| spec | [IV8_S19](Test-Specs-IV8#iv8_s19) |
| v0.6 TC-ID | TC-DATA-NRDB-04 |
| 판정 · 커버리지 | ✅ PASS · 5/5 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S19_AWS.webm`
- **AWS** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S19_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S19_GCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S19_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S19_NCP.webm`

### TC-DATA-016

**Object Storage Bucket 생성 → Bucket List 표시**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S03](Test-Scenarios-IV8#iv8_s03) Object Storage: Bucket 생성 → Bucket List 표시 |
| spec | [IV8_S03](Test-Specs-IV8#iv8_s03) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_NCP.webm`
- **IBM** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S03_OS_BucketCreate_KT.webm`

### TC-DATA-017

**Object Storage Bucket 삭제 (테스트 자원 정리)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / Object Storage |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S08](Test-Scenarios-IV8#iv8_s08) Object Storage: Bucket 삭제 (테스트 자원 정리) |
| spec | [IV8_S08](Test-Specs-IV8#iv8_s08) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 8/9 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_AWS.webm`
- **Azure** ⏭️ SKIP
- **Alibaba** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_GCP.webm`
- **Tencent** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_NCP.webm`
- **IBM** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S08_OS_BucketDelete_IBM.webm`
- **KT** ✅ PASS (2026-10-12) · 녹화 `v07_IV8_S08_OS_BucketDelete_KT.webm`

### TC-DATA-018

**RDBMS 인스턴스 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S09](Test-Scenarios-IV8#iv8_s09) SQL Database: RDBMS 인스턴스 생성 → Instance List 표시 |
| spec | [IV8_S09](Test-Specs-IV8#iv8_s09) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S09_RDB_InstanceCreate_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S09_RDB_InstanceCreate_GCP.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S09_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S09_Alibaba.webm`

### TC-DATA-019

**RDBMS 인스턴스 삭제 (테스트 자원 정리)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / RDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S10](Test-Scenarios-IV8#iv8_s10) SQL Database: RDBMS 인스턴스 삭제 (테스트 자원 정리) |
| spec | [IV8_S10](Test-Specs-IV8#iv8_s10) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 4/4 |

**Provider 결과 (v07)**

- **AWS** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S10_RDB_InstanceDelete_AWS.webm`
- **GCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S10_RDB_InstanceDelete_GCP.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S10_NCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S10_Alibaba.webm`

### TC-DATA-020

**NRDB 인스턴스 생성**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S15](Test-Scenarios-IV8#iv8_s15) No-SQL: NRDB 인스턴스 생성 → Instance List 표시 |
| spec | [IV8_S15](Test-Specs-IV8#iv8_s15) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 3/3 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S15_GCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S15_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S15_NCP.webm`

### TC-DATA-021

**NRDB 인스턴스 삭제 (테스트 자원 정리)**

| 항목 | 내용 |
|---|---|
| 분류 | C8 데이터 백업/복구/마이그레이션 / Data Manager Service / NRDBMS |
| 유형 | 정상 |
| 테스트 시나리오 | [IV8_S20](Test-Scenarios-IV8#iv8_s20) No-SQL: NRDB 인스턴스 삭제 (테스트 자원 정리) |
| spec | [IV8_S20](Test-Specs-IV8#iv8_s20) |
| v0.6 TC-ID | — |
| 판정 · 커버리지 | ✅ PASS · 3/3 |

**Provider 결과 (v07)**

- **GCP** ✅ PASS (2026-10-14) · 녹화 `v07_IV8_S20_GCP.webm`
- **Alibaba** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S20_Alibaba.webm`
- **NCP** ✅ PASS (2026-10-15) · 녹화 `v07_IV8_S20_NCP.webm`
