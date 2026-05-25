# Privacy Policy — Static Site

這個資料夾包含 AntiGravity AI Remote Control 的隱私權政策，
設計為**獨立的 GitHub Pages 靜態網站**。

## 內容

| 檔案 | 用途 |
|------|------|
| `index.md` | 英文版隱私權政策（預設首頁） |
| `zh-tw/index.md` | 繁體中文版 |
| `_config.yml` | Jekyll 設定（GitHub Pages 自動處理） |

## 部署到 GitHub Pages 的步驟

### 方法 A：獨立 Repo（推薦，最乾淨）

1. 在 GitHub 建立 **public** repo，例如 `antigravity-privacy`
2. 把這個資料夾的內容（**不含資料夾本身**）推到 repo 根目錄：
   ```powershell
   cd privacy-policy
   git init
   git add .
   git commit -m "Initial privacy policy"
   git branch -M main
   git remote add origin https://github.com/<your-user>/antigravity-privacy.git
   git push -u origin main
   ```
3. 進 repo 的 **Settings → Pages**
4. **Source** 選 `Deploy from a branch`
5. **Branch** 選 `main` / `(root)` → Save
6. 等 1–2 分鐘，網址會在頁面頂端顯示：
   ```
   https://<your-user>.github.io/antigravity-privacy/
   ```
7. **這個 URL 就是 Microsoft Store 上架時要填的 Privacy Policy URL**

### 方法 B：主 repo 的子資料夾（共用一個 repo）

1. 確認主 repo 是 public
2. **Settings → Pages → Source** 選 `Deploy from a branch`
3. **Branch** 選 `main`，**folder** 選 `/privacy-policy`
4. URL 會是：
   ```
   https://<your-user>.github.io/<main-repo-name>/privacy-policy/
   ```

> ⚠️ 主 repo 若是 private，無法用免費 GitHub Pages 發佈，請改用方法 A。

## 上架前檢查

- [ ] URL 可從外部瀏覽器（含手機）正常開啟
- [ ] 英文版內容完整、聯絡 email 正確
- [ ] 繁中版的「English version」連結可運作
- [ ] 將 URL 填入 Partner Center → Product → Properties → Privacy policy URL
- [ ] 將同一 URL 填入 App 內「關於」對話框（之後 Step 2 做英文 UI 時加）

## 未來修改注意事項

每次更新政策內容時：
1. 修改 `index.md` 與 `zh-tw/index.md`
2. 同步更新「Effective date」與「Last updated」
3. 在 App 內加 in-app 通知（GDPR 要求重大變更須通知使用者）
