## Context

oysterSkyWorld 需要基本的身份驗證系統。目標使用者只有自己和女朋友，不需要企業級的 OAuth 或 MFA。重點是安全存儲密碼和安全傳遞 JWT。

## Goals / Non-Goals

**Goals:**
- 安全的 Email + 密碼登入
- JWT 以 httpOnly cookie 儲存，防止 XSS 攻擊
- ASP.NET Core 標準 JWT 驗證 middleware
- 密碼以 bcrypt 雜湊

**Non-Goals:**
- OAuth / Google 登入
- 多因素驗證（MFA）
- Refresh token（7 天效期到期後重新登入即可）
- 忘記密碼功能（個人專案，手動處理即可）

## Decisions

### 1. JWT 儲存位置：httpOnly cookie vs. localStorage

選擇 **httpOnly cookie**。

理由：localStorage 可被 JavaScript 存取，有 XSS 風險。httpOnly cookie 瀏覽器會自動附帶，前端不需要手動處理 token，且無法被 JS 讀取。

缺點：需要設定 SameSite 和 Secure 屬性，跨域請求需要 CORS 允許 credentials。

### 2. 密碼雜湊：bcrypt vs. Argon2

選擇 **bcrypt**（`BCrypt.Net-Next`）。

理由：.NET 生態系最成熟的選擇，文件和範例最多，對個人專案的安全需求完全足夠。

### 3. JWT 效期：7 天，無 Refresh Token

理由：個人使用，不需要複雜的 token 輪換機制。7 天效期在安全和便利之間取得平衡。

### 4. 使用者資料表設計

```sql
users (id UUID, email VARCHAR UNIQUE, password_hash VARCHAR, created_at TIMESTAMP)
```

不儲存使用者名稱，email 即身份識別。

## Risks / Trade-offs

- **CSRF 攻擊**（httpOnly cookie）→ 設定 `SameSite=Strict`，並在需要時加 CSRF token
- **Token 無法撤銷**（JWT 無狀態）→ 個人專案可接受，若需要可之後加 token 黑名單
- **Email 重複註冊**→ DB UNIQUE constraint + 明確錯誤訊息
