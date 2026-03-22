## ADDED Requirements

### Requirement: 後端可成功啟動
ASP.NET Core Web API SHALL 能在本機以 `dotnet run` 啟動，並在 `https://localhost:5001` 提供服務。

#### Scenario: 啟動成功
- **WHEN** 執行 `dotnet run` 於 `backend/src/oysterSkyWorld.WebApi/`
- **THEN** 應用程式啟動且無錯誤，console 顯示監聽位址

### Requirement: Health Check Endpoint 存在
系統 SHALL 提供 `GET /health` endpoint，回傳 HTTP 200 和狀態訊息。

#### Scenario: Health check 回傳正常
- **WHEN** 發送 `GET /health` 請求
- **THEN** 回傳 HTTP 200，body 包含 `{"status": "healthy"}`

### Requirement: 資料庫連線正常
後端 SHALL 能成功連接 PostgreSQL，EF Core Migration 可以執行。

#### Scenario: Migration 執行成功
- **WHEN** 執行 `dotnet ef database update`
- **THEN** 資料庫建立成功，無錯誤

### Requirement: Clean Architecture 分層正確
各層 SHALL 只依賴比自己更內層的層，不得有反向依賴。

#### Scenario: Domain 層無外部依賴
- **WHEN** 檢查 `oysterSkyWorld.Domain` 的 `.csproj`
- **THEN** 不包含任何對 Infrastructure 或 WebApi 的 ProjectReference

#### Scenario: DI 正確組裝
- **WHEN** 後端啟動
- **THEN** 所有 Service 和 Repository 透過 DI container 正確解析，無例外
