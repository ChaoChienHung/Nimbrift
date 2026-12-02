# Nimbrift

Nimbrift 是一個透過 SSH/SFTP 傳輸檔案的工具。macOS 使用者可以下載並雙擊 `Nimbrift.app` 開啟 GUI；開發者也可以使用 CLI 執行上傳、下載或 shell 自動化。兩種介面共用同一套傳輸核心。

![Nimbrift GUI 預覽](docs/gui-preview.png)

**本地 GUI 程式位置：`dist/Nimbrift.app`。** 在 Finder 打開專案的 `dist/` 資料夾，雙擊 `Nimbrift.app` 即可啟動。`dist/` 是建置輸出，已被 Git 忽略，因此不會出現在 GitHub 的 Code 檔案列表；GitHub 版本請從下方的 Actions artifact 下載。

## 目前狀態

目前版本為 **0.1.0**，支援檔案與資料夾上傳／下載、單檔進度、取消、SSH 金鑰或密碼登入、主機金鑰驗證、單跳／多跳跳板機（ProxyJump），以及明確的覆寫控制。GUI 使用 PySide6 製作，macOS `.app` 由 PyInstaller 打包。

`tests/` 涵蓋傳輸核心、CLI、GUI 與跳板機設定的基本行為。本地已成功建置並啟動 macOS app；尚未用實際 SSH 伺服器驗證端到端傳輸。遠端目錄瀏覽、續傳、同步與工作佇列等後續項目記在 [TODO.md](TODO.md)。

## 快速開始（Quick start）

### 直接使用 macOS GUI

1. 到 [GitHub Actions 的桌面建置頁面](https://github.com/ChaoChienHung/Nimbrift/actions/workflows/desktop.yml)，打開最近一次**成功**的執行。
2. 在該次執行的 **Artifacts** 下載 `Nimbrift-macOS-arm64`，解壓縮後雙擊 `Nimbrift.app`。這個版本提供給 Apple silicon Mac，不需要另外安裝 Python。
3. 若 macOS 提示程式未經公證，可在 Finder 對 app 按右鍵並選 **Open**，依系統提示確認。CI 產生的 app 目前沒有 Apple Developer ID 簽署或公證。

### 從原始碼安裝

需要 **Python 3.10+**。只使用 CLI 時安裝基本依賴；要從原始碼執行 GUI，安裝 `gui` extra：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[gui]'
```

Windows 的虛擬環境啟用指令為 `.venv\Scripts\activate`。CLI 只需 `python -m pip install -e .`。安裝後可使用 `nimbrift gui` 或 `nimbrift-gui`；也能在專案根目錄執行 `python desktop_app.py`。根目錄的 `main.py` 是 CLI 入口；`desktop_app.py` 是 GUI 打包入口，雙擊成品時會直接開啟視窗。

連線前請先確認 SSH 登入與主機金鑰；GUI 操作、CLI 參數與跳板機設定見 [使用指南](docs/guide/usage-guide.md)。

## 專案術語（Terminology）

- **Transfer service**：`nimbrift/service.py` 的 `TransferService`，CLI 與 GUI 共同呼叫的傳輸入口。
- **Transport**：`service.py` 定義的傳輸 protocol；`SFTPTransport`（`nimbrift/sftp.py`）是目前唯一的實作，也是唯一直接使用 Paramiko 的 adapter。
- **Jump host（跳板機，ProxyJump）**：抵達內網目標主機前經過的一或多台 SSH 主機；由 `-J`、GUI 欄位或 `~/.ssh/config` 指定。
- **`.part` 暫存檔**：傳輸中寫在目標旁的暫存檔，完成後改名，取消或失敗時清除。
- **Actions artifact**：GitHub Actions 測試通過後產生的 `Nimbrift-macOS-arm64` zip，不是已簽署／公證的正式發行版。

## 專案結構（Repository Map）

```text
Nimbrift/
├── nimbrift/                  # 套件：model、service、sftp adapter、cli、gui
├── main.py                    # CLI 薄入口
├── desktop_app.py             # GUI 打包入口（雙擊 app 直接開啟視窗）
├── scripts/                   # 打包、圖示繪製與 app smoke test 腳本
├── tests/                     # unittest 測試（假 transport，不連真實主機）
├── docs/                      # specs/、design/、tech/、guide/、workflows/ 與 GUI 預覽圖
│   └── README.md              # docs/ 分類、放置規則與功能導覽
├── .github/workflows/         # macOS 測試與 app 建置 CI
├── pyproject.toml             # 套件定義、依賴與 extras（gui、build）
├── AGENTS.md                  # Agent 指引與全 repo 不可退化契約
├── HANDOFF.md                 # 最近停點
├── TODO.md                    # 未完成與長期待辦
├── REVIEW.md                  # 已完成、待人工驗收的工作
└── README.md                  # 專案入口
```

## 日常工作流程（Everyday workflow）

1. 修改 `nimbrift/` 中對應的層（介面、service 或 adapter；分層見 [系統規格](docs/specs/system-spec.md)）。
2. 執行測試。
3. 需要確認 app 時，在 macOS 本地打包並啟動 `dist/Nimbrift.app`。

### 常用指令（Common commands）

```bash
python -m unittest discover -s tests -v   # 執行全部測試
python main.py --help                     # 從原始碼執行 CLI
python desktop_app.py                     # 從原始碼開啟 GUI
python scripts/build_app.py               # 先測試，再打包 macOS app
```

完整打包步驟見 [建置 macOS app 流程](docs/workflows/build-app-workflow.md)。

## 持續整合建置（Deploy）

- 目標：GitHub Actions 的 `Nimbrift-macOS-arm64` artifact（Apple silicon macOS）。
- 觸發：每次 push、pull request 或手動觸發 [`.github/workflows/desktop.yml`](.github/workflows/desktop.yml)；先執行 `tests/`，通過後才建立新的 `.app` artifact。
- 這是持續整合建置，尚未自動建立 GitHub Release，也沒有簽署與公證。CI 細節見 [技術說明](docs/tech/technical-stack.md#測試與建置流程)。

## 文件分工（Documentation ownership）

這是全 repo 唯一完整的文件分工表；其他文件只用一句話指向這裡，不另寫一份。`docs/` 內部的分類與放置規則見 [docs/README.md](docs/README.md)。

- **專案與文件入口**
  - `README.md`：共用的專案入口，包含快速開始、術語、結構、日常工作流程與本分工表。
  - [docs/README.md](docs/README.md)：`docs/` 分類、放置規則與功能導覽。

- **Agent 指引與詳細文件**
  - [AGENTS.md](AGENTS.md)：Agent 必要指引、全 repo 不可退化契約與文件入口。
  - [docs/specs/system-spec.md](docs/specs/system-spec.md)：架構、傳輸資料流、跳板機通道、GUI 執行緒模型與安全邊界。
  - [docs/design/architecture-design.md](docs/design/architecture-design.md)：設計原則、跳板機支援的理由與擴充路徑。
  - [docs/tech/technical-stack.md](docs/tech/technical-stack.md)：依賴套件、標準函式庫用法、套件邊界與 CI 建置流程。
  - [docs/guide/usage-guide.md](docs/guide/usage-guide.md)：連線準備、GUI 與 CLI 操作、跳板機設定。
  - [docs/workflows/build-app-workflow.md](docs/workflows/build-app-workflow.md)：本地測試並打包 macOS app。

- **工作追蹤**
  - [HANDOFF.md](HANDOFF.md)：最近停點。
  - [TODO.md](TODO.md)：未完成與長期待辦。
  - [REVIEW.md](REVIEW.md)：已完成、待人工驗收的工作。
