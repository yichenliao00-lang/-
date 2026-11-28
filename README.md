# 景美天龍一對一招生官網

React、Vite 與 Tailwind CSS 製作的招生網站。GitHub Pages 部署由 GitHub Actions 自動建置。

## 發布到 GitHub Pages

1. 將整個專案資料夾（包含 `.github`、`.gitattributes`、`pnpm-lock.yaml` 和 `public`）上傳到 GitHub repository，並使用 `main` 分支。
2. 在 repository 開啟 **Settings → Pages**，將 **Build and deployment → Source** 設為 **GitHub Actions**。
3. 推送到 `main` 後，開啟 **Actions** 確認 `Deploy website to GitHub Pages` 執行成功。網站網址會顯示在 Pages 部署紀錄及 **Settings → Pages**。

工作流程會安裝鎖定版本的依賴、建置網站並發布 `dist`。建置會使用相對資源路徑，支援 `https://<帳號>.github.io/<repository>/` 這類專案網站；Git LFS 圖片也會在建置時一併取回。

## 本機預覽

需要 Node.js 22 和 pnpm 10：

```bash
pnpm install --frozen-lockfile
pnpm dev
```

正式建置可用 `pnpm build`，本機預覽建置結果可用 `pnpm preview`。
