## ADDED Requirements

### Requirement: 使用者可以設定通知偏好
系統 SHALL 允許登入使用者開關 Email 通知和 Telegram 通知，並設定 Telegram Chat ID。

#### Scenario: 啟用 Email 通知
- **WHEN** 使用者在設定頁開啟 Email 通知並儲存
- **THEN** `notification_settings.email_enabled` 設為 true，回傳 HTTP 200

#### Scenario: 設定 Telegram Chat ID
- **WHEN** 使用者輸入有效的 Telegram Chat ID 並儲存
- **THEN** `notification_settings.telegram_chat_id` 更新，回傳 HTTP 200

#### Scenario: 清除 Telegram Chat ID
- **WHEN** 使用者清空 Telegram Chat ID 欄位並儲存
- **THEN** `telegram_chat_id` 設為 null，Telegram 通知停止發送

### Requirement: 使用者首次使用時自動建立預設設定
系統 SHALL 在使用者首次查詢通知設定時，若無記錄則自動建立（Email 和 Telegram 預設皆關閉）。

#### Scenario: 新使用者查詢設定
- **WHEN** 新註冊使用者第一次開啟設定頁
- **THEN** 系統回傳預設設定（email_enabled: false, telegram_chat_id: null）
