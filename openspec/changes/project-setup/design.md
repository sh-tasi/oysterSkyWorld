## Context

oysterSkyWorld 是全新專案，沒有既有程式碼。需要在單一 repository 中建立 Next.js 前端和 ASP.NET Core 後端的開發基礎，並確保兩者可以互相溝通。後端採用 Clean Architecture 分層，方便後續功能 change 的擴充。

## Goals / Non-Goals

**Goals:**
- 建立可運作的 Monorepo 目錄結構
- 前端能成功呼叫後端 API
- 後端能連上 PostgreSQL
- Clean Architecture 分層設定完成，DI 正確運作
- 開發者可以在本機啟動前後端

**Non-Goals:**
- 任何業務功能（登入、搜尋等）
- 生產環境部署設定（留給 deployment change）
- Docker Compose（保持簡單，本機直接跑）

## Decisions

### 1. Monorepo 結構：扁平目錄 vs. Turborepo/Nx

選擇**扁平目錄**（`frontend/`、`backend/` 直接放在根目錄）。

理由：這是個人專案，不需要 Turborepo / Nx 的複雜度。扁平結構最直覺，兩個子專案各自獨立管理依賴和 build。

### 2. 後端架構：Clean Architecture 分層

```
backend/src/
  oysterSkyWorld.Domain/         # Entities, Value Objects, Interfaces
  oysterSkyWorld.Application/    # Use Cases, DTOs, Service Interfaces
  oysterSkyWorld.Infrastructure/ # EF Core, Amadeus API, Notifications
  oysterSkyWorld.WebApi/         # Controllers, Middleware, DI 設定入口
```

`WebApi` 是啟動專案，負責組裝所有 DI。各層只依賴內層，不反向依賴。

### 3. ORM：Entity Framework Core + Code First

使用 EF Core Code First，由 C# 的 Entity 類別產生資料庫 Migration。

理由：與 ASP.NET Core 整合最好，支援 PostgreSQL（透過 Npgsql）。

### 4. 前端 API Client：原生 fetch + 自訂 wrapper

不引入 axios 或 react-query（保持輕量）。建立一個簡單的 `lib/api.ts` wrapper，統一處理 base URL 和錯誤。

### 5. 環境變數管理

- 後端：`appsettings.Development.json`（不 commit）+ `appsettings.json`（只有非敏感預設值）
- 前端：`.env.local`（不 commit）+ `.env.example`（commit 作範本）

## Risks / Trade-offs

- **CORS 設定錯誤** → 前端無法呼叫後端。緩解：開發環境允許 `localhost:3000`，並加 health check 確認連線。
- **EF Core Migration 衝突**（未來多人開發）→ 目前只有一人開發，風險低。
- **PostgreSQL 本機安裝門檻** → 提供清楚的 README 說明（或未來考慮加 Docker Compose）。
