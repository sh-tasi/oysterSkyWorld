## ADDED Requirements

### Requirement: Header 在所有頁面一致
系統 SHALL 在所有頁面顯示統一的 Header，包含 logo 左側、登入/登出按鈕右側，背景色為 slate-800。

#### Scenario: 未登入時 Header
- **WHEN** 未登入使用者瀏覽任何頁面
- **THEN** Header 右側顯示「登入」按鈕

#### Scenario: 已登入時 Header
- **WHEN** 已登入使用者瀏覽任何頁面
- **THEN** Header 右側顯示使用者 email 和「登出」選項，以及「我的追蹤」連結

### Requirement: 首頁為搜尋入口
系統 SHALL 以搜尋表單為首頁主體，置中顯示，提供清楚的行動呼籲。

#### Scenario: 首頁載入
- **WHEN** 使用者開啟首頁
- **THEN** 顯示 oysterSkyWorld logo、大型搜尋表單，背景為淺色漸層

### Requirement: 搜尋結果頁採用左篩選 + 右列表佈局
系統 SHALL 在桌機版搜尋結果頁，左側顯示篩選欄（280px），右側顯示航班列表。

#### Scenario: 桌機版結果頁佈局
- **WHEN** 使用者在桌機版查看搜尋結果
- **THEN** 左側篩選欄固定寬度，右側列表自適應剩餘空間

#### Scenario: 手機版結果頁佈局
- **WHEN** 使用者在手機版查看搜尋結果
- **THEN** 篩選欄隱藏，顯示「篩選」按鈕，點擊後展開篩選選項

### Requirement: 登入和註冊頁為置中卡片
系統 SHALL 在登入/註冊頁顯示置中白色卡片，最大寬度 400px，背景為淺灰色。

#### Scenario: 登入頁顯示正確
- **WHEN** 使用者開啟登入頁
- **THEN** 頁面中央顯示白色卡片，含 email/密碼輸入框和「登入」按鈕
