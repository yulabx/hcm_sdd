# Provider 介接 Sequence Diagrams

本文件說明雲地整合平台 Provider 介接流程。各 Provider 依目標平台特性實作不同外部 API / SDK，並收斂為平台一致的資源池、網路、映像樣板、VM 清單與 VM 操作流程。

## 共通流程

### 1. 連線設定與驗證

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant Provider as Provider Driver
    participant External as 外部平台 API / SDK
    participant DB as 平台資料庫

    Admin->>Portal: 建立雲環境連線設定
    Portal->>DB: 保存 base_url / 認證資訊 / 同步參數
    Portal->>Provider: validateConnection(connection)
    Provider->>External: 呼叫輕量驗證 API
    External-->>Provider: 驗證結果
    Provider-->>Portal: 連線可用 / 錯誤原因
    Portal->>DB: 更新連線狀態
```

### 2. 分段同步

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant Provider as Provider Driver
    participant External as 外部平台 API / SDK
    participant DB as 平台資料庫

    Admin->>Portal: 啟動資源池同步
    Portal->>Provider: syncPools(providerId, connId)
    Provider->>External: 查詢資源池 / VPC / VDC / Cluster
    External-->>Provider: 原生資源池資料
    Provider->>DB: upsert Pool / Capacity / Metadata

    Admin->>Portal: 啟動網路同步
    Portal->>Provider: syncSubnets(providerId, connId)
    Provider->>External: 查詢 Network / Subnet / Security Group
    External-->>Provider: 原生網路資料
    Provider->>DB: upsert Subnet / Network Mapping

    Admin->>Portal: 啟動 VM 清單同步
    Portal->>Provider: syncVms(providerId, connId)
    Provider->>External: 查詢 VM / Instance / Template / Image
    External-->>Provider: 原生 VM 與樣板資料
    Provider->>DB: upsert VM / Image / Template / NIC / Disk / Status
```

### 3. VM 操作入口

```mermaid
sequenceDiagram
    autonumber
    participant User as 使用者
    participant Portal as 雲地整合平台
    participant Provider as Provider Driver
    participant External as 外部平台 API / SDK
    participant DB as 平台資料庫

    User->>Portal: 建立 VM
    Portal->>DB: 檢查角色、資源池、配置與配額
    Portal->>Provider: createVm(input)
    Provider->>External: 呼叫外部建機 API / SDK
    External-->>Provider: provider_vm_id / 初始狀態
    Provider-->>Portal: 建立結果
    Portal->>DB: 建立 VM 紀錄並回寫 refId

    User->>Portal: 查詢 VM 狀態
    Portal->>Provider: pollVm(provider_vm_id)
    Provider->>External: 查詢外部 VM 狀態
    External-->>Provider: state / IP / NIC
    Portal->>DB: 更新 VM 狀態

    User->>Portal: 啟動 / 停止 VM
    Portal->>Provider: powerVm(provider_vm_id, action)
    Provider->>External: 呼叫外部 power API / SDK
    External-->>Provider: 操作結果
    Portal->>DB: 更新 VM 狀態
```

## Harvester

### Harvester 1. 連線驗證

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant Driver as Harvester Driver
    participant Harvester as Harvester / Kubernetes API
    participant DB as 平台資料庫

    Admin->>Portal: 儲存 Harvester 連線<br/>base_url / api_token / skip_tls
    Portal->>DB: 保存 API Token
    Portal->>Driver: validateConnection(connection)
    Driver->>Harvester: GET /api/v1/nodes
    Harvester-->>Driver: 200 OK / 401 Unauthorized
    Driver-->>Portal: 連線驗證結果
```

### Harvester 2. 資源同步

```mermaid
sequenceDiagram
    autonumber
    participant Portal as 雲地整合平台
    participant Driver as Harvester Driver
    participant Harvester as Harvester / Kubernetes API
    participant DB as 平台資料庫

    Portal->>Driver: syncPools(providerId, connId)
    Driver->>Harvester: GET /api/v1/nodes
    Driver->>Harvester: GET /apis/longhorn.io/.../nodes
    Driver->>Harvester: GET /apis/harvesterhci.io/.../settings/overcommit-config
    Driver->>DB: upsert Pool / Node Capacity / Overcommit

    Portal->>Driver: syncSubnets(providerId, connId)
    Driver->>Harvester: GET /apis/k8s.cni.cncf.io/v1/network-attachment-definitions
    Driver->>Harvester: GET /apis/network.harvesterhci.io/v1beta1/ippools
    Driver->>DB: upsert Network / IPPool

    Portal->>Driver: syncVms(providerId, connId)
    Driver->>Harvester: GET /apis/harvesterhci.io/v1beta1/virtualmachineimages
    Driver->>Harvester: GET /apis/kubevirt.io/v1/virtualmachines
    Driver->>Harvester: GET /apis/kubevirt.io/v1/virtualmachineinstances
    Driver->>Harvester: GET /apis/subresources.kubevirt.io/.../guestosinfo
    Driver->>DB: upsert Image / VM / NIC / Disk / Status
```

### Harvester 3. VM 建立與操作

```mermaid
sequenceDiagram
    autonumber
    participant User as 使用者
    participant Portal as 雲地整合平台
    participant Driver as Harvester VM Driver
    participant Harvester as Harvester / KubeVirt API
    participant DB as 平台資料庫

    User->>Portal: 建立 VM
    Portal->>DB: 建立 status=creating 佔位紀錄
    Portal->>Driver: createVm(namespace, image, network, spec)
    Driver->>Harvester: GET /apis/kubevirt.io/v1/namespaces/{ns}/virtualmachines/{name}
    Driver->>Harvester: GET /apis/harvesterhci.io/v1beta1/namespaces/{imageNs}/virtualmachineimages/{imageName}
    Driver->>Harvester: POST /api/v1/namespaces/{ns}/persistentvolumeclaims
    Driver->>Harvester: POST /api/v1/namespaces/{ns}/secrets
    Driver->>Harvester: POST /apis/kubevirt.io/v1/namespaces/{ns}/virtualmachines
    Driver-->>Portal: provider_vm_id = namespace/name
    Portal->>DB: 回寫 VM refId

    User->>Portal: 查詢 VM 狀態
    Portal->>Driver: pollVm(namespace/name)
    Driver->>Harvester: GET /apis/kubevirt.io/v1/namespaces/{ns}/virtualmachines/{name}
    Driver-->>Portal: running / stopped / starting / stopping
    Portal->>DB: 更新 VM 狀態

    User->>Portal: 啟動 / 停止 VM
    Portal->>Driver: powerVm(namespace/name, action)
    Driver->>Harvester: PUT /apis/subresources.kubevirt.io/v1/namespaces/{ns}/virtualmachines/{name}/{action}
    Portal->>DB: 更新 VM 狀態
```

## hiCloud / VMware Cloud Director

### hiCloud 1. OAuth 授權

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant VCD as VMware Cloud Director API
    participant DB as 平台資料庫

    Admin->>Portal: 建立 hiCloud 連線<br/>base_url / tenant_name / client_id
    Portal->>VCD: POST /oauth/tenant/{tenant}/device_authorization
    VCD-->>Portal: device_code / user_code / verification_uri
    Portal->>DB: 保存授權等待狀態
    Portal-->>Admin: 顯示 user_code / verification_uri
    Admin->>Portal: 確認授權
    Portal->>VCD: POST /oauth/tenant/{tenant}/token<br/>grant_type=device_code
    VCD-->>Portal: refresh_token
    Portal->>DB: 保存 refresh_token
```

### hiCloud 2. 資源納管同步

```mermaid
sequenceDiagram
    autonumber
    participant Portal as 雲地整合平台
    participant Driver as hiCloud Driver
    participant VCD as VMware Cloud Director API
    participant DB as 平台資料庫

    Portal->>Driver: syncPools(providerId, connId)
    Driver->>VCD: POST /oauth/tenant/{tenant}/token<br/>grant_type=refresh_token
    VCD-->>Driver: access_token / refresh_token
    Driver->>VCD: GET /cloudapi/1.0.0/vdcs?page={page}&pageSize=25
    Driver->>VCD: GET /api/vdc/{vdcId}
    Driver->>VCD: GET VDC Storage Profile href
    Driver->>DB: upsert VDC as Pool

    Portal->>Driver: syncSubnets(providerId, connId)
    Driver->>VCD: GET /cloudapi/1.0.0/orgVdcNetworks?page={page}&pageSize=25
    Driver->>VCD: GET /cloudapi/1.0.0/orgVdcNetworks/{networkId}
    alt Network owner 是 VDC Group
        Driver->>VCD: GET /cloudapi/1.0.0/vdcGroups/{groupRef}/vdcs?page={page}&pageSize=25
        VCD-->>Driver: VDC Group 成員 VDC
        Driver->>DB: 建立 Network 與多個 VDC / Pool 的對應
    else Network owner 是單一 VDC
        Driver->>DB: 建立 Network 與 owner VDC / Pool 的對應
    end

    Portal->>Driver: syncVms(providerId, connId)
    Driver->>VCD: GET /api/query?type=vAppTemplate&filter=vdc=={vdcId}
    Driver->>VCD: GET /api/query?type=vm&filter=vdc=={vdcId}
    Driver->>VCD: GET VMRecord href
    Driver->>DB: upsert Template / VM / NIC / Disk / Status
```

## AWS

### AWS 1. 連線驗證

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant Driver as AWS Driver
    participant EC2 as AWS EC2 SDK
    participant DB as 平台資料庫

    Admin->>Portal: 建立 AWS 連線<br/>region / access_key_id / secret_access_key / session_token
    Portal->>DB: 保存連線設定
    Portal->>Driver: validateConnection(connection)
    Driver->>EC2: DescribeRegionsCommand<br/>RegionNames=[region]
    EC2-->>Driver: Region / Credential 驗證結果
    Driver-->>Portal: 連線驗證結果
```

### AWS 2. 資源同步

```mermaid
sequenceDiagram
    autonumber
    participant Portal as 雲地整合平台
    participant Driver as AWS Driver
    participant EC2 as AWS EC2 SDK
    participant SSM as AWS SSM SDK
    participant DB as 平台資料庫

    Portal->>Driver: syncPools(providerId, connId)
    Driver->>EC2: DescribeVpcsCommand
    Driver->>DB: upsert VPC as Pool

    Portal->>Driver: syncSubnets(providerId, connId)
    Driver->>EC2: DescribeSubnetsCommand<br/>Filter: vpc-id
    Driver->>EC2: DescribeSecurityGroupsCommand<br/>Filter: vpc-id
    Driver->>DB: upsert Subnet / Security Group Mapping

    Portal->>Driver: syncVms(providerId, connId)
    Driver->>EC2: DescribeInstancesCommand<br/>Filter: vpc-id
    Driver->>EC2: DescribeInstanceTypesCommand
    Driver->>EC2: DescribeImagesCommand
    opt Managed Instance
        Driver->>SSM: DescribeInstanceInformationCommand
    end
    Driver->>DB: upsert EC2 Instance / AMI / Spec / OS / NIC / Status
```

### AWS 3. EC2 建立與操作

```mermaid
sequenceDiagram
    autonumber
    participant User as 使用者
    participant Portal as 雲地整合平台
    participant Driver as AWS Driver
    participant EC2 as AWS EC2 SDK
    participant DB as 平台資料庫

    User->>Portal: 建立 EC2
    Portal->>DB: 檢查權限、Pool、Allocation 與配額
    Portal->>Driver: createVm(image, instanceType, subnet, securityGroups, disks, tags)
    Driver->>EC2: RunInstancesCommand
    Note over Driver,EC2: ImageId / InstanceType / SubnetId / SecurityGroupIds / BlockDeviceMappings / Tags
    EC2-->>Driver: InstanceId / initial state
    Driver-->>Portal: provider_vm_id / state
    Portal->>DB: 建立 VM 紀錄並回寫 refId

    User->>Portal: 查詢 EC2 狀態
    Portal->>Driver: pollVm(instanceId)
    Driver->>EC2: DescribeInstancesCommand<br/>InstanceIds=[instanceId]
    EC2-->>Driver: state / privateIp / NIC
    Portal->>DB: 更新 VM 狀態與 IP

    User->>Portal: 啟動 / 停止 EC2
    alt start
        Portal->>Driver: powerVm(instanceId, start)
        Driver->>EC2: StartInstancesCommand
    else stop
        Portal->>Driver: powerVm(instanceId, stop)
        Driver->>EC2: StopInstancesCommand
    end
    Portal->>DB: 更新 VM 狀態
```

## vSphere

### vSphere 1. Adapter 連線驗證

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理者
    participant Portal as 雲地整合平台
    participant Driver as vSphere Driver
    participant Adapter as vSphere Adapter API
    participant DB as 平台資料庫

    Admin->>Portal: 建立 vSphere 連線<br/>adapter_base_url / api_token
    Portal->>DB: 保存 Adapter 連線設定
    Portal->>Driver: validateConnection(connection)
    Driver->>Adapter: GET /health
    Adapter-->>Driver: health OK
    Driver-->>Portal: 連線驗證結果
```

### vSphere 2. Inventory 與樣板同步

```mermaid
sequenceDiagram
    autonumber
    participant Portal as 雲地整合平台
    participant Driver as vSphere Driver
    participant Adapter as vSphere Adapter API
    participant vCenter as vCenter / pyVmomi
    participant DB as 平台資料庫

    Portal->>Driver: syncPools(providerId, connId)
    Driver->>Adapter: GET /clusters
    Adapter->>vCenter: 讀取 Cluster / Datastore 容量
    Adapter-->>Driver: cluster records
    Driver->>DB: upsert Cluster as Pool

    Portal->>Driver: syncSubnets(providerId, connId)
    Driver->>Adapter: GET /networks
    Adapter->>vCenter: 讀取 Port Group / Network
    Adapter-->>Driver: network records
    Driver->>DB: upsert Network as Subnet

    Portal->>Driver: syncVms(providerId, connId)
    Driver->>Adapter: GET /templates
    Adapter->>vCenter: 讀取 Template Catalog
    Adapter-->>Driver: template records
    Driver->>Adapter: GET /vms
    Adapter->>vCenter: 讀取 VM Inventory
    Adapter-->>Driver: VM records
    Driver->>DB: upsert Template / VM / NIC / Disk / Status
```

### vSphere 3. Clone 建立 VM

```mermaid
sequenceDiagram
    autonumber
    participant User as 使用者
    participant Portal as 雲地整合平台
    participant Driver as vSphere Driver
    participant Adapter as vSphere Adapter API
    participant vCenter as vCenter
    participant DB as 平台資料庫

    User->>Portal: 建立 vSphere VM（選 template / cluster / network / cpu / memory）
    Portal->>DB: 檢查權限、Pool、Allocation 與配額
    Portal->>Driver: createVm(template, cluster, datastore, network, cpu, memory)
    Driver->>Adapter: POST /cloneVM
    Adapter->>vCenter: CloneVM_Task（placement / customize）
    Adapter-->>Driver: 202 task_id / state=queued
    Driver-->>Portal: 受理，建立中

    loop 輪詢直到完成
        Driver->>Adapter: GET /tasks/{task_id}
        Adapter->>vCenter: 讀取 Task 進度
        Adapter-->>Driver: state running / success / error
    end

    Note over Driver,Adapter: success → result.vm_ref；error（含 DuplicateName）由 task 回報
    Driver->>Adapter: GET /vms/{vm_ref}
    Adapter-->>Driver: VM record（power_state / IP / NIC）
    Driver->>DB: 回填 VM refId / 狀態 / IP / NIC
```

### vSphere 4. VM 開機 / 關機

```mermaid
sequenceDiagram
    autonumber
    participant User as 使用者
    participant Portal as 雲地整合平台
    participant Driver as vSphere Driver
    participant Adapter as vSphere Adapter API
    participant vCenter as vCenter
    participant DB as 平台資料庫

    Note over User,DB: 開機（非同步 Task）
    User->>Portal: 開機 VM
    Portal->>Driver: powerOn(vm_ref)
    Driver->>Adapter: POST /vms/{vm_ref}/powerOn
    Adapter->>vCenter: PowerOnVM_Task
    Adapter-->>Driver: 202 task_id
    loop 輪詢
        Driver->>Adapter: GET /tasks/{task_id}
        Adapter-->>Driver: state running / success / error
    end
    Driver->>DB: 更新 VM 狀態

    Note over User,DB: 關機（同步送訊號 + 輪詢確認）
    User->>Portal: 關機 VM
    Portal->>Driver: shutdown(vm_ref)
    Driver->>Adapter: POST /vms/{vm_ref}/shutdown
    Adapter->>vCenter: ShutdownGuest（需 VMware Tools）
    Adapter-->>Driver: 200 power_state（可能仍 poweredOn）
    loop 輪詢直到 poweredOff
        Driver->>Adapter: GET /vms/{vm_ref}
        Adapter-->>Driver: power_state
    end
    Driver->>DB: 更新 VM 狀態
```

## Provider 能力範圍

| Provider | 連線驗證 | 資源池同步 | 網路同步 | 樣板 / 映像同步 | VM 清單同步 | VM 建立 | VM 狀態 | 開關機 |
|---|---|---|---|---|---|---|---|---|
| Harvester | API Token / Nodes | Nodes / Longhorn | NAD / IPPool | VM Images | KubeVirt VM / VMI | KubeVirt VM | KubeVirt Status | KubeVirt Subresource |
| hiCloud | OAuth Device Flow | VDC | Org VDC Network / VDC Group | vApp Template | VM Query | 不提供 | 同步檢視 | 不提供 |
| AWS | DescribeRegions | VPC | Subnet / Security Group | AMI / Instance Type | EC2 / SSM | RunInstances | DescribeInstances | Start / Stop |
| vSphere | Adapter /health | /clusters | /networks | /templates | /vms | /cloneVM + /tasks | /vms/{vm_ref} 或 /tasks | /powerOn / /shutdown |
