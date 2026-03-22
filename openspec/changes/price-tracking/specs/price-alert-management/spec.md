## ADDED Requirements

### Requirement: 登入使用者可以建立價格追蹤
系統 SHALL 允許登入使用者建立追蹤，設定出發地、目的地、日期範圍、艙等和目標票價。

#### Scenario: 成功建立追蹤
- **WHEN** 登入使用者提供完整的追蹤設定並送出
- **THEN** 系統建立 `price_alerts` 記錄，`is_active` 預設為 true，回傳 HTTP 201

#### Scenario: 未登入嘗試建立追蹤
- **WHEN** 未登入使用者呼叫建立追蹤 endpoint
- **THEN** 系統回傳 HTTP 401

### Requirement: 使用者可以查看自己的追蹤清單
系統 SHALL 提供 `GET /api/alerts` endpoint，只回傳目前登入使用者的追蹤記錄。

#### Scenario: 查詢追蹤清單
- **WHEN** 登入使用者呼叫 `GET /api/alerts`
- **THEN** 系統回傳該使用者的所有追蹤（含啟用和停用），不回傳其他使用者的資料

### Requirement: 使用者可以啟用/停用或刪除追蹤
系統 SHALL 允許使用者切換追蹤的啟用狀態或永久刪除。

#### Scenario: 停用追蹤
- **WHEN** 使用者停用某追蹤
- **THEN** `is_active` 設為 false，背景排程跳過此追蹤，回傳 HTTP 200

#### Scenario: 刪除追蹤
- **WHEN** 使用者刪除某追蹤
- **THEN** 資料庫記錄刪除，回傳 HTTP 204

#### Scenario: 操作他人的追蹤
- **WHEN** 使用者嘗試修改不屬於自己的追蹤
- **THEN** 系統回傳 HTTP 403
