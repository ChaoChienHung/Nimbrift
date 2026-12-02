# Nimbrift 系統規格

## 目標與範圍

Nimbrift 目前是單機桌面／CLI 檔案傳輸工具。一次處理一項傳輸工作，使用 SSH 的 SFTP 子系統上傳或下載檔案與資料夾。尚未提供排程、續傳或分散式執行。設計目標、原則與擴充路徑見 [架構設計理由](../design/architecture-design.md)。

## 架構與依賴方向

```text
CLI (argparse) ───┐
                  ├─> TransferService ─> Transport protocol ─> SFTPTransport ─> SSH server
GUI (PySide6) ────┘          │
                            └─> Progress / cancellation / errors

GitHub Actions (macOS): tests ──pass──> build ──> Nimbrift.app artifact
```

`model.py` 定義不可變的 `Connection`、`Transfer` 與 `Progress` 資料。`service.py` 是介面共同呼叫的應用層入口，透過可注入的 transport factory 建立實作。`sftp.py` 是基礎設施 adapter，負責 SSH 認證、遠端路徑、逐檔傳輸與暫存檔。`cli.py` 與 `gui.py` 僅負責輸入、驗證後建立請求，以及回報結果。`main.py`、`desktop_app.py` 和 `__main__.py` 是薄入口，不包含傳輸邏輯。

## 傳輸資料流

1. CLI 或 GUI 收集連線與路徑，建立 `Connection` 和 `Transfer`。
2. `TransferService.run()` 建立 transport。
3. `SFTPTransport` 於連線前解析 `~/.ssh/config` 與跳板機設定（若指定 `-J` 或設定了 `ProxyJump`／`ProxyCommand`，則構建安全跳板通道），接著開啟 SSH 連線與 SFTP 子系統。
4. adapter 檢查來源類型，遞迴走訪目錄並逐檔處理；進度 callback 回傳目前檔案位元組數。
5. 目標旁先建立 `.part` 暫存檔；確認傳輸完成後改名。若取消或失敗，清除該暫存檔。
6. context manager 關閉 SFTP、SSH 與跳板通道；介面顯示成功、取消或錯誤。

下載檔案透過本地 `os.replace` 完成替換。上傳覆寫優先用 SFTP `posix_rename`；伺服器不支援時先將舊檔改名為備份，再將新檔改名。資料夾整體不是交易：前面已完成的檔案不會因後續失敗而回滾。

## 多層跳板機（ProxyJump / Bastion）

需要跳板機的情境見 [架構設計理由](../design/architecture-design.md#為何支援多層跳板機)；使用方式見 [使用指南](../guide/usage-guide.md#多層跳板機與內網叢集連線jump-host--proxyjump)。

### 解決方案與生命週期
- **透明解析**：連線前自動檢查本機 `~/.ssh/config`，解析目標主機別名、連接埠、`ProxyJump` 與 `ProxyCommand`。
- **鏈式通道構建**：將跳板序列轉換為標準 OpenSSH ProxyCommand（如 `ssh -J hop1 -W [target]:port hop2`），藉由 Paramiko 的 `ProxyCommand` 建立 socket channel，直通目標主機。
- **端對端加密**：跳板機僅作為 TCP 流量轉發媒介，目標主機的 SSH 認證與 SFTP 傳輸均直接在本地與目標端建立，跳板主機無法窺探傳輸內容或金鑰。
- **子程序釋放**：在 `SFTPTransport.__exit__` 中明確終止 ProxyCommand 子程序，避免背景遺留孤兒程序。

## GUI 執行緒模型

Qt 主執行緒只建立與更新視窗。`TransferWorker(QThread)` 執行阻塞的 SFTP 工作，透過 Qt Signal 將進度、成功、取消與錯誤送回 `MainWindow` 的 Slot。視窗只在工作執行緒結束後恢復開始按鈕；關閉視窗時先發送取消旗標，避免執行緒仍在工作時銷毀 UI。取消使用 `threading.Event`，在每次進度 callback 和每個檔案間檢查，屬於合作式取消。

## 安全與邊界

- 透過 Paramiko 載入已知主機，使用 `RejectPolicy` 拒絕未知主機金鑰。
- SSH agent、標準金鑰、指定私鑰或執行時密碼由 Paramiko 認證流程處理；專案不儲存密碼。
- 支援多跳跳板機通道（ProxyJump / ProxyCommand），傳輸使用端對端 SSH 加密，跳板主機無法取得傳輸明文；連線關閉時自動終止轉發子程序。
- 上傳的本地來源與下載的遠端來源拒絕符號連結；遠端目錄項目檢查 `.`、`..` 和路徑分隔符。
- 預設拒絕覆寫。暫存檔與逐檔改名降低不完整檔案暴露，但資料夾不是原子操作。
- GUI 進度只描述目前檔案；不同檔案的大小沒有先被掃描成總進度。

## 建置與發布邊界

`tests/` 在 GitHub Actions 的 macOS job 先執行；只有測試步驟成功才會進入打包步驟。PyInstaller 把 Python 執行環境與依賴凍結為 macOS `.app`，zip 由 Actions artifact 提供下載。artifact 並非已簽署／公證的正式發行版。完整套件與工具資訊見 [技術說明](../tech/technical-stack.md)；本地建置步驟見 [建置 macOS app 流程](../workflows/build-app-workflow.md)。
