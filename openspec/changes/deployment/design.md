## Context

Monorepo 結構（`frontend/`、`backend/`）需要分別部署到 Vercel 和 Railway。兩個平台都支援從 GitHub 自動部署，push 到 main branch 即觸發重新部署。

## Goals / Non-Goals

**Goals:**
- Vercel 自動部署前端，偵測 `frontend/` 子目錄
- Railway 自動部署後端，偵測 `backend/` 子目錄
- Railway PostgreSQL 連接後端
- 生產環境 CORS 正確設定
- 所有環境變數文件化

**Non-Goals:**
- CI/CD pipeline（GitHub Actions）
- 多環境部署（staging、production）
- 自定義網域（先用平台預設網域）
- 容器化（Docker）

## Decisions

### 1. Vercel 子目錄設定

在 Vercel 專案設定中將 Root Directory 設為 `frontend/`。Vercel 會只看這個目錄的 `package.json` 和 Next.js 設定。

### 2. Railway 子目錄設定

在 Railway 服務設定中將 Root Directory 設為 `backend/src/oysterSkyWorld.WebApi`。Railway 會在此目錄找到 `.csproj` 並自動 build。

### 3. 環境變數管理

各平台分別設定，不使用共享的 `.env` 檔案。環境變數清單記錄於 `docs/env-variables.md`（只列名稱，不記錄值）。

### 4. 生產環境 CORS

後端 `appsettings.json` 加入 `AllowedOrigins` 設定，Railway 環境變數設為 Vercel 部署網址（例如 `https://oysterskyworld.vercel.app`）。

## Risks / Trade-offs

- **Railway 冷啟動**（免費方案閒置後休眠）→ 首次請求約等待 10-30 秒，個人使用可接受
- **Vercel 免費方案限制**（每月 100GB 流量）→ 個人使用遠低於限制
- **環境變數設定錯誤**→ 部署後立即測試 health check，確認前後端連線正常
