## 1. 後端 - 資料庫設定

- [ ] 1.1 在 Domain 層建立 `PriceAlert` entity（id, userId, origin, destination, dateFrom, dateTo, cabinClass, targetPrice, isActive, lastNotifiedAt, createdAt）
- [ ] 1.2 在 `AppDbContext` 加入 `PriceAlerts` DbSet
- [ ] 1.3 執行 EF Core Migration（`AddPriceAlertsTable`）

## 2. 後端 - CRUD API

- [ ] 2.1 建立 `IPriceAlertRepository` 介面和 EF Core 實作
- [ ] 2.2 建立 `PriceAlertController`，實作 `POST /api/alerts`（建立追蹤，需登入）
- [ ] 2.3 實作 `GET /api/alerts`（查詢目前使用者的追蹤清單）
- [ ] 2.4 實作 `PATCH /api/alerts/{id}`（啟用/停用）
- [ ] 2.5 實作 `DELETE /api/alerts/{id}`（刪除），加入 user_id 所有權驗證

## 3. 後端 - 背景排程

- [ ] 3.1 建立 `PriceMonitoringJob` 繼承 `BackgroundService`（`IHostedService`）
- [ ] 3.2 實作每 6 小時執行一次的 `PeriodicTimer` 邏輯
- [ ] 3.3 實作查詢所有 `is_active = true` 追蹤並呼叫 Amadeus API 的邏輯
- [ ] 3.4 實作低於目標價格時呼叫 `INotificationService` 的邏輯
- [ ] 3.5 加入 24 小時重複通知防止（檢查 `last_notified_at`）
- [ ] 3.6 在 WebApi `Program.cs` 註冊 `PriceMonitoringJob` 為 `IHostedService`

## 4. 前端 - 追蹤管理頁面

- [ ] 4.1 建立 `app/alerts/page.tsx`，顯示追蹤清單
- [ ] 4.2 建立 `components/alerts/AlertCard.tsx`，顯示單筆追蹤資訊和操作按鈕
- [ ] 4.3 建立新增追蹤的表單（可複用搜尋表單的部分欄位，加上目標票價輸入）
- [ ] 4.4 實作啟用/停用和刪除操作
