# AGENTS

Nimbrift（Python 3.10+、Paramiko、PySide6 Essentials、PyInstaller）的根指引與**全 repo 不可退化契約**。術語、專案結構、日常工作流程，以及唯一完整的文件分工表在 [README.md](README.md)；`docs/` 分類與功能導覽在 [docs/README.md](docs/README.md)。

## Related

- `README.md`：術語、Repository Map、日常工作流與文件分工表。
- `docs/`：規格、契約、流程、指南與技術現況；從 `docs/README.md` 進入。
- `skills/`：可攜任務流程（目前沒有）；依下方「文件與 Skills」的方式檢查。

## 指令（Commands）

先跑最小相關檢查；交接或跨模組修改前跑完整測試：

```bash
python -m unittest tests.test_transfer -v       # 單一模組（另有 test_cli、test_gui、test_jump_host）
QT_QPA_PLATFORM=offscreen python -m unittest discover -s tests -v   # 完整測試（CI 同款）
python scripts/build_app.py                     # macOS：先測試再打包 dist/Nimbrift.app
```

## 邊界（Boundaries）

### 一律（Always）

- **先從索引進入（無條件）**：任何非瑣碎任務開始前，先做「文件與 Skills」的兩步（`docs/README.md` 路由、`skills/` 觸發條件），並讀 `README.md`（術語、Repository Map、文件分工）。接手工作時讀 `HANDOFF.md` 並核對 `git status --short`。
- 修改傳輸核心、CLI 或 GUI 前讀 [docs/specs/system-spec.md](docs/specs/system-spec.md)，維持既有分層。
- 編輯任何文件時讀前後文，避免矛盾、重複或局部補丁。
- 交付前檢查 diff、相關測試與使用者可見行為；回報已驗證與未驗證的部分（目前測試不連真實 SSH 主機）。
- 進行中狀態改變或工作結束時更新 `HANDOFF.md`（目標 ≤ 2,000 tokens，硬上限 6 KiB UTF-8）；不要複製 `TODO.md` 的待辦。

### 先詢問（Ask first）

- 新增依賴、刪除資料、推送或發布（除非任務已授權）。
- 契約不明確，或修正會跨越分層形成大型重構時：先回報已驗證的事實與最小可行方案，再詢問缺少的決定。

### 絕不（Never）

- 提交密碼、私鑰、token 或任何憑證；不要把密碼寫進設定檔或命令列參數。
- 提交 `dist/`、`build/`、虛擬環境等建置輸出，或手動修改它們。
- 把 `TODO.md` 或 `REVIEW.md` 中未指派的項目當成要接續的進行中工作。
- 讓 CLI 或 GUI 直接呼叫 Paramiko，或讓傳輸核心依賴 Qt。

## 文件與 Skills（Documentation & Skills）

本文件不放「任務 → 文件」的路由：路由集中在一處，才能持續增加而不讓本文件膨脹。沒有 Agent 會自動載入這兩個資料夾，所以任何非瑣碎任務開始前：

1. **`docs/`**：讀 `docs/README.md`，並打開它為這個任務指向的每份文件。新增路由時改 `docs/README.md`，不改本文件。
2. **`skills/`**：本 repo 目前沒有。新增後用 `grep -H '^description:' skills/*/SKILL.md` 列出觸發條件；描述中的 `Use when ...` 符合任務時，完整讀該 `SKILL.md` 並照做。

本 repo 專屬流程放 `docs/workflows/`；可攜、自足的流程放 `skills/`（放置規則見 `docs/README.md`）。

## 全 repo 不可退化契約（Repo-wide non-regression invariants）

- **單一傳輸核心**：CLI 與 GUI 都透過 `TransferService` 執行傳輸；`nimbrift/sftp.py` 是唯一直接使用 Paramiko 的 adapter。
- **安全預設**：使用 `RejectPolicy` 拒絕未知主機金鑰；預設不覆寫；不跟隨符號連結；不儲存密碼。
- **傳輸完整性**：寫入 `.part` 暫存檔後才改名；取消或失敗時清除暫存檔；跳板機 ProxyCommand 子程序在連線關閉時終止。
- **GUI 執行緒**：阻塞工作只在 `TransferWorker(QThread)` 執行，透過 Signal/Slot 回報；主執行緒只更新視窗。
- **最小工具鏈與產出物**：CLI 只需 Paramiko；GUI 與打包依賴放在 `gui`／`build` extras。建置輸出留在 `.gitignore`。
- **CI 閘門**：GitHub Actions 必須先通過 `tests/` 才打包 app。

## 工程紀律與追蹤（Engineering discipline & tracking）

- **把重複錯誤變成可執行的約束**：重現反覆出現的 bug 或審查發現，盡可能收緊模組邊界，並加上針對性的自動測試；只有無法可靠檢查的判斷才寫成文字規則。
- **文件分工（Documentation ownership）**：`README.md` 的文件分工是唯一完整的分工表；其他地方用一句話連結。路由改變時更新 `docs/README.md`，資料夾職責改變時才更新 `README.md` 的專案結構。
