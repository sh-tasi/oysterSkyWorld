## Why

使用者希望能設定目標票價，當機票降價時自動收到通知，而不需要每天手動查詢。這需要一個持久化的追蹤清單和背景排程定期監控價格。

## What Changes

- 新增 `price_alerts` 資料表儲存使用者的追蹤設定
- 新增 `PriceAlertController`（CRUD：建立、查詢、啟用/停用、刪除追蹤）
- 新增 `PriceMonitoringJob`（`IHostedService`），每 6 小時查詢一次 Amadeus API
- 當最低票價低於目標價格時，觸發通知事件（由 notifications change 處理發送）
- 前端新增「我的追蹤」頁面，顯示並管理追蹤清單

## Capabilities

### New Capabilities
- `price-alert-management`: 使用者管理自己的追蹤清單（CRUD）
- `price-monitoring-job`: 背景排程自動監控票價並觸發通知

### Modified Capabilities
（無）

## Impact

- 後端新增 `price_alerts` 資料表（EF Core migration）
- 後端新增 `IHostedService` 背景服務
- 依賴 auth change（需要 user_id）
- 依賴 notifications change（觸發通知事件）
- 前端新增 `/alerts` 頁面
