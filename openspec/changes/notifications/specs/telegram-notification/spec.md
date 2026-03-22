## ADDED Requirements

### Requirement: 系統可透過 Telegram Bot API 發送訊息通知
系統 SHALL 在觸發價格通知時，若使用者設定了 Telegram Chat ID，向其 Telegram 帳號發送通知訊息。

#### Scenario: 成功發送 Telegram 通知
- **WHEN** `INotificationService` 被呼叫且使用者有設定 `telegram_chat_id`
- **THEN** 系統呼叫 Telegram Bot API 的 `sendMessage`，發送包含路線、目標票價、找到票價的訊息

#### Scenario: Chat ID 無效
- **WHEN** Telegram API 回傳「chat not found」錯誤
- **THEN** 系統記錄錯誤 log，不拋出例外，繼續處理 Email 通知（若啟用）

#### Scenario: 使用者未設定 Telegram Chat ID
- **WHEN** `INotificationService` 被呼叫但使用者 `telegram_chat_id` 為 null
- **THEN** 系統跳過 Telegram 發送
