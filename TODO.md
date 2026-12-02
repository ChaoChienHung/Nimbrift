# TODO

## 任務規則（Task rules）

- 每個核取方塊一項任務，寫明結果與驗收條件。
- 只在影響實作時記錄範圍與依賴。
- 長期構想留在這裡，直到被接受、否決或完成；已完成待驗收的工作移到 `REVIEW.md`。

## 任務分類（Task classification）

- `P0..P4` 表示重要性與影響，不是實作成本。原本「下一版」的項目標為 P1／P2，「長期方向」標為 P3。
- `Agent-friendly`：規則與驗收明確，可少量確認後交辦。
- `Author-driven`：取決於作者的判斷、方向、帳號或基礎設施決定。

## Agent-friendly

### 下一版

- [ ] P1 加入連線設定檔，儲存主機、使用者、連接埠及金鑰路徑；密碼交由系統金鑰圈管理。
  - **Acceptance:** CLI 與 GUI 可讀取同一份設定檔；密碼不寫入任何專案或設定檔。
- [ ] P1 傳輸前顯示檔案清單與預估總大小，提供整體進度。
  - **Acceptance:** 資料夾傳輸的 GUI 進度條反映整批總進度，而非僅目前檔案。
- [ ] P2 檢測伺服器對原子覆寫的支援程度，提供明確的相容策略。
  - **Context:** 目前上傳覆寫優先用 `posix_rename`，不支援時退回備份改名（見 `docs/specs/system-spec.md`）。
- [ ] P2 加入可選的重試與續傳，明確區分可重試與不可重試的錯誤。
- [ ] P2 GUI 增加遠端目錄瀏覽器與多工作佇列。

### 長期方向

- [ ] P3 加入單向同步：先比較來源與目標，再預覽傳輸計畫。
  - **Scope:** 依 `docs/design/architecture-design.md` 的擴充路徑，在 service 上方建立計畫層。
- [ ] P3 為大型目錄加入可恢復的 job manifest、並行限制與傳輸歷史。

## Author-driven

- [ ] P1 加入真實 SSH/SFTP 測試主機的端到端測試，覆蓋認證、主機金鑰與網路中斷。
  - **Decision needed:** 使用哪一台測試主機或容器，以及 CI 是否能取得連線。
- [ ] P2 為 macOS app 加入正式簽署與公證流程。
  - **Decision needed:** Apple Developer ID 帳號與 CI 中的憑證管理方式。
- [ ] P3 將傳輸核心打包成可供其他 Python 程式使用的穩定 API。
  - **Decision needed:** 公開哪些型別與函式、版本相容承諾。
