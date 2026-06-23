# 04 vSphere Provider Plugin

## 1. Provider 基本資訊

vSphere Provider Plugin 用於透過既有 vSphere 介接 API 取得 Cluster、Network、Template 與 VM inventory，轉成 HCM 標準資料供 Cloud Settings 與 VM Management 查詢使用。

HCM 中的 Cloud / Provider ID 可以是業務命名；Driver ID 固定為 `vsphere`，用來套用本文件定義的 Provider Plugin 規格。

| 項目 | 說明 |
| --- | --- |
| Provider 名稱 | vSphere |
| Provider 類型 | 私有雲 |
| HCM Provider Driver | `vsphere` |
| 主要資源概念 | Cluster、Resource Pool、Network / Portgroup、Template、VM |
| HCM 主要對應資料 | Cloud Connection、Pool、Subnet、Template Catalog、VM |
| 主要使用功能 | Cloud Settings、VM Management |

## 2. 共同規範勾稽

### 2.1 掛載點對照表

| 02 規範掛載點 | vSphere 是否支援 | 標準輸入 | 標準輸出 | 外部介接章節 | 影響的 HCM 資料 |
| --- | --- | --- | --- | --- | --- |
| Provider 授權 | 支援 | Connection Auth Input | Auth Result | 6.1 取得 Token | Cloud Connection |
| 同步資源池 | 支援 | Sync Pools Input | Pool Sync Result | 6.3 同步 Cluster / Pool | Pool |
| 同步網路 | 支援 | Sync Network Input | Network Sync Result | 6.4 同步 Network | Subnet |
| 同步 VM 規格來源 | 支援 | Sync VM Catalog Input | VM Catalog Result | 6.5 同步 Template | Pool VM Catalog |
| 同步 VM 清單 | 支援 | Sync VM Inventory Input | VM Inventory Result | 6.6 同步 VM 清單 | VM |
| Allocation 附加資源 | 不支援 | Allocation Extension Input | Allocation Extension Result | 不支援 | 無 |
| 建立 VM | 支援 | Create VM Input | Create VM Result | 6.8 從 Template Clone VM | VM |
| VM 開機 | 支援 | VM Power Input | VM Power Result | 6.9 VM 開機 / 關機 | VM |
| VM 關機 | 支援 | VM Power Input | VM Power Result | 6.9 VM 開機 / 關機 | VM |
| VM 狀態追蹤 | 支援 | VM Status Input | VM Status Result | 6.6 查詢單一 VM、6.10 查詢 Task | VM |

### 2.2 標準輸入/輸出落地表

| 02 標準資料 | vSphere 對應欄位/概念 | Provider 文件章節 | 轉換或限制 |
| --- | --- | --- | --- |
| Connection Auth Input | vCenter Host、Port、User、Password、Pool Filter | Auth 與連線設定 | 以 vCenter 連線資訊呼叫介接 API /getToken 取得 access token，之後呼叫其他介接 API 時皆須帶上此 token 以取得授權。 |
| Auth Result | 介接 API `/getToken` 成功狀態 | 取得 Token | `/getToken` 成功代表可連線並回傳 token、expires_at、host、port |
| Sync Pools Input | Cloud Connection、cluster scope | 同步 Cluster / Pool | vSphere 以 Cluster 作為 HCM Pool |
| Pool Sync Result | `/clusters` records | Cluster / Pool 映射 | 需對齊持久層基礎單位 (Bytes/Millicores) |
| Sync Network Input | Cloud Connection、cluster_ref | 同步 Network | 可依 cluster_refs 過濾 |
| Network Sync Result | `/networks` records | Network / Subnet 映射 | Network name 可推導 CIDR，不足時需人工補齊 |
| Sync VM Catalog Input | Cloud Connection、cluster_ref | 同步 Template | Template 目前不依 pool 過濾 |
| VM Catalog Result | `/templates` records | Template Catalog 映射 | 需對齊基礎單位 (Bytes/Millicores) |
| Sync VM Inventory Input | Cloud Connection、cluster_ref | 同步 VM 清單 | `/vms` records 依 cluster_ref 過濾 |
| VM Inventory Result | VM inventory record | VM 映射 | 規格需對齊持久層基礎單位 (Bytes/Millicores) |
| Allocation Extension Input / Result | 不適用 | 功能畫面差異 | vSphere Allocation 使用 HCM 共通 Project/System/Quota/Subnet |
| Create VM Input | `/cloneVM` body | 從 Template Clone VM | 透過 `/cloneVM` 由現有 template clone；沿用 terraform 既驗證的 placement / 網路 / Linux guest customization 流程 |
| Create VM Result | `/cloneVM` 202 `{ task_id }` → `/tasks` result | 從 Template Clone VM | 非同步建立；`task_id` 供 `/tasks` 追蹤，成功時 `result.vm_ref` 為新 VM |
| VM Power Input / Result | `/vms/{vm_ref}/powerOn`、`/vms/{vm_ref}/shutdown` | VM 開機 / 關機 | powerOn 非同步（回 task_id）；shutdown 同步、需 VMware Tools |
| VM Status Input / Result | `GET /vms/{vm_ref}`、`GET /tasks/{task_id}` | 查詢單一 VM / 查詢 Task | 單台 inventory 查詢回 `power_state`；非同步操作進度查 `/tasks` |

## 3. Auth 與連線設定

vSphere Connection 指向 HCM 可呼叫的 vSphere Adapter 介接 API，而不是讓前端直接連 vCenter。介接 API 內部可透過 pyVmomi 或其他既有機制讀取 vSphere inventory。

授權畫面的顯示規則與事件行為，統一定義於 `4.1 Provider 授權差異區詳情`。

| 欄位 | 業務意義 | 必填 | 範例 | 備註 |
| --- | --- | --- | --- | --- |
| Cloud | 選擇 vSphere Provider | 是 | vSphere |
| Label | HCM 內顯示的連線名稱 | 是 | vSphere Taipei |
| Connection Method | 連線 vSphere 方式 | 是 | vSphere Adapter API | 不知道幹嘛用的，要問 Fuyu |
| Host | vCenter Host | 是 | `10.254.10.9` | 
| Port | vCenter Port | 是 | `443` |
| User | vCenter Username | 是 | `administrator@vsphere.local` |
| Password | vCenter Password | 是 | `your-password` | 必須遮罩 |
| Pool Filter | 限制同步 Cluster / Resource Pool 範圍 | 否 | `domain-c1` | 多 cluster 情境可使用 |
| Auth Type | 授權方式 | 是 | session token | 不知道幹嘛用的，要問 Fuyu |

## 4. 功能畫面差異

| 功能 | 畫面/流程位置 | 畫面差異 | 欄位/選項差異 | 可操作能力 | 業務限制/提示 |
| --- | --- | --- | --- | --- | --- |
| Cloud Settings | Connection 表單 | 顯示 vSphere 介接 API 設定 | vCenter Host、Port、User、Password、Pool Filter | 可建立/更新連線 | Password 必須遮罩 |
| Cloud Settings | 同步資料 Wizard | Pool 為 Cluster；Template 為 vSphere Template | 同步 Cluster、Network、Template、VM | 可同步資料 | Network CIDR 可能需人工補齊 |
| Allocation Management | Shared Allocation 表單 | 使用共通欄位 | Project、System、Quota、Subnet | 不建立 Provider 附加資源 | 不顯示 Provider Extension |
| VM Management | VM 清單 | 顯示同步回來的 vSphere VM | power_state、IP、Template 來源 | 檢視同步資料、建立 VM（clone）、開機 / 關機 | 建立 VM 透過 Adapter `/cloneVM` 由 template clone；開機非同步、關機同步且需 VMware Tools |

### 4.1 Provider 授權差異區詳情

| Auth Type | 顯示欄位/區塊 | 主要操作 | 畫面輸出 | 備註 |
| --- | --- | --- | --- | --- |
| `session token` | 不顯示授權差異區 | 儲存 Connection 後直接進同步 | 無額外授權畫面 | 以連線資訊呼叫 vSphere Adapter API `/getToken` 取得 Token ，其可用性也可由 `/health` 回應判斷。 |

#### 4.1.1 Connection 表單

**畫面示意圖**

```text
+--------------------------------------------------------------+
| Cloud Settings / 編輯 Connection                              |
+--------------------------------------------------------------+
| Provider: vSphere                                              |
| Label: vSphere Taipei                                          |
| Connection Method: [vSphere Adapter API ▼]                    |
| Host: x.x.x.x                                                 |
| Port: 443                                                     |
| User: abc                                                     |
| Password: ********                                            |
| Insecure: [ ]                                                 |
| Pool Filter: domain-c1 (optional)                             |
| Auth Type: session token                                      |
+--------------------------------------------------------------+
| Provider 授權差異區：vSphere Adapter API                        |
| 說明：儲存後先以 Host / Port /User / Password                    |
|      向 vSphere Adapter API 取得 Session Token，               |
|      後續呼叫其他API須帶上該 Token 取得授權。若 Token 不存在、      |
|      過期或驗證失敗，系統須重新以連線資訊取得新的 Token。            |
+--------------------------------------------------------------+
```

| Event/動作 | 觸發 | 成功結果 | 失敗結果 |
| --- | --- | --- | --- |
| 儲存 Connection | 點擊儲存 | 進入可同步狀態 | 顯示連線建立失敗訊息 |
| 執行授權驗證 | 同步前觸發 `/getToken` | 健康檢查成功，進入後續流程 | 顯示連線資訊無效或 API 不可用訊息 |

## 5. vSphere Adapter API 介接架構

本章說明 HCM 為何透過 vSphere Adapter API 介接 vCenter、整體部署拓樸，以及 token 取得與失效後的處理流程，作為閱讀後續「外部介接上下行與範例」前的背景。

### 5.1 背景與目的

與 vCenter 溝通的成熟方案是 Python 的 pyVmomi，但 HCM 主程式並非以 Python 實作。為了讓 HCM 能使用 pyVmomi 的能力，pyVmomi 被包成一支獨立的 Python REST API（以下稱 vSphere Adapter API），HCM 透過 HTTP 呼叫此介接層，不直接接觸 vCenter SOAP 介面。

vSphere Adapter API 提供 `/getToken`、`/health`、`/clusters`、`/networks`、`/templates`、`/vms`、`/vms/{vm_ref}`、`/vms/metrics`、`/cloneVM`、`/tasks/{task_id}`、`/vms/{vm_ref}/powerOn`、`/vms/{vm_ref}/shutdown` 等端點；除 `/getToken` 外皆須以 `Authorization: Bearer <token>` 授權。token 是 stateless JWT 由 `/getToken` 取得，內含加密後的 vCenter 連線資訊；HCM 端需保管 token 與其效期 `expires_at`。

| 項目 | 說明 |
| --- | --- |
| HCM 主程式 | 非 Python（透過 HTTP 介接 Adapter） |
| Adapter 介接層 | Python（FastAPI + pyVmomi） |
| 後端目標 | vCenter (vSphere) |
| 授權方式 | Bearer Token（stateless JWT） |

### 5.2 整體架構

```text
                 ┌─────────────────────────────┐
      HCM       │   Load Balancer (HTTPS)     │
        │        └─────────────┬───────────────┘
        │  Bearer token        │
        ▼                      ▼
  ┌──────────────┐      ┌──────────────┐     每台共用同一把金鑰
  │ Adapter #1   │ ...  │ Adapter #N   │     （stateless，可水平擴展）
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

對 HCM 介接的影響：

- Adapter 後可有多台機器，HCM 可經 Load Balancer 呼叫，**不需指定打到哪一台**；任一台 Adapter 都能以同一把金鑰驗章並執行請求。
- Adapter 端為 stateless（不保存 session），HCM 端也**不需追蹤 session keepalive**，只要保管 `/getToken` 取得的 token。
- 若 token 過期或 Adapter 金鑰輪替，HCM 任何 API 都會收到 Http Status `401`，此時依 §5.3 流程重新呼叫 `/getToken`。

### 5.3 認證與操作流程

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

> 若檢視環境無法渲染 Mermaid，可直接看下方靜態圖檔（內容相同）：

![認證與操作流程](vsphere_auth_flow.png)

HCM 端對接的三個關鍵：

- **取得 token**：`POST /getToken` 成功才回 token；Adapter 會以收到的帳密實際連一次 vCenter 驗證。vCenter 拒帳密回 `401 vcenter_unauthorized`，vCenter 不可達回 `502 vcenter_unreachable`。成功時回應除 `token` 外還包含 `expires_at`、`host`、`port`，HCM 應記下 `expires_at` 作為主動換 token 的依據（見 §6.1）。
- **後續操作**：所有同步、查詢 API 一律帶 `Authorization: Bearer <token>`。Adapter 為 stateless，每次請求才會連線 vCenter；HCM 端不需任何 session keepalive。
- **失效處理**：以 HTTP status 區分故障類型——
  - `401`（auth 問題，如 token 過期、Adapter 金鑰輪替、`/getToken` 帳密錯）：HCM 必須重新呼叫 `POST /getToken`。
  - `502`（vCenter 不可達，token 本身仍有效）：HCM **不需重新登入**，稍後重試即可。
  - 錯誤 body 採統一結構 `{ error, message }`，error_code 列舉見 §6 章首「通用錯誤回應」。

## 6. 外部介接上下行與範例

本章列出 vSphere Provider Plugin 需要呼叫的 vSphere Adapter API。HCM 先以 Connection 表單的連線資訊呼叫 `/getToken` 取得 access token（見 §6.1），之後呼叫其他介接 API 時皆須於 request header 帶上此 access token 以取得授權：

| Header | 值 | 說明 |
| --- | --- | --- |
| Authorization | `Bearer <masked>` | vSphere Adapter API /getToken 回應的 token，一律遮罩 |
| Content-Type | `application/json` | JSON API 使用 |

**通用錯誤回應**

§6 所有端點的錯誤回應採統一 JSON schema：

```json
{ "error": "<error_code>", "message": "<human readable>" }
```

`error_code` 對照表：

| `error` | HTTP | 用途 |
| --- | --- | --- |
| `clone_invalid_request` | 400 | `POST /cloneVM` 的 placement/network 名稱查無或撞名歧義 |
| `missing_bearer` | 401 | request 沒帶 `Authorization: Bearer` header |
| `token_expired` | 401 | JWT `exp` 過期 |
| `token_invalid` | 401 | 驗章 / 解密 / payload 異常 |
| `vcenter_unauthorized` | 401 | `/getToken` 時 vCenter 拒帳密（`InvalidLogin`） |
| `vm_not_found` | 404 | `GET /vms/{vm_ref}`、`powerOn` / `shutdown` 指定的 vm_ref 查無對應 VM |
| `task_not_found` | 404 | `GET /tasks/{task_id}` 指定的 task_id 查無對應 task |
| `tools_unavailable` | 409 | `POST /vms/{vm_ref}/shutdown` 時 VM 無 VMware Tools，無法正常關機 |
| `internal_error` | 500 | Adapter 內部未預期錯誤（含 pyvmomi 解析 vCenter 回應失敗、非預期 fault） |
| `vcenter_unreachable` | 502 | vCenter network / DNS / timeout，token 本身仍有效 |

HCM 端解讀規則：

- **400**：請求內容錯（如 `/cloneVM` 給了不存在/撞名的 placement 名稱），修正 body 後重送。
- **401**：auth 問題，HCM 應重新呼叫 `/getToken`（使用者修 Connection 帳密、或拿到新 token 後重試）。
- **404**：指定資源不存在（如 `/vms/{vm_ref}` 查無該 VM、`/tasks/{task_id}` 查無 task），token 與 Adapter 都正常。
- **409**：資源狀態衝突，當下無法執行（如 `shutdown` 對象無 VMware Tools），token 與 Adapter 都正常。
- **500**：Adapter 內部未預期錯誤；body 仍為統一 `{ error, message }`，細節記於 server log，應洽維運查 log。
- **502**：vCenter 端故障，token 與 Adapter 都正常；HCM 應**稍後重試，不必重新登入**。

### 6.1 取得 Token

`/getToken` 是 vSphere Adapter API **唯一不需 Bearer token 授權**的端點。HCM 以 Connection 表單上的 vCenter 連線資訊呼叫此 API，Adapter 端會以該帳密實際連一次 vCenter 驗證，成功才回 token。

| 項目 | 說明 |
| --- | --- |
| Method | POST |
| URL | `{adapterApiUrl}/getToken` |
| 上行 | JSON body：`host`、`port`、`username`、`password`、`insecure` |
| 下行 | `200 { token, expires_at, host, port }`；vCenter 拒帳密回 `401 { error: "vcenter_unauthorized", message }`；vCenter 不可達回 `502 { error: "vcenter_unreachable", message }`（共用 error schema 見章首） |
| HCM 取用 | `token` → Connection 授權資料；`expires_at` → 主動換 token 排程；`host`、`port` → 稽核與比對 token 對應 vCenter |

**上行 Request 範例：**

```http
POST {adapterApiUrl}/getToken
Content-Type: application/json

{
  "host": "10.254.10.9",
  "port": 443,
  "username": "administrator@vsphere.local",
  "password": "your-password",
  "insecure": false
}
```

**下行 Response 範例：**

```json
{
  "token": "<masked>",
  "expires_at": "2026-06-09T18:30:00+08:00",
  "host": "10.254.10.9",
  "port": 443
}
```

| 欄位 | 說明 |
| --- | --- |
| `token` | Bearer token；後續所有 API 帶於 `Authorization: Bearer <token>` |
| `expires_at` | ISO 8601 格式，**台北時區 UTC+8 帶 offset**（例：`2026-06-09T18:30:00+08:00`）。HCM 可解析為時刻，在過期前主動重新呼叫 `/getToken`，不必只靠 401 被動觸發 |
| `host` | Adapter 回傳此 token 對應的 vCenter host（同上行 `host`），HCM 可比對與 Connection 設定一致 |
| `port` | Adapter 回傳此 token 對應的 vCenter port，同上 |

**錯誤回應範例：**

vCenter 拒帳密（HTTP 401）：

```json
{ "error": "vcenter_unauthorized", "message": "vCenter rejected credentials" }
```

vCenter 不可達（HTTP 502）：

```json
{ "error": "vcenter_unreachable", "message": "cannot reach vCenter at 10.254.10.9:443" }
```

對應 02 規範掛載點：Provider 授權；對應標準輸出：Auth Result。

### 6.2 連線健康檢查

`/health` 不負責發 token，只負責驗證 **token 仍有效** 且 **vCenter 可連線**，並回報 token 到期時間。HCM 可在開始同步前先做一次健康檢查；若回 `401`，依 §6.1 重新取 token。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/health` |
| 上行 | Header `Authorization: Bearer <masked>` |
| 下行 | `200 { host, port, vcenter_connected: true, expires_at }`；token 失效回 `401 { error, message }`；token 有效但 vCenter 不可達回 `502 { error: "vcenter_unreachable", message, host, port, vcenter_connected: false, expires_at }`（共用 error schema 見章首） |
| HCM 取用 | `host`、`port` → 比對 token 對應 vCenter；`expires_at` → 換 token 排程的對齊點；`vcenter_connected` → 健康狀態 |

**上行 Request 範例：**

```http
GET {adapterApiUrl}/health
Authorization: Bearer <masked>
```

**下行 Response 範例：**

```json
{
  "host": "10.254.10.9",
  "port": 443,
  "vcenter_connected": true,
  "expires_at": "2026-06-09T18:30:00+08:00"
}
```

| 欄位 | 說明 |
| --- | --- |
| `host` | token 對應 vCenter host；若同一 Adapter 後管多組 vCenter，HCM log 可明確標出檢查的是哪一台 |
| `port` | token 對應 vCenter port |
| `vcenter_connected` | Adapter 此次能否成功連到 vCenter。200 時恆為 `true`；502 時為 `false`（同 body 含 `error: "vcenter_unreachable"`） |
| `expires_at` | 格式同 §6.1，由 token payload 的 `exp` 換算為台北時區 ISO 字串。即使 HCM 遺失原本 `/getToken` 的 `expires_at`，仍可透過 `/health` 再次取得 |

**錯誤回應範例：**

token 失效（HTTP 401，由 §6 章首通用 error schema 處理）：

```json
{ "error": "token_expired", "message": "JWT exp claim has passed" }
```

token 有效但 vCenter 不可達（HTTP 502）；body 額外帶 health 欄位，HCM 可一次拿到「token 仍有效 + vCenter 故障 + 剩餘有效期」三項資訊：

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

### 6.3 同步 Cluster / Pool

#### 6.3.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET | `{adapterApiUrl}/clusters` | 取得 Cluster / Resource Pool 清單與容量 | 無 body | `count`、`records[].cluster_ref`、`name`、`total_cpu_mhz`、`used_cpu_mhz`、`total_memory_bytes`、`used_memory_bytes`、`total_storage_bytes`、`free_storage_bytes`、`used_storage_bytes` |

#### 6.3.2 上下行範例

**上行 Request 範例：**

```http
GET {adapterApiUrl}/clusters
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例：**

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

> `count`（top-level）= `records` 筆數，由 Adapter 自動帶出，HCM 不必自行 `len()`。

#### 6.3.3 掛載點輸出

| 標準輸出欄位（Pool Sync Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `provider_pool_id` | `cluster_ref` | 必填；vSphere Cluster reference |
| `name` | `name` | 必填；Cluster 名稱 |
| `cpu_capacity_millicores` | `total_cpu_mhz` | 單位為 MHz；以 `cpu_mhz_per_core` 換算為 CPU Core，再轉成 Millicores |
| `cpu_allocatable_millicores` | `cpu_capacity_millicores * cpu_allocatable_overcommit_ratio` | vSphere 預設 CPU allocatable overcommit 為 5 倍；若 HCM 管理者設定 allocatable policy，則使用 policy 結果 |
| `cpu_committed_millicores` | `/vms records[].cpu_count` 依 Cloud `committed_calculation_scope` 加總 | VM configured vCPU 加總；預設僅計入開機 VM；`cpu_count * 1000` |
| `cpu_used_millicores` | `used_cpu_mhz` | vSphere 實際使用 CPU；單位為 MHz，換算為 Millicores |
| `mem_capacity_bytes` | `total_memory_bytes` | 原始單位即為 **Bytes** |
| `mem_allocatable_bytes` | 預設同 `mem_capacity_bytes` | 若 HCM 管理者設定 overcommit / allocatable policy，則使用 policy 結果 |
| `mem_committed_bytes` | `/vms records[].memory_bytes` 依 Cloud `committed_calculation_scope` 加總 | VM configured Memory 加總；預設僅計入開機 VM |
| `mem_used_bytes` | `used_memory_bytes` | vSphere 實際使用 Memory；介接服務轉出的 **Bytes** |
| `disk_capacity_bytes` | `total_storage_bytes` | 原始單位即為 **Bytes** |
| `disk_allocatable_bytes` | 預設同 `disk_capacity_bytes` | 若 HCM 管理者設定 overcommit / allocatable policy，則使用 policy 結果 |
| `disk_committed_bytes` | 同 `disk_used_bytes` | vSphere Disk 佔額依 datastore 實際已用容量認定，不加總 VM configured disk |
| `disk_used_bytes` | `used_storage_bytes` | vSphere 實際已使用 Storage；若來源缺值，HCM fallback 為 `total_storage_bytes - free_storage_bytes` |
| `ref.id` | `cluster_ref`（如 `domain-c1`） | 重複同步識別既有 Pool |
| `ref.name` | Cluster 名稱 | 備援識別 |
| `ref.cloud_connection_id` | Connection ID | 隔離不同連線的 Pool |
| `ref.sync_meta.cpu_mhz_per_core` | MHz → CPU Core 換算基準 | vSphere 使用 MHz；換算 CPU Core 時需要此值 |
| `ref.sync_meta.cpu_allocatable_overcommit_ratio` | CPU capacity → CPU allocatable 倍率 | 預設 `5`；用於產生 `cpu_allocatable_millicores` |
| `ref.sync_meta.cpu_total_mhz` | `total_cpu_mhz` | 保留原始 MHz 值供換算調整 |
| `ref.sync_meta.cpu_used_mhz` | `used_cpu_mhz` | 保留原始 MHz 值供換算調整 |
| `ref.sync_meta.cpu_mhz_per_core` | HCM 手動校正值優先；首次同步預設 `2000` | vSphere 介接 API 不回報 MHz/Core 時，Admin 可在 Cloud Initialization 手動輸入；後續同步不得覆蓋回預設值 |
| `ref.sync_meta.cpu_allocatable_overcommit_ratio` | HCM 手動校正值優先；首次同步預設 `5` | 表示 Pool CPU allocatable 預設為 capacity 的 5 倍 |

vSphere CPU 預設公式：

```text
cpu_cores = total_cpu_mhz / cpu_mhz_per_core
cpu_capacity_millicores = cpu_cores * 1000
cpu_allocatable_millicores = cpu_capacity_millicores * cpu_allocatable_overcommit_ratio
```

以預設值來看，`cpu_mhz_per_core = 2000`、`cpu_allocatable_overcommit_ratio = 5`。也就是 provider 回報 CPU MHz 後，HCM 先以 MHz/Core 轉為 CPU capacity，再套用 allocatable overcommit。`cpu_used_millicores` 同樣使用 `cpu_mhz_per_core` 換算，讓 used / capacity 使用相同單位。

> UI 資源條顯示規則：Pool bar 支援「佔額」與「使用量」兩種視角。佔額視角使用 `*_committed_* / *_allocatable_*`；vSphere CPU / Memory committed 由 VM 清單 configured spec 依 Cloud `committed_calculation_scope` 加總，Disk committed 則同 `disk_used_bytes`，以 datastore 實際已用容量作為佔額口徑。使用量視角使用 `*_used_* / *_capacity_*`，來源為 `/clusters` 的 CPU、Memory、Storage used 欄位。

### 6.4 同步 Network

#### 6.4.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET | `{adapterApiUrl}/networks` | 取得 Network / Portgroup | 無 body | `count`、`records[].network_ref`、`name`、`cluster_refs`、`cluster_names` |

#### 6.4.2 上下行範例

**上行 Request 範例：**

```http
GET {adapterApiUrl}/networks
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例：**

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

> `count`（top-level）= `records` 筆數，由 Adapter 自動帶出，HCM 不必自行 `len()`。

#### 6.4.3 掛載點輸出

| 標準輸出欄位（Network Sync Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `provider_network_id` | `network_ref` | 必填；vSphere Network reference |
| `name` | `name` | 必填；Network 名稱（通常為 IP pattern，如 `192.168.1.X`） |
| `cidr` | `name` 推導 | 由 Network 名稱推導 CIDR；如 `192.168.1.X` 推導 `192.168.1.0/24` |
| `gateway` | `name` 推導 | 由 CIDR 推導 gateway；如 `192.168.1.0/24` 推導 `.254` |
| `owner_pool_ids` | `cluster_refs[]` | 必填；Network 隸屬的 Cluster 清單 |
| `ref.id` | `network_ref`（如 `network-100`） | 重複同步識別既有 Subnet |
| `ref.name` | Network 名稱 | 備援識別 |
| `ref.subnet_idx` | `1`（固定） | vsphere driver 固定回傳 1；vSphere Network 為單一 subnet |
| `ref.owner_ref` | 不寫入（undefined） | vsphere driver 不設定 owner_ref；cluster 歸屬由 pool_ref_ids 決定 |
| `ref.pool_ref_ids` | `cluster_refs[]` | 追蹤 Network 隸屬的所有 Cluster；透過 targetPoolRefIds 路徑寫入 |
| `ref.cloud_connection_id` | Connection ID | 隔離不同連線的 Subnet |

### 6.5 同步 Template

#### 6.5.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET | `{adapterApiUrl}/templates` | 取得 vSphere Template | 無 body | `count`、`records[].vm_ref`、`name`、`guest_id`、`cpu_count`、`memory_bytes`、`disk_total_bytes` |

#### 6.5.2 上下行範例

**上行 Request 範例：**

```http
GET {adapterApiUrl}/templates
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例：**

```json
{
  "count": 1,
  "records": [
    {
      "vm_ref": "vm-100",
      "name": "Ubuntu-22.04-template",
      "guest_os": "Red Hat Enterprise Linux 7 (64-bit)",
      "guest_id": "rhel8_64Guest",
      "cluster_ref": "domain-c8",
      "cluster_name": "PPMGT01",
      "host_ref": "host-1003",
      "host_name_runtime": "ppesxi014",
      "cpu_count": 2,
      "memory_bytes": 8589934592,
      "disk_total_bytes": 64424509440,
      "network_refs": [
        "network-28"
      ],
      "network_names": [
        "vSwitch_10.254.10.X"
      ],
    }
  ]
}
```

> `count`（top-level）= `records` 筆數，由 Adapter 自動帶出，HCM 不必自行 `len()`。

#### 6.5.3 掛載點輸出

| 標準輸出欄位（VM Catalog Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `template_id` | `vm_ref` | 必填；vSphere Template reference |
| `name` | `name` | 必填；Template 名稱 |
| `default_cpu` | `cpu_count` | 需對齊基礎單位 (Millicores) |
| `default_memory_bytes` | `memory_bytes` | 介接服務轉出的 **Bytes** |
| `default_disk_bytes` | `disk_total_bytes` | 原始單位即為 **Bytes** |

### 6.6 同步 VM 清單

#### 6.6.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET | `{adapterApiUrl}/vms` | 取得 vSphere VM inventory | 無 body | `count`、`records[].vm_ref`、`name`、`cluster_ref`、`power_state`、`cpu_count`、`memory_bytes`、`disk_total_bytes`、`primary_ip`、`nics`、`disks` |

#### 6.6.2 上下行範例

**上行 Request 範例：**

```http
GET {adapterApiUrl}/vms
Authorization: Bearer <masked>
Accept: application/json
```

**下行 Response 範例：**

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
      "cluster_ref": "domain-c1",
      "cluster_ref": "domain-c8",
      "cluster_name": "PPMGT01",
      "host_ref": "host-1006",
      "host_name_runtime": "ppesxi018",
      "cpu_count": 4,
      "memory_bytes": 8589934592,
      "disk_total_bytes": 64424509440,
      "primary_ip": "192.168.1.100",
      "network_refs": [
        "network-100"
      ],
      "network_names": [
        "vSwitch_192.168.1.X"
      ],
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

> `count`（top-level）= `records` 筆數，由 Adapter 自動帶出，HCM 不必自行 `len()`。

#### 6.6.3 掛載點輸出

| 標準輸出欄位（VM Inventory Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `provider_vm_id` | `records[].vm_ref` | 必填；作為 provider 端 VM 識別，後續追蹤使用 |
| `name` | `records[].name` | 必填；直接作為 VM 顯示名稱 |
| `status` | `records[].power_state` | 必填；需先轉成 HCM 標準狀態（如 `poweredOn` -> `running`） |
| `cpu` | `records[].cpu_count` | 需對齊基礎單位 (Millicores) |
| `ram` | `records[].memory_bytes` | 介接服務轉出的 **Bytes** |
| `disk` | `records[].disk_total_bytes` | 原始單位即為 **Bytes** |
| `ip` | `records[].primary_ip` | 主要 IP |
| `hostname` | `records[].name` 或 `host_name`（若有） | 無獨立 hostname 欄位時可回推名稱 |
| `nics` | `records[].nics` | 解析 network 名稱與 `ipv4s` |
| `disks` | `records[].disks` | 取各 disk 容量 |
| `tags` | vSphere custom attributes（若有） | 無值可留空 |
| `ref.id` | `vm_ref`（如 `vm-200`） | 重複同步識別既有 VM；避免重複建立 |
| `ref.name` | `name` | 備援識別 |
| `ref.cloud_connection_id` | Connection ID | 隔離不同連線的 VM |

#### 6.6.4 查詢單一 VM（GET /vms/{vm_ref}）

不帶 path param 的 `GET /vms` 列出全部；帶 `vm_ref`（VM 的 `_moId`，對應 §6.6.3 `vm_ref`）時改查單一 VM。此端點即 **VM 狀態追蹤（VM Status Result）** 的來源：建立（clone）、開機、關機後 HCM 可輪詢此端點取得最新 `power_state` 與 IP。

| 項目 | 說明 |
| --- | --- |
| Method | GET |
| URL | `{adapterApiUrl}/vms/{vm_ref}` |
| 上行 | 無 body，Header `Authorization: Bearer <masked>` |
| 下行 | `200 { count, records: [...] }`，`records` 含命中的 1 筆（`count == 1`）；欄位與單位同 §6.6.3；查無回 `404 { error: "vm_not_found", message }` |

下行刻意維持與 `GET /vms` 相同的 `{ count, records }` 包裝，HCM 解析邏輯不變。範本（template）的 moid 不會由本端點回傳（僅回 `config.template == False` 的 VM）。

### 6.7 取得 VM Metrics

對指定的多台 VM 一次取得即時運行指標（CPU / Memory 使用率、CPU MHz 用量、Memory MB 用量、Guest OS 各 mount point 的 disk 使用率）。HCM 用於 VM 詳情頁的即時指標、Project / System 維度的資源使用儀表板。

本 endpoint 為 vSphere-specific 擴充，**02 規範目前無對應標準掛載點**（§2.1 不會有對應列）；HCM 落地時依需要把 MB / MHz 換算成 Bytes / Millicores（單位換算見 §7）。

#### 6.7.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | POST | `{adapterApiUrl}/vms/metrics` | 批次取得指定 VM 即時 metrics | JSON body `{ "vm_refs": string[] }` | `count`、`not_found_count`、`records[]`（成功取得 metrics 的 VM）、`not_found[]`（vm_refs 中找不到對應 VM 的 ID） |

錯誤回應沿用 §6 章首通用 schema：`401`（token 問題）／`502 vcenter_unreachable`（vCenter 不可達）。

#### 6.7.2 上下行範例

**上行 Request 範例：**

```http
POST {adapterApiUrl}/vms/metrics
Authorization: Bearer <masked>
Content-Type: application/json

{
  "vm_refs": ["vm-178750", "vm-178751", "vm-9999"]
}
```

**下行 Response 範例：**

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
        },
        {
          "path": "/boot",
          "filesystem_type": "ext4",
          "capacity_bytes": 510873600,
          "free_bytes": 432705536,
          "used_bytes": 78168064,
          "used_pct": 15.30
        },
        {
          "path": "/boot/efi",
          "filesystem_type": "vfat",
          "capacity_bytes": 10446848,
          "free_bytes": 8421376,
          "used_bytes": 2025472,
          "used_pct": 19.39
        }
      ]
    }
  ],
  "not_found": ["vm-9999"]
}
```

即使所有 vm_refs 都找到，`not_found` 仍回 `[]`（schema 穩定，HCM 不必判斷欄位是否存在）。

> `count` = `records` 筆數（成功取得 metrics 的 VM 數）、`not_found_count` = `not_found` 筆數，由 Adapter 自動帶出，HCM 不必自行 `len()`。

#### 6.7.3 欄位語意

| 欄位 | 業務含義 | 備註 |
| --- | --- | --- |
| `vm_ref` | vSphere VM reference | 對應 §6.6 `vm_ref` |
| `instance_uuid` | vSphere `config.instanceUuid` | 跨 vCenter 唯一 |
| `name` | VM 名稱 |  |
| `power` | vSphere 原生 power state | `poweredOn` / `poweredOff` / `suspended` |
| `on` | `power == poweredOn` 且有 quickStats 才為 true | `true` / `false` |
| `tools_ok` | VMware Tools 安裝且可用（`summary.guest.toolsRunningStatus == guestToolsRunning`） | **`false` 時 `guest_disks` 為空**；`mem_usage_mb` / `mem_pct` 不受影響 |
| `cpu_pct` | VM CPU 使用率 | 百分比，四捨五入到小數點後 2 位 |
| `mem_pct` | VM memory 使用率（host quickStats 視角） | 百分比，2 位小數；= `mem_usage_mb / mem_total_mb * 100` |
| `cpu_mhz` | VM 當下 CPU 用量 | **單位 MHz**（vSphere 原生） |
| `total_mhz` | VM CPU 配額上限 | **單位 MHz** |
| `mem_usage_mb` | VM memory 用量 | **單位 MB**；來源 `vm.summary.quickStats.guestMemoryUsage`，**不需 VMware Tools 也有值** |
| `mem_total_mb` | VM 配置 memory 總量 | **單位 MB** |
| `guest_disks[]` | Guest OS 各 mount point 的 disk 使用 | 取自 VMware Tools；**`tools_ok: false` 時為空陣列** |
| `guest_disks[].path` | mount path | 例 `/`、`/boot` |
| `guest_disks[].filesystem_type` | filesystem 類型 | 例 `ext4`、`vfat` |
| `guest_disks[].capacity_bytes` | filesystem 容量 | **單位 Bytes** |
| `guest_disks[].free_bytes` | 剩餘可用 | **單位 Bytes** |
| `guest_disks[].used_bytes` | 已用 | **單位 Bytes** |
| `guest_disks[].used_pct` | 使用率 | 百分比，2 位小數 |

caveats：

- **單位不一致**：`cpu_mhz` / `total_mhz` 為 MHz、`mem_usage_mb` / `mem_total_mb` 為 MB、`guest_disks` 為 Bytes。違反 §7「持久層 Millicores / Bytes」基線；本節 spec 記錄 Adapter 實際回傳格式，HCM 端在落地時依需要換算。
- **`tools_ok: false` 影響範圍**：僅影響 `guest_disks`（無 tools 時為空陣列）。`cpu_*`、`mem_usage_mb`、`mem_pct`、`mem_total_mb`、`power`、`on` 等皆來自 vSphere quickStats / config，不受 VMware Tools 狀態影響。
- **`*_pct` 取捨**：所有百分比欄位由 Adapter 端取小數點後第 2 位四捨五入，HCM 端不必再處理。

#### 6.7.4 與其他章節關係

- 本 endpoint 為 vSphere-specific 擴充，02 規範未列為標準掛載點；§2.1 不會有對應列。後續若 02 規範擴出「VM Metrics 查詢」掛載點，再回頭補 §2 勾稽。
- 部分欄位概念與 §6.6 同步 VM 清單重疊（`vm_ref` / `name` / `power`），但 §6.6 是 inventory（VM 配置），§6.7 是 metrics（運行時即時值），兩節分工明確：靜態資料同步用 §6.6，動態指標用 §6.7。
- 單位換算（MB → Bytes / MHz → Millicores）參考 §7「單位換算與狀態映射」。

### 6.8 從 Template Clone VM（建立 VM）

由現有 template 非同步 clone 出新 VM（vCenter `CloneVM_Task`），移植自既驗證的 terraform placement / 網路 / Linux guest customization 流程。HCM 送出後立刻取得 `task_id`，再以 §6.10 `GET /tasks/{task_id}` 追蹤建立進度。對應 02 規範掛載點：建立 VM；對應標準輸出：Create VM Result。

> 通用「空白建立 VM」與其他 task 類型暫不支援，僅支援 clone-from-template（見 §8）。

#### 6.8.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | POST | `{adapterApiUrl}/cloneVM` | 從 template clone 出 VM（非同步） | JSON body（見 §6.8.3） | `task_id`、`state` |

placement / network 名稱查無或撞名歧義回 `400 clone_invalid_request`；其餘錯誤沿用 §6 章首通用 schema（`401` token 問題 / `500 internal_error` / `502 vcenter_unreachable`）。

#### 6.8.2 上下行範例

**上行 Request 範例：**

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

**下行 Response 範例（202）：**

```json
{ "task_id": "task-104", "state": "queued" }
```

caveats：

- **scripts 不進 body**：初始化 scripts（ssh key 注入）由 Adapter 部署層級環境變數控制（總開關 + template `guestId` 白名單兩道閘門），避免經 API 注入任意 shell。HCM 不送 scripts 欄位。
- **不先擋重名**：即使 `name` 撞名也先送出，由 §6.10 回 `state=error`（`DuplicateName`）。
- **錯誤分流**：`400 clone_invalid_request` **僅**用於 placement/network 名稱查無或撞名歧義（HCM 可改 body 修正）；送出階段的 vCenter fault、pyvmomi 解析失敗一律 `500 internal_error`；連線問題 `401 / 502`。

#### 6.8.3 上行欄位與掛載點輸入

| 欄位 | 必填 | 型別 | 預設 | 對應 Create VM Input / 說明 |
| --- | --- | --- | --- | --- |
| `template` | 是 | string | — | 來源 template VM 名稱（即 §6.5 `/templates` 回應的 `name`） |
| `datacenter` | 否 | string \| null | `null` | `null` 則由 cluster 沿 parent 鏈推導所屬 datacenter |
| `cluster` | 是 | string | — | 目的 cluster 名稱 → `resourcePool` |
| `folder` | 否 | string | `""` | 相對 datacenter `vmFolder` 的路徑；`""` = 根；需事先存在 |
| `datastore` | 是 | string | — | 目的 datastore 名稱 |
| `name` | 是 | string | — | 新 VM 名稱 |
| `cpu` | 否 | int | 沿用 template | vCPU 數 |
| `memory` | 否 | int | 沿用 template | 記憶體（**MB**，注意非 Bytes，見 §7） |
| `networks` | 否 | array | `[]` | 每張卡一筆；最終 NIC 數 = 清單長度 |
| `networks[].network_name` | 是（每筆） | string | — | port group 名稱，即 §6.4 `/networks` 回應的 `name` |
| `networks[].ipv4_address` | 是（每筆） | string | — | 固定 IP |
| `networks[].ipv4_netmask` | 是（每筆） | int | — | CIDR 位元數（如 `24`） |
| `ipv4_gateway` | 否 | string | — | 整台共用一個 gateway |
| `hostname` | 否 | string | — | guest hostname |
| `domain` | 否 | string | — | DNS 網域，與 `hostname` 合成 FQDN |
| `power_on` | 否 | bool | `true` | clone 後是否開機（開機才觸發 guest customization） |

**掛載點輸出（Create VM Result）：**

| 標準輸出欄位（Create VM Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `task_id` | `task_id` | 非同步建立的追蹤識別；以 §6.10 `GET /tasks/{task_id}` 輪詢 |
| `follow_up_required` | 固定 `true` | clone 為非同步 Task，必須後續追蹤 |
| `provider_vm_id` | `/tasks` `result.vm_ref` | 成功（`state=success`）後由 §6.10 取得新 VM 識別碼 |

### 6.9 VM 開機 / 關機

對指定 VM 執行電源操作。開機（`PowerOnVM_Task`）為**非同步**，回 `202` + task_id 後以 §6.10 追蹤；關機（`ShutdownGuest`）為**同步**送訊號、需 VMware Tools。path param `vm_ref` 為 **VM 識別碼**，僅接受 moref（同 §6.6）。對應 02 規範掛載點：VM 開機 / VM 關機；對應標準輸出：VM Power Result。

#### 6.9.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | POST | `{adapterApiUrl}/vms/{vm_ref}/powerOn` | VM 開機（非同步） | 無 body | `task_id`、`state` |
| 2 | POST | `{adapterApiUrl}/vms/{vm_ref}/shutdown` | VM 正常關機（同步） | 無 body | `vm_ref`、`power_state` |

vm_ref 查無回 `404 vm_not_found`；`shutdown` 時 VM 無 VMware Tools 回 `409 tools_unavailable`。`powerOn` 不先擋已開機，對已開機 VM 仍送出，`InvalidPowerState` 由 §6.10 回 `state=error`。

#### 6.9.2 上下行範例

**開機 — 下行 Response 範例（202）：**

```json
{ "task_id": "task-201", "state": "queued" }
```

**關機 — 下行 Response 範例（200）：**

```json
{ "vm_ref": "vm-62", "power_state": "poweredOn" }
```

> `ShutdownGuest` 為同步送訊號、無對應 Task，回應的 `power_state` 是訊號剛送出當下的狀態（可能仍 `poweredOn`）。**要確認是否真的關機完成，HCM 需自行輪詢 §6.6.4 `GET /vms/{vm_ref}`（看 `power_state`）或 §6.7 `/vms/metrics`（看 `power`），直到變成 `poweredOff`**。

#### 6.9.3 掛載點輸出

| 標準輸出欄位（VM Power Result） | Provider 欄位 | 重要備註 |
| --- | --- | --- |
| `provider_vm_id` | path `vm_ref` | 操作目標 VM 識別碼 |
| `accepted` | powerOn 回 `202`、shutdown 回 `200` 即代表受理 | powerOn 非同步、shutdown 同步 |
| `task_ref` | powerOn `task_id` | 僅 powerOn 有；以 §6.10 追蹤 |
| `current_status` | shutdown `power_state` | 訊號送出當下狀態；最終狀態需輪詢 §6.6.4 / §6.7 確認 |

### 6.10 查詢非同步 Task（clone / powerOn 進度）

查 §6.8 clone 或 §6.9 powerOn 送出的 `vim.Task` 即時狀態。`task_id` 即 task moref。對應 02 規範掛載點：VM 狀態追蹤（非同步操作進度）。

#### 6.10.1 API 清單

| 順序 | Method | URL | 用途 | 上行 | 下行取用欄位 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET | `{adapterApiUrl}/tasks/{task_id}` | 查詢非同步 task 進度 | 無 body | `task_id`、`state`、`progress`、`result`、`error` |

task_id 查無回 `404 task_not_found`。

#### 6.10.2 上下行範例

**下行 Response 範例：**

```json
// 進行中
{ "task_id": "task-104", "state": "running", "progress": 45 }

// 成功 —— result 帶新 VM 的 vm_ref 與 class type（電源 task 通常無 result）
{ "task_id": "task-104", "state": "success", "progress": 100,
  "result": { "vm_ref": "vm-106", "type": "VirtualMachine" } }

// 失敗（含重名）—— 由這裡回報，不在送出階段先擋
{ "task_id": "task-104", "state": "error",
  "error": { "type": "DuplicateName", "message": "folder 內已有名為 'ppdanova01' 的 VM" } }
```

#### 6.10.3 欄位語意

| 欄位 | 業務含義 | 備註 |
| --- | --- | --- |
| `task_id` | task 識別碼 | 同上行 |
| `state` | task 狀態 | `queued` / `running` / `success` / `error` |
| `progress` | 進度百分比 | running 時有值，完成後常為 `null` |
| `result` | 成功時的產出物件 | `{ vm_ref, type }`；`vm_ref` = 新 VM 識別碼（同 §6.6 `vm_ref`）；clone 才有，電源 task 通常無 |
| `error` | 失敗時的 fault | `{ type, message }` |

## 7. 單位換算與狀態映射

| 項目 | vSphere 單位 / 狀態 | HCM 表示 | 規則 |
| --- | --- | --- | --- |
| CPU | MHz / cpu_count | **Millicores** | Cluster CPU 依每 core MHz 換算；VM CPU 依 cpu_count 乘以 1000 |
| Memory | GiB / Bytes | **Bytes** | 同步回傳的 `memory_bytes` 原始 Bytes 直送；GiB 依二進位 ($1024^3$) 換算 |
| Memory（clone 輸入） | **MB** | — | §6.8 `/cloneVM` 的 `memory` 上行欄位為 **MB**（與同步回傳的 `memory_bytes` 不同），HCM 送出前換算 |
| Storage | GiB / Bytes | **Bytes** | 原始 Bytes 直送；GiB 依二進位 ($1024^3$) 換算 |
| Network name | `192.168.1.X` | CIDR | 推導為 `192.168.1.0/24` |
| Gateway | CIDR `.0/24` | gateway | 推導 `.254` |
| power_state | poweredOn | RUNNING / running | 執行中 |
| power_state | 其他 | STOPPED / stopped | 非 poweredOn 先視為停止 |

## 8. 限制與待確認

| 項目 | 說明 |
| --- | --- |
| vSphere 建立 VM | 透過 Adapter `/cloneVM` 由 template clone-from-template 建立（§6.8）；通用「空白建立 VM」與其他 task 類型仍未支援 |
| vSphere 開關機 | 支援 powerOn（非同步，§6.9）/ shutdown（同步、需 VMware Tools）；shutdown 為送訊號，須自行輪詢 §6.6.4 / §6.7 確認關機完成 |
| clone customization | guest customization / scriptText 須在真實 vCenter + 已開 `enable-custom-scripts` 的 template 上驗證；vcsim 不會真的套用 |
| Security Group | vSphere 目前不支援 HCM Security Group 同步 |
| Network CIDR | CIDR 目前可能由名稱推導，推導不到時需管理者補齊 |
| Storage total | 介接資料以 `total_storage_bytes` 為準；若來源無法完整計算 datastore capacity，需以介接服務可取得資料呈現 |

## 9. 附錄：vSphere Inventory 介接服務規格 (Integration SDK Specification)

vSphere 介接服務負責將 vCenter 原始的 SOAP 介面轉化為 HCM 易於處理的 JSON REST API。本章節定義 Adapter 介接服務的底層 SDK 邏輯與資料映射規格；API 上下行範例為單一事實來源，請見 §6.3–6.6。

### 9.1 連線生命週期與會話管理 (Connection & Session - SDK)

介接服務底層透過 `pyVmomi` 的 `SmartConnect` 與 vCenter 建立持久連線。

| 階段 | 實作邏輯 | 說明 |
|---|---|---|
| **身分認證** | **SOAP 帳密認證** | SDK 使用 `VCENTER_USER` 與 `VCENTER_PASSWORD` 向 vCenter 進行身分驗證。 |
| **初始化** | `SmartConnect(host, user, pwd, port, sslContext)` | 建立全域會話物件 (`ServiceInstance`)，作為所有檢索動作的入口。 |
| **安全性** | `ssl._create_unverified_context()` | 若 `VCENTER_INSECURE` 為 true，則忽略 SSL 憑證驗證（適用於測試環境）。 |
| **自動清理** | `atexit.register(Disconnect, si)` | 服務關閉時自動向 vCenter 登出並釋放 Session 資源。 |

### 9.2 資料檢索與映射規格 (Retrieval & Mapping - SDK Logic)

本節定義介接服務如何將 vSphere 原始物件屬性檢索並轉換為上述 API 欄位。

#### 9.2.1 檢索模式
為確保效能，採用 **ContainerView** 模式進行批次檢索：
- **指令**：`content.viewManager.CreateContainerView(rootFolder, [vim.Type], recursive=True)`。
- **目標**：`ClusterComputeResource` (資源池)、`Network` (網路)、`VirtualMachine` (VM/Template)。

#### 9.2.2 Cluster (資源池) 映射
- **關鍵邏輯**：
    - **Storage**：遍歷 `cluster.datastore` 成員，手動加總 `capacity`、`freeSpace`、`uncommitted`，並輸出實際使用資料。

| API 欄位 | SDK 屬性路徑 | 說明 |
|---|---|---|
| `cluster_ref` | `_moId` | vSphere 內部唯一識別碼 |
| `total_cpu_mhz` | `cluster.summary.totalCpu` | 叢集總 CPU 頻率 |
| `used_cpu_mhz` | `cluster.resourcePool.summary.quickStats.overallCpuUsage` | 需啟用 DRS 始可精確統計 |
| `total_memory_bytes` | `cluster.summary.totalMemory` | 原始記憶體 Bytes |
| `used_memory_bytes` | `cluster.resourcePool.summary.quickStats.guestMemoryUsage` | 介接服務轉為 Bytes (MiB * 1024^2) |
| `total_storage_bytes` | `cluster.datastore[].summary.capacity` 加總 | Datastore 總容量 Bytes |
| `free_storage_bytes` | `cluster.datastore[].summary.freeSpace` 加總 | Datastore 剩餘容量 Bytes |
| `used_storage_bytes` | `total_storage_bytes - free_storage_bytes` | Datastore 實際已使用容量 Bytes |
| `uncommitted_storage_bytes` | `cluster.datastore[].summary.uncommitted` 加總 | Thin provisioning 尚未實際寫入但已承諾容量 Bytes |
| `provisioned_storage_bytes` | `used_storage_bytes` + `uncommitted_storage_bytes` |  |

#### 9.2.3 Network (網路) 映射
- **關鍵邏輯**：
    - **叢集歸屬**：遍歷 `host` 參照並透過 `host.parent` 向上溯源至 `vim.ClusterComputeResource`。

| API 欄位 | SDK 屬性路徑 | 說明 |
|---|---|---|
| `network_ref` | `_moId` | 網路物件識別碼 |
| `vlan` | `config.defaultPortConfig.vlan.vlanId` | 僅分散式交換機支援 |

#### 9.2.4 VM & Template (虛擬機與範本) 映射
- **關鍵邏輯**：
    - **類型區分**：依據 `config.template` (Boolean) 分流至 `/templates` (True) 或 `/vms` (False)。
    - **IP 取得**：讀取 `guest.ipAddress` (需安裝 VMware Tools)。

| API 欄位 | SDK 屬性路徑 | 說明 |
|---|---|---|
| `vm_ref` | `_moId` | 虛擬機識別碼 |
| `memory_bytes` | `config.hardware.memoryMB` | 介接服務轉為 Bytes (MiB * 1024^2)；inventory 走 `config.hardware`，metrics 端才用 `summary.config` |
| `disk_total_bytes` | `config.device(VirtualDisk).capacityInBytes` | 總磁碟容量 Bytes (Fallback to capacityInKB) |
| `is_template` | `config.template` | **辨識關鍵**：True 為範本，False 為一般 VM |

### 9.3 業務約束與限制 (Constraints)

- **VMware Tools 依賴**：虛擬機的詳細 IP 資訊高度依賴於 Guest OS 內安裝的 VMware Tools。
- **DRS 依賴**：資源池的「已使用資源」指標需在 vCenter 啟用 DRS 才能精確統計。
- **儲存總量限制**：由於 vSphere 未提供 Cluster 級別的總儲存容量，同步結果為物理加總。
