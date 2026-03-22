## Why

oysterSkyWorld 的核心功能是讓使用者搜尋並比較機票價格。需要串接 Amadeus API 取得即時票價，並提供直覺的搜尋介面讓使用者輸入條件、瀏覽結果。

## What Changes

- 後端新增 Amadeus API 串接，處理機票搜尋請求
- 後端新增 `FlightSearchController`，提供 `POST /api/flights/search` endpoint
- 前端新增搜尋表單（出發地、目的地、日期、人數、艙等、單程/來回）
- 前端新增搜尋結果頁，顯示航班資訊並支援價格排序和最高預算篩選
- Amadeus API key 只在後端使用，不暴露給前端

## Capabilities

### New Capabilities
- `flight-search-api`: 後端 Amadeus 串接與搜尋 endpoint
- `flight-search-ui`: 前端搜尋表單與結果展示

### Modified Capabilities
（無）

## Impact

- 後端新增 Amadeus SDK（`Amadeus` NuGet 套件）
- 後端環境變數新增 `AMADEUS_API_KEY`、`AMADEUS_API_SECRET`
- 前端新增搜尋頁面 `/search` 和結果頁面 `/results`
- Amadeus 免費方案每月 2,000 次限制，超過顯示提示訊息
