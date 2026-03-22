## ADDED Requirements

### Requirement: 前端成功部署到 Vercel 並可公開存取
系統 SHALL 在 push 到 GitHub main branch 時，自動觸發 Vercel 重新部署前端，部署完成後可透過 Vercel 網址存取。

#### Scenario: Push 觸發自動部署
- **WHEN** 開發者 push 程式碼到 GitHub main branch 的 `frontend/` 目錄
- **THEN** Vercel 自動 build 並部署，約 1-2 分鐘後新版本上線

#### Scenario: 前端可存取後端 API
- **WHEN** 使用者透過 Vercel 網址存取 oysterSkyWorld
- **THEN** 前端成功呼叫後端 API（`NEXT_PUBLIC_API_URL` 指向 Railway 後端），無 CORS 錯誤

### Requirement: 前端環境變數在 Vercel 正確設定
系統 SHALL 在 Vercel 設定以下環境變數，不 commit 到 repo。

#### Scenario: 環境變數生效
- **WHEN** Vercel 部署完成
- **THEN** `NEXT_PUBLIC_API_URL` 指向 Railway 後端網址，前端 API 呼叫正常運作
