## Why

所有功能開發完成後，需要將前後端部署到雲端平台，讓使用者可以透過公開網址存取，並確保生產環境的設定（CORS、環境變數、資料庫）正確運作。

## What Changes

- 設定 Vercel 部署前端（Next.js），連接 GitHub repo 並指定 `frontend/` 子目錄
- 設定 Railway 部署後端（ASP.NET Core），連接 GitHub repo 並指定 `backend/` 子目錄
- 在 Railway 建立 PostgreSQL 服務並連接後端
- 設定生產環境所有必要的環境變數
- 設定生產環境 CORS，允許 Vercel 網域存取後端 API
- 文件化所有環境變數清單

## Capabilities

### New Capabilities
- `vercel-frontend-deploy`: 前端持續部署流程設定
- `railway-backend-deploy`: 後端與資料庫部署設定

### Modified Capabilities
（無）

## Impact

- 需要 Vercel 帳號（免費）和 Railway 帳號（免費，$5/月額度）
- 後端 CORS 設定需加入 Vercel 生產網域
- 所有環境變數需在各平台設定（不 commit 到 repo）
- GitHub repo 需為 public 或授權各平台存取
