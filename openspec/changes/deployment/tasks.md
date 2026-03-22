## 1. 準備工作

- [ ] 1.1 確認所有功能 change 已實作完成並可在本機正常運行
- [ ] 1.2 建立 `docs/env-variables.md`，列出所有環境變數名稱和說明（不記錄值）
- [ ] 1.3 確認 `frontend/.env.example` 和 `backend/appsettings.json` 含所有環境變數範本

## 2. Railway - 後端與資料庫部署

- [ ] 2.1 在 Railway 建立新專案，連接 GitHub repo
- [ ] 2.2 新增後端服務，設定 Root Directory 為 `backend/src/oysterSkyWorld.WebApi`
- [ ] 2.3 在 Railway 新增 PostgreSQL 服務，複製連線字串
- [ ] 2.4 在後端服務設定所有環境變數（DB 連線字串、JWT_SECRET、AMADEUS_API_KEY、AMADEUS_API_SECRET、RESEND_API_KEY、TELEGRAM_BOT_TOKEN）
- [ ] 2.5 部署後確認 `GET /health` 回傳 200

## 3. Vercel - 前端部署

- [ ] 3.1 在 Vercel 建立新專案，連接 GitHub repo
- [ ] 3.2 設定 Root Directory 為 `frontend/`
- [ ] 3.3 設定環境變數 `NEXT_PUBLIC_API_URL` 指向 Railway 後端網址
- [ ] 3.4 部署後確認前端網站可正常存取

## 4. 生產環境設定驗證

- [ ] 4.1 更新後端 CORS 設定，允許 Vercel 生產網域（`https://<your-app>.vercel.app`）
- [ ] 4.2 重新部署後端，確認 CORS 正常（前端可呼叫後端 API）
- [ ] 4.3 端對端測試：註冊帳號、登入、搜尋機票、建立追蹤
- [ ] 4.4 確認 PWA 加入主畫面功能在生產環境正常運作
