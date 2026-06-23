# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo 性質

本 repo 為 **純文件 repo**：HCM（Hybrid Cloud Management）Portal 的 System Design Document（SDD）。所有內容都是繁體中文 Markdown，沒有應用程式碼，因此 **沒有 build、lint、test 指令**。

圖表以 Mermaid code block 內嵌於 Markdown（`sequenceDiagram`、`flowchart` 為主），參考 `provider_plugins/00_Provider_Sequence_Diagrams.md`。

## 文件分層

文件依下列層次組織，編輯時必須遵守分層邊界：

```
功能畫面 / Event           (10_~18_*.md)
  → HCM Backend API        (03_HCM_Backend_API_Contract.md)
    → Provider Plugin 掛點  (02_Provider_Plugin_Model.md)
      → Provider 外部 API   (provider_plugins/*.md)
        → HCM 邏輯資料模型  (01_Business_Data_Dictionary.md)
```

**設計原則**：

- 功能文件（`10_`–`18_`）只描述業務主流程，**不寫死任何 Provider 差異**。
- Provider 差異一律集中在 `provider_plugins/` 對應檔。
- 業務名詞與欄位定義集中在 `01_Business_Data_Dictionary.md`，後續文件 **不重複定義**，需要時用相對連結引用。

編輯時依目的選擇正確的層次：

- 新增跨 provider 共用欄位 → 先改 `01_Business_Data_Dictionary.md`，其他文件再引用。
- 新增 Plugin 能力 → 先改 `02_Provider_Plugin_Model.md`（掛載點總表 + 標準輸入/輸出），再到各 `provider_plugins/` 補實作差異。
- 新增 Frontend↔Backend endpoint → 在 `03_HCM_Backend_API_Contract.md` 表格新增列，並標示是否進入 Provider Plugin 掛點（或 `無`）。

## Provider 文件勾稽契約

每份 `provider_plugins/*.md` 必須能勾稽回 `02_Provider_Plugin_Model.md`。文件前段需放「共同規範勾稽」章節，至少包含兩張表（格式見 `02` §3.1）：

1. **掛載點對照表** — `02 規範掛載點` 欄需逐字使用 `02` §3 總表中的名稱；`標準輸入`、`標準輸出` 需使用 `02` §4 定義的名稱（例如 `Connection Auth Input`、`Pool Sync Result`、`Create VM Input`）。
2. **標準輸入/輸出落地表** — 把 `02` §4 標準欄位映射到該 provider 的實際欄位/概念；不適用需明確標 `不適用` 並寫原因。

此外每份 provider 文件還需包含：

- **Provider 能力矩陣**（格式見 `02` §7）
- **外部 API 上下行摘要**（格式見 `02` §5）
- **欄位轉換表**（格式見 `02` §6）
- **功能畫面差異索引**（格式見 `02` §8）

新增 provider 時依 `README.md`「寫新的 Provider 文件」章節順序。

## 跨文件強規範

### 資源單位（`01_Business_Data_Dictionary.md` §4）

這是最容易出錯的部分：

| 資源 | 持久層 / API 傳輸 | UI 呈現 |
|---|---|---|
| CPU | **Millicores**（1 vCPU = 1000 millicores） | vCPU / Core |
| Memory | **Bytes** | GB / GiB |
| Disk | **Bytes** | TB / GB |

- API 回傳 **不換算**，直接回原始 Millicores / Bytes，由前端換算。
- Provider 同步時必須將原生單位轉成 Millicores / Bytes 後才存入。
- vSphere CPU 特殊：由 `total_cpu_mhz / cpu_mhz_per_core` 換算成 millicores。

### Pool 容量欄位命名

固定使用 `*_capacity_*`、`*_allocatable_*`、`*_committed_*`、`*_used_*` 四種前綴，搭配 `_millicores` 或 `_bytes` 後綴。UI 提供兩種視角：

- 佔額視角：`*_committed_* / *_allocatable_*`
- 使用量視角：`*_used_* / *_capacity_*`

CPU / Memory 的 committed 來源受 Cloud 的 `committed_calculation_scope` 設定影響；Disk 預設加總全部 VM（關機不釋放）。

### 敏感資訊遮罩（`02` §9）

文件範例中下列資料一律寫成 `<masked>`：password、token、secret access key、refresh token、private key。endpoint 可用範例 domain 或 `https://provider.example.com`。

### Provider 命名

固定使用 `AWS`、`VCD`、`Harvester`、`vSphere`，與 `02` 掛載點與能力矩陣的命名一致；不要引入縮寫變體（例如不要寫 `VMware Cloud Director` 縮成 `vCD`，正式名稱統一）。

### 角色名稱

`admin`、`project_manager`、`viewer`、`project viewer`，定義於 `00_System_Overview.md` §2 與 `01_Business_Data_Dictionary.md` §3。功能文件直接使用這些名稱，不要造變體。

## 編輯風格

- 全部使用繁體中文（zh-TW），語氣偏技術、精簡，比照既有檔案。
- 大量使用表格組織內容，少用條列散文。
- 引用其他文件用相對連結（例：`[03_HCM_Backend_API_Contract.md](./03_HCM_Backend_API_Contract.md)`），格式比照 `README.md`。
- 切勿在多份文件中重複同一份定義；若需要該定義，連結回 `01_Business_Data_Dictionary.md` 或 `02_Provider_Plugin_Model.md`。
