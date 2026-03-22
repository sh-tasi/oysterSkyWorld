## Context

機票搜尋是 oysterSkyWorld 的核心功能。Amadeus API key 必須保密，所有 API 呼叫都在後端進行。前端只呼叫我們自己的後端，後端再去呼叫 Amadeus。

## Goals / Non-Goals

**Goals:**
- 後端安全呼叫 Amadeus Flight Offers Search API
- 支援單程和來回搜尋
- 前端搜尋結果按價格排序、可設最高預算篩選
- Amadeus API 錯誤時回傳清楚的錯誤訊息

**Non-Goals:**
- 搜尋結果快取（Amadeus 沙盒資料不真實，正式上線後再考慮）
- 多城市行程
- 模糊機場名稱搜尋（先用 IATA code 輸入）

## Decisions

### 1. Amadeus SDK vs. 直接 HTTP 呼叫

選擇 **Amadeus .NET SDK**（官方提供）。

理由：SDK 處理 OAuth token 自動更新，不需要自己管理 access token 的效期。直接 HTTP 呼叫需要手動實作 token 快取邏輯。

### 2. 搜尋 endpoint 設計

`POST /api/flights/search`，body 傳搜尋條件。

選擇 POST 而非 GET，理由：搜尋條件較複雜（巢狀物件），POST body 比 query string 更適合；且搜尋結果不應被瀏覽器快取。

### 3. 機場輸入方式

開發初期使用 **IATA code 直接輸入**（如 TPE、NRT）。

理由：簡化開發，Amadeus API 本來就接受 IATA code。之後可加入機場名稱自動完成。

### 4. 結果筆數限制

預設回傳最多 20 筆，前端顯示全部。

理由：Amadeus 預設最多回傳 250 筆，對個人使用 20 筆已足夠，節省 API 使用量。

## Risks / Trade-offs

- **Amadeus 每月 2,000 次限制** → 超過時後端回傳 503，前端顯示「服務暫時無法使用，請明天再試」
- **搜尋速度**（Amadeus API 回應約 1-3 秒）→ 前端加 loading 狀態，避免使用者以為卡住
- **沙盒 vs. 正式資料不一致** → 開發時用沙盒，上線前切換正式 endpoint
