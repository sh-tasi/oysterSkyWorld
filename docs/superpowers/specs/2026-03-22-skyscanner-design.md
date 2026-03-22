# oysterSkyWorld — 設計文件
日期：2026-03-22

## 概述

一個個人用的機票搜尋與比價網頁應用，具備價格追蹤和通知功能。以 Next.js + ASP.NET Core 開發，作為學習和 portfolio 專案。

---

## Tech Stack

| 層級 | 技術 |
|------|------|
| Frontend | Next.js (TypeScript) |
| Backend | ASP.NET Core Web API (C#) |
| 架構 | Clean Architecture + DI |
| 資料庫 | PostgreSQL |
| 機票資料 | Amadeus API |
| 驗證 | Email + Password (JWT) |
| 通知 | Email (Resend) + Telegram Bot |
| Frontend 部署 | Vercel |
| Backend 部署 | Railway |
| Repo 結構 | Monorepo (`frontend/` + `backend/`) |

---

## 架構

```
oysterSkyWorld/
  frontend/               # Next.js (TypeScript)
    app/                  # App Router 頁面
    components/
    lib/                  # API client, utils
  backend/                # ASP.NET Core Web API (C#)
    src/
      Domain/             # Entities, interfaces
      Application/        # Use Cases, DTOs
      Infrastructure/     # Amadeus API, DB, Notifications
      WebApi/             # Controllers, middleware
```

---

## 功能

### 1. 使用者驗證 (Authentication)
- Email + 密碼 註冊和登入
- 以 JWT 維持 Session
- 密碼加密（bcrypt）

### 2. 機票搜尋
- **搜尋條件：** 出發地、目的地、出發日期、回程日期（選填）、乘客人數、艙等
- **行程類型：** 單程 / 來回
- **篩選：** 最高預算、價格排序（最低優先）
- **資料來源：** Amadeus Flight Offers Search API
- 搜尋結果顯示：航空公司、航班號、出發/抵達時間、飛行時長、轉機次數、票價

### 3. 價格追蹤
- 使用者設定：出發地、目的地、日期範圍、目標票價
- 背景排程每 6 小時向 Amadeus API 查詢一次
- 當票價低於目標價格 → 發送通知
- 使用者可檢視和管理自己的追蹤清單

### 4. 通知
- 使用者在設定頁選擇：Email、Telegram 或兩者都開
- **Email：** 透過 Resend API 發送
- **Telegram：** 透過 Telegram Bot API（使用者提供自己的 Chat ID）

---

## 資料庫 Schema（高層級）

```
users
  id, email, password_hash, created_at

price_alerts
  id, user_id, origin, destination, date_from, date_to,
  cabin_class, target_price, is_active, created_at

notification_settings
  id, user_id, email_enabled, telegram_chat_id
  -- email 固定使用使用者的登入信箱
```

---

## OpenSpec Changes（規劃）

專案將拆分為以下幾個獨立的 OpenSpec change 依序實作：

1. **project-setup** — Monorepo 骨架，Next.js + ASP.NET Core 基礎設定
2. **auth** — 註冊、登入、JWT（httpOnly cookie，7 天效期，暫不做 refresh token）
3. **flight-search** — Amadeus 串接，搜尋 UI
4. **price-tracking** — 追蹤清單 CRUD，背景排程（`IHostedService`，每 6 小時執行）
5. **notifications** — Email (Resend) + Telegram Bot
6. **pwa** — Service worker、manifest、加入主畫面支援
7. **deployment** — Vercel + Railway 部署設定

---

## 測試策略（TDD）

### 原則

採用 **Test-Driven Development**：每個功能先寫測試，再寫實作。測試案例直接對應 `specs/<capability>/spec.md` 裡的 `#### Scenario`，不另外猜測案例。

### 工具

| 層 | 框架 |
|----|------|
| ASP.NET Core（Unit / Integration） | xUnit + Moq |
| Next.js（Component / Integration） | Vitest + Testing Library |

### 流程（每個 task）

1. 讀該功能對應的 `spec.md`，找出所有 Scenario
2. 將每個 Scenario 寫成一個測試（紅燈）
3. 實作功能讓測試通過（綠燈）
4. Refactor（保持綠燈）

### 涵蓋範圍

- **後端：** 每個 Use Case / Service 方法有對應的 Unit Test；Controller endpoint 有 Integration Test
- **前端：** 核心 component 和 API 呼叫有 Vitest 測試；不追求 100% coverage
- **不測試：** UI 細節、樣式、第三方 SDK 內部邏輯

### 風險說明

spec.md 的 Scenario 不會涵蓋所有邊緣情況，但已涵蓋主要路徑和已知錯誤處理。漏掉的情境可在發現時補充 spec 和測試。

---

## 限制與備注

- Amadeus API：開發階段使用 Sandbox（無限制）；正式環境免費方案每月 2,000 次。超過上限時顯示「服務暫時無法使用」，目前不打算升級付費方案。
- Railway 免費方案：每月約 $5 USD 用量額度
- 目標使用者：個人使用（自己 + 女朋友），無需考慮擴展
- PWA 支援：iPhone 14 可加入主畫面（iOS 16.4+）
- 通知 Email 固定使用使用者的登入信箱，不另設通知信箱欄位
- JWT 存放於 httpOnly cookie，避免 XSS 風險
