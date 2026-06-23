# vSphere 介接 REST API — 系統設計文件 (SD)

## 1. 背景與目的

與 vCenter 溝通的成熟方案是 Python 的 pyVmomi,但 HCM 主程式並非以 Python 實作。為了讓 HCM 能使用 pyVmomi 的能力,將 pyVmomi 包成一支獨立的 Python REST API,由 HCM 透過 HTTP 呼叫。

此 REST API(以下稱 vSphere Adapter API）即 HCM 期望呼叫的「vSphere 介接 API」,提供 `/getToken`、`/health`、`/clusters`、`/networks`、`/templates`、`/vms`、`/vms/{vm_ref}`、`/vms/metrics`、`/cloneVM`、`/tasks/{task_id}`、`/vms/{vm_ref}/powerOn`、`/vms/{vm_ref}/shutdown` 等端點,除 `/getToken` 外皆以 `Authorization: Bearer <token>` 授權。本文件涵蓋:**token 如何產生、如何換回 vCenter 連線資訊**,以及各端點的上下行規格。

| 項目 | 說明 |
| --- | --- |
| HCM 主程式 | 非 Python(透過 HTTP 介接) |
| 介接 API | Python (FastAPI + pyVmomi) |
| 後端目標 | vCenter (vSphere) |
| 授權方式 | Bearer Token (stateless JWT) |

## 2. 設計決策

整體採 **stateless(無狀態)** 設計,token 本身攜帶加密後的 vCenter 連線資訊,伺服器端不儲存任何 session 狀態。主要決策與理由如下。

採用 stateless JWT 而非伺服器端儲存(記憶體 / Redis):伺服器不需保存任何 token,驗證一把 token 只需要金鑰。因此可任意水平擴展 —— 多台機器、多個 worker 共用同一把金鑰即可,彼此無需溝通、無需共享儲存,服務重啟也不受影響。相對於 Redis 方案,省去部署與維運一個 stateful 服務、避免單點故障。

連線資訊以 Fernet 加密後置入 token:JWT 預設只簽章、不加密,payload 為任何人可解碼的 base64。因此 vCenter 帳密這類機敏資料必須額外用 Fernet 對稱式加密,確保即使 token 外流也無法被讀出帳密。

使用兩把金鑰:一把 `JWT_SIGN_KEY`(HS256 簽章,防竄改),一把 `CRED_ENC_KEY`(Fernet 加密,保護帳密)。兩者責任分離,任一外洩的影響範圍較易控制。

token 短時效:`exp` 設定為較短時間(預設 30 分鐘)。stateless 方案無法即時撤銷單一把 token,改以短時效縮小外洩暴露窗口。HCM 收到 `401` 會自動重新登入,短時效不影響使用體驗。

不支援臨時撤銷:目前無「立即作廢單一 token」的需求。若懷疑金鑰外洩,直接輪替金鑰即可使所有現存 token 一次失效(見第 7 節)。

每次請求才連線 vCenter:第一版採「請求進來才 `SmartConnect`,做完即 `Disconnect`」,僅將帳密(加密形式)留在 token。此法不需處理 vCenter session 逾時、reconnect 與執行緒安全問題,程式單純。日後若連線成本成為瓶頸,再加入以 token 為 key 的連線快取進行優化。

## 3. 整體架構

```
                 ┌─────────────────────────────┐
      HCM       │   Load Balancer (HTTPS)     │
        │        └─────────────┬───────────────┘
        │  Bearer token        │
        ▼                      ▼
  ┌──────────────┐      ┌──────────────┐     每台共用同一把金鑰
  │ REST API #1  │ ...  │ REST API #N  │     (stateless,可水平擴展)
  │ FastAPI +    │      │ FastAPI +    │
  │ pyVmomi      │      │ pyVmomi      │
  └──────┬───────┘      └──────┬───────┘
         │                     │
         └──────────┬──────────┘
                    ▼
                ┌────────┐
                │ vCenter│
                └────────┘
```

伺服器端不保存 token,因此任一台 REST API 都能獨立驗證 token 並連線 vCenter,加機器即水平擴展,無共享儲存。

## 4. 認證與操作流程

```mermaid
sequenceDiagram
    participant HCM as HCM
    participant API as vSphere Adapter API (FastAPI + pyVmomi)
    participant VC as vCenter

    Note over HCM,VC: ① 取得 token
    HCM->>API: POST /getToken（host, port, 帳密）
    API->>VC: SmartConnect 驗證連線
    VC-->>API: 連線成功
    Note right of API: Fernet 加密帳密 → 簽 JWT<br/>Adapter 端不儲存任何狀態
    API-->>HCM: Http Status 200 · token + expires_at + host + port

    Note over HCM,VC: ② 後續操作（同步 / 查詢）
    HCM->>API: GET /clusters（Bearer token）
    Note right of API: 驗章 + 驗 exp → 解密取出帳密
    API->>VC: connect → 取資料
    VC-->>API: 回傳結果
    API-->>HCM: Http Status 200 · 標準化 records[]

    Note over HCM,VC: ③ token 過期 / 金鑰輪替
    HCM->>API: GET /vms（token 失效）
    API-->>HCM: Http Status 401 · { error, message }
    Note over HCM: 重新呼叫 ① POST /getToken

    Note over HCM,VC: ④ vCenter 不可達（token 仍有效）
    HCM->>API: GET /clusters（Bearer token）
    API->>VC: connect → 失敗
    API-->>HCM: Http Status 502 · { error: "vcenter_unreachable", ... }
    Note over HCM: 稍後重試,不必重新登入
```

> 若檢視環境無法渲染 Mermaid,可直接看下方靜態圖檔(內容相同):

![認證與操作流程](vsphere_auth_flow.png)

流程要點:`POST /getToken` 時先以帳密實際連一次 vCenter 驗證,成功才發 token;之後每次請求,API 從 token 解出帳密、連線 vCenter 做事。失效分兩類:token 過期或金鑰輪替一律回 `401`,觸發 HCM 重新呼叫 `/getToken`;vCenter 不可達則回 `502 vcenter_unreachable`,token 本身仍有效,HCM 稍後重試即可、不必重新登入(錯誤碼見 §6.0)。

## 5. Token 設計

token 為 HS256 簽章的 JWT,payload 結構如下:

| 欄位 | 內容 | 說明 |
| --- | --- | --- |
| `cred` | Fernet 加密後的連線資訊密文 | 內含 `host / port / user / password / insecure`,**加密**儲存 |
| `host` | vCenter host | 非機敏,放明文方便除錯與稽核;**密碼絕不放明文** |
| `exp` | 過期時間 | 預設簽發後 30 分鐘;依 JWT 標準存為 Unix epoch |

`insecure` 一併封裝進 `cred`:Adapter 為 stateless、每次請求才重連 vCenter,需沿用首次 `/getToken` 的憑證信任策略(`true` 時略過 TLS 憑證驗證,見 §9.3 `_connect`)。此值非機敏,但與帳密一起加密最單純,不另拉成明文 claim。

`exp` 與對 HCM 回傳的 `expires_at` 代表同一時刻,僅表達形式不同:`exp` 為 JWT 標準的 Unix epoch(驗章/驗 exp 用);`expires_at` 為由 `exp` 換算的 ISO 8601 台北時區字串(`+08:00`),供 HCM 直接 parse 並排程主動換 token。

兩把金鑰皆為對稱式、所有機器共用、從環境變數或秘密管理服務讀取:

| 金鑰 | 用途 | 產生方式 |
| --- | --- | --- |
| `JWT_SIGN_KEY` | HS256 簽章,防竄改 | `secrets.token_urlsafe(32)` |
| `CRED_ENC_KEY` | Fernet 加密連線資訊,保護帳密 | `Fernet.generate_key()` |

## 6. API 規格

### 6.0 通用錯誤回應

§6 所有端點的錯誤回應採統一 JSON schema(對應 §9.4 `ApiError`,**不採** FastAPI 預設的 `{"detail": ...}`):

```json
{ "error": "<error_code>", "message": "<human readable>" }
```

`error_code` 對照表:

| `error` | HTTP | 觸發時機 |
| --- | --- | --- |
| `clone_invalid_request` | 400 | `POST /cloneVM` 的 placement/network 名稱查無或撞名歧義 |
| `missing_bearer` | 401 | 未帶 `Authorization: Bearer` header |
| `token_expired` | 401 | JWT `exp` 過期 |
| `token_invalid` | 401 | 驗章 / 解密 / payload 異常 |
| `vcenter_unauthorized` | 401 | `/getToken` 時 vCenter 拒帳密(`InvalidLogin`) |
| `vm_not_found` | 404 | `GET /vms/{vm_ref}`、`powerOn`/`shutdown` 指定的 vm_ref 查無對應 VM |
| `task_not_found` | 404 | `GET /tasks/{task_id}` 指定的 task_id 查無對應 task |
| `tools_unavailable` | 409 | `POST /vms/{vm_ref}/shutdown` 時 VM 無 VMware Tools,無法正常關機 |
| `internal_error` | 500 | Adapter 內部未預期錯誤(含 pyvmomi 解析 vCenter 回應失敗、非預期 fault) |
| `vcenter_unreachable` | 502 | vCenter network / DNS / timeout,token 本身仍有效 |

呼叫端解讀規則:

- **400**:請求內容錯(如 `POST /cloneVM` 給了不存在/撞名的 placement 名稱),修正 body 後重送。
- **401**:auth 問題(token 過期、金鑰輪替、`/getToken` 帳密錯),HCM 應重新呼叫 `POST /getToken`。
- **404**:指定資源不存在(如 `GET /vms/{vm_ref}` 查無該 VM、`GET /tasks/{task_id}` 查無 task),token 與 Adapter 都正常。
- **409**:資源狀態衝突,當下無法執行(如 `shutdown` 對象無 VMware Tools),token 與 Adapter 都正常。
- **500**:Adapter 內部未預期錯誤(如 pyvmomi 解析 vCenter 回應失敗、非預期 fault);body 仍為統一 `{error,message}`,細節記於 server log。重試未必有用,應洽維運查 log。
- **502**:vCenter 端故障,token 與 Adapter 都正常,HCM **稍後重試即可,不必重新登入**。

少數端點(目前僅 `/health`)在 502 時會於 body 額外帶該端點專屬欄位(見 §6.3);其餘端點(含 `/vms/metrics`)一律僅回統一 `{error,message}`。

### 6.1 API 清單

| Method | Path | 授權 | 用途 | 詳細 |
| --- | --- | --- | --- | --- |
| POST | `/getToken` | 無 | 驗證 vCenter 連線並簽發 access token | §6.2 |
| GET | `/health` | Bearer | 驗證 token 有效且 vCenter 可連線 | §6.3 |
| GET | `/clusters` | Bearer | 同步 Cluster / Pool 清單與容量 | §6.4 |
| GET | `/networks` | Bearer | 同步 Network / Portgroup | §6.5 |
| GET | `/templates` | Bearer | 同步 vSphere Template | §6.6 |
| GET | `/vms` | Bearer | 同步 VM inventory | §6.7 |
| GET | `/vms/{vm_ref}` | Bearer | 查詢單一 VM | §6.7 |
| POST | `/vms/metrics` | Bearer | 批次取得指定 VM 即時 metrics | §6.8 |
| POST | `/cloneVM` | Bearer | 從 template clone 出 VM(非同步) | §6.9 |
| GET | `/tasks/{task_id}` | Bearer | 查詢非同步 task(clone / powerOn)進度 | §6.10 |
| POST | `/vms/{vm_ref}/powerOn` | Bearer | VM 開機(非同步) | §6.11 |
| POST | `/vms/{vm_ref}/shutdown` | Bearer | VM 正常關機(同步) | §6.12 |

> 建立 VM 採 **clone-from-template**(`POST /cloneVM`,§6.9):由現有 template clone 出新 VM,沿用 terraform 既驗證的 placement / 網路 / customize 流程。通用「空白建立 VM」與其他 task 類型暫不實作,日後擴充。

> 以下 §6.2–§6.12 為各端點的詳細規格(上下行範例 + 輸入/輸出欄位語意);錯誤回應一律沿用 §6.0 通用 schema。

### 6.2 取得 Token(POST /getToken)

`/getToken` 是 **唯一不需 Bearer token** 的端點。Adapter 收到帳密後先以 `SmartConnect` 實際連一次 vCenter 驗證(見 §9.3 `verify_connection`),成功才簽發 token(見 §9.2 `issue_token`)。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/getToken` |
| 授權 | 無 |
| 上行 | JSON body：`host`、`port`、`username`、`password`、`insecure` |
| 下行 | `200 { token, expires_at, host, port }`;vCenter 拒帳密 `401 vcenter_unauthorized`;vCenter 不可達 `502 vcenter_unreachable`(error schema 見 §6.0) |

**上行 Request 範例:**

```http
POST {adapterApiUrl}/getToken
Content-Type: application/json

{
  "host": "10.254.10.9",
  "port": 443,
  "username": "administrator@vsphere.local",
  "password": "<masked>",
  "insecure": false
}
```

**上行欄位:**

| 欄位 | 必填 | 型別 | 說明 |
| --- | --- | --- | --- |
| `host` | 是 | string | vCenter host |
| `port` | 否 | int | vCenter port,預設 `443` |
| `username` | 是 | string | vCenter 帳號 |
| `password` | 是 | string | vCenter 密碼;log 須遮罩,絕不輸出明文 |
| `insecure` | 否 | bool | `true` 時忽略 SSL 憑證驗證(測試環境),預設 `true` |

**下行 Response 範例:**

```json
{
  "token": "<masked>",
  "expires_at": "2026-06-09T18:30:00+08:00",
  "host": "10.254.10.9",
  "port": 443
}
```

**下行欄位:**

| 欄位 | Adapter 回傳語意 | 來源 | 備註 |
| --- | --- | --- | --- |
| `token` | HS256 簽章的 stateless JWT,payload 內含 Fernet 加密的連線資訊 | §9.2 `issue_token` | 後續 API 帶 `Authorization: Bearer <token>` |
| `expires_at` | token 過期時刻,ISO 8601、台北時區 `+08:00` | 由 payload `exp` 換算 | 供 HCM 主動換 token,不必只靠 401 被動觸發 |
| `host` | 此 token 對應的 vCenter host(同上行) | 上行 `host` | 非機敏,供稽核 / 比對 |
| `port` | 此 token 對應的 vCenter port | 上行 `port` | 同上 |

**錯誤回應範例:**

vCenter 拒帳密(HTTP 401):

```json
{ "error": "vcenter_unauthorized", "message": "vCenter rejected credentials" }
```

vCenter 不可達(HTTP 502):

```json
{ "error": "vcenter_unreachable", "message": "cannot reach vCenter at 10.254.10.9:443" }
```

### 6.3 連線健康檢查(GET /health)

驗證 **token 仍有效** 且 **vCenter 可連線**,並回報 token 到期時間。不負責發 token。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/health` |
| 授權 | Bearer |
| 上行 | 無 body,Header `Authorization: Bearer <masked>` |
| 下行 | `200 { host, port, vcenter_connected: true, expires_at }`;token 失效 `401`;token 有效但 vCenter 不可達 `502`(body 含 health 欄位,見下) |

**上行 Request 範例:**

```http
GET {adapterApiUrl}/health
Authorization: Bearer <masked>
```

**下行 Response 範例:**

```json
{
  "host": "10.254.10.9",
  "port": 443,
  "vcenter_connected": true,
  "expires_at": "2026-06-09T18:30:00+08:00"
}
```

**下行欄位:**

| 欄位 | Adapter 回傳語意 | 來源 | 備註 |
| --- | --- | --- | --- |
| `host` | token 對應 vCenter host | token payload `host` | 多組 vCenter 時可標明檢查對象 |
| `port` | token 對應 vCenter port | token payload | |
| `vcenter_connected` | 本次能否成功連到 vCenter | §9.3 `verify_connection` | 200 恆為 `true`;502 為 `false` |
| `expires_at` | token 過期時刻,格式同 §6.2 | payload `exp` 換算 | 即使 HCM 遺失原 `expires_at`,仍可由此再取得 |

**錯誤回應範例:**

token 失效(HTTP 401):

```json
{ "error": "token_expired", "message": "JWT exp claim has passed" }
```

token 有效但 vCenter 不可達(HTTP 502);body 額外帶 health 欄位,讓 HCM 一次拿到「token 仍有效 + vCenter 故障 + 剩餘有效期」:

```json
{
  "error": "vcenter_unreachable",
  "message": "cannot reach vCenter at 10.254.10.9:443",
  "host": "10.254.10.9",
  "port": 443,
  "vcenter_connected": false,
  "expires_at": "2026-06-09T18:30:00+08:00"
}
```

### 6.4 同步 Cluster / Pool(GET /clusters)

以 ContainerView 批次檢索 `ClusterComputeResource`,加總 datastore 容量(見 §9.2.1–§9.2.2)。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/clusters` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { count, records: [...] }` |

**上行 Request 範例:**

```http
GET {adapterApiUrl}/clusters
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例:**

```json
{
  "count": 1,
  "records": [
    {
      "cluster_ref": "domain-c1",
      "name": "Cluster-Prod",
      "total_cpu_mhz": 80000,
      "used_cpu_mhz": 24000,
      "total_memory_bytes": 549755813888,
      "used_memory_bytes": 137438953472,
      "total_storage_bytes": 2199023255552,
      "free_storage_bytes": 1099511627776,
      "used_storage_bytes": 1099511627776,
      "uncommitted_storage_bytes": 412316860416,
      "provisioned_storage_bytes": 1511828488192
    }
  ]
}
```

**`records[]` 欄位:**

| 欄位 | Adapter 回傳語意 | SDK 屬性來源(§9.2.2) | 單位/備註 |
| --- | --- | --- | --- |
| `cluster_ref` | Cluster 唯一識別碼 | `_moId` | |
| `name` | Cluster 名稱 | `cluster.name` | |
| `total_cpu_mhz` | 叢集總 CPU 頻率 | `cluster.summary.totalCpu` | **MHz**(HCM 端再換算 Millicores) |
| `used_cpu_mhz` | 已使用 CPU 頻率 | `cluster.resourcePool.summary.quickStats.overallCpuUsage` | **MHz**;需啟用 DRS 才精確 |
| `total_memory_bytes` | 總記憶體 | `cluster.summary.totalMemory` | **Bytes** |
| `used_memory_bytes` | 已使用記憶體 | `quickStats.guestMemoryUsage`(MiB × 1024²) | **Bytes** |
| `total_storage_bytes` | datastore 總容量 | `cluster.datastore[].summary.capacity` 加總 | **Bytes** |
| `free_storage_bytes` | datastore 剩餘容量 | `cluster.datastore[].summary.freeSpace` 加總 | **Bytes** |
| `used_storage_bytes` | datastore 已使用 | `total_storage_bytes - free_storage_bytes` | **Bytes** |
| `uncommitted_storage_bytes` | thin provisioning 已承諾未寫入 | `cluster.datastore[].summary.uncommitted` 加總 | **Bytes** |
| `provisioned_storage_bytes` | 已配置總量 | `used_storage_bytes + uncommitted_storage_bytes` | **Bytes** |

> `count`(top-level)= `records` 筆數,由 Adapter 自動帶出,呼叫端不必自行 `len()`。

### 6.5 同步 Network(GET /networks)

以 ContainerView 檢索 `Network`,透過 `host.parent` 向上溯源至所屬 Cluster(見 §9.2.3)。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/networks` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { count, records: [...] }` |

**上行 Request 範例:**

```http
GET {adapterApiUrl}/networks
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例:**

```json
{
  "count": 1,
  "records": [
    {
      "network_ref": "network-100",
      "name": "vSwitch_192.168.1.X",
      "cluster_refs": ["domain-c1"],
      "cluster_names": ["Cluster-Prod"]
    }
  ]
}
```

**`records[]` 欄位:**

| 欄位 | Adapter 回傳語意 | SDK 屬性來源(§9.2.3) | 備註 |
| --- | --- | --- | --- |
| `network_ref` | 網路物件識別碼 | `_moId` | |
| `name` | Network / Portgroup 名稱 | `network.name` | 常為 IP pattern,如 `192.168.1.X` |
| `cluster_refs` | 隸屬的 Cluster 清單 | `host.parent` 溯源至 `ClusterComputeResource` 的 `_moId` | 陣列 |
| `cluster_names` | 對應 Cluster 名稱 | 同上對應 `cluster.name` | 陣列 |

> `count`(top-level)= `records` 筆數,由 Adapter 自動帶出,呼叫端不必自行 `len()`。

> CIDR / gateway 由 `name` 推導(由 HCM 端處理);分散式交換機 VLAN(`config.defaultPortConfig.vlan.vlanId`)僅 DVS 支援,目前不納入 `records[]`。

### 6.6 同步 Template(GET /templates)

以 ContainerView 檢索 `VirtualMachine`,依 `config.template == True` 分流至本端點(見 §9.2.4)。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/templates` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { count, records: [...] }` |

**上行 Request 範例:**

```http
GET {adapterApiUrl}/templates
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例:**

```json
{
  "count": 1,
  "records": [
    {
      "vm_ref": "vm-100",
      "name": "Ubuntu-22.04-template",
      "guest_os": "Red Hat Enterprise Linux 7 (64-bit)",
      "guest_id": "rhel7_64Guest",
      "cluster_ref": "domain-c8",
      "cluster_name": "PPMGT01",
      "host_ref": "host-1003",
      "host_name_runtime": "ppesxi014",
      "cpu_count": 2,
      "memory_bytes": 8589934592,
      "disk_total_bytes": 64424509440,
      "network_refs": ["network-28"],
      "network_names": ["vSwitch_10.254.10.X"]
    }
  ]
}
```

**`records[]` 欄位:**

| 欄位 | Adapter 回傳語意 | SDK 屬性來源(§9.2.4) | 單位/備註 |
| --- | --- | --- | --- |
| `vm_ref` | 範本(VM)識別碼,即 VM 識別碼 | `_moId` | 同 §6.7 的 vm_ref |
| `name` | Template 名稱 | `name` | |
| `guest_os` | Guest OS 全名 | `config.guestFullName` | |
| `guest_id` | Guest OS 識別碼 | `config.guestId` | |
| `cluster_ref` / `cluster_name` | 所屬 Cluster | parent cluster `_moId` / `name` | |
| `host_ref` / `host_name_runtime` | 所在實體 host | `runtime.host` 的 `_moId` / `name` | |
| `cpu_count` | vCPU 數 | `config.hardware.numCPU` | HCM 端乘 1000 換算 Millicores |
| `memory_bytes` | 配置記憶體 | `config.hardware.memoryMB`(MiB × 1024²) | **Bytes** |
| `disk_total_bytes` | 總磁碟容量 | `config.device(VirtualDisk).capacityInBytes` 加總(fallback `capacityInKB`) | **Bytes** |
| `network_refs` / `network_names` | 連接的 Network | nic backing portgroup `_moId` / `name` | 陣列 |

> `count`(top-level)= `records` 筆數,由 Adapter 自動帶出,呼叫端不必自行 `len()`。

### 6.7 同步 VM 清單(GET /vms)

同 §6.6 來源,依 `config.template == False` 分流至本端點;IP 取自 `guest.ipAddress`(需 VMware Tools)。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/vms` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { count, records: [...] }` |

**上行 Request 範例:**

```http
GET {adapterApiUrl}/vms
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例:**

```json
{
  "count": 1,
  "records": [
    {
      "vm_ref": "vm-200",
      "name": "web-server-01",
      "host_name": "dbtest",
      "power_state": "poweredOn",
      "guest_os": "Red Hat Enterprise Linux 8 (64-bit)",
      "guest_id": "rhel8_64Guest",
      "cluster_ref": "domain-c8",
      "cluster_name": "PPMGT01",
      "host_ref": "host-1006",
      "host_name_runtime": "ppesxi018",
      "cpu_count": 4,
      "memory_bytes": 8589934592,
      "disk_total_bytes": 64424509440,
      "primary_ip": "192.168.1.100",
      "network_refs": ["network-100"],
      "network_names": ["vSwitch_192.168.1.X"],
      "nics": [
        {
          "device_ref": 4000,
          "label": "Network adapter 1",
          "network_ref": "network-100",
          "network_name": "vSwitch_192.168.1.X",
          "ipv4s": ["192.168.1.100"]
        }
      ],
      "disks": [
        {
          "disk_ref": 2000,
          "label": "Hard disk 1",
          "capacity_bytes": 64424509440,
          "thin_provisioned": true
        }
      ]
    }
  ]
}
```

**`records[]` 欄位:**

| 欄位 | Adapter 回傳語意 | SDK 屬性來源(§9.2.4) | 單位/備註 |
| --- | --- | --- | --- |
| `vm_ref` | VM 識別碼 | `_moId` | |
| `name` | VM 名稱 | `name` | |
| `host_name` | Guest hostname(若有) | `guest.hostName` | 無值可省略 |
| `power_state` | 原生電源狀態 | `runtime.powerState` | `poweredOn` / `poweredOff` / `suspended` |
| `guest_os` / `guest_id` | Guest OS 全名 / 識別碼 | `config.guestFullName` / `config.guestId` | |
| `cluster_ref` / `cluster_name` | 所屬 Cluster | parent cluster `_moId` / `name` | |
| `host_ref` / `host_name_runtime` | 所在實體 host | `runtime.host` 的 `_moId` / `name` | |
| `cpu_count` | vCPU 數 | `config.hardware.numCPU` | HCM 端乘 1000 換算 Millicores |
| `memory_bytes` | 配置記憶體 | `config.hardware.memoryMB`(MiB × 1024²) | **Bytes** |
| `disk_total_bytes` | 總磁碟容量 | `config.device(VirtualDisk).capacityInBytes` 加總 | **Bytes** |
| `primary_ip` | 主要 IP | `guest.ipAddress` | 需 VMware Tools |
| `network_refs` / `network_names` | 連接的 Network | nic backing portgroup `_moId` / `name` | 陣列 |
| `nics[]` | 各網卡明細 | `config.hardware.device`(VirtualEthernetCard)+ `guest.net` | `device_ref` / `label` / `network_ref` / `network_name` / `ipv4s[]` |
| `disks[]` | 各虛擬磁碟明細 | `config.device`(VirtualDisk) | `disk_ref` / `label` / `capacity_bytes` / `thin_provisioned` |

> `power_state` 由 HCM 端轉為標準狀態(如 `poweredOn → running`)。

> `count`(top-level)= `records` 筆數,由 Adapter 自動帶出,呼叫端不必自行 `len()`。

**查詢單一 VM(GET /vms/{vm_ref})**

不帶 path param 的 `GET /vms` 列出全部;帶 `vm_ref`(VM 的 `_moId`,對應上表 `records[].vm_ref`)時改查單一 VM。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/vms/{vm_ref}` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { count, records: [...] }`,`records` 含命中的 1 筆;欄位與單位同上表 |

下行格式刻意維持與 `GET /vms` 相同的 `{ count, records }` 包裝(`count == 1`),HCM 解析邏輯不變。
查無對應 VM 時回 `404 { "error": "vm_not_found", "message": "<vm_ref> not found" }`。範本(template)的 moid 不會由本端點回傳(僅回 `config.template == False` 的 VM)。

### 6.8 取得 VM Metrics(POST /vms/metrics)

對指定的多台 VM 一次取得即時運行指標(CPU / Memory 使用率、CPU MHz、Memory MB、Guest OS 各 mount point 的 disk 使用)。為 vSphere-specific 擴充。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/vms/metrics` |
| 授權 | Bearer |
| 上行 | JSON body `{ "vm_refs": string[] }` |
| 下行 | `200 { count, not_found_count, records: [...], not_found: [...] }`;`records[]` 為成功取得 metrics 的 VM,`not_found[]` 為查無對應的 vm_ref;`count` / `not_found_count` 分別為兩者筆數 |

**上行 Request 範例:**

```http
POST {adapterApiUrl}/vms/metrics
Authorization: Bearer <masked>
Content-Type: application/json

{
  "vm_refs": ["vm-178750", "vm-178751", "vm-9999"]
}
```

**上行欄位:**

| 欄位 | 必填 | 型別 | 說明 |
| --- | --- | --- | --- |
| `vm_refs` | 是 | string[] | 欲查詢的 **VM 識別碼**(vm_ref)清單(對應 §6.7 `vm_ref`) |

**下行 Response 範例:**

```json
{
  "count": 1,
  "not_found_count": 1,
  "records": [
    {
      "vm_ref": "vm-178750",
      "instance_uuid": "50376174-e478-c166-fb9e-5a10e2a1f9a3",
      "name": "VMware-SHD-4.0.3-23166264_10.252.10.93",
      "power": "poweredOn",
      "on": true,
      "tools_ok": true,
      "cpu_pct": 0.74,
      "mem_pct": 2.00,
      "cpu_mhz": 65,
      "total_mhz": 8776,
      "mem_usage_mb": 327,
      "mem_total_mb": 16384,
      "guest_disks": [
        {
          "path": "/",
          "filesystem_type": "ext4",
          "capacity_bytes": 252513021952,
          "free_bytes": 231601471488,
          "used_bytes": 20911550464,
          "used_pct": 8.28
        }
      ]
    }
  ],
  "not_found": ["vm-9999"]
}
```

> 即使所有 vm_refs 都找到,`not_found` 仍回 `[]`(schema 穩定,呼叫端不必判斷欄位是否存在)。
>
> `count` = `records` 筆數(成功取得 metrics 的 VM 數)、`not_found_count` = `not_found` 筆數,由 Adapter 自動帶出,呼叫端不必自行 `len()`。

**`records[]` 欄位:**

| 欄位 | Adapter 回傳語意 | 來源 | 單位/備註 |
| --- | --- | --- | --- |
| `vm_ref` | **VM 識別碼** | `_moId` | 對應 §6.7 `vm_ref` |
| `instance_uuid` | 跨 vCenter 唯一 UUID | `summary.config.instanceUuid` | |
| `name` | VM 名稱 | `summary.config.name` | |
| `power` | 原生 power state | `summary.runtime.powerState` | `poweredOn` / `poweredOff` / `suspended` |
| `on` | `power == poweredOn` 且有 quickStats 才為 true | 由 `power` 與 quickStats 推導 | `true` / `false` |
| `tools_ok` | VMware Tools 安裝且可用 | `summary.guest.toolsRunningStatus`(`== guestToolsRunning`) | **`false` 時 `guest_disks` 為空** |
| `cpu_pct` | VM CPU 使用率 | quickStats 換算 | %,2 位小數 |
| `mem_pct` | VM memory 使用率 | `mem_usage_mb / mem_total_mb × 100` | %,2 位小數 |
| `cpu_mhz` | 當下 CPU 用量 | `summary.quickStats.overallCpuUsage` | **MHz** |
| `total_mhz` | CPU 配額上限 | `runtime` / config 換算 | **MHz** |
| `mem_usage_mb` | memory 用量 | `summary.quickStats.guestMemoryUsage` | **MB**;不需 VMware Tools |
| `mem_total_mb` | 配置 memory 總量 | `summary.config.memorySizeMB` | **MB** |
| `guest_disks[]` | Guest OS 各 mount point 使用 | `guest.disk`(VMware Tools) | `tools_ok: false` 時為空陣列 |
| `guest_disks[].path` | mount path | `guest.disk.diskPath` | 例 `/`、`/boot` |
| `guest_disks[].filesystem_type` | filesystem 類型 | `guest.disk.filesystemType` | 例 `ext4`、`vfat` |
| `guest_disks[].capacity_bytes` | filesystem 容量 | `guest.disk.capacity` | **Bytes** |
| `guest_disks[].free_bytes` | 剩餘可用 | `guest.disk.freeSpace` | **Bytes** |
| `guest_disks[].used_bytes` | 已用 | `capacity - freeSpace` | **Bytes** |
| `guest_disks[].used_pct` | 使用率 | 由上述換算 | %,2 位小數 |

caveats:

- **單位不一致**:`cpu_mhz` / `total_mhz` 為 MHz、`mem_usage_mb` / `mem_total_mb` 為 MB、`guest_disks` 為 Bytes。本節記錄 Adapter 實際回傳格式,HCM 端依需要換算成 Millicores / Bytes。
- **`tools_ok: false` 影響範圍**:僅影響 `guest_disks`(無 tools 時為空陣列);`cpu_*`、`mem_usage_mb`、`mem_pct`、`mem_total_mb`、`power`、`on` 來自 quickStats / config,不受影響。
- **`*_pct` 取捨**:所有百分比由 Adapter 端取小數點後第 2 位四捨五入,呼叫端不必再處理。

### 6.9 從 Template Clone VM(POST /cloneVM)

由現有 template 非同步 clone 出新 VM(`CloneVM_Task`),移植自 terraform 既驗證的 placement / 網路 / Linux guest customization 流程(見 `clone_from_template.md`、`terraform_clone_migration.md`)。**不自建 job store**:直接把 vCenter 回的 `vim.Task` moref 當 `task_id`,送出後立刻回 `202`,後續以 §6.10 `GET /tasks/{task_id}` 追蹤。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/cloneVM` |
| 授權 | Bearer |
| 上行 | JSON body(見下表;**不含連線與 scripts 欄位**) |
| 下行 | `202 { task_id, state }`;placement/network 名稱查無或撞名 `400 clone_invalid_request`(error schema 見 §6.0) |

**上行 Request 範例:**

```http
POST {adapterApiUrl}/cloneVM
Authorization: Bearer <masked>
Content-Type: application/json

{
  "template": "Terraform_template_20231223",
  "datacenter": null,
  "cluster": "PPMGT01",
  "folder": "/PPMGT",
  "datastore": "ESX_PPMGT01_G800_SAS_DS01",
  "name": "ppdanova01",
  "cpu": 8,
  "memory": 32768,
  "networks": [
    { "network_name": "vSwitch_10.200.6.X", "ipv4_address": "10.200.6.55", "ipv4_netmask": 24 }
  ],
  "ipv4_gateway": "10.200.6.254",
  "hostname": "ppdanova01",
  "domain": "einvoice.nat.gov.tw",
  "power_on": true
}
```

**上行欄位:**

| 欄位 | 必填 | 型別 | 預設 | 說明 |
| --- | --- | --- | --- | --- |
| `template` | 是 | string | — | 來源 template VM 名稱 |
| `datacenter` | 否 | string \| null | `null` | datacenter 名稱, `null` 則由 cluster 沿 parent 鏈推導所屬 datacenter |
| `cluster` | 是 | string | — | 目的 cluster 名稱 → `resourcePool` |
| `folder` | 否 | string | `""` | folder名稱, 相對 datacenter `vmFolder` 的路徑;`""` = 根;需事先存在 |
| `datastore` | 是 | string | — | 目的 datastore 名稱 |
| `name` | 是 | string | — | 新 VM 名稱 |
| `cpu` | 否 | int | 沿用 template | vCPU 數 |
| `memory` | 否 | int | 沿用 template | 記憶體(**MB**) |
| `networks` | 否 | array | `[]` | 每張卡一筆;最終 NIC 數 = 清單長度(與 template 對帳 edit/add/remove) |
| `networks[].network_name` | 是(每筆) | string | — | port group 名稱(標準 / DVPG / OpaqueNetwork 皆可), 即 /networks 回應的 name |
| `networks[].ipv4_address` | 是(每筆) | string | — | 固定 IP |
| `networks[].ipv4_netmask` | 是(每筆) | int | — | CIDR 位元數(如 `24`),內部換算點分十進位 |
| `ipv4_gateway` | 否 | string | — | 整台共用一個 gateway(只設在子網包含它的那張卡) |
| `hostname` | 否 | string | — | guest hostname |
| `domain` | 否 | string | — | DNS 網域,與 `hostname` 合成 FQDN |
| `power_on` | 否 | bool | `true` | clone 後是否開機(開機才觸發 guest customization) |

**下行 Response 範例(202):**

```json
{ "task_id": "task-104", "state": "queued" }
```

caveats:

- **scripts 走環境變數,不進 body**:初始化 scripts(ssh key 注入)由部署層級的 `RUN_INIT_SCRIPTS` / `SCRIPT_GUEST_IDS` / `SCRIPT_FILE` / `SCRIPT_NAMES` 控制(兩道閘門:總開關 **且** template `guestId` 命中白名單才注入),避免 client 經 API 注入任意 shell。
- **不先擋重名**:即使 `name` 撞名也先送出,由 §6.10 回 `state=error`(`DuplicateName`)。
- **錯誤分流**:`400 clone_invalid_request` **僅**用於 placement/network 名稱(template/cluster/datastore/folder/network)查無或撞名歧義(client 可改 body 修正);scripts 部署設定錯(`SCRIPT_FILE` 缺區塊、LinuxPrep 不支援 scriptText)、vCenter 送出階段的 fault、pyvmomi 解析 vCenter 回應失敗等一律 `500 internal_error`;連線問題 `401 / 502`。
- **假設 DRS 已開**:只給 `resourcePool`、不指定 host,交由 DRS 選機。

### 6.10 查詢非同步 Task(GET /tasks/{task_id})

查 clone(§6.9)/ powerOn(§6.11)送出的 `vim.Task` 即時狀態。`task_id` 即 task moref。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/tasks/{task_id}` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { task_id, state, progress?, result?, error? }`;task_id 查無 `404 task_not_found` |

**下行 Response 範例:**

```json
// 進行中
{ "task_id": "task-104", "state": "running", "progress": 45 }

// 成功 —— result 帶新 VM 的 vm_ref 與 class type(電源 task 通常無 result)
{ "task_id": "task-104", "state": "success", "progress": 100,
  "result": { "vm_ref": "vm-106", "type": "VirtualMachine" } }

// 失敗(含重名)—— 由這裡回報,不在送出階段先擋
{ "task_id": "task-104", "state": "error",
  "error": { "type": "DuplicateName", "message": "folder 內已有名為 'ppdanova01' 的 VM" } }
```

**下行欄位:**

| 欄位 | Adapter 回傳語意 | 來源 | 備註 |
| --- | --- | --- | --- |
| `task_id` | task 識別碼 | task `_moId` | 同上行 |
| `state` | task 狀態 | `task.info.state` | `queued` / `running` / `success` / `error` |
| `progress` | 進度百分比 | `task.info.progress` | running 時有值,完成後常為 `null` |
| `result` | 成功時的產出物件 | `task.info.result` | `{vm_ref, type}`;`vm_ref` = 新 VM 識別碼(同 §6.7 的 vm_ref),`type` 為類別(如 `VirtualMachine`);clone 才有,電源 task 通常無 |
| `error` | 失敗時的 fault | `task.info.error` | `{type, message}` |

### 6.11 VM 開機(POST /vms/{vm_ref}/powerOn)

對指定 VM 送出 `PowerOnVM_Task`(非同步),立刻回 `202` + task_id,後續以 §6.10 追蹤。path param `vm_ref` 為 **VM 識別碼**,**僅接受 moref**(同 §6.7)。不先擋已開機:對已開機 VM 仍直接送出,`InvalidPowerState` 由 §6.10 回 `state=error`。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/vms/{vm_ref}/powerOn` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `202 { task_id, state }`;vm_ref 查無 `404 vm_not_found` |

**下行 Response 範例(202):**

```json
{ "task_id": "task-201", "state": "queued" }
```

### 6.12 VM 正常關機(POST /vms/{vm_ref}/shutdown)

對指定 VM 送出 `ShutdownGuest`(**同步**、需 VMware Tools):只送出關機訊號即返回,**不等 OS 關完**,回當下 `power_state`。path param 與下行的 `vm_ref` 皆為 **VM 識別碼**,**僅接受 moref**(同 §6.7)。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/vms/{vm_ref}/shutdown` |
| 授權 | Bearer |
| 上行 | 無 body |
| 下行 | `200 { vm_ref, power_state }`;vm_ref 查無 `404 vm_not_found`;VM 無 Tools `409 tools_unavailable` |

**下行 Response 範例(200):**

```json
{ "vm_ref": "vm-62", "power_state": "poweredOn" }
```

> `ShutdownGuest` 為同步送訊號、無對應 Task,回應的 `power_state` 是訊號剛送出當下的狀態(可能仍 `poweredOn`)。**要確認 VM 是否真的關機完成,呼叫端需自行輪詢 `GET /vms/{vm_ref}`(看回應的 `power_state`)或 `POST /vms/metrics`(看 `power`),直到變成 `poweredOff`**(此操作無對應 task 可查,故改以查詢端點輪詢)。

## 7. 金鑰輪替

目前可承受「換金鑰時所有 token 一次失效、使用者重新登入」的結果,因此採最精簡做法,不實作新舊金鑰並存:

1. 產生新的 `JWT_SIGN_KEY` / `CRED_ENC_KEY`。
2. 更新**所有機器**的環境變數為新金鑰。
3. 滾動重啟(rolling restart)各機器。

重啟後,舊 token 因金鑰不符一律驗不過 → 回 `401` → HCM 自動重新呼叫 `POST /getToken` 取得新 token。此波集中重新登入即為可接受的代價。

> 若日後不能接受全體登出,可改為「簽發只用新 key、驗證新舊 key 皆試,等舊 token 全部自然過期後再下架舊 key」的平順輪替;加密端可用 `cryptography` 的 `MultiFernet` 自動支援多金鑰解密。本版本暫不採用。

## 8. 安全性考量

一律走 HTTPS:token 與帳密皆透過網路傳輸,務必使用 TLS。

金鑰保管:`JWT_SIGN_KEY` 與 `CRED_ENC_KEY` 從環境變數或秘密管理服務(如 Vault、雲端 Secrets Manager)讀取,**不寫死於程式碼、不進版控**。

日誌過濾:log 中絕不可出現 `password`,序列化請求時主動遮罩。

短時效:`exp` 設短(30–60 分鐘),縮小 token 外洩的暴露窗口。

緊急作廢:懷疑金鑰外洩時,直接輪替金鑰即可使所有現存 token 立即失效。

## 9. 範例程式 (FastAPI)

> 以下為說明用骨架,欄位映射(尤其 cluster 容量單位換算)需依實際 vCenter 環境校正。

### 9.1 設定與金鑰 `config.py`

```python
import os
from cryptography.fernet import Fernet

JWT_SIGN_KEY = os.environ["JWT_SIGN_KEY"]                 # HS256 簽章用
CRED_FERNET = Fernet(os.environ["CRED_ENC_KEY"].encode()) # 帳密加密用
TOKEN_TTL_MINUTES = int(os.getenv("TOKEN_TTL_MINUTES", "30"))
```

### 9.2 Token 簽發與解析 `token.py`

```python
import json
import datetime
from zoneinfo import ZoneInfo  # Python 3.9+
import jwt
from config import JWT_SIGN_KEY, CRED_FERNET, TOKEN_TTL_MINUTES

# 對 HCM 回傳的 expires_at 一律使用台北時區(+08:00),log / 維運畫面不必再換算
TPE_TZ = ZoneInfo("Asia/Taipei")


def issue_token(creds: dict) -> tuple[str, str]:
    """驗證成功後簽發 token;帳密以 Fernet 加密後置入 payload。"""
    enc = CRED_FERNET.encrypt(json.dumps(creds).encode()).decode()
    expires_at = datetime.datetime.now(TPE_TZ) + \
        datetime.timedelta(minutes=TOKEN_TTL_MINUTES)
    payload = {
        "cred": enc,            # 加密後的連線資訊
        "host": creds["host"],  # 非機敏;密碼絕不放明文
        "exp": expires_at,      # PyJWT 自動把 tz-aware datetime 轉成 Unix epoch
    }
    token = jwt.encode(payload, JWT_SIGN_KEY, algorithm="HS256")
    # isoformat() 帶 +08:00 offset,例:'2026-06-09T18:30:00+08:00'
    return token, expires_at.isoformat()


def read_creds(token: str) -> dict:
    """驗章 + 驗 exp,通過後解密取回連線資訊;失敗則拋出例外。"""
    creds, _ = read_creds_and_exp(token)
    return creds


def read_creds_and_exp(token: str) -> tuple[dict, str]:
    """同 read_creds,額外回傳 token 過期時間(台北時區 ISO 字串)。

    /health 需要回報 expires_at 給 HCM 作為換 token 排程的對齊點。
    payload["exp"] 為 JWT 標準的 Unix epoch,在此換算為與 issue_token 一致的
    台北時區 ISO 字串,兩者代表同一時刻。
    """
    payload = jwt.decode(token, JWT_SIGN_KEY, algorithms=["HS256"])
    creds = json.loads(CRED_FERNET.decrypt(payload["cred"].encode()))
    expires_at = datetime.datetime.fromtimestamp(
        payload["exp"], tz=TPE_TZ).isoformat()
    return creds, expires_at
```

### 9.3 pyVmomi 連線與查詢 `vsphere.py`

```python
import ssl
from pyVim.connect import SmartConnect, Disconnect
from pyVmomi import vim


def _connect(creds: dict):
    ctx = ssl._create_unverified_context() if creds.get("insecure") else None
    return SmartConnect(
        host=creds["host"],
        port=int(creds.get("port", 443)),
        user=creds["user"],
        pwd=creds["password"],
        sslContext=ctx,
    )


def verify_connection(creds: dict) -> None:
    """連得上且認證成功即不拋例外;用於 POST /getToken 驗證。"""
    si = _connect(creds)
    try:
        si.CurrentTime()  # 能取得即代表連線正常
    finally:
        Disconnect(si)


def list_clusters(creds: dict) -> list[dict]:
    """取得 Cluster 清單,轉成規格的 records[] 格式。"""
    si = _connect(creds)
    try:
        content = si.RetrieveContent()
        view = content.viewManager.CreateContainerView(
            content.rootFolder, [vim.ClusterComputeResource], True)
        records = []
        for c in view.view:
            s = c.summary
            records.append({
                "cluster_ref": c._moId,
                "name": c.name,
                "total_cpu_mhz": s.totalCpu,
                "used_cpu_mhz": s.totalCpu - s.effectiveCpu,
                "total_memory_gib": round(s.totalMemory / (1024 ** 3)),
                # effectiveMemory 單位為 MB,依環境校正
                "used_memory_gib": round(
                    (s.totalMemory - s.effectiveMemory * 1024 * 1024) / (1024 ** 3)),
                "total_storage_gib": 0,
                "free_storage_gib": 0,
            })
        view.Destroy()
        return records
    finally:
        Disconnect(si)
```

### 9.4 API 進入點 `main.py`

```python
import jwt
from fastapi import FastAPI, Header, Depends, Request
from fastapi.responses import JSONResponse
from pydantic import BaseModel
from pyVmomi import vim

import token as token_mod
import vsphere

app = FastAPI(title="HCM vSphere Provider API")


class ApiError(Exception):
    """錯誤統一回 {error, message, ...extras} schema(不採 FastAPI 預設的
    {"detail": ...})。對應本文件 §6.0「通用錯誤回應」。"""
    def __init__(self, status: int, code: str, message: str, **extras):
        self.status = status
        self.body = {"error": code, "message": message, **extras}


@app.exception_handler(ApiError)
def _api_error_handler(_req: Request, exc: ApiError):
    return JSONResponse(status_code=exc.status, content=exc.body)


class GetTokenReq(BaseModel):
    host: str
    port: int = 443
    username: str
    password: str
    insecure: bool = False


def _decode_or_401(authorization: str, decoder):
    """Bearer 解析 + JWT 驗章 → 失敗轉 401 結構化 ApiError。"""
    if not authorization.startswith("Bearer "):
        raise ApiError(401, "missing_bearer",
                       "Authorization header missing or not Bearer")
    token = authorization.removeprefix("Bearer ").strip()
    try:
        return decoder(token)
    except jwt.ExpiredSignatureError:
        raise ApiError(401, "token_expired", "JWT exp claim has passed")
    except Exception as exc:
        raise ApiError(401, "token_invalid", f"invalid token: {exc}")


def get_creds(authorization: str = Header(...)) -> dict:
    return _decode_or_401(authorization, token_mod.read_creds)


def get_creds_and_exp(authorization: str = Header(...)) -> tuple[dict, str]:
    return _decode_or_401(authorization, token_mod.read_creds_and_exp)


@app.post("/getToken")
def get_token(req: GetTokenReq):
    """① 驗證 vCenter 連線 → 簽發 token。

    錯誤分流:
    - vCenter 拒帳密 (InvalidLogin) → 401 vcenter_unauthorized
    - vCenter 不可達 (network / DNS / timeout) → 502 vcenter_unreachable
    """
    creds = {
        "host": req.host,
        "port": req.port,
        "user": req.username,
        "password": req.password,
        "insecure": req.insecure,
    }
    try:
        vsphere.verify_connection(creds)
    except vim.fault.InvalidLogin:
        raise ApiError(401, "vcenter_unauthorized",
                       "vCenter rejected credentials")
    except Exception as exc:
        raise ApiError(502, "vcenter_unreachable",
                       f"cannot reach vCenter at {req.host}:{req.port}: {exc}")
    token, expires_at = token_mod.issue_token(creds)
    # 回 host/port 供 HCM 比對 token 對應到哪一台 vCenter(host 非機敏)
    return {
        "token": token,
        "expires_at": expires_at,
        "host": req.host,
        "port": req.port,
    }


@app.get("/health")
def health(creds_and_exp: tuple[dict, str] = Depends(get_creds_and_exp)):
    """驗證 token 仍有效 + vCenter 可連線。

    錯誤分流:
    - token 問題 → 401 (由 get_creds_and_exp dependency 拋出 token_expired /
      token_invalid / missing_bearer)
    - token 有效但 vCenter 連不上 → 502 vcenter_unreachable;body 額外帶 health
      欄位,讓 HCM 一次拿到「token 仍有效 + vCenter 故障 + 剩餘有效期」
    """
    creds, expires_at = creds_and_exp
    try:
        vsphere.verify_connection(creds)
    except Exception as exc:
        raise ApiError(
            502, "vcenter_unreachable",
            f"cannot reach vCenter at {creds['host']}:{creds['port']}: {exc}",
            host=creds["host"], port=creds["port"],
            vcenter_connected=False, expires_at=expires_at,
        )
    return {
        "host": creds["host"],
        "port": creds["port"],
        "vcenter_connected": True,
        "expires_at": expires_at,
    }


# 注意:用一般 def(同步),FastAPI 會自動丟進 threadpool,
# 避免阻塞的 pyVmomi 呼叫卡住 event loop。
@app.get("/clusters")
def get_clusters(creds: dict = Depends(get_creds)):
    """② 同步 Cluster / Pool。"""
    return {"records": vsphere.list_clusters(creds)}
```

### 9.5 啟動

```bash
export JWT_SIGN_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
export CRED_ENC_KEY="$(python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"

uvicorn main:app --host 0.0.0.0 --port 8080
# 多 worker / 多機器:每台用相同的 JWT_SIGN_KEY 與 CRED_ENC_KEY 即可
```

## 10. 限制與待確認

| 項目 | 說明 |
| --- | --- |
| 臨時撤銷 | stateless 設計無法即時作廢單一 token;以短 `exp` 與金鑰輪替因應 |
| 金鑰輪替 | 目前採全體失效式輪替,接受使用者重新登入 |
| token 長度 | 因含加密帳密,token 約 500–650 字元;確認反向代理 / log / HCM 儲存欄位皆可容納 |
| vCenter 連線成本 | 第一版每次請求重連,單次 `SmartConnect` 約數百毫秒;高併發時再加連線快取 |
| 容量單位換算 | cluster CPU(MHz)、Memory / Storage(GiB)等欄位換算需依實際 vCenter 環境校正 |
| 建立 VM | 已支援 **clone-from-template**(`POST /cloneVM`,§6.9);通用「空白建立 VM」與其他 task 類型仍為擴充預留 |
| clone customization | guest customization / scriptText 須在真實 vCenter + 已開 `enable-custom-scripts` 的 template 上驗證;vcsim 不會真的套用 |
