## 1. 後端 - 資料庫與套件設定

- [ ] 1.1 安裝 `BCrypt.Net-Next` 和 `Microsoft.AspNetCore.Authentication.JwtBearer` NuGet 套件至 Infrastructure 和 WebApi
- [ ] 1.2 在 Domain 層建立 `User` entity（id, email, passwordHash, createdAt）
- [ ] 1.3 在 `AppDbContext` 加入 `Users` DbSet，設定 email UNIQUE constraint
- [ ] 1.4 執行 EF Core Migration（`AddUserTable`）

## 2. 後端 - Auth 邏輯實作

- [ ] 2.1 在 Application 層建立 `IAuthService` 介面（Register、Login 方法）
- [ ] 2.2 在 Infrastructure 層實作 `AuthService`：密碼 bcrypt 雜湊、JWT 產生
- [ ] 2.3 在 `appsettings.json` 加入 JWT 設定（Issuer、Audience、Key 從環境變數讀取）
- [ ] 2.4 在 WebApi `Program.cs` 設定 JWT Bearer 驗證 middleware

## 3. 後端 - API Endpoints

- [ ] 3.1 建立 `AuthController`，實作 `POST /api/auth/register`
- [ ] 3.2 實作 `POST /api/auth/login`（成功後設定 httpOnly cookie，效期 7 天）
- [ ] 3.3 實作 `POST /api/auth/logout`（清除 cookie）
- [ ] 3.4 實作 `GET /api/me`（需要 `[Authorize]` attribute，回傳目前使用者資訊）

## 4. 前端 - Auth 頁面與狀態管理

- [ ] 4.1 建立 `app/(auth)/register/page.tsx` 註冊頁面（email、密碼輸入表單）
- [ ] 4.2 建立 `app/(auth)/login/page.tsx` 登入頁面
- [ ] 4.3 在 `lib/api.ts` 加入 `credentials: 'include'` 確保 cookie 自動附帶
- [ ] 4.4 建立 `context/auth-context.tsx`，儲存目前登入狀態，提供 `useAuth` hook
- [ ] 4.5 在 Navbar 顯示登入/登出按鈕，依登入狀態切換
