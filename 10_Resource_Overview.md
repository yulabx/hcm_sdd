# 10 Resource Overview (資源總覽)

## 1. 功能目的

本功能為 HCM 的首頁儀表板，提供管理員全系統的容量統計與資源分布概況。透過圖表呈現 Pool Capacity、Pool Allocatable、Committed 與 Used，協助管理員判斷是否需要擴充雲端資源或調整可配置上限。

## 2. 使用者與權限

| 角色 | 操作權限 | 說明 |
|---|---|---|
| admin | 全系統檢視 | 可看見所有 Cloud、Site、Pool 的容量統計 |
| viewer | 全系統檢視 | 同 admin |
| project 角色 | 無權限 | 此頁面通常不對一般專案使用者開放，專案視角請看 11 |

## 3. 畫面與 Event 規格

### 3.1 資源熱點統計 (Dashboard)

```text
+-----------------------------------------------------------------------+
| 資源總覽                                        [佔額] [使用量] [重整資料 ↻] |
+-----------------------------------------------------------------------+
| [ 全系統 CPU ]          [ 全系統 Memory ]        [ 全系統 Disk ]        |
|    75% 使用中              60% 使用中              40% 使用中           |
|  (450/600 Cores)        (1.2/2.0 TB)            (40/100 TB)           |
+-----------------------------------------------------------------------+
| 雲端分布概況：                                                          |
| Provider    Pool 數    VM 數     CPU (分子/總量)    Mem (分子/總量)       |
| Harvester   2          45       120 / 200         400 / 800 GB        |
| AWS         1          12       10 / -            40 / -              |
+-----------------------------------------------------------------------+
```

**畫面資料**

| 資料 | 用途 | 來源 |
|---|---|---|
| 全系統統計 | 顯示加總後的資源百分比 | `pools` collection 加總計算 |
| Provider 分布 | 依雲端類型拆分顯示 | `pools` 依 `cloud` 分群加總 |
| 資源視角切換 | 切換容量圖表語意：佔額或使用量 | 前端全域狀態，預設佔額 |
| 容量百分比 | 依目前資源視角呈現分子佔分母比率 | 佔額：`pool_committed / pool_allocatable`；使用量：`pool_used / pool_capacity` |

## 4. 主要業務資料異動流程

### 4.1 容量計算邏輯
1.  **Capacity 基準容量**：來自 provider 實體或可管理基準容量，例如 node allocatable、cluster total、VDC limit。
2.  **Pool Allocatable 可配置上限**：Pool 最多可配置出去的容量，可等於 Capacity，也可由 overcommit / provider policy / HCM policy 得出。
3.  **佔額視角 (Committed)**：分子使用 `*_committed_*`，分母使用 `*_allocatable_*`；此為預設視角，用於查看 Pool 可配置容量已被平台認定占掉多少。有明確平台佔額的 provider 直接使用同步回報值，例如 VCD 與 Harvester；其餘 provider 可由 VM requested 加總。CPU / Memory 依 Cloud `committed_calculation_scope` 決定全部 VM 或僅開機 VM，Disk 預設加總全部 VM disk requested。
4.  **使用量視角 (Used)**：分子使用 `*_used_*`，分母使用 `*_capacity_*`；用於查看 provider / monitoring 回報的實際消耗量。
   - Harvester Storage：佔額視角使用 `storageScheduled / ((storageMaximum - storageReserved) * over-provisioning)`；使用量視角使用 `(storageMaximum - storageAvailable) / storageMaximum`，對齊 Harvester Capacity Used。
5.  **視覺呈現**：百分比文字保留真實值；若分子超過分母，bar 視覺寬度 capped 在 100%，並以警示色呈現。
6.  **公有雲特殊性**：AWS 等公有雲 VPC 通常不提供 Capacity 容量，畫面上可顯示為 `N/A`，或使用 HCM 管理者設定的 Pool Allocatable 呈現可申請容量。
