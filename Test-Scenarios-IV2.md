# Test Scenarios — IV2 Cloud Resources 제어 (vNet/SG/SSH Key/Disk/Resource Sync)

> 생성: 2026-12-15 · 기준: v07 설치 후 통합 검증(IV) · 원본: 여정별 계획서(Excel)
> [← Test Scenarios](Test-Scenarios) · [IV 허브](Test-Scenarios-IV) · [기능 TC](Test-Cases)

## 요약

| 시나리오 | 기능 TC | 제목 | 유형 | 결과 (CSP별) | spec |
|---|---|---|---|---|---|
| [IV2_S01](#iv2_s01) | [TC-INFRA-007](Test-Cases-INFRA#tc-infra-007) | vNet 생성 → 목록 표시 → CSP 필터 | 정상 | ✅ 9건 | [TC-INFRA-007](Test-Specs-INFRA#tc-infra-007) |
| [IV2_S02](#iv2_s02) | [TC-INFRA-008](Test-Cases-INFRA#tc-infra-008) | Security Group 생성 → 목록 표시 → CSP 필터 | 정상 | ✅ 9건 | [TC-INFRA-008](Test-Specs-INFRA#tc-infra-008) |
| [IV2_S03](#iv2_s03) | [TC-INFRA-009](Test-Cases-INFRA#tc-infra-009) | SSH Key 생성 → 목록 표시 → CSP 필터 | 정상 | ✅ 9건 | [TC-INFRA-009](Test-Specs-INFRA#tc-infra-009) |
| [IV2_S04](#iv2_s04) | [TC-INFRA-010](Test-Cases-INFRA#tc-infra-010) | Data Disk 생성 → 목록 표시 → CSP 필터 | 정상 | ✅ 9건 | [TC-INFRA-010](Test-Specs-INFRA#tc-infra-010) |
| [IV2_S05](#iv2_s05) | [TC-INFRA-012](Test-Cases-INFRA#tc-infra-012) | 8종 목록 통합 조회 (멀티클라우드) → CSP 필터 | 정상 | ✅ 공통 | [TC-INFRA-012](Test-Specs-INFRA#tc-infra-012) |
| [IV2_S06](#iv2_s06) | [TC-INFRA-013](Test-Cases-INFRA#tc-infra-013) | Resource Sync: NHN vNet 동기화 → Networks 목록에 NHN vNet 표시 | 정상 | ✅ NHN Cloud | [TC-INFRA-013](Test-Specs-INFRA#tc-infra-013) |
| [IV2_S07](#iv2_s07) | [TC-INFRA-014](Test-Cases-INFRA#tc-infra-014) | Resource Sync: NCP vNet·Security Group 동기화 → Networks / Security Groups 목록에 NCP 표시 | 정상 | ✅ NCP | [TC-INFRA-014](Test-Specs-INFRA#tc-infra-014) |
| [IV2_S08](#iv2_s08) | [TC-INFRA-015](Test-Cases-INFRA#tc-infra-015) | Resource Sync 후 CSP Resource Sync Status 등록수 확인 (목록과 일치) | 정상 | ✅ NHN Cloud, NCP | [TC-INFRA-015](Test-Specs-INFRA#tc-infra-015) |

## 상세

### IV2_S01

**vNet 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-007](Test-Cases-INFRA#tc-infra-007) vNet 생성 → 목록 표시 → CSP 필터 |
| 화면 | Cloud Resources > Networks (Create VPC 팝업) → 목록 → 우상단 깔때기(필터) → Provider 선택 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [TC-INFRA-007](Test-Specs-INFRA#tc-infra-007) |

**절차**

1.Networks 진입 2.Create VPC: Connection=aws-ap-northeast-2, VPC Name=v1, IPv4 CIDR=10.1.0.0/16, Subnet s1-1 (10.1.1.0/24) 3.Create 4.목록에 v1 표시(Provider/Region/CIDR/Subnet/CSP Resource ID) 5.Provider 필터로 AWS 자원만 표시되는지 확인

**기대결과**

vNet v1 생성·목록 표시, CSP 필터 시 해당 CSP 자원만 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) — v07 PASS(29s): [create-messages] VPC "v1" created successfully / [list-row] v1awsap-northeast-<PUBLIC_IP>/161vpc-0b86ac12f8b907466 / [filter-provider-options] aws / [filter-result] Provider=aws → Showing 1-1 of 1 rows / 행 Provider: aws · 녹화 `v07_IV2_S01_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) — v07 PASS(34s): [create-messages] VPC "v2" created successfully / [list-row] v2azurekoreacentral10.2.0.0/161/subscriptions/<SUBSCRIPTION>/resourceGroups/koreacentral/providers/Microsoft.Network/virtualNetworks/tbemrh47takcaemp0f5r / [filter-provider-options]… · 녹화 `v07_IV2_S01_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) — v07 PASS(32s): [create-messages] VPC "v3" created successfully / [list-row] v3alibabaap-northeast-<PUBLIC_IP>/161vpc-mj7q63v6auwat93b1p4ii / [filter-provider-options] alibaba, aws, azure, gcp / [filter-result] Provider=alibaba → Showing 1-1 of 1 rows / 행 Provider: alibaba · 녹화 `v07_IV2_S01_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) — v07 PASS(59s): [create-messages] VPC "v4" created successfully / [list-row] v4gcpasia-northeast<PUBLIC_IP>/161tb93k5gmk6f36d6sme56 / [filter-provider-options] alibaba, aws, azure, gcp / [filter-result] Provider=gcp → Showing 1-2 of 2 rows / 행 Provider: gcp · 녹화 `v07_IV2_S01_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) — v07 PASS(46s): [create-messages] VPC "v5" created successfully / [list-row] v5tencentap-seoul10.5.0.0/161vpc-paghtxqe / [filter-provider-options] alibaba, aws, azure, gcp, tencent / [filter-result] Provider=tencent → Showing 1-1 of 1 rows / 행 Provider: tencent · 녹화 `v07_IV2_S01_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(17s): [existing-vpc] NHN Cloud: vNet 과금 CSP → 신규 생성 없이 기존 VPC nhn-kr1-22c68100-6909-4091-8736-21d467389a63 로 목록·필터 검증 / [preexisting] nhn-kr1-22c68100-6909-4091-8736-21d467389a63 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] nhn-kr1-22c68100… · 녹화 `v07_IV2_S01_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) — v07 PASS(19s): [existing-vpc] NCP: vNet 과금 CSP → 신규 생성 없이 기존 VPC ncp-kr-142413 로 목록·필터 검증 / [preexisting] ncp-kr-142413 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] ncp-kr-142413ncpkr10.156.0.0/164142413 / [filter-provider-options] alibaba, aws, azu… · 녹화 `v07_IV2_S01_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) — v07 PASS(49s): [create-messages] VPC "v8" created successfully / [list-row] v8ibmjp-tok10.8.0.0/161r022-495d180b-8406-4769-b6d9-22393842603e / [filter-provider-options] alibaba, aws, azure, gcp, ibm, tencent / [filter-result] Provider=ibm → Showing 1-1 of 1 rows / 행 Provider: ibm · 녹화 `v07_IV2_S01_IBM.webm`
- **KT** ✅ PASS (2026-10-08) — v07 PASS(52s): [create-messages] VPC "v9" created successfully / [list-row] v9ktkr1172.25.0.0/1214c2e4286-7226-43c4-9512-3d120e47a706 / [filter-provider-options] alibaba, aws, azure, gcp, ibm, kt, ncp, nhn, tencent / [filter-result] Provider=kt → Showing 1-1 of 1 rows / 행 Provid… · 녹화 `v07_IV2_S01_KT.webm`

### IV2_S02

**Security Group 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-008](Test-Cases-INFRA#tc-infra-008) Security Group 생성 → 목록 표시 → CSP 필터 |
| 화면 | Cloud Resources > Security Groups (Create SG 팝업) → 목록 → 우상단 깔때기(필터) → Provider 선택 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. IV2_S01 vNet v1 존재 |
| 자동화 | [TC-INFRA-008](Test-Specs-INFRA#tc-infra-008) |

**절차**

1.Security Groups 진입 2.Create SG: VPC=v1 선택(Connection 자동 입력), SG Name=sg1, Firewall Rule inbound TCP 22(0.0.0.0/0), inbound TCP 80(0.0.0.0/0) 3.Create 4.목록에 sg1 표시 5.CSP 필터 확인

**기대결과**

SG sg1 생성·목록 표시, CSP 필터 시 해당 CSP 자원만 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) — v07 PASS(65s): [create-messages] SecurityGroup "sg1" created successfully / [list-row] sg1awsap-northeast-2v13sg-0ccaf0c644caaf4df / [filter-provider-options] aws / [filter-result] Provider=aws → Showing 1-1 of 1 rows / 행 Provider: aws · 녹화 `v07_IV2_S02_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) — v07 PASS(33s): [create-messages] SecurityGroup "sg2" created successfully / [list-row] sg2azurekoreacentralv23/subscriptions/<SUBSCRIPTION>/resourceGroups/koreacentral/providers/Microsoft.Network/networkSecurityGroups/tb6krk6so343mj2v7qqt / [filter-provider… · 녹화 `v07_IV2_S02_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) — v07 PASS(29s): [create-messages] SecurityGroup "sg3" created successfully / [list-row] sg3alibabaap-northeast-2v33sg-mj7ghhuvo2jntwr53k6i / [filter-provider-options] alibaba, aws, azure, gcp / [filter-result] Provider=alibaba → Showing 1-1 of 1 rows / 행 Provider: alibaba · 녹화 `v07_IV2_S02_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) — v07 PASS(53s): [create-messages] SecurityGroup "sg4" created successfully / [list-row] sg4gcpasia-northeast3v43tbl4c8s6hcbbv767sscu / [filter-provider-options] alibaba, aws, azure, gcp / [filter-result] Provider=gcp → Showing 1-2 of 2 rows / 행 Provider: gcp · 녹화 `v07_IV2_S02_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) — v07 PASS(36s): [create-messages] SecurityGroup "sg5" created successfully / [list-row] sg5tencentap-seoulv53sg-m5tf3ixf / [filter-provider-options] alibaba, aws, azure, gcp, tencent / [filter-result] Provider=tencent → Showing 1-1 of 1 rows / 행 Provider: tencent · 녹화 `v07_IV2_S02_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(25s): [no-project-option] default 를 선택할 수 없음(목록에 없음) / [preexisting] sg6 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] sg6nhnkr1nhn-kr1-22c68100-6909-4091-8736-21d467389a635b2205fe7-1074-486f-b047-f908c77c2126 / [filter-provider-options] ali… · 녹화 `v07_IV2_S02_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) — v07 PASS(20s): [existing-vpc] NCP: vNet 과금 CSP → 신규 생성 없이 기존 VPC ncp-kr-365868 로 목록·필터 검증 / [preexisting] ncp-kr-365868 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] ncp-kr-365868ncpkrncp-kr-1424135365868 / [filter-provider-options] alibaba, aws, azu… · 녹화 `v07_IV2_S02_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) — v07 PASS(23s): [preexisting] sg8 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] sg8ibmjp-tokv83r022-d43febd0-23a4-4f48-b4fb-1283c180354d / [filter-provider-options] alibaba, aws, azure, gcp, ibm, nhn, tencent / [filter-result] Provider=ibm → Showing 1… · 녹화 `v07_IV2_S02_IBM.webm`
- **KT** ✅ PASS (2026-10-08) — v07 PASS(33s): [create-messages] SecurityGroup "sg9" created successfully / [list-row] sg9ktkr1v93tbq7ulnf3m4rtbrsngk1 / [filter-provider-options] alibaba, aws, azure, gcp, ibm, kt, ncp, nhn, tencent / [filter-result] Provider=kt → Showing 1-1 of 1 rows / 행 Provider: kt · 녹화 `v07_IV2_S02_KT.webm`

### IV2_S03

**SSH Key 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-009](Test-Cases-INFRA#tc-infra-009) SSH Key 생성 → 목록 표시 → CSP 필터 |
| 화면 | Cloud Resources > SSH Keys (Create SSH Key 팝업) → 목록 → 우상단 깔때기(필터) → Provider 선택 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [TC-INFRA-009](Test-Specs-INFRA#tc-infra-009) |

**절차**

1.SSH Keys 진입 2.Create SSH Key: Connection=aws-ap-northeast-2, Key Name=key1 3.Create 4.목록에 key1 표시 5.CSP 필터 확인

**기대결과**

SSH Key key1 생성·목록 표시, CSP 필터 시 해당 CSP 자원만 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) — v07 PASS(24s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key1" created successfully / [list-row] key1awsap-northeast-235:ce:fc:47:f7:18:11:dd:4d:cb:a3:eb:84:ad:7b:1f:2d:5a:ca:7etbkhng7bu51ur7r2a1cq / [f… · 녹화 `v07_IV2_S03_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) — v07 PASS(32s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key2" created successfully / [list-row] key2azurekoreacentral /subscriptions/<SUBSCRIPTION>/resourceGroups/KOREACENTRAL/pro… · 녹화 `v07_IV2_S03_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) — v07 PASS(24s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key3" created successfully / [list-row] key3alibabaap-northeast-2f8d3a88cee3d7c7798a2e5caae19f489tbt5g8csbboc7tnjappo / [filter-provider-options]… · 녹화 `v07_IV2_S03_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) — v07 PASS(24s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key4" created successfully / [list-row] key4gcpasia-northeast3 tbolad8bbunjjsp917hd / [filter-provider-options] alibaba, aws, azure, gcp / [filte… · 녹화 `v07_IV2_S03_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) — v07 PASS(34s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key5" created successfully / [list-row] key5tencentap-seoul skey-ov2f0uwh / [filter-provider-options] alibaba, aws, azure, gcp, tencent / [filter… · 녹화 `v07_IV2_S03_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(25s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key6" created successfully / [list-row] key6nhnkr103:43:89:04:df:0e:55:60:ce:84:a3:2f:aa:5e:2b:79tba8tlr521ht5rgjlqa6 / [filter-provider-options]… · 녹화 `v07_IV2_S03_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) — v07 PASS(26s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key7" created successfully / [list-row] key7ncpkr0e:d6:33:3f:c2:f0:65:70:de:2f:0d:5c:51:15:b1:88tbkssublk3kgnkntfrlp / [filter-provider-options] … · 녹화 `v07_IV2_S03_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) — v07 PASS(35s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key8" created successfully / [list-row] key8ibmjp-tokSHA256:05Ba12hZVlhiNV5WWof5WvDGGA1EhD3Ctoaif6Sfdtcr022-12d7cdd5-7129-4617-9629-92aa655e1b76 … · 녹화 `v07_IV2_S03_IBM.webm`
- **KT** ✅ PASS (2026-10-08) — v07 PASS(31s): [create-messages] Warning: The Private Key is only viewable immediately after creation. Be sure to copy it. \| SSH Key "key9" created successfully / [list-row] key9ktkr1cb:48:b1:0d:22:71:1b:d9:91:6e:9e:3e:55:40:38:44tbjipqaiedr9gne1nlf2 / [filter-provider-options] … · 녹화 `v07_IV2_S03_KT.webm`

### IV2_S04

**Data Disk 생성 → 목록 표시 → CSP 필터**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-010](Test-Cases-INFRA#tc-infra-010) Data Disk 생성 → 목록 표시 → CSP 필터 |
| 화면 | Cloud Resources > Disks (Create Data Disk 팝업) → 목록 → 우상단 깔때기(필터) → Provider 선택 |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작 |
| 자동화 | [TC-INFRA-010](Test-Specs-INFRA#tc-infra-010) |

**절차**

1.Disks 진입 2.Create Data Disk: Connection=aws-ap-northeast-2, Disk Name=disk1, Disk Size=10 GB(Disk Type 기본) 3.Create 4.목록에 disk1 표시 5.CSP 필터 확인

**기대결과**

Disk disk1 생성·목록 표시, CSP 필터 시 해당 CSP 자원만 표시

**결과 (v07)**

- **AWS** ✅ PASS (2026-10-06) — v07 PASS(41s): [disk-types] Select (optional), standard\|1\|1024\|GB, gp2\|1\|16384\|GB, gp3\|1\|16384\|GB, io1\|4\|16384\|GB, io2\|4\|16384\|GB, st1\|125\|16384\|GB, sc1\|125\|16384\|GB → Size 10GB / [create-messages] Data Disk "disk1" created successfully / [list-row] disk1awsap-northeast-2standar… · 녹화 `v07_IV2_S04_AWS.webm`
- **Azure** ✅ PASS (2026-10-08) — v07 PASS(33s): [disk-types] Select (optional), Standard_LRS\|1\|32767\|GB, StandardSSD_LRS\|1\|32767\|GB, Premium_LRS\|4\|32767\|GB, UltraSSD_LRS\|4\|65536\|GB → Size 10GB / [create-messages] Data Disk "disk2" created successfully / [list-row] disk2azurekoreacentralPremiumSSD10Available-/su… · 녹화 `v07_IV2_S04_Azure.webm`
- **Alibaba** ✅ PASS (2026-10-08) — v07 PASS(28s): [disk-types] Select (optional), cloud\|5\|2000\|GB, cloud_efficiency\|20\|32768\|GB, cloud_ssd\|20\|32768\|GB, cloud_essd_PL0\|40\|32768\|GB, cloud_essd_PL1\|20\|32768\|GB → Size 40GB / [create-messages] Data Disk "disk3" created successfully / [list-row] disk3alibabaap-northeas… · 녹화 `v07_IV2_S04_Alibaba.webm`
- **GCP** ✅ PASS (2026-10-08) — v07 PASS(27s): [disk-types] Select (optional), pd-standard\|10\|65536\|GB, pd-balanced\|10\|65536\|GB, pd-ssd\|10\|65536\|GB, pd-extreme\|500\|65536\|GB → Size 10GB / [create-messages] Data Disk "disk4" created successfully / [list-row] disk4gcpasia-northeast3pd-standard10Available-tbj7bol6… · 녹화 `v07_IV2_S04_GCP.webm`
- **Tencent** ✅ PASS (2026-10-08) — v07 PASS(40s): [disk-types] Select (optional), CLOUD_PREMIUM\|10\|32000\|GB, CLOUD_SSD\|20\|32000\|GB, CLOUD_HSSD\|20\|32000\|GB, CLOUD_BSSD\|20\|32000\|GB → Size 10GB / [create-messages] Data Disk "disk5" created successfully / [list-row] disk5tencentap-seoulCLOUD_PREMIUM10Available-disk-g… · 녹화 `v07_IV2_S04_Tencent.webm`
- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(30s): [disk-types] Select (optional), General HDD\|20\|2048\|GB, General SSD\|20\|2048\|GB → Size 20GB / [create-messages] Data Disk "disk6" created successfully / [list-row] disk6nhnkr1General_HDD20Available-5c06e290-1812-45f4-88e9-ed20cb3cf4a0 / [filter-provider-options] al… · 녹화 `v07_IV2_S04_NHNCloud.webm`
- **NCP** ✅ PASS (2026-10-08) — v07 PASS(30s): [preexisting] disk7 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] disk7ncpkrSSD100Available-146117033 / [filter-provider-options] alibaba, aws, azure, gcp, ibm, ncp, nhn, tencent / [filter-result] Provider=ncp → Showing 1-1 of 1 rows /… · 녹화 `v07_IV2_S04_NCP.webm`
- **IBM** ✅ PASS (2026-10-08) — v07 PASS(21s): [preexisting] disk8 이미 존재(기존 자원) → 생성 건너뛰고 목록·필터 검증, PASS 로 기록(사용자 결정 2026-10-02) / [list-row] disk8ibmjp-tokgeneral-purpose10Available-r022-7b7fd8d6-66ea-49c0-bf56-3c14ea11e000 / [filter-provider-options] alibaba, aws, azure, gcp, ibm, ncp, nhn, tencent / [filter… · 녹화 `v07_IV2_S04_IBM.webm`
- **KT** ✅ PASS (2026-10-08) — v07 PASS(33s): [disk-types] Select (optional) → Size 10GB / [create-messages] Data Disk "disk9" created successfully / [list-row] disk9ktkr1HDD10Available-a063f2cd-a54e-4ffb-8a02-02be8092e6e0 / [filter-provider-options] alibaba, aws, azure, gcp, ibm, kt, ncp, nhn, tencent / [fil… · 녹화 `v07_IV2_S04_KT.webm`

### IV2_S05

**8종 목록 통합 조회 (멀티클라우드) → CSP 필터**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-012](Test-Cases-INFRA#tc-infra-012) 자원 8종 통합 목록 조회 (멀티클라우드) → CSP 필터 |
| 화면 | Cloud Resources: Specs, Images, Networks, Security Groups, MyImages, SSH Keys, Disks, NLB (8개 화면) → Provider 필터 |
| 구분 | 정상 · 공통 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. 각 CSP 의 IV2_S01~S04 완료 |
| 자동화 | [TC-INFRA-012](Test-Specs-INFRA#tc-infra-012) |

**절차**

1.Networks, Security Groups, SSH Keys, Disks 목록에서 2개 이상 CSP 자원이 함께 표시되는지 확인 2.Provider 필터로 CSP별 구분 3.Specs, Images, MyImages, NLB 화면 진입(렌더 확인, JS 예외 없음)

**기대결과**

여러 CSP 자원이 함께 표시, CSP 필터 동작, 8개 화면 오류 없음

**결과 (v07)**

- **공통** ✅ PASS (2026-10-08) — v07 PASS(92s): [menu] Disks=/webconsole/settings/environment/cloudresources/disks, Images=/webconsole/settings/environment/cloudresources/serverimages, MyImages=/webconsole/settings/environment/cloudresources/myimages, NLB=/webconsole/settings/environment/cloudresources/nlbs, Ne… · 녹화 `v07_IV2_S05.webm`

### IV2_S06

**Resource Sync: NHN vNet 동기화 → Networks 목록에 NHN vNet 표시**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-013](Test-Cases-INFRA#tc-infra-013) Resource Sync: vNet 동기화 → Networks 목록 표시 (NHN) |
| 화면 | Cloud Resources > Resource Sync (Sync Status Resources 탭: Search Conditions / CSP Resource Sync Status / Run Sync) → Cloud Resources > Networks |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. NHN Credential·연결(nhn-kr1, nhn-kr2) 등록됨 |
| 자동화 | [TC-INFRA-013](Test-Specs-INFRA#tc-infra-013) |

**절차**

1.Cloud Resources > Resource Sync 진입 2.Search Conditions: Provider=Partial 선택 후 NHN 체크, Connection=NHN 체크 후 nhn-kr1, nhn-kr2 체크, Resource Type=Partial 선택 후 vNet 선택 → Query 클릭 3.CSP Resource Sync Status 에서 Connection nhn-kr1, nhn-kr2 선택 4.Run Sync: Namespace=default, Target Provider=Partial 선택 후 NHN 체크, Resource Type=Partial 선택 후 vNet 체크 → Run Sync 5.완료 후 Cloud Resources > Networks 목록에서 NHN vNet 확인

**기대결과**

Run Sync 가 수행되고, Cloud Resources > Networks 목록에 Provider nhn 의 vNet 이 표시된다

**결과 (v07)**

- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(206s): [sync-status] CSP Resource Sync Status Connections found: 3 Available: 3 Connections with unregistered resources: 2 Connection vNet nhn-jp10/1 nhn-kr13/3 nhn-kr20/3 FirstPrev1NextLast Run Sync Namespace Select Namespace default p1 system Target Connection Select … · 녹화 `v07_IV2_S06_ResourceSync_NHN_vNet.webm`

### IV2_S07

**Resource Sync: NCP vNet·Security Group 동기화 → Networks / Security Groups 목록에 NCP 표시**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-014](Test-Cases-INFRA#tc-infra-014) Resource Sync: vNet·Security Group 동기화 → 목록 표시 (NCP) |
| 화면 | Cloud Resources > Resource Sync (Search Conditions / CSP Resource Sync Status / Run Sync) → Cloud Resources > Networks, Security Groups |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default 선택된 상태에서 시작. NCP Credential·연결(ncp-kr) 등록됨 |
| 자동화 | [TC-INFRA-014](Test-Specs-INFRA#tc-infra-014) |

**절차**

1.Cloud Resources > Resource Sync 진입 2.Search Conditions: Provider=Partial 선택 후 NCP 체크, Connection=NCP 체크 후 ncp-kr 체크, Resource Type=Partial 선택 후 vNet, Security Group 선택 → Query 클릭 3.CSP Resource Sync Status 에서 Connection ncp-kr 선택 4.Run Sync: Namespace=default, Target Provider=Partial 선택 후 NCP 체크, Resource Type=Partial 선택 후 vNet, Security Group 체크 → Run Sync 5.Cloud Resources > Networks, Security Groups 목록에서 NCP 자원 확인

**기대결과**

Run Sync 가 수행되고, Networks 목록에 Provider ncp 의 vNet, Security Groups 목록에 Provider ncp 의 SG 가 표시된다

**결과 (v07)**

- **NCP** ✅ PASS (2026-10-08) — v07 PASS(204s): [sync-status-before] CSP Resource Sync Status Connections found: 1 Available: 1 Connections with unregistered resources: 1 Connection vNet Security Group ncp-kr0/30/10 FirstPrev1NextLast Run Sync Namespace Select Namespace default p1 system p6 Target Connection S… · 녹화 `v07_IV2_S07_ResourceSync_NCP_vNet-SG.webm`

### IV2_S08

**Resource Sync 후 CSP Resource Sync Status 등록수 확인 (목록과 일치)**

| 항목 | 내용 |
|---|---|
| 기능 TC | [TC-INFRA-015](Test-Cases-INFRA#tc-infra-015) Resource Sync Status 등록 수 확인 (목록과 일치) |
| 화면 | Cloud Resources > Resource Sync (Search Conditions → Query → CSP Resource Sync Status 의 Connection / vNet 등록수/전체수) → Cloud Resources > Networks |
| 구분 | 정상 · CSP별 |
| 사전 조건 | admin(mcmp) 로그인 상태, Workspace=ws01 / Project=default. IV2_S06 으로 NHN vNet 을 동기화한 뒤 |
| 자동화 | [TC-INFRA-015](Test-Specs-INFRA#tc-infra-015) |

**절차**

1.Resource Sync 진입 2.Provider=NHN, Connection=nhn-kr1, nhn-kr2, Resource Type=vNet 으로 Query 3.CSP Resource Sync Status 의 연결별 vNet 등록수/전체수 확인 4.Networks 목록에서 각 연결(nhn-kr1, nhn-kr2)의 NHN vNet 개수 확인 5.두 값이 일치하는지 비교

**기대결과**

동기화한 연결의 등록수가 전체수와 같고(예: 3/3), Networks 목록의 해당 연결 vNet 개수와 일치한다

**결과 (v07)**

- **NHN Cloud** ✅ PASS (2026-10-08) — v07 PASS(45s): [sync-status] {"nhn-kr1":{"vNet":"3/3"},"nhn-kr2":{"vNet":"3/3"}} / [compare] nhn-kr1 vNet: Sync Status 3/3 / 목록 3개 / [compare] nhn-kr2 vNet: Sync Status 3/3 / 목록 3개 · 녹화 `v07_IV2_S08_ResourceSync_StatusCheck_NHN.webm`
- **NCP** ✅ PASS (2026-10-08) — v07 PASS(38s): [sync-status] {"ncp-kr":{"vNet":"3/3","Security Group":"10/10"}} / [compare] ncp-kr vNet: Sync Status 3/3 / 목록 3개 / [compare] ncp-kr Security Group: Sync Status 10/10 / 목록 10개 · 녹화 `v07_IV2_S08_ResourceSync_StatusCheck_NCP.webm`
