# Richard Ledger V1.0

## Windows 免費部署（GitHub Pages）
1. 解壓縮 ZIP。登入 https://github.com/ ，沒有帳號就免費註冊。
2. 點右上角 + → New repository，名稱 richard-ledger，選 Public，建立 repository。公開的是程式碼，不是帳本；不要上傳備份或 CSV。
3. 在 repository 選 Add file → Upload files（空 repository 可點 uploading an existing file）。將 index.html、app.js、sw.js、manifest.json、icon192.png、icon512.png 六個檔案直接上傳到根目錄，不要包在子資料夾。Commit changes。
4. Settings → Pages → Build and deployment → Source 選 Deploy from a branch，Branch 選 main、/(root)，Save。等待部署完成，Pages 顯示 Visit site。網址通常為 https://你的帳號.github.io/richard-ledger/ 。免費方案與介面可能變動。
5. iPhone 用 Safari 開啟該 HTTPS 網址，分享 → 加入主畫面（若有「以網頁 App 開啟」請啟用）→ 加入。從主畫面圖示開啟，之後以此圖示記帳，不要混用 Safari 或其他瀏覽器的帳本。
6. 首次保持連線，重新開啟一次，確認可操作。開啟飛航模式後關閉再開啟 APP，測試離線記帳、重新開啟後資料仍在。

## 驗收
先用虛構資料：新增收入 1000、支出 450、自訂分類驗車；月報應顯示結餘 550。測試編輯、刪除、搜尋、分類改名/停用、年度及自訂期間報表。匯出加密備份，測試錯誤密碼不能還原、正確密碼可還原，再刪除測試資料。不要使用真實資料直到驗收完成。

## 備份與移轉
設定 → 輸入至少12字元的強密碼 → 匯出 AES-256 加密備份。確認檔案確實存入「檔案」App，並另存 Windows 電腦（可透過 USB 隨身碟或本地網路傳輸）。不要把密碼與備份放在一起。加密採 Web Crypto AES-256-GCM、PBKDF2-SHA256 600000 次、隨機 salt 與 IV。忘記密碼無法還原。CSV 未加密，僅供分析。
新手機以相同網址加入主畫面，開啟後選設定 → 選擇備份檔 → 輸入密碼 → 還原帳本。還原會取代全部現有資料，先備份新帳本。核對筆數及金額後才清除舊手機。

## 限制
本機資料可能被 iOS 清除；沒有原生 Face ID、背景備份提醒或雲端同步。備份需手動執行。不要同時開多個視窗編輯；目前以單一 IndexedDB 狀態保存，並非多視窗並行設計。資料量受裝置容量限制。公開託管程式更新可能影響安全，請保護 GitHub 帳號並啟用雙重驗證。更新程式時保留同一網址，先備份，並修改 sw.js 的 CACHE 版本。尚未經 iPhone 實機測試或安全稽核。不要直接雙擊 HTML 當正式 APP 使用；需 HTTPS 或 localhost。
