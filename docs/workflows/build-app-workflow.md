# 建置 macOS app 流程

在本機執行測試並打包 `Nimbrift.app`。CI 中的同一流程與工具細節見 [技術說明的測試與建置流程](../tech/technical-stack.md#測試與建置流程)。

## 步驟

1. 在 **macOS** 上建立並啟用虛擬環境（見 [README 的快速開始](../../README.md#快速開始quick-start)），安裝 build extra：

   ```bash
   python -m pip install -e '.[build]'
   ```

2. 執行建置腳本：

   ```bash
   python scripts/build_app.py
   ```

   腳本會先執行 `python -m unittest discover -s tests -v`；只有全部通過才呼叫 PyInstaller。`--skip-tests` 只供 CI 中已通過測試步驟的後續建置使用。

3. 完成後在 Finder 打開 `dist/`，雙擊 `dist/Nimbrift.app` 啟動。

建置輸出（`dist/`、`build/`）與虛擬環境已列入 `.gitignore`，不會提交到 Git。
