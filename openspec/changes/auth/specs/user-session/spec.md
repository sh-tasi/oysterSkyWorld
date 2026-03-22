## ADDED Requirements

### Requirement: 系統可識別目前登入的使用者
系統 SHALL 提供 `GET /api/me` endpoint，回傳目前 JWT cookie 對應的使用者基本資訊。

#### Scenario: 已登入使用者查詢自己
- **WHEN** 帶有有效 JWT cookie 的請求呼叫 `GET /api/me`
- **THEN** 系統回傳 HTTP 200 和使用者資訊（id、email、created_at）

#### Scenario: 未登入使用者查詢
- **WHEN** 不帶 JWT cookie 的請求呼叫 `GET /api/me`
- **THEN** 系統回傳 HTTP 401

### Requirement: 受保護的 API 需要登入才能存取
系統 SHALL 對所有標記為需要驗證的 endpoint 檢查 JWT cookie，未登入時拒絕存取。

#### Scenario: 有效 token 存取受保護 API
- **WHEN** 帶有有效且未過期 JWT cookie 的請求存取受保護 endpoint
- **THEN** 系統正常處理請求

#### Scenario: 無 token 存取受保護 API
- **WHEN** 不帶 JWT cookie 的請求存取受保護 endpoint
- **THEN** 系統回傳 HTTP 401

#### Scenario: Token 已過期
- **WHEN** 帶有過期 JWT cookie 的請求存取受保護 endpoint
- **THEN** 系統回傳 HTTP 401
