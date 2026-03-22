## 1. 後端 - Amadeus API 串接

- [ ] 1.1 安裝 Amadeus .NET SDK（`Amadeus` NuGet 套件）至 Infrastructure
- [ ] 1.2 在環境變數加入 `AMADEUS_API_KEY` 和 `AMADEUS_API_SECRET`
- [ ] 1.3 在 Infrastructure 層建立 `IFlightSearchService` 介面和 `AmadeusFlightSearchService` 實作
- [ ] 1.4 實作 `SearchFlightsAsync` 方法，呼叫 Amadeus Flight Offers Search API
- [ ] 1.5 設定 DI，在 WebApi `Program.cs` 注入 `IFlightSearchService`

## 2. 後端 - 搜尋 Endpoint

- [ ] 2.1 建立 `FlightSearchRequest` DTO（origin, destination, departureDate, returnDate, passengers, cabinClass, tripType）
- [ ] 2.2 建立 `FlightOffer` DTO（airline, flightNumber, departureTime, arrivalTime, duration, stops, price）
- [ ] 2.3 建立 `FlightsController`，實作 `POST /api/flights/search`
- [ ] 2.4 加入 Amadeus API 錯誤處理（429 → 503，其他錯誤 → 500）

## 3. 前端 - 搜尋表單

- [ ] 3.1 建立 `app/search/page.tsx` 搜尋頁面
- [ ] 3.2 建立 `components/search/SearchForm.tsx`，包含所有搜尋欄位和單程/來回切換
- [ ] 3.3 加入表單驗證（必填欄位、日期合理性檢查）
- [ ] 3.4 呼叫後端 `POST /api/flights/search`，送出時顯示 loading 狀態

## 4. 前端 - 搜尋結果

- [ ] 4.1 建立 `components/search/FlightCard.tsx`，顯示單筆航班資訊
- [ ] 4.2 建立 `components/search/SearchResults.tsx`，顯示航班列表
- [ ] 4.3 實作價格由低至高排序功能（前端排序，不重新呼叫 API）
- [ ] 4.4 實作最高預算篩選（前端篩選）
- [ ] 4.5 API 額度超限時顯示友善提示訊息
