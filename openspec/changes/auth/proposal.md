## Why

oysterSkyWorld 需要使用者帳號系統，讓每位使用者能儲存自己的價格追蹤清單並接收個人化通知。沒有身份驗證就無法區分不同使用者的資料。

## What Changes

- 新增使用者註冊功能（email + 密碼）
- 新增使用者登入功能，成功後發行 JWT 並存於 httpOnly cookie
- 新增登出功能，清除 cookie
- 新增 `GET /api/me` endpoint，回傳目前登入使用者資訊
- 密碼以 bcrypt 雜湊儲存，不存明文
- 所有受保護的 API 加入 JWT 驗證 middleware，未登入回傳 401

## Capabilities

### New Capabilities
- `user-registration`: 使用者以 email + 密碼建立帳號
- `user-login`: 使用者登入並取得 JWT session
- `user-session`: JWT 驗證機制與目前使用者查詢

### Modified Capabilities
（無，這是全新功能）

## Impact

- 後端新增 `users` 資料表（EF Core migration）
- 後端新增 `AuthController`（register、login、logout、me）
- 後端加入 bcrypt 套件（`BCrypt.Net-Next`）
- 後端加入 JWT 設定（`Microsoft.AspNetCore.Authentication.JwtBearer`）
- 前端新增登入、註冊頁面
- 前端加入 auth context，儲存目前登入狀態
- 所有後續 change 的受保護 API 都依賴此 middleware
