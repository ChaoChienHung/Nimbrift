# Nimbrift 架構設計理由

本文說明架構為何這樣切分、跳板機支援為何存在，以及未來擴充應走的方向。實際架構、資料流與安全邊界見 [系統規格](../specs/system-spec.md)；套件與工具見 [技術說明](../tech/technical-stack.md)。

## 設計目標

讓 CLI 與 GUI 兩種介面行為一致、傳輸失敗有可預期的結果，並保留擴充其他傳輸 adapter、同步計畫與工作佇列的邊界。

## 主要設計原則

| 原則 | 在程式中的做法 | 效益 |
| --- | --- | --- |
| 關注點分離與單一職責 | UI、應用服務、SFTP adapter 各自處理不同工作 | 修改 GUI 不必重寫傳輸協定 |
| 依賴反轉 | `TransferService` 只要求 `Transport` protocol，工廠可注入 | 測試可用假 transport，未來可新增 adapter |
| 單一真實來源 | CLI 與 GUI 都呼叫同一個 service | 避免兩套傳輸規則逐漸分歧 |
| 明確狀態與資料 | `dataclass(frozen=True)` 表達請求，`Direction` enum 限制方向 | 邊界資料容易驗證與測試 |
| 安全預設 | `RejectPolicy`、預設不覆寫、不跟隨符號連結 | 減少意外信任主機或改寫資料 |
| 資源生命週期 | transport context manager 關閉 SSH/SFTP；GUI 等工作執行緒結束後再收尾 | 連線與視窗狀態可預期 |
| 漸進式擴充 | 傳輸 adapter 與未來的同步／佇列層分開 | 避免把未來功能堆進 UI 或協定層 |

## 為何支援多層跳板機

校園運算叢集或私有雲內部主機（如 `xlogin`）常位於嚴格防火牆內，不具公網 IP，外部訪問必須先經由一層或多層跳板主機（如 `stujump` -> `stu` -> `xlogin`）。若工具不具備跳板轉發能力，使用者必須手動多層 SSH 並在跳板機中繼暫存檔案，傳輸效率低且操作繁瑣。因此 Nimbrift 在 adapter 內建跳板通道，實作方式見 [系統規格的跳板機章節](../specs/system-spec.md#多層跳板機proxyjump--bastion)。

## 擴充路徑

若加入同步，先在 service 上方建立 **計畫層**：比較兩端目錄，產生可預覽的傳輸清單，再交給現有 service 執行。若加入重試與續傳，需要定義錯誤類型、部分檔案狀態與 job manifest。若加入多工作佇列，新增 job manager 控制併發、取消與持久化；不要在 GUI 或 SFTP adapter 中維護全域工作狀態。新增傳輸方式時實作 `Transport` protocol，並透過工廠切換。
