## ADDED Requirements

### Requirement: 使用者可以用 Email 和密碼註冊帳號
系統 SHALL 允許使用者提供 email 和密碼建立新帳號，密碼以 bcrypt 雜湊後儲存，絕不儲存明文。

#### Scenario: 成功註冊
- **WHEN** 使用者提供有效的 email 和密碼（至少 8 字元）
- **THEN** 系統建立帳號，回傳 HTTP 201，並自動登入（發行 JWT cookie）

#### Scenario: Email 已被使用
- **WHEN** 使用者提供的 email 已存在於資料庫
- **THEN** 系統回傳 HTTP 409，錯誤訊息說明該 email 已被註冊

#### Scenario: 密碼太短
- **WHEN** 使用者提供的密碼少於 8 字元
- **THEN** 系統回傳 HTTP 400，說明密碼長度不足
