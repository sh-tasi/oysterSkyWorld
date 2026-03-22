## ADDED Requirements

### Requirement: 使用者可以用 Email 和密碼登入
系統 SHALL 驗證使用者的 email 和密碼，成功後發行 JWT 並以 httpOnly cookie 傳送給瀏覽器，cookie 效期 7 天。

#### Scenario: 成功登入
- **WHEN** 使用者提供正確的 email 和密碼
- **THEN** 系統回傳 HTTP 200，設定 httpOnly JWT cookie，效期 7 天

#### Scenario: 密碼錯誤
- **WHEN** 使用者提供的密碼與資料庫雜湊不符
- **THEN** 系統回傳 HTTP 401，錯誤訊息為「Email 或密碼不正確」（不說明是哪個錯誤）

#### Scenario: Email 不存在
- **WHEN** 使用者提供的 email 不在資料庫中
- **THEN** 系統回傳 HTTP 401，同樣回傳「Email 或密碼不正確」

### Requirement: 使用者可以登出
系統 SHALL 提供登出功能，清除 JWT cookie。

#### Scenario: 成功登出
- **WHEN** 登入中的使用者呼叫登出 endpoint
- **THEN** 系統清除 JWT cookie，回傳 HTTP 200
