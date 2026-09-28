## API Coverage

> 생성: 2026-09-28 · 결과 기준: 최근 실행 2026-09-16 · 대상 배포 버전: `web:0.5.2 infra:0.12.9 conn:0.12.18 wf:0.5.1 app:0.5.2 data:0.5.3 cost:0.5.2 obs:0.5.0`

콘솔 화면이 호출하는 프레임워크 API(operationId) 중 TC가 검증하는 비율이다. 분모는 mc-web-console 소스에서 추출한 화면별 호출 API, 분자는 TC의 `covers` 선언이다.

| Framework | operationId | TC 연결 | 커버율 | PASS 확인 |
|---|---|---|---|---|
| mc-iam-manager | 83 | 1 | 1% | 0 |
| mc-infra-manager | 104 | 82 | 79% | 13 |
| mc-observability | 14 | 0 | 0% | 0 |
| mc-web-console(self) | 3 | 0 | 0% | 0 |
| **합계** | 204 | 83 | 41% | 13 |

※ 호출 URL을 코드에서 동적으로 조립해 operationId를 정적으로 확정할 수 없는 호출 3건은 제외했다.

<details>
<summary><b>mc-iam-manager</b> — 83개</summary>

| operationId | Method | 사용 화면 | 검증 TC |
|---|---|---|---|
| `AppendResourcePermissionPolicesByOperationId` | PUT | Workspaces | — |
| `Assignuserorganizations` | POST | Groups, Users | — |
| `ChangeMyPassword` | PUT | 공통 레이아웃 (모든 화면) | — |
| `CreateCspPolicy` | POST | CSP Roles | — |
| `CreateCspRole` | POST | CSP Roles | — |
| `CreateRole` | POST | Workspaces | — |
| `CreateWorkspace` | POST | Workspaces | — |
| `Createmenu` | POST | Menus | — |
| `Createorganization` | POST | Groups | — |
| `Createrole` | POST | Roles | — |
| `Createuser` | POST | Users | — |
| `DeleteCspPolicy` | DELETE | CSP Roles | — |
| `DeleteCspRole` | DELETE | CSP Roles | — |
| `DeleteResourcePermissionPolicesByOperationId` | DELETE | Workspaces | — |
| `DeleteRoleById` | DELETE | Workspaces | — |
| `Deletemenu` | DELETE | Menus | — |
| `Deleteorganization` | DELETE | Groups | — |
| `Deleterolebyid` | DELETE | Roles | — |
| `Deleteuser` | DELETE | Users | — |
| `GetAllAvailableMenus` | POST | 공통 레이아웃 (모든 화면), Roles, Menus, login (메뉴 미등재), unauthorized (메뉴 미등재) | — |
| `GetCspPolicyById` | GET | CSP Roles, Roles | — |
| `GetCspRoleById` | GET | CSP Roles | — |
| `GetPoliciesByRoleId` | GET | CSP Roles, Roles | — |
| `GetRoleList` | POST | Workspaces, Roles, Groups, Users | — |
| `GetdependentPermissionsByPolicyId` | GET | Workspaces | — |
| `Getmappedmenusbyrolelist` | POST | Roles | — |
| `Getmenuresources` | POST | Roles, Menus | — |
| `Getorganizations` | GET | Groups, Users | — |
| `Getorganizationusers` | GET | Groups | — |
| `Getrolelist` | POST | Menus | — |
| `Getrolescsproles` | GET | Roles | — |
| `Getuserorganizations` | GET | Users | — |
| `Getuserworkspacesbyuserid` | GET | Users | — |
| `ListCspAccounts` | POST | Infra Workloads | [TC-INFRA-IMPORT-01](Test-Scenarios-Infra-Screen#tc-infra-import-01) 📝 |
| `Listusers` | POST | Workspaces, Roles, Approvals, Groups, Users | — |
| `Removeuserorganization` | DELETE | Groups, Users | — |
| `ResetUserPassword` | PUT | Users | — |
| `UpdateCspPolicy` | PUT | CSP Roles | — |
| `UpdateCspRole` | PUT | CSP Roles | — |
| `UpdateUserStatus` | POST | Approvals, Users | — |
| `Updatemenu` | PUT | Menus | — |
| `Updateorganization` | PUT | Groups | — |
| `Updaterole` | PUT | Roles | — |
| `Updateuser` | PUT | Users | — |
| `activateCompany` | POST | Company Info | — |
| `activateCspAccount` | POST | Cloud Overview | — |
| `addProjectToWorkspace` | POST | Workspaces, Projects | — |
| `assignGroupPlatformRole` | POST | Groups | — |
| `assignPlatformRole` | POST | Roles, Users | — |
| `assignWorkspaceRole` | POST | Workspaces, Users | — |
| `createCompany` | POST | Company Info | — |
| `createCspAccount` | POST | Cloud Overview, cspaccounts (메뉴 미등재) | — |
| `createPolicy` |  | accesscontrols (메뉴 미등재) | — |
| `createProject` | POST | Workspaces, Projects | — |
| `deactivateCompany` | DELETE | Company Info | — |
| `deactivateCspAccount` | POST | Cloud Overview | — |
| `deleteCspAccount` | DELETE | Cloud Overview, cspaccounts (메뉴 미등재) | — |
| `deletePolicy` |  | accesscontrols (메뉴 미등재) | — |
| `deleteProject` | DELETE | Projects | — |
| `deleteWorkspace` | DELETE | Workspaces | — |
| `getCompany` | GET | Company Info | — |
| `getCspAccountByID` | GET | Cloud Overview | — |
| `getGroupPlatformRoles` | GET | Groups | — |
| `getProjectWorkspaces` | GET | Projects | — |
| `getTempCredentialProviders` | GET | CSP Roles, Roles | — |
| `getWorkspaceProjectsByWorkspaceId` | GET | Workspaces | — |
| `listCSPRoles` | POST | CSP Roles, Roles | — |
| `listCspAccounts` | POST | Cloud Overview, cspaccounts (메뉴 미등재) | — |
| `listMciamPermissions` | POST | Workspaces | — |
| `listPolicy` |  | accesscontrols (메뉴 미등재) | — |
| `listProjects` | POST | Workspaces, Projects | — |
| `listUserProjectsByWorkspace` | GET | 공통 레이아웃 (모든 화면), Infra Workloads, Disks, MyImages, Networks, NLB, Security Groups, Images, Specs, SSH Keys, Cloud Overview, logconfig (메뉴 미등재), logmanage (메뉴 미등재), infrasmonitoring (메뉴 미등재), infratemplates (메뉴 미등재), networktemplates (메뉴 미등재) | — |
| `listUserWorkspaces` | POST | 공통 레이아웃 (모든 화면), Infra Workloads, Disks, MyImages, Networks, NLB, Security Groups, Images, Specs, SSH Keys, logconfig (메뉴 미등재), logmanage (메뉴 미등재), infrasmonitoring (메뉴 미등재), infratemplates (메뉴 미등재), networktemplates (메뉴 미등재) | — |
| `listUsersAndRolesByWorkspaces` | POST | Workspaces | — |
| `listWorkspaceProjects` | POST | Workspaces | — |
| `listWorkspaces` | POST | Workspaces, Projects | — |
| `removePlatformRole` | DELETE | Users | — |
| `removeWorkspaceFromProject` | DELETE | Workspaces, Projects | — |
| `removeWorkspaceRole` | DELETE | Workspaces | — |
| `updateCompany` | PUT | Company Info | — |
| `updateProject` | PUT | Projects | — |
| `updateWorkspace` | PUT | Workspaces | — |
| `validateCspAccount` | POST | Cloud Overview, cspaccounts (메뉴 미등재) | — |

</details>

<details>
<summary><b>mc-infra-manager</b> — 104개</summary>

| operationId | Method | 사용 화면 | 검증 TC |
|---|---|---|---|
| `AddNLBNodes` | POST | Infra Workloads, NLB | [TC-INFRA-NLBTAB-02](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-02) 📝 |
| `CreateOrUpdateLabel` | PUT | Infra Workloads | [TC-INFRA-LABELS-01](Test-Scenarios-Infra-Workload#tc-infra-labels-01) 📝<br>[TC-INFRA-LABELS-03](Test-Scenarios-Infra-Workload#tc-infra-labels-03) 📝 |
| `DelCustomImage` | DELETE | MyImages | — |
| `DelDataDisk` | DELETE | Disks | [TC-INFRA-DISK-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-delete-01) ✅<br>[TC-INFRA-DISK-DELETE-02](Test-Scenarios-Cloud-Resources#tc-infra-disk-delete-02) 📝 |
| `DelImage` | DELETE | Images | — |
| `DelInfra` | DELETE | Infra Workloads | [TC-INFRA-DELETE-01](Test-Scenarios-Infra-Workload#tc-infra-delete-01) 📝<br>[TC-INFRA-DELETE-02](Test-Scenarios-Infra-Workload#tc-infra-delete-02) 📝 |
| `DelInfraNode` | DELETE | Infra Workloads | [TC-INFRA-NODE-DELETE-01](Test-Scenarios-Infra-Workload#tc-infra-node-delete-01) 📝<br>[TC-INFRA-NODE-DELETE-02](Test-Scenarios-Infra-Workload#tc-infra-node-delete-02) 📝 |
| `DelInfraPolicy` | DELETE | Infra Workloads | [TC-INFRA-POLICY-02](Test-Scenarios-Infra-Workload#tc-infra-policy-02) 📝 |
| `DelNLB` | DELETE | Infra Workloads, NLB | [TC-INFRA-NLBTAB-04](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-04) 📝<br>[TC-INFRA-NLBTAB-05](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-05) 📝 |
| `DelSecurityGroup` | DELETE | Security Groups | [TC-INFRA-SG-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-delete-01) ✅<br>[TC-INFRA-SG-DELETE-02](Test-Scenarios-Cloud-Resources#tc-infra-sg-delete-02) 📝 |
| `DelSpec` | DELETE | Specs | — |
| `DelSshKey` | DELETE | SSH Keys | [TC-INFRA-SSHKEY-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-delete-01) ✅<br>[TC-INFRA-SSHKEY-DELETE-02](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-delete-02) 📝 |
| `DelSubnet` | DELETE | Networks | — |
| `DelVNet` | DELETE | Networks | [TC-INFRA-VPC-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-delete-01) ✅<br>[TC-INFRA-VPC-DELETE-02](Test-Scenarios-Cloud-Resources#tc-infra-vpc-delete-02) 📝 |
| `DeleteAllInfraDynamicTemplate` | DELETE | infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-08](Test-Scenarios-Infra-Template#tc-infra-template-08) 📝<br>[TC-INFRA-TEMPLATE-09](Test-Scenarios-Infra-Template#tc-infra-template-09) 📝 |
| `DeleteAllVNetTemplate` | DELETE | networktemplates (메뉴 미등재) | — |
| `DeleteInfraDynamicTemplate` | DELETE | infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-04](Test-Scenarios-Infra-Template#tc-infra-template-04) 📝 |
| `DeleteK8sNodeGroup` | DELETE | K8s Workloads | [TC-K8S-NODEGROUP-DELETE-01](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-delete-01) 📝<br>[TC-K8S-NODEGROUP-DELETE-02](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-delete-02) 📝 |
| `Deletek8scluster` | DELETE | K8s Workloads | [TC-K8S-DELETE-01](Test-Scenarios-K8s-Workload#tc-k8s-delete-01) 📝<br>[TC-K8S-DELETE-02](Test-Scenarios-K8s-Workload#tc-k8s-delete-02) 📝 |
| `FilterSpecsByRange` | POST | Specs | — |
| `ForwardAnyReqToAny` | POST | Images, Specs, Cloud Drivers | [TC-CONSOLE-CLOUDDRIVER-LIST-01](Test-Scenarios-Cloud-SPs#tc-console-clouddriver-list-01) 📝 |
| `GetAllCustomImage` | GET | Infra Workloads, MyImages | [TC-INFRA-NODE-SNAPSHOT-01](Test-Scenarios-Infra-Workload#tc-infra-node-snapshot-01) 📝 |
| `GetAllDataDisk` | GET | Infra Workloads, Disks | [TC-INFRA-DISK-LIST-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-list-01) ✅<br>[TC-INFRA-DISK-LIST-02](Test-Scenarios-Cloud-Resources#tc-infra-disk-list-02) ✅<br>[TC-INFRA-DISK-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-create-01) ✅<br>[TC-INFRA-DISK-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-delete-01) ✅<br>[TC-INFRA-NODE-DISK-01](Test-Scenarios-Infra-Workload#tc-infra-node-disk-01) 📝 |
| `GetAllInfra` | GET | Infra Workloads, Disks, NLB, logconfig (메뉴 미등재), logmanage (메뉴 미등재), dashboard (메뉴 미등재), infrasmonitoring (메뉴 미등재), monitoringconfig (메뉴 미등재), infratemplates (메뉴 미등재) | [TC-INFRA-DISK-ATTACH-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-attach-01) 🚧<br>[TC-INFRA-TEMPLATE-06](Test-Scenarios-Infra-Template#tc-infra-template-06) 📝<br>[TC-INFRA-SCREEN-ENTRY-03](Test-Scenarios-Infra-Screen#tc-infra-screen-entry-03) ✅<br>[TC-INFRA-SCREEN-ENTRY-04](Test-Scenarios-Infra-Screen#tc-infra-screen-entry-04) ✅<br>[TC-INFRA-SCREEN-ENTRY-07](Test-Scenarios-Infra-Screen#tc-infra-screen-entry-07) ✅<br>[TC-INFRA-SCREEN-ENTRY-05](Test-Scenarios-Infra-Screen#tc-infra-screen-entry-05) ✅<br>[TC-INFRA-IMPORT-02](Test-Scenarios-Infra-Screen#tc-infra-import-02) 📝<br>[TC-INFRA-SCREEN-ENTRY-06](Test-Scenarios-Infra-Screen#tc-infra-screen-entry-06) ✅<br>[TC-INFRA-DELETE-01](Test-Scenarios-Infra-Workload#tc-infra-delete-01) 📝 |
| `GetAllInfraDynamicTemplate` | GET | infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-01](Test-Scenarios-Infra-Template#tc-infra-template-01) 📝<br>[TC-INFRA-TEMPLATE-02](Test-Scenarios-Infra-Template#tc-infra-template-02) 📝<br>[TC-INFRA-TEMPLATE-04](Test-Scenarios-Infra-Template#tc-infra-template-04) 📝<br>[TC-INFRA-TEMPLATE-08](Test-Scenarios-Infra-Template#tc-infra-template-08) 📝<br>[TC-INFRA-TEMPLATE-10](Test-Scenarios-Infra-Template#tc-infra-template-10) 📝<br>[TC-INFRA-TEMPLATE-11](Test-Scenarios-Infra-Template#tc-infra-template-11) 📝 |
| `GetAllInfraPolicy` | GET | Infra Workloads | [TC-INFRA-POLICY-01](Test-Scenarios-Infra-Workload#tc-infra-policy-01) 📝<br>[TC-INFRA-POLICY-02](Test-Scenarios-Infra-Workload#tc-infra-policy-02) 📝 |
| `GetAllK8sCluster` | GET | K8s Workloads | [TC-K8S-SCREEN-ENTRY-01](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-01) 📝<br>[TC-K8S-SCREEN-ENTRY-02](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-02) 📝<br>[TC-K8S-SCREEN-ENTRY-03](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-03) 📝<br>[TC-K8S-SCREEN-ENTRY-04](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-04) 📝<br>[TC-K8S-SCREEN-ENTRY-05](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-05) 📝<br>[TC-K8S-SCREEN-ENTRY-06](Test-Scenarios-K8s-Screen#tc-k8s-screen-entry-06) 📝<br>[TC-K8S-WORKLOAD-CREATE-01](Test-Scenarios-K8s-Workload#tc-k8s-workload-create-01) ⬜<br>[TC-K8S-DELETE-01](Test-Scenarios-K8s-Workload#tc-k8s-delete-01) 📝 |
| `GetAllNLB` | GET | Infra Workloads | [TC-INFRA-NLBTAB-01](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-01) 📝<br>[TC-INFRA-NLBTAB-04](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-04) 📝<br>[TC-INFRA-NLB-CREATE-01](Test-Scenarios-NLB#tc-infra-nlb-create-01) ⬜ |
| `GetAllNLBInNs` | GET | NLB | — |
| `GetAllSecurityGroup` | GET | K8s Workloads, Security Groups | [TC-INFRA-SG-LIST-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-list-01) ✅<br>[TC-INFRA-SG-LIST-02](Test-Scenarios-Cloud-Resources#tc-infra-sg-list-02) ✅<br>[TC-INFRA-SG-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-create-01) ✅<br>[TC-INFRA-SG-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-delete-01) ✅<br>[TC-INFRA-CREATE-EXPERT-01](Test-Scenarios-Infra-Workload#tc-infra-create-expert-01) 📝<br>[TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 |
| `GetAllSshKey` | GET | K8s Workloads, SSH Keys | [TC-INFRA-SSHKEY-LIST-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-list-01) ✅<br>[TC-INFRA-SSHKEY-LIST-02](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-list-02) ✅<br>[TC-INFRA-SSHKEY-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-create-01) ✅<br>[TC-INFRA-SSHKEY-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-delete-01) ✅<br>[TC-INFRA-CREATE-EXPERT-01](Test-Scenarios-Infra-Workload#tc-infra-create-expert-01) 📝<br>[TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 |
| `GetAllVNet` | GET | K8s Workloads, Networks, Security Groups | [TC-INFRA-VPC-LIST-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-list-01) ✅<br>[TC-INFRA-VPC-LIST-02](Test-Scenarios-Cloud-Resources#tc-infra-vpc-list-02) ✅<br>[TC-INFRA-VPC-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-create-01) ✅<br>[TC-INFRA-VPC-DELETE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-delete-01) ✅<br>[TC-INFRA-CREATE-EXPERT-01](Test-Scenarios-Infra-Workload#tc-infra-create-expert-01) 📝<br>[TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 |
| `GetAllVNetTemplate` | GET | networktemplates (메뉴 미등재) | — |
| `GetAvailableK8sNodeImage` | GET | K8s Workloads | [TC-K8S-CREATE-EXPERT-02](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-02) 📝 |
| `GetAvailableK8sVersion` | GET | K8s Workloads | [TC-K8S-CREATE-EXPERT-02](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-02) 📝 |
| `GetCloudInfo` | GET | CSP Definitions | [TC-CONSOLE-CSPDEF-LIST-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-list-01) 📝<br>[TC-CONSOLE-CSPDEF-PLATFORM-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-platform-01) 📝<br>[TC-CONSOLE-CSPDEF-CREATE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-create-01) 📝<br>[TC-CONSOLE-CSPDEF-DELETE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-delete-01) 📝 |
| `GetConnConfig` | GET | Connections | — |
| `GetConnConfigList` | GET | K8s Workloads, Disks, MyImages, Networks, Images, Specs, SSH Keys, Connections, networktemplates (메뉴 미등재) | [TC-K8S-CREATE-DYN-01](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-01) 📝 |
| `GetControlInfra` | GET | Infra Workloads | [TC-INFRA-LIFECYCLE-01](Test-Scenarios-Infra-Workload#tc-infra-lifecycle-01) 📝<br>[TC-INFRA-LIFECYCLE-02](Test-Scenarios-Infra-Workload#tc-infra-lifecycle-02) 📝<br>[TC-INFRA-LIFECYCLE-03](Test-Scenarios-Infra-Workload#tc-infra-lifecycle-03) 📝 |
| `GetControlInfraNode` | GET | Infra Workloads | [TC-INFRA-NODE-REBOOT-01](Test-Scenarios-Infra-Workload#tc-infra-node-reboot-01) ⬜<br>[TC-INFRA-NODE-LIFECYCLE-01](Test-Scenarios-Infra-Workload#tc-infra-node-lifecycle-01) 📝<br>[TC-INFRA-NODE-LIFECYCLE-02](Test-Scenarios-Infra-Workload#tc-infra-node-lifecycle-02) 📝 |
| `GetCredentialHolderList` | GET | Connections, Credentials | — |
| `GetCustomImage` | GET | MyImages | — |
| `GetDataDisk` | GET | Disks | [TC-INFRA-DISK-DETACH-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-detach-01) 🚧<br>[TC-INFRA-DISK-DETACH-02](Test-Scenarios-Cloud-Resources#tc-infra-disk-detach-02) 📝 |
| `GetImage` | GET | Infra Workloads | [TC-INFRA-NODE-OSINFO-01](Test-Scenarios-Infra-Workload#tc-infra-node-osinfo-01) 📝<br>[TC-INFRA-NODE-OSINFO-02](Test-Scenarios-Infra-Workload#tc-infra-node-osinfo-02) 📝 |
| `GetInfra` | GET | Infra Workloads, Disks, NLB, logconfig (메뉴 미등재), dashboard (메뉴 미등재), infrasmonitoring (메뉴 미등재), monitoringconfig (메뉴 미등재) | [TC-INFRA-LIFECYCLE-01](Test-Scenarios-Infra-Workload#tc-infra-lifecycle-01) 📝<br>[TC-INFRA-NODE-DELETE-01](Test-Scenarios-Infra-Workload#tc-infra-node-delete-01) 📝<br>[TC-INFRA-NLBTAB-02](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-02) 📝 |
| `GetInfraGroupIds` | GET | Disks, NLB | — |
| `GetInfraNode` | GET | Infra Workloads | [TC-INFRA-NODE-LIFECYCLE-01](Test-Scenarios-Infra-Workload#tc-infra-node-lifecycle-01) 📝 |
| `GetInfraReqFromInfra` | GET | Infra Workloads, infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-06](Test-Scenarios-Infra-Template#tc-infra-template-06) 📝<br>[TC-INFRA-TEMPLATE-07](Test-Scenarios-Infra-Template#tc-infra-template-07) 📝<br>[TC-INFRA-TEMPLATE-SAVE-01](Test-Scenarios-Infra-Workload#tc-infra-template-save-01) 📝 |
| `GetK8sCluster` | GET | K8s Workloads | [TC-K8S-DETAIL-01](Test-Scenarios-K8s-Workload#tc-k8s-detail-01) 📝 |
| `GetK8sClusterKubeconfig` | GET | K8s Workloads | [TC-K8S-DETAIL-02](Test-Scenarios-K8s-Workload#tc-k8s-detail-02) 📝<br>[TC-K8S-DETAIL-03](Test-Scenarios-K8s-Workload#tc-k8s-detail-03) 📝 |
| `GetLabels` | GET | Infra Workloads | [TC-INFRA-LABELS-01](Test-Scenarios-Infra-Workload#tc-infra-labels-01) 📝<br>[TC-INFRA-LABELS-02](Test-Scenarios-Infra-Workload#tc-infra-labels-02) 📝 |
| `GetNLB` | GET | Infra Workloads, NLB | [TC-INFRA-NLBTAB-01](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-01) 📝<br>[TC-INFRA-NLBTAB-03](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-03) 📝 |
| `GetNLBHealth` | GET | Infra Workloads, NLB | [TC-INFRA-NLB-HEALTH-01](Test-Scenarios-NLB#tc-infra-nlb-health-01) ⬜ |
| `GetNLBSupport` | GET | NLB | — |
| `GetProviderList` | GET | K8s Workloads, CSP Definitions | [TC-CONSOLE-CSPDEF-CREATE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-create-01) 📝<br>[TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 |
| `GetResourcesByLabelSelector` | GET | Infra Workloads | [TC-INFRA-LABELS-04](Test-Scenarios-Infra-Workload#tc-infra-labels-04) 📝<br>[TC-INFRA-LABELS-05](Test-Scenarios-Infra-Workload#tc-infra-labels-05) 📝 |
| `GetSecurityGroup` | GET | Security Groups | [TC-INFRA-SG-EDIT-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-edit-01) ❌ |
| `GetSshKey` | GET | SSH Keys | — |
| `GetVNet` | GET | K8s Workloads, Networks | [TC-INFRA-VPC-EDIT-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-edit-01) 📝<br>[TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝 |
| `Getallsubnet` | GET | K8s Workloads | — |
| `PostCmdInfra` | POST | Infra Workloads | [TC-INFRA-CMD-NGINX-01](Test-Scenarios-Infra-Workload#tc-infra-cmd-nginx-01) ⬜<br>[TC-INFRA-CMD-02](Test-Scenarios-Infra-Workload#tc-infra-cmd-02) 📝<br>[TC-INFRA-CMD-03](Test-Scenarios-Infra-Workload#tc-infra-cmd-03) 📝<br>[TC-INFRA-CMD-04](Test-Scenarios-Infra-Workload#tc-infra-cmd-04) 📝 |
| `PostCustomImage` | POST | MyImages | — |
| `PostDataDisk` | POST | Disks | [TC-INFRA-DISK-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-disk-create-01) ✅<br>[TC-INFRA-DISK-CREATE-02](Test-Scenarios-Cloud-Resources#tc-infra-disk-create-02) 📝 |
| `PostFileToInfra` | POST | Infra Workloads | [TC-INFRA-FILE-01](Test-Scenarios-Infra-Workload#tc-infra-file-01) 📝<br>[TC-INFRA-FILE-02](Test-Scenarios-Infra-Workload#tc-infra-file-02) 📝 |
| `PostImage` | POST | Images | — |
| `PostInfra` | POST | Infra Workloads | [TC-INFRA-CREATE-EXPERT-01](Test-Scenarios-Infra-Workload#tc-infra-create-expert-01) 📝<br>[TC-INFRA-CREATE-EXPERT-03](Test-Scenarios-Infra-Workload#tc-infra-create-expert-03) 📝 |
| `PostInfraDynamic` | POST | Infra Workloads | [TC-INFRA-WORKLOAD-CREATE-01](Test-Scenarios-Infra-Workload#tc-infra-workload-create-01) 📝<br>[TC-INFRA-WORKLOAD-CREATE-02](Test-Scenarios-Infra-Workload#tc-infra-workload-create-02) 📝 |
| `PostInfraDynamicCheckRequest` | POST | K8s Workloads | [TC-K8S-CREATE-EXPERT-02](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-02) 📝 |
| `PostInfraDynamicFromTemplate` | POST | Infra Workloads | [TC-INFRA-TEMPLATE-DEPLOY-01](Test-Scenarios-Infra-Workload#tc-infra-template-deploy-01) 📝<br>[TC-INFRA-TEMPLATE-DEPLOY-02](Test-Scenarios-Infra-Workload#tc-infra-template-deploy-02) 📝 |
| `PostInfraDynamicNodeGroupNodeReview` | POST | Infra Workloads | [TC-INFRA-NODEGROUP-ADD-02](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-add-02) 📝 |
| `PostInfraDynamicReview` | POST | Infra Workloads | [TC-INFRA-WORKLOAD-CREATE-03](Test-Scenarios-Infra-Workload#tc-infra-workload-create-03) 📝 |
| `PostInfraDynamicTemplate` | POST | Infra Workloads, infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-02](Test-Scenarios-Infra-Template#tc-infra-template-02) 📝<br>[TC-INFRA-TEMPLATE-05](Test-Scenarios-Infra-Template#tc-infra-template-05) 📝<br>[TC-INFRA-TEMPLATE-SAVE-01](Test-Scenarios-Infra-Workload#tc-infra-template-save-01) 📝<br>[TC-INFRA-TEMPLATE-SAVE-02](Test-Scenarios-Infra-Workload#tc-infra-template-save-02) 📝 |
| `PostInfraNode` | POST | Infra Workloads | [TC-INFRA-NODEGROUP-ADD-01](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-add-01) 📝 |
| `PostInfraNodeGroupDynamic` | POST | Infra Workloads | [TC-INFRA-NODEGROUP-ADD-01](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-add-01) 📝<br>[TC-INFRA-NODEGROUP-ADD-03](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-add-03) 📝 |
| `PostInfraNodeGroupScaleOut` | POST | Infra Workloads | [TC-INFRA-NODEGROUP-SCALEOUT-01](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-scaleout-01) ⬜<br>[TC-INFRA-NODEGROUP-SCALEOUT-02](Test-Scenarios-Infra-Workload#tc-infra-nodegroup-scaleout-02) 📝 |
| `PostInfraNodeSnapshot` | POST | Infra Workloads | [TC-INFRA-NODE-SNAPSHOT-01](Test-Scenarios-Infra-Workload#tc-infra-node-snapshot-01) 📝<br>[TC-INFRA-NODE-SNAPSHOT-02](Test-Scenarios-Infra-Workload#tc-infra-node-snapshot-02) 📝 |
| `PostInfraPolicy` | POST | Infra Workloads | [TC-INFRA-POLICY-01](Test-Scenarios-Infra-Workload#tc-infra-policy-01) 📝<br>[TC-INFRA-POLICY-03](Test-Scenarios-Infra-Workload#tc-infra-policy-03) 📝 |
| `PostK8sCluster` | POST | K8s Workloads | [TC-K8S-CREATE-EXPERT-01](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-01) 📝<br>[TC-K8S-CREATE-EXPERT-03](Test-Scenarios-K8s-Workload#tc-k8s-create-expert-03) 📝 |
| `PostK8sClusterDynamic` | POST | K8s Workloads | [TC-K8S-WORKLOAD-CREATE-01](Test-Scenarios-K8s-Workload#tc-k8s-workload-create-01) ⬜<br>[TC-K8S-WORKLOAD-CREATE-02](Test-Scenarios-K8s-Workload#tc-k8s-workload-create-02) 📝 |
| `PostK8sClusterDynamicCheckRequest` | POST | K8s Workloads | [TC-K8S-CREATE-DYN-01](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-01) 📝 |
| `PostK8sNodeGroup` | POST | K8s Workloads | [TC-K8S-NODEGROUP-ADD-02](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-add-02) ⏭️<br>[TC-K8S-NODEGROUP-ADD-03](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-add-03) 📝<br>[TC-K8S-NODEGROUP-ADD-04](Test-Scenarios-K8s-Workload#tc-k8s-nodegroup-add-04) 📝 |
| `PostNLB` | POST | NLB | [TC-INFRA-NLB-CREATE-01](Test-Scenarios-NLB#tc-infra-nlb-create-01) ⬜<br>[TC-INFRA-NLB-CREATE-02](Test-Scenarios-NLB#tc-infra-nlb-create-02) 📝 |
| `PostNodeDataDisk` | POST | Infra Workloads | [TC-INFRA-NODE-DISK-01](Test-Scenarios-Infra-Workload#tc-infra-node-disk-01) 📝 |
| `PostSecurityGroup` | POST | Security Groups | [TC-INFRA-SG-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-create-01) ✅<br>[TC-INFRA-SG-CREATE-02](Test-Scenarios-Cloud-Resources#tc-infra-sg-create-02) 📝 |
| `PostSpec` | POST | Specs | — |
| `PostSpecImagePairReview` | POST | Infra Workloads | [TC-INFRA-CREATE-EXPERT-02](Test-Scenarios-Infra-Workload#tc-infra-create-expert-02) 📝 |
| `PostSshKey` | POST | SSH Keys | [TC-INFRA-SSHKEY-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-create-01) ✅<br>[TC-INFRA-SSHKEY-CREATE-02](Test-Scenarios-Cloud-Resources#tc-infra-sshkey-create-02) 📝 |
| `PostSubnet` | POST | Networks | [TC-INFRA-VPC-EDIT-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-edit-01) 📝<br>[TC-INFRA-VPC-EDIT-02](Test-Scenarios-Cloud-Resources#tc-infra-vpc-edit-02) 📝 |
| `PostVNet` | POST | Networks | [TC-INFRA-VPC-CREATE-01](Test-Scenarios-Cloud-Resources#tc-infra-vpc-create-01) ✅<br>[TC-INFRA-VPC-CREATE-02](Test-Scenarios-Cloud-Resources#tc-infra-vpc-create-02) 📝 |
| `PostVNetTemplate` | POST | networktemplates (메뉴 미등재) | — |
| `PutChangeK8sNodeGroupAutoscaleSize` | PUT | K8s Workloads | [TC-K8S-AUTOSCALESIZE-01](Test-Scenarios-K8s-Workload#tc-k8s-autoscalesize-01) 📝<br>[TC-K8S-AUTOSCALESIZE-02](Test-Scenarios-K8s-Workload#tc-k8s-autoscalesize-02) 📝 |
| `PutInfraDynamicTemplate` | PUT | infratemplates (메뉴 미등재) | [TC-INFRA-TEMPLATE-03](Test-Scenarios-Infra-Template#tc-infra-template-03) 📝 |
| `PutNodeDataDisk` | PUT | Infra Workloads, Disks | [TC-INFRA-NODE-DISK-02](Test-Scenarios-Infra-Workload#tc-infra-node-disk-02) 📝<br>[TC-INFRA-NODE-DISK-03](Test-Scenarios-Infra-Workload#tc-infra-node-disk-03) 📝 |
| `PutSecurityGroup` | PUT | Security Groups | [TC-INFRA-SG-EDIT-01](Test-Scenarios-Cloud-Resources#tc-infra-sg-edit-01) ❌<br>[TC-INFRA-SG-EDIT-02](Test-Scenarios-Cloud-Resources#tc-infra-sg-edit-02) 📝 |
| `PutSetK8sNodeGroupAutoscaling` | PUT | K8s Workloads | [TC-K8S-AUTOSCALING-01](Test-Scenarios-K8s-Workload#tc-k8s-autoscaling-01) 📝<br>[TC-K8S-AUTOSCALING-02](Test-Scenarios-K8s-Workload#tc-k8s-autoscaling-02) 📝 |
| `PutVNetTemplate` | PUT | networktemplates (메뉴 미등재) | — |
| `RecommendK8sNode` | POST | K8s Workloads | — |
| `RecommendSpec` | POST | Infra Workloads, K8s Workloads | [TC-INFRA-WORKLOAD-CREATE-01](Test-Scenarios-Infra-Workload#tc-infra-workload-create-01) 📝<br>[TC-K8S-CREATE-DYN-02](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-02) 📝 |
| `RegisterCredential` | POST | Credentials | — |
| `RegisterCspDefinition` | POST | CSP Definitions | [TC-CONSOLE-CSPDEF-CREATE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-create-01) 📝 |
| `RemoveLabel` | DELETE | Infra Workloads | [TC-INFRA-LABELS-02](Test-Scenarios-Infra-Workload#tc-infra-labels-02) 📝 |
| `RemoveNLBNodes` | DELETE | Infra Workloads, NLB | [TC-INFRA-NLBTAB-03](Test-Scenarios-Infra-Workload#tc-infra-nlbtab-03) 📝 |
| `SearchImage` | POST | Infra Workloads, K8s Workloads, Images | [TC-INFRA-WORKLOAD-CREATE-01](Test-Scenarios-Infra-Workload#tc-infra-workload-create-01) 📝<br>[TC-K8S-CREATE-DYN-02](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-02) 📝<br>[TC-K8S-CREATE-DYN-03](Test-Scenarios-K8s-Workload#tc-k8s-create-dyn-03) 📝 |
| `UnregisterCspDefinition` | DELETE | CSP Definitions | [TC-CONSOLE-CSPDEF-DELETE-01](Test-Scenarios-Cloud-SPs#tc-console-cspdef-delete-01) 📝<br>[TC-CONSOLE-CSPDEF-DELETE-02](Test-Scenarios-Cloud-SPs#tc-console-cspdef-delete-02) 📝 |

</details>

<details>
<summary><b>mc-observability</b> — 14개</summary>

| operationId | Method | 사용 화면 | 검증 TC |
|---|---|---|---|
| `AddLogConfig` |  | logconfig (메뉴 미등재) | — |
| `Createtriggerpolicy` | POST | thresholdconfig (메뉴 미등재) | — |
| `Deletetriggerpolicy` | DELETE | thresholdconfig (메뉴 미등재) | — |
| `GetAnomalyDetectionVMHistory` | GET | infrasmonitoring (메뉴 미등재) | — |
| `GetLogConfig` |  | logconfig (메뉴 미등재) | — |
| `GetMeasurementFields` | GET | infrasmonitoring (메뉴 미등재) | — |
| `GetMetricsByVMId` | POST | dashboard (메뉴 미등재), infrasmonitoring (메뉴 미등재) | — |
| `GetPredictionVMHistory` | GET | infrasmonitoring (메뉴 미등재) | — |
| `GetVMByNsMci` | GET | monitoringconfig (메뉴 미등재) | — |
| `Getplugins` | GET | infrasmonitoring (메뉴 미등재) | — |
| `Gettriggerhistoryalllist` |  | alarmshistory (메뉴 미등재) | — |
| `Gettriggerpolicyalllist` |  | alarmshistory (메뉴 미등재), thresholdconfig (메뉴 미등재) | — |
| `LogRangeQuery` | GET | logmanage (메뉴 미등재) | — |
| `RemoveLogConfig` |  | logconfig (메뉴 미등재) | — |

</details>

<details>
<summary><b>mc-web-console(self)</b> — 3개</summary>

| operationId | Method | 사용 화면 | 검증 TC |
|---|---|---|---|
| `login` | POST | login (메뉴 미등재), unauthorized (메뉴 미등재) | — |
| `refresh` | POST | 공통 레이아웃 (모든 화면), login (메뉴 미등재), unauthorized (메뉴 미등재) | — |
| `signup` | POST | signup (메뉴 미등재) | — |

</details>

