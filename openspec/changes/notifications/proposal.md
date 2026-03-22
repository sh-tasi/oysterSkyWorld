## Why

當價格追蹤系統偵測到票價低於目標時，需要主動通知使用者，否則使用者必須自己開網站查看，失去追蹤的意義。提供 Email 和 Telegram 兩種通知方式，讓使用者選擇自己習慣的管道。

## What Changes

- 新增 `notification_settings` 資料表儲存使用者的通知偏好
- 新增 Email 通知功能，透過 Resend API 發送，使用登入信箱
- 新增 Telegram Bot 通知功能，透過 Telegram Bot API 發送
- 新增前端設定頁，讓使用者開關 Email/Telegram，並輸入 Telegram Chat ID
- 提供 `INotificationService` 介面，price-tracking 的背景排程透過此介面觸發通知

## Capabilities

### New Capabilities
- `notification-settings`: 使用者設定通知偏好（Email、Telegram）
- `email-notification`: 透過 Resend API 發送 Email 通知
- `telegram-notification`: 透過 Telegram Bot API 發送 Telegram 通知

### Modified Capabilities
（無）

## Impact

- 後端新增 `notification_settings` 資料表（EF Core migration）
- 後端新增 Resend SDK（`Resend` NuGet 套件）
- 後端環境變數新增 `RESEND_API_KEY`、`TELEGRAM_BOT_TOKEN`
- 前端新增 `/settings` 通知設定頁面
- 依賴 auth change（需要 user_id 和登入信箱）
