## ADDED Requirements

### Requirement: 前端可成功啟動
Next.js 應用程式 SHALL 能在本機以 `npm run dev` 啟動，並在 `http://localhost:3000` 提供服務。

#### Scenario: 啟動成功
- **WHEN** 執行 `npm run dev` 於 `frontend/`
- **THEN** 應用程式啟動且無錯誤，瀏覽器可開啟 `http://localhost:3000`

### Requirement: 前端可成功呼叫後端 API
前端 SHALL 能透過 `lib/api.ts` 的 API client 呼叫後端，並正確處理回應。

#### Scenario: Health check 呼叫成功
- **WHEN** 前端首頁載入時呼叫後端 `GET /health`
- **THEN** 收到 HTTP 200 回應，無 CORS 錯誤

### Requirement: 基本 Layout 存在
應用程式 SHALL 有一個共用的 Layout，包含 navbar（含應用程式名稱）和主要內容區域。

#### Scenario: Layout 顯示正確
- **WHEN** 使用者瀏覽任何頁面
- **THEN** 頁面顯示 navbar 和頁面內容，無 console 錯誤
