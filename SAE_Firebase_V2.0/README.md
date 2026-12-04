# SAE 案件通報系統 V2.0（Firebase 雲端版）

兩個獨立入口：`A/`（普通人員）與 `B/`（高層）。共用 Firebase Authentication、Cloud Firestore、選配 Cloud Storage。GitHub Pages 只託管公開前端，案件資料不得提交至 GitHub。

## 1. Firebase 設定
1. 到 https://console.firebase.google.com/ 建立獨立 SAE 專案，不要覆蓋其他系統既有的規則。
2. Project settings（專案設定）→ 新增 Web 應用程式，複製 Web SDK `firebaseConfig` 欄位到 `assets/firebase-config.js`。不得填入服務帳戶 JSON、私鑰、管理員密碼。
3. Authentication → Sign-in method → Email/Password 啟用。Authentication → Settings → Authorized domains 增加 `ken990616.github.io`。如使用其他網域，改成該網域。
4. Firestore Database → 建立原生模式預設資料庫，採正式/鎖定模式；Rules 頁貼上 `firestore.rules` 全文並發布。
5. Authentication → Users → Add user。逐個建立普通人員及高層帳號，複製每個 UID。Firestore → 建立 `users` 集合，每個文件 ID 使用完整 UID。三個欄位：`name`（string，顯示名稱，非空）、`role`（string，`A` 或 `B`）、`enabled`（boolean，`true`）。登入不設公開註冊，角色只由管理者在 Firebase 控制台設定。停權將 enabled 改 false；必要時也停用 Auth 帳號。
6. （可選）Storage → 建立 bucket，需要 Blaze 計費方案。貼上 `storage.rules` 並發布，允許 Storage 規則使用 Firestore 查詢所需的 IAM 權限。附件下載採驗證後 getBlob；需依 Firebase 文件設定 bucket CORS，範例 `cors.json`：
   `gcloud storage buckets update gs://你的實際bucket --cors-file=cors.json`
   未啟用 Storage 可先使用 HTTPS 證據連結；若附件上傳失敗，案件仍保存並可再次上傳。請確認檔案 MIME 與 CORS。
7. 規則也可以透過 Firebase CLI 發布：在此資料夾執行 `firebase login`，再 `firebase deploy --project YOUR_PROJECT_ID --only firestore:rules`；若 Storage 已啟用，再執行 `firebase deploy --project YOUR_PROJECT_ID --only storage`。不要對其他既有專案覆蓋規則。

## 2. GitHub Pages
1. 開啟 https://github.com/new ，建立 `sae-incident-system` 新儲存庫（免費 GitHub Pages 通常需公開儲存庫）。不要上傳案件資料或私密憑證。
2. 解壓專案包，把所有檔案及資料夾放在儲存庫根目錄。確認包含 `.nojekyll`（隱藏檔案）。可使用 GitHub Upload files 或 Git CLI：
   ```sh
   git init -b main
   git add .
   git commit -m "SAE cloud V2.0"
   git remote add origin https://github.com/ken990616/sae-incident-system.git
   git push -u origin main
   ```
   上述 git init/push 方式假設新儲存庫為空。若已有 README，請先 clone 後複製檔案再 commit/push。
3. Settings → Pages → Deploy from a branch → main / (root) → Save。等待 GitHub Pages 顯示正式網址。
4. 預期入口（尚未部署）：`https://ken990616.github.io/sae-incident-system/A/` 與 `/B/`。

## 3. 驗收清單
- 使用兩個不同 A 帳號及一個 B 帳號測試登入；A 登入 B 應拒絕。將 enabled=false，驗證資料請求拒絕。
- 手機 A 提交三種類別各一件；電腦 B 即時顯示。另一 A 不可讀取其他人的案件，即使知道 ID。檢查 Firestore Rules Playground/Emulator。
- B 指定優先級/負責人、待審議、補件、公開決議；A 能收到案件狀態更新，原始通報不得改寫。
- B 新增內部備註，A 不可從 API 讀取 notes；附件權限同樣確認。實際測試上傳與下載、跨裝置同步及斷線行為。
- 以匿名未登入請求驗證 cases/users/notes/audit/storage 均拒絕，A 不得更改角色文件或案件處理欄位。

## 4. 本版的取捨與限制
- 帳號採管理者預建 Email/Password；不提供匿名或撤回功能，這些規格尚未確認。A 可補件，不可覆寫原文。
- 案件使用分類前綴加 UUID，避免多裝置同時送出碰撞，非連續流水號。證據預設選填，連結需 HTTPS。日期時間以使用者裝置填入的值儲存；系統時間顯示台北時區。
- 通知中心為案件狀態更新列表，無推播、未讀狀態或 Discord 通知。匯出為 JSON。沒有線上會議室。
- 高層操作日誌由網站在同一批次新增，且一般客戶端不能刪除，但高層可透過直接 API 更新案件而繞過日誌，故不屬於不可規避的完整安全稽核。高層同時修改以最後寫入為準，正式上線前宜加入交易、版本衝突處理及伺服器端稽核。附件上傳與 metadata 寫入非原子交易，可能留下孤立檔案，需要管理者維護清理。
- 檔案上傳/下載規則不等同惡意程式掃描；勿開啟不明附件。檔案儲存可能產生費用。
- 舊原型 localStorage 資料未自動遷移。Firebase 尚未實際開通、規則未部署、真實雲端端到端測試未完成，不能視為正式上線版本。
