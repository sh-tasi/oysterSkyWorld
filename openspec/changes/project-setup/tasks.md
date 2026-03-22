## 1. Monorepo 根目錄設定

- [ ] 1.1 建立根目錄 `.gitignore`（含 Node.js、.NET、`.env` 相關忽略規則）
- [ ] 1.2 建立根目錄 `README.md`（含專案介紹和本機啟動說明）

## 2. 後端專案初始化

- [ ] 2.1 建立 `backend/` 目錄，初始化 ASP.NET Core Web API 專案（`oysterSkyWorld.WebApi`）
- [ ] 2.2 建立 `oysterSkyWorld.Domain` 類別庫專案
- [ ] 2.3 建立 `oysterSkyWorld.Application` 類別庫專案
- [ ] 2.4 建立 `oysterSkyWorld.Infrastructure` 類別庫專案
- [ ] 2.5 設定各專案間的 ProjectReference（WebApi → Application → Domain，Infrastructure → Application）
- [ ] 2.6 在 `WebApi` 加入 DI 設定（`builder.Services` 組裝各層 service）

## 3. 資料庫設定

- [ ] 3.1 安裝 `Npgsql.EntityFrameworkCore.PostgreSQL` 套件至 Infrastructure
- [ ] 3.2 建立 `AppDbContext`，設定 PostgreSQL 連線字串讀取自 `appsettings.Development.json`
- [ ] 3.3 建立 `appsettings.Development.json`（本機開發用，不 commit）和 `appsettings.json`（含空白連線字串範本）
- [ ] 3.4 執行初始 EF Core Migration（`dotnet ef migrations add InitialCreate`）
- [ ] 3.5 確認 `dotnet ef database update` 可成功執行

## 4. Health Check 與 CORS

- [ ] 4.1 新增 `GET /health` endpoint，回傳 `{"status": "healthy"}`
- [ ] 4.2 設定 CORS，開發環境允許 `http://localhost:3000`

## 5. 前端專案初始化

- [ ] 5.1 建立 `frontend/` 目錄，初始化 Next.js (TypeScript) 專案（使用 App Router）
- [ ] 5.2 建立 `frontend/.env.local`（不 commit）和 `frontend/.env.example`（含 `NEXT_PUBLIC_API_URL` 範本）
- [ ] 5.3 建立 `lib/api.ts`，封裝 fetch 並讀取 `NEXT_PUBLIC_API_URL` 作為 base URL

## 6. 前端基本 Layout

- [ ] 6.1 建立共用 `app/layout.tsx`，包含 navbar（顯示 "oysterSkyWorld"）和主要內容區域
- [ ] 6.2 建立首頁 `app/page.tsx`，在載入時呼叫後端 `GET /health` 並顯示狀態
- [ ] 6.3 確認瀏覽器無 CORS 錯誤，health check 回傳正常
