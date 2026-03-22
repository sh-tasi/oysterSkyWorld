## Context

通知系統是 price-tracking 的下游依賴。需要提供統一的 `INotificationService` 介面，讓 price-tracking 的背景排程可以呼叫，而不需要知道底層是 Email 還是 Telegram。

## Goals / Non-Goals

**Goals:**
- 統一的 `INotificationService` 介面
- Email 通知（Resend API）
- Telegram 通知（Telegram Bot API）
- 使用者可在設定頁開關兩種通知、設定 Telegram Chat ID
- 兩種通知可同時啟用

**Non-Goals:**
- Line、WhatsApp 或其他通知管道
- 通知範本自定義
- 通知記錄/歷史查詢

## Decisions

### 1. Email 服務：Resend vs. SendGrid vs. SMTP

選擇 **Resend**。

理由：免費方案 3,000 封/月，申請不需信用卡。API 最簡潔，有 .NET SDK。對個人專案完全足夠。

### 2. Telegram Bot 設定流程

使用者需要：
1. 在 Telegram 搜尋並開啟我們的 Bot（`/start`）
2. Bot 回傳 Chat ID
3. 使用者將 Chat ID 填入設定頁

理由：這是 Telegram Bot 的標準流程，最簡單。

### 3. 通知介面設計

```csharp
public interface INotificationService {
    Task SendPriceAlertAsync(User user, PriceAlert alert, decimal currentPrice);
}
```

實作類別根據使用者的 `notification_settings` 決定發送 Email、Telegram 或兩者。

### 4. 失敗處理

通知發送失敗（如 Telegram Chat ID 錯誤）不應讓整個背景排程崩潰，記錄 log 後繼續。

## Risks / Trade-offs

- **Telegram Chat ID 填錯** → 發送失敗，記錄 log，不影響其他使用者
- **Resend API 失敗** → 記錄 log，跳過此次 Email，不影響 Telegram 發送
- **Email 被標為垃圾信** → 提醒使用者加入白名單，個人使用影響有限
