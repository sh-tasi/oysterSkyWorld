## ADDED Requirements

### Requirement: 後端成功部署到 Railway 並可接受請求
系統 SHALL 在 push 到 GitHub main branch 時，自動觸發 Railway 重新部署後端，部署完成後 `GET /health` 回傳 200。

#### Scenario: Push 觸發自動部署
- **WHEN** 開發者 push 程式碼到 GitHub main branch 的 `backend/` 目錄
- **THEN** Railway 自動 build 並部署 .NET 應用程式

#### Scenario: Health check 正常
- **WHEN** 部署完成後呼叫 Railway 後端的 `GET /health`
- **THEN** 回傳 HTTP 200，`{"status": "healthy"}`

### Requirement: Railway PostgreSQL 正確連接後端
系統 SHALL 在 Railway 建立 PostgreSQL 服務，後端透過環境變數連接，EF Core migration 在部署時自動執行。

#### Scenario: 資料庫連線正常
- **WHEN** 後端啟動時
- **THEN** EF Core 成功連接 PostgreSQL，應用程式無啟動錯誤

### Requirement: 生產環境 CORS 允許 Vercel 網域
系統 SHALL 在生產環境只允許 Vercel 前端網域的跨域請求。

#### Scenario: 前端跨域請求成功
- **WHEN** Vercel 前端向 Railway 後端發送 API 請求
- **THEN** 後端回傳正確的 CORS headers，瀏覽器不阻擋請求
