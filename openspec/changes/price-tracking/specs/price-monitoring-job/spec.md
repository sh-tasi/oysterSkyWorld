## ADDED Requirements

### Requirement: 背景排程定期監控所有啟用中的追蹤
系統 SHALL 每 6 小時自動執行一次，查詢所有 `is_active = true` 的追蹤，向 Amadeus API 搜尋最低票價。

#### Scenario: 排程正常執行
- **WHEN** 距離上次執行已過 6 小時
- **THEN** 系統依序查詢所有啟用中的追蹤，記錄執行 log

#### Scenario: Amadeus API 查詢失敗
- **WHEN** 某個追蹤的 Amadeus API 請求失敗（網路錯誤或額度超限）
- **THEN** 系統記錄錯誤 log，跳過此追蹤，繼續處理下一個，不拋出例外中斷整個排程

### Requirement: 票價低於目標時觸發通知
系統 SHALL 在找到低於目標票價的航班時，透過 `INotificationService` 發送通知，且同一追蹤 24 小時內最多通知一次。

#### Scenario: 發現低價航班
- **WHEN** Amadeus API 回傳的最低票價低於追蹤的 `target_price`
- **THEN** 系統呼叫 `INotificationService.SendPriceAlertAsync`，更新 `last_notified_at` 為當前時間

#### Scenario: 24 小時內已通知過
- **WHEN** 找到低價但 `last_notified_at` 距今不足 24 小時
- **THEN** 系統跳過通知，不重複發送
