## ADDED Requirements

### Requirement: 系統可透過 Resend API 發送 Email 通知
系統 SHALL 在觸發價格通知時，若使用者啟用了 Email 通知，向其登入信箱發送包含航班資訊的通知 Email。

#### Scenario: 成功發送 Email 通知
- **WHEN** `INotificationService` 被呼叫且使用者 `email_enabled = true`
- **THEN** 系統透過 Resend API 發送 Email 到使用者的登入信箱，Email 包含：追蹤路線、目標票價、找到的票價、大約的訂票連結提示

#### Scenario: Resend API 發送失敗
- **WHEN** Resend API 回傳錯誤（如網路問題或 API key 無效）
- **THEN** 系統記錄錯誤 log，不拋出例外，繼續處理 Telegram 通知（若啟用）

#### Scenario: 使用者未啟用 Email 通知
- **WHEN** `INotificationService` 被呼叫但使用者 `email_enabled = false`
- **THEN** 系統跳過 Email 發送，不呼叫 Resend API
