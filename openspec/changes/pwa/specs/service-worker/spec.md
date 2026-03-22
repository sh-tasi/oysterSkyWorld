## ADDED Requirements

### Requirement: Service Worker 快取靜態資源
系統 SHALL 安裝 Service Worker，以 CacheFirst 策略快取靜態資源（JS、CSS、圖片），減少重複下載。

#### Scenario: 靜態資源被快取
- **WHEN** 使用者第一次載入 oysterSkyWorld
- **THEN** Service Worker 安裝並快取靜態資源，後續載入使用快取版本

#### Scenario: API 請求不被快取
- **WHEN** 前端呼叫後端 API（如 `/api/flights/search`）
- **THEN** 請求直接發到網路（NetworkFirst），不使用快取

### Requirement: 離線時顯示友善提示頁面
系統 SHALL 在無網路連線時顯示離線提示頁面，而非瀏覽器預設的錯誤頁面。

#### Scenario: 無網路存取應用程式
- **WHEN** 使用者在無網路環境開啟 oysterSkyWorld
- **THEN** 顯示離線提示頁面，說明需要網路連線才能搜尋機票
