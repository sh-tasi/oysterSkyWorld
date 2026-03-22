## Context

價格追蹤需要一個持久化的追蹤清單，以及背景排程定期查詢 Amadeus API。排程不能太頻繁（避免消耗 API 額度），但也不能太少（讓通知失去及時性）。

## Goals / Non-Goals

**Goals:**
- 使用者可 CRUD 自己的追蹤清單
- `IHostedService` 每 6 小時自動查詢所有啟用中的追蹤
- 找到低於目標價格的票時，透過 `INotificationService` 觸發通知
- 排程查詢失敗不影響主程式運行

**Non-Goals:**
- 即時價格監控（每分鐘查詢）
- 價格歷史圖表
- 跨使用者的追蹤共享

## Decisions

### 1. 背景排程：IHostedService vs. Hangfire vs. Quartz.NET

選擇 **IHostedService**（ASP.NET Core 內建）。

理由：個人專案不需要 Hangfire 或 Quartz.NET 的複雜度（分散式、持久化排程、管理 UI）。`IHostedService` + `PeriodicTimer` 足夠，零外部依賴。

缺點：應用程式重啟後，下次執行時間從重啟時算起。對個人專案可接受。

### 2. 排程頻率：6 小時

理由：每月 2,000 次 API 限制。若有 10 個追蹤項目，每 6 小時查一次 = 每天 40 次 = 每月 1,200 次，保留足夠餘量給搜尋功能使用。

### 3. 通知觸發機制

排程查詢後，透過 DI 注入的 `INotificationService` 發送通知，不直接呼叫 Resend/Telegram。

理由：notifications change 可獨立替換，price-tracking 不直接依賴通知實作。

### 4. 重複通知防止

同一個追蹤在價格持續低於目標時，每 24 小時最多通知一次。在 `price_alerts` 加 `last_notified_at` 欄位判斷。

## Risks / Trade-offs

- **Amadeus API 失敗**（網路或額度）→ 記錄錯誤 log，跳過此次查詢，下次排程繼續
- **應用程式重啟**→ 排程重設，最多延遲 6 小時，個人使用可接受
- **大量追蹤項目**→ 個人使用不超過 10-20 筆，效能不是問題
