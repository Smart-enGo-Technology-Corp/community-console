# community-console

Engo 管理中心平板 App 的公開下載頁（GitHub Pages）：<https://smart-engo-technology-corp.github.io/community-console/>

- APK 公開放在本 repo 的 **Releases**（比照 engo3-apk，只留最新 20 版）；附件檔名 `engo-console-vX.Y.Z_BUILD.apk`，說明最後附 `SHA-256`。
- `versions.json`（最新 20 版）是 Engo 後端的**唯一版本來源**：後端定期抓取，新版自動發佈並通知平板，平板直接從這裡的 Release 下載並驗 SHA-256。**寫入即發佈**，只由 App repo 的 `scripts/release_apk.sh` 在上傳成功後產生，不要手改。
- `latest.json` 給本頁顯示最新版用（同一支腳本產生）；`versions-dev.json` 只給測試環境後端讀。尚未發佈時這些檔不存在或為空，頁面顯示「尚未發佈第一版」。
- 這是公開 repo：說明裡不寫社區名稱、內網位址或設備識別資料。
