## 1. 後端 - 資料庫與介面設定

- [ ] 1.1 在 Domain 層建立 `NotificationSettings` entity（id, userId, emailEnabled, telegramChatId）
- [ ] 1.2 在 `AppDbContext` 加入 `NotificationSettings` DbSet
- [ ] 1.3 執行 EF Core Migration（`AddNotificationSettingsTable`）
- [ ] 1.4 在 Application 層建立 `INotificationService` 介面（`SendPriceAlertAsync` 方法）

## 2. 後端 - Email 通知（Resend）

- [ ] 2.1 安裝 `Resend` NuGet 套件至 Infrastructure
- [ ] 2.2 在環境變數加入 `RESEND_API_KEY`
- [ ] 2.3 建立 Email 通知範本（包含路線、目標票價、找到的票價）
- [ ] 2.4 在 `NotificationService` 實作中加入 Resend 發送邏輯，失敗時只記錄 log

## 3. 後端 - Telegram 通知

- [ ] 3.1 在環境變數加入 `TELEGRAM_BOT_TOKEN`
- [ ] 3.2 建立 `TelegramService`，直接用 `HttpClient` 呼叫 Telegram Bot API `sendMessage`
- [ ] 3.3 在 `NotificationService` 加入 Telegram 發送邏輯，Chat ID 無效時只記錄 log

## 4. 後端 - 設定 API

- [ ] 4.1 建立 `NotificationSettingsController`，實作 `GET /api/settings/notifications`
- [ ] 4.2 實作 `PUT /api/settings/notifications`（更新設定，不存在時自動建立）

## 5. 前端 - 通知設定頁面

- [ ] 5.1 建立 `app/settings/page.tsx` 設定頁面
- [ ] 5.2 建立通知設定表單：Email 開關、Telegram Chat ID 輸入欄位
- [ ] 5.3 加入 Telegram 設定說明（如何取得 Chat ID 的步驟說明）
- [ ] 5.4 實作設定儲存，成功後顯示確認訊息
