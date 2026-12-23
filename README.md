# community-console

Engo 管理中心平板 App 的公開下載頁（GitHub Pages）：<https://smart-engo-technology-corp.github.io/community-console/>

- APK 公開放在本 repo 的 **Releases**（比照 engo3-apk，只留最新 20 版）；附件檔名 `engo-console-vX.Y.Z_BUILD.apk`，說明最後附 `SHA-256`。
- `latest.json` 是最新版本號、說明、下載網址與 SHA-256，由 App repo 的 `scripts/release_apk.sh` 發版時產生並推上來；頁面只讀這個檔，不呼叫任何 API。
- 已安裝的平板經 Engo 後端得知「目前發佈版」後，直接從這裡的 Release 下載並驗 SHA-256 自動更新。
- 這是公開 repo：說明裡不寫社區名稱、內網位址或設備識別資料。
