## Why

oysterSkyWorld 專案需要一個完整的 Monorepo 骨架，將 Next.js 前端與 ASP.NET Core 後端放在同一個 repository 中，並建立開發環境所需的基礎設定，讓後續每個功能 change 都能在此基礎上進行開發。

## What Changes

- 建立 Monorepo 目錄結構（`frontend/` + `backend/`）
- 初始化 Next.js (TypeScript) 前端專案，含基本路由和 layout
- 初始化 ASP.NET Core Web API 後端專案，含 Clean Architecture 分層結構
- 設定 PostgreSQL 連線（使用 Entity Framework Core）
- 建立 `.env` 範本和 `.gitignore`
- 設定前後端 CORS，讓前端可以呼叫後端 API
- 建立基本的 health check endpoint（`GET /health`）

## Capabilities

### New Capabilities

- `monorepo-structure`: 定義整個專案的目錄結構與各層職責
- `backend-foundation`: ASP.NET Core Web API + Clean Architecture 基礎，含 DI 設定、EF Core、PostgreSQL 連線
- `frontend-foundation`: Next.js App Router 基礎，含基本 layout、API client 設定

### Modified Capabilities

（無，這是全新專案）

## Impact

- 建立整個專案的開發基礎，所有後續 change 都依賴此基礎
- 引入依賴：Next.js、ASP.NET Core、Entity Framework Core、PostgreSQL
- 需要本機安裝：Node.js、.NET SDK、PostgreSQL（或 Docker）
