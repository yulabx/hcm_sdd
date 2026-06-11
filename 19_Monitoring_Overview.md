# 19 Monitoring Overview (監控總覽)

## 1. 功能目的

Monitoring Overview 提供一個**客製化的監控視圖**，讓使用者把關注的 VM 收進自訂「監控群組」（概念近似股票自選清單），並以群組為單位檢視其 CPU、Memory、Disk 使用率的**加總**。

與 Resource Overview 依「Cloud → Site → Pool」固定階層瀏覽不同，Monitoring Overview 由使用者自行決定群組組成，跨 Pool 聚合同一專案內的多台 VM，方便日常營運盯關鍵主機。

群組屬於使用者疊加層，與 Provider 同步流程解耦：VM 由 Provider Plugin 同步或建立，群組只記錄成員 VM 的識別，因此 VM 重新同步不會影響群組設定。本功能不負責建立 VM、Project、System 或 Allocation。

每個群組**固定隸屬一個 Project**，作為可見範圍與成員資格的界線（見第 2、3 章）。

## 2. 使用者與權限

群組以 Project 為單位授權；判斷依使用者所屬 Project（`users.projectIds`）。

| 角色 | 可執行動作 | 說明 |
| --- | --- | --- |
| admin | 檢視全部群組、建立/編輯/刪除任一專案群組、加退 VM | 建立時需指定群組所屬 Project |
| project_manager | 檢視所屬專案群組、在所屬專案建立/編輯/刪除群組、加退 VM | 僅限 `projectIds` 內的專案 |
| project_viewer | 僅檢視所屬專案群組 | 唯讀，不可建立、編輯或加退 VM |

權限規則：

- **檢視**：`group.project_id` ∈ 使用者 `projectIds`（admin 視為全部）。
- **編輯**（改名、換色、刪除、加退 VM）：群組所屬專案的任一 project_manager 與 admin 皆可，採**專案共用**；project_viewer 不可。
- **建立**：admin 或 project_manager；project_viewer 不提供建立入口。

## 3. 前置資料與業務規則

| 前置資料 | 用途 | 來源 |
| --- | --- | --- |
| Project | 群組歸屬與授權單位 | Project Dimension |
| VM Inventory | 群組成員與使用率來源 | VM Management / Provider Plugin 同步 |
| VM 使用率欄位 | 計算使用率分子與分母 | HCM VM 規格與（未來）即時用量 |

主要業務規則：

- 一個群組**只能屬於一個 Project**；群組成員只能是同一 Project 的 VM。跨專案無法組成同一群組。
- VM 對群組為**多對多**：一台 VM 可加入多個（同專案）群組。
- 成員資格儲存於群組文件（`monitor-groups.vm_ids`），不寫回 VM；VM 同步不影響群組。
- 加入 VM 一律由 VM Management 端以**多選後批次加入**完成；總覽與群組詳細頁不提供加入入口。
- 群組顏色於建立時由系統色盤輪流指派，使用者可於群組卡換色。

### 使用率計算（分子 / 分母）

每台 VM 的單軸使用率 = `used`（分子）/ `cap`（分母）：

| 軸 | 分母 `cap`（配置量） | 分子 `used`（即時用量） |
| --- | --- | --- |
| CPU | `vcpu_millicores` | `cpu_used_millicores` |
| Memory | `ram_bytes` | `mem_used_bytes` |
| Disk | `disk_bytes` | `disk_used_bytes` |

- 群組單軸使用率 = `Σ(各成員 used) / Σ(各成員 cap)`，即先加總分子與分母再相除。
- 分子（即時用量）為**未來資料**：目前 VM Inventory 尚無即時用量欄位，分子暫以配置量代入（`used = cap`），畫面以「配置量」標示；待 Provider 同步補入 `*_used_*` 欄位後自動切換為「即時」，UI 不需變更。
- 資料來源標示：群組卡與詳細頁顯示「配置量 / 即時」徽章，標明目前分子來源。

## 4. 畫面與 Event 規格

### 4.1 Monitoring Overview 主畫面

#### 畫面目的

列出目前使用者可見的監控群組；每個群組以一張卡片呈現加總使用率，並作為進入群組詳細頁的入口。

```text
┌────────────────────────────────────────────────────────────┐
│ 監控總覽                                       [+ 新增群組]  │
├────────────────────────────────────────────────────────────┤
│ [群組數 N]            [監控中 VM M]                          │
├──────────────────────────────┬─────────────────────────────┤
│ ● 電發核心   [EIN] 8 VM·6 run │ ● DR 機房  [EIN] 4 VM·4 run │
│   ◔ CPU   ◔ MEM   ◔ DISK      │   ◔ CPU   ◔ MEM   ◔ DISK    │
│        查看 8 台 VM ›          │        查看 4 台 VM ›        │
└──────────────────────────────┴─────────────────────────────┘
```

**畫面資料**

| 資料 | 用途 | 來源 |
| --- | --- | --- |
| 可見群組清單 | 依使用者專案過濾後的群組 | `monitor-groups`，依 `project_id` 過濾 |
| 群組加總使用率 | 卡片三軸圓環 | 成員 VM 的 used / cap 加總 |
| KPI（群組數、監控中 VM 數） | 總覽指標 | 可見群組與其 `vm_ids` |
| 可建立專案清單 | 建立群組時指定 Project | admin：全部 Project；project_manager：所屬 Project |

**Event**

| UI 元件 | Event | 業務動作 | 異動/查詢資料 | HCM Backend API | 畫面結果 |
| --- | --- | --- | --- | --- | --- |
| 新增群組 | 點擊 | 開啟建立列 | — | 無額外 API | 顯示名稱輸入與專案選擇 |
| 建立群組 | 送出 | 建立群組於指定 Project | 新增 `monitor-groups` | `POST /api/monitor-groups` | 群組卡出現於清單 |
| 群組卡 | 點擊 | 進入群組詳細頁 | 讀取群組與成員 VM | 無額外 API | 切換至 `monitor-group` 路由 |

> project_viewer 不顯示「新增群組」入口；無可見群組時顯示唯讀提示。

### 4.2 群組卡 (Group Card)

#### 畫面目的

呈現單一群組的加總使用率與基本資訊，並提供管理動作入口（限可編輯者）。

```text
┌──────────────────────────────────────┐
│ ● 電發核心        [配置量]        ⋯  │
│ [EIN] 8 VM · 6 運行中                 │
├──────────────────────────────────────┤
│     ◔ 62%      ◔ 58%      ◔ 40%       │
│      CPU         MEM        DISK       │
├──────────────────────────────────────┤
│            查看 8 台 VM ›              │
└──────────────────────────────────────┘
```

**畫面資料**

| 資料 | 用途 | 來源 |
| --- | --- | --- |
| 群組名稱、顏色 | 識別與視覺分群 | `monitor-groups.name`、`color` |
| 所屬專案 | 標示群組歸屬 | `monitor-groups.project_id` → Project name |
| VM 數 / 運行中數 | 群組規模摘要 | 成員 VM 與其 status |
| 三軸加總圓環 | 群組使用率 | 成員 VM used / cap 加總 |
| 資料來源徽章 | 標示分子來源（配置量 / 即時） | 成員 VM 是否含 `*_used_*` |

**Event**

| UI 元件 | Event | 業務動作 | 異動/查詢資料 | HCM Backend API | 畫面結果 |
| --- | --- | --- | --- | --- | --- |
| ⋯ 選單 | 點擊 | 開啟管理選單（限可編輯者） | — | 無額外 API | 顯示換色 / 改名 / 刪除 |
| 改名 | 送出 | 更新群組名稱 | 更新 `monitor-groups.name` | `PUT /api/monitor-groups/:id` | 卡片名稱更新 |
| 換色 | 點擊 | 更新群組顏色 | 更新 `monitor-groups.color` | `PUT /api/monitor-groups/:id` | 卡片顏色更新 |
| 刪除 | 確認 | 刪除群組 | 刪除 `monitor-groups` | `DELETE /api/monitor-groups/:id` | 卡片自清單移除 |

> ⋯ 選單僅對該專案的 project_manager 與 admin 顯示。

### 4.3 群組詳細頁 (Group Detail)

#### 畫面目的

由群組卡點入，顯示群組加總與**群組內每台 VM 的使用率**，以一排圓環呈現、名稱精簡顯示。

```text
┌────────────────────────────────────────────────────────────┐
│ ‹ 返回總覽   ● 電發核心  [EIN]  8 VM · 6 運行中   [配置量]   │
├────────────────────────────────────────────────────────────┤
│        ◔ 62% CPU        ◔ 58% MEM        ◔ 40% DISK         │
├────────────────────────────────────────────────────────────┤
│ 群組內 VM 使用率                                            │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐         │
│ │ ● ein-web-01 │ │ ● ein-web-02 │ │ ● ein-db-01  │         │
│ │ ◔  ◔  ◔      │ │ ◔  ◔  ◔      │ │ ◔  ◔  ◔      │         │
│ └──────────────┘ └──────────────┘ └──────────────┘         │
└────────────────────────────────────────────────────────────┘
```

**畫面資料**

| 資料 | 用途 | 來源 |
| --- | --- | --- |
| 群組加總圓環 | 群組整體使用率 | 成員 VM used / cap 加總 |
| 成員 VM 卡（名稱 + 三軸圓環） | 個別 VM 使用率 | 各成員 VM 的 used / cap |

**Event**

| UI 元件 | Event | 業務動作 | 異動/查詢資料 | HCM Backend API | 畫面結果 |
| --- | --- | --- | --- | --- | --- |
| 返回總覽 | 點擊 | 回到 Monitoring Overview | — | 無額外 API | 切換至 `monitor` 路由 |
| 成員圓環 | 顯示 | 呈現各 VM 使用率 | 讀取 VM `*_used_*`、配置量欄位 | `GET /api/vms` | 圓環顯示百分比 |

> 直接以 URL 進入不可見專案的群組時，視為找不到群組。

### 4.4 VM 端批次加入群組

#### 畫面目的

於 VM Management 的 VM 清單以**多選 + 批次**方式，將選定 VM 一次加入某個（同專案）群組。此為唯一的加入入口。

```text
┌────────────────────────────────────────────────────────────┐
│ ☑ 已選 3 台   [+ 加入群組 ▾]   清除選取                     │
│   └─ 選擇群組 · 電發專案                                    │
│      ● 電發核心                                            │
│      ● DR 機房                                             │
│      [ 輸入名稱後 Enter 新增… ]                            │
├──┬─────────────┬────────┬───────┬──────────────────────────┤
│☑ │ 名稱        │ 狀態   │ 規格  │ 監控群組                 │
│☑ │ ein-web-01  │ running│ 4C/8G │ ● 電發核心 ×             │
│☐ │ ein-web-02  │ running│ 4C/8G │ —                        │
└──┴─────────────┴────────┴───────┴──────────────────────────┘
```

**畫面資料**

| 資料 | 用途 | 來源 |
| --- | --- | --- |
| 勾選的 VM | 批次加入的對象 | 使用者選取 |
| 選取 VM 所屬專案 | 決定可加入的群組範圍 | 選取 VM 的 `tags.project_id` |
| 可加入群組清單 | 同專案且使用者可編輯的群組 | `monitor-groups`，依專案與權限過濾 |
| 群組晶片 | 顯示該 VM 目前所屬群組 | `monitor-groups.vm_ids` |

**Event**

| UI 元件 | Event | 業務動作 | 異動/查詢資料 | HCM Backend API | 畫面結果 |
| --- | --- | --- | --- | --- | --- |
| 列勾選框 | 點擊 | 選取 / 取消 VM | — | 無額外 API | 出現批次列 |
| 加入群組 → 群組 | 點擊 | 將選取 VM 加入該群組 | 更新 `monitor-groups.vm_ids` | `PUT /api/monitor-groups/:id` | 晶片即時顯示、Toast 提示 |
| 加入群組 → 新增 | 送出 | 於選取專案建立群組並加入 | 新增 `monitor-groups` 後更新 `vm_ids` | `POST` 後 `PUT /api/monitor-groups/:id` | 建立並完成加入 |
| 群組晶片 × | 點擊 | 將 VM 移出該群組 | 更新 `monitor-groups.vm_ids` | `PUT /api/monitor-groups/:id` | 晶片移除 |

主要規則：

- 勾選框、批次列與晶片 × 僅對 admin 與 project_manager 顯示；project_viewer 不提供。
- 選取 VM **跨多個專案**時，顯示警示且不提供加入（群組為單一專案）。
- 批次加入只收與群組同專案的 VM；非同專案者於後端聚合時略過。

## 5. 主要業務流程

### 5.1 建立群組

1. admin 或 project_manager 於 Monitoring Overview 點「新增群組」。
2. 輸入名稱並選擇所屬 Project（單一可管理專案時自動帶入）。
3. 系統建立群組（`POST /api/monitor-groups`），指派預設顏色與空成員。

### 5.2 加入 / 移出 VM

1. 於 VM Management 勾選一台或多台同專案 VM。
2. 由批次列「加入群組」選擇目標群組，或輸入名稱新增群組並加入。
3. 系統將 VM 識別寫入 `monitor-groups.vm_ids`（`PUT`）。移出則由晶片 × 反向更新。

### 5.3 檢視群組使用率

1. 於 Monitoring Overview 檢視各群組卡的加總圓環。
2. 點群組卡進入詳細頁，檢視群組加總與各成員 VM 使用率。

### 5.4 管理群組

- 群組所屬專案的 project_manager 或 admin 可改名、換色、刪除（`PUT` / `DELETE`）。

## 6. 資料模型

群組儲存於泛用文件集合 `monitor-groups`：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | string | 群組識別（例 `mg-xxxx`） |
| `project_id` | string | 所屬 Project；決定可見範圍與成員資格 |
| `name` | string | 顯示名稱 |
| `color` | string | 卡片 / 晶片顏色，建立時由色盤指派 |
| `icon` | string? | 選用圖示 |
| `order` | number? | 顯示排序 |
| `vm_ids` | string[] | 成員 VM 識別（多對多） |

成員資格集中於群組文件，VM 文件不新增群組欄位，避免 Provider 同步覆寫。

## 7. 狀態與資料異動

| 動作 | 異動資料 | 說明 |
| --- | --- | --- |
| 建立群組 | 新增 `monitor-groups` | 指定 `project_id`、`name`，成員為空 |
| 改名 / 換色 | 更新 `monitor-groups` | 更新 `name` / `color` |
| 加入 / 移出 VM | 更新 `monitor-groups.vm_ids` | 多對多成員調整，後端略過非同專案 VM |
| 刪除群組 | 刪除 `monitor-groups` | 自清單移除，不影響 VM |

## 8. 與其他功能的資料流

| 來源功能 | 流入 Monitoring Overview 的資料 | 用途 |
| --- | --- | --- |
| Project Dimension | Project 清單與授權 | 群組歸屬、可見範圍、建立可選專案 |
| VM Management / Provider Plugin | VM Inventory、規格、（未來）即時用量 | 群組成員與使用率計算 |
| User and Role | 使用者角色與 `projectIds` | 檢視 / 編輯 / 建立權限判斷 |

| Monitoring Overview 產出資料 | 流向功能 | 用途 |
| --- | --- | --- |
| 監控群組與成員 | VM Management | VM 清單顯示所屬群組晶片 |

## 9. 待確認事項

| 項目 | 說明 |
| --- | --- |
| 即時用量來源 | `cpu_used_millicores` / `mem_used_bytes` / `disk_used_bytes` 的同步管線尚未實作；目前分子以配置量代入 |
| 群組擁有者 | 目前採專案共用編輯；是否需記錄建立者並限制為個人自選清單，待確認 |
| 跨專案群組 | 為支撐專案權限，目前不支援跨專案群組；若有跨專案監控需求需另定義 |
| 使用率門檻 | 圓環顏色門檻（如 70% / 85%）沿用既有容量視覺規則；是否需群組層級告警，待確認 |
