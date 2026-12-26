# Docs（文件導覽）

本頁依用途整理 `docs/`，並把各功能導向起始文件。術語、資料夾職責與各根目錄檔案負責什麼，見根目錄 [README.md](../README.md)（文件分工）。本頁不是逐檔索引。

## 依任務查找（Find by task）

- 修改傳輸核心、CLI 或 GUI 前：讀 [specs/system-spec.md](specs/system-spec.md)。
- 想知道為何如此分層、或規劃同步／續傳／佇列等擴充：讀 [design/architecture-design.md](design/architecture-design.md)。
- 新增或升級依賴、調整 CI：讀 [tech/technical-stack.md](tech/technical-stack.md)。
- 改動行為、介面或流程後：同步更新受影響的文件（見下方維護方式）。

## 功能導覽（Feature navigation）

| 功能／範圍 | 主要資料夾 | 起始文件 |
| --- | --- | --- |
| 傳輸核心與 SFTP adapter | `nimbrift/` | `specs/system-spec.md`、`tech/technical-stack.md` |
| 跳板機（ProxyJump） | `nimbrift/sftp.py` | `specs/system-spec.md`、`guide/usage-guide.md` |
| CLI 與 GUI 操作 | `nimbrift/cli.py`、`nimbrift/gui.py` | `guide/usage-guide.md` |
| 測試、打包與 CI | `tests/`、`scripts/`、`.github/workflows/` | `workflows/build-app-workflow.md`、`tech/technical-stack.md` |

## 文件分類與放置規則（Classification & placement rules）

`docs/` 依文件回答的問題與是否必須遵守來分類，不依作者或讀者分類。只建立有內容的資料夾；目前未使用 `rules/`、`templates/`、`agents/`、`miscellaneous/`，需要時再依下表建立。

| 資料夾 | 回答什麼 | 約束力 | 本 repo 內容 |
| --- | --- | --- | --- |
| `specs/` | 系統精確如何運作：架構、資料流、行為 | 描述性；具權威 | 系統規格 |
| `rules/` | 什麼不可退化、交付前要驗證什麼 | 必須遵守 | （尚無；全 repo 契約在 `AGENTS.md`） |
| `workflows/` | 一項 repo 任務如何依序完成 | 依步驟執行 | 建置 macOS app |
| `guide/` | 判斷用知識：使用方式、維護與排錯 | 依判斷套用 | 使用指南 |
| `templates/` | repo 內使用的填寫範本 | 選用 | （尚無） |
| `design/` | 為何這樣設計：原則、取捨、演進 | 解釋性；非約束 | 架構設計理由 |
| `tech/` | 使用哪些技術、目前如何實作 | 描述性 | 技術說明 |
| `agents/` | 可攜的 Agent 護欄、Eval、工作流、失敗紀錄 | 依檔案 | （尚未採用） |
| `local/` | 只留在這台電腦的私人筆記與草稿 | 不約束；不進 Git，正式文件不連到這裡 | — |

放置規則：

- **流程 vs 知識 vs 條件**：固定的端到端步驟放 `workflows/`；判斷原則與操作說明放 `guide/`；結果必須滿足的條件放 `specs/` 或 `rules/`。流程與指南連結規格，不複製規格。
- **規格 vs 規則**：定義只放 `specs/`；規則只寫什麼不可退化，細節連回規格章節。
- **需求 vs 由來**：需求放 `rules/` 或 `guide/`；由來放 `design/`，雙向連結。
- **圖片資產**：`gui-preview.png` 留在 `docs/` 根目錄，由根 `README.md` 引用；移動時需同步更新引用。

## 維護方式（Maintenance）

- 只更新實際受影響的文件，不維護逐檔索引；一個事實只有一個家，其他地方用連結。
- 分類或導覽改變時更新本頁；資料夾職責改變時才更新根 `README.md` 的專案結構。
- 檔名使用 kebab-case 並帶分類後綴（`README.md` 除外）：`-spec.md`、`-rules.md`、`-workflow.md`、`-guide.md`、`-templates.md`、`-design.md`；`tech/` 不加後綴。
