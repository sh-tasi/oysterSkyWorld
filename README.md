# ✈️ oysterSkyWorld

機票搜尋、比價與價格追蹤的個人 Web 應用。

> 這個專案同時也是一個 **Spec-Driven Development (SDD)** 的實際範例——從需求討論到規格文件，再到實作，完整記錄整個開發流程。

---

## 功能

- **機票搜尋** — 輸入出發地、目的地、日期，比較各航空公司票價
- **單程 / 來回** — 支援兩種行程類型，可篩選艙等和最高預算
- **價格追蹤** — 設定目標票價，低於目標時自動通知
- **通知** — Email（Resend）或 Telegram Bot，自己選
- **PWA 支援** — 加入 iPhone 主畫面，用起來像 App

---

## Tech Stack

| 層級 | 技術 |
|------|------|
| Frontend | Next.js (TypeScript) |
| Backend | ASP.NET Core Web API (C#) |
| 架構 | Clean Architecture + DI |
| 資料庫 | PostgreSQL |
| 機票資料 | Amadeus API |
| 部署 | Vercel（前端）+ Railway（後端） |

---

## 專案狀態

目前完成規格設計階段，進入實作中。

| Change | 狀態 |
|--------|------|
| `project-setup` | 📋 待實作 |
| `auth` | 📋 待實作 |
| `flight-search` | 📋 待實作 |
| `price-tracking` | 📋 待實作 |
| `notifications` | 📋 待實作 |
| `pwa` | 📋 待實作 |
| `deployment` | 📋 待實作 |

---

## 開發流程（SDD）

這個專案採用 **Spec-Driven Development** 流程，由 [OpenSpec](https://github.com/obra/openspec) 管理：

```
brainstorming → 設計文件 → OpenSpec changes → 實作
```

每個功能都有對應的規格文件（`openspec/changes/<name>/`）：
- `proposal.md` — 為什麼做這個
- `design.md` — 怎麼做
- `specs/` — 系統應該做什麼（可測試的需求）
- `tasks.md` — 實作清單

主設計文件：[docs/superpowers/specs/2026-03-22-oysterskyworld-design.md](docs/superpowers/specs/2026-03-22-oysterskyworld-design.md)

---

## 本機開發

> 詳細說明待 `project-setup` 實作完成後補充。

**環境需求：**
- Node.js 20+
- .NET 8 SDK
- PostgreSQL

```bash
# 前端
cd frontend
cp .env.example .env.local
npm install
npm run dev

# 後端
cd backend/src/oysterSkyWorld.WebApi
cp appsettings.example.json appsettings.Development.json
dotnet run
```

---

## License

MIT
