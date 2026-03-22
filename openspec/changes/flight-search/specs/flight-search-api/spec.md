## ADDED Requirements

### Requirement: 後端提供機票搜尋 endpoint
系統 SHALL 提供 `POST /api/flights/search` endpoint，接受搜尋條件，向 Amadeus API 查詢後回傳結果。

#### Scenario: 成功搜尋單程機票
- **WHEN** 請求包含出發地、目的地、出發日期、乘客人數、艙等，且 originDestinations 只有一段
- **THEN** 系統回傳 HTTP 200 和航班列表，每筆包含航空公司、航班號、出發/抵達時間、飛行時長、轉機次數、票價

#### Scenario: 成功搜尋來回機票
- **WHEN** 請求包含出發地、目的地、出發日期、回程日期、乘客人數、艙等
- **THEN** 系統回傳 HTTP 200 和來回航班組合列表

#### Scenario: Amadeus API 額度超限
- **WHEN** Amadeus API 回傳 429 Too Many Requests
- **THEN** 系統回傳 HTTP 503，訊息為「機票搜尋服務暫時無法使用，請明天再試」

#### Scenario: 搜尋條件不完整
- **WHEN** 請求缺少必要欄位（出發地、目的地或出發日期）
- **THEN** 系統回傳 HTTP 400 和欄位驗證錯誤訊息
