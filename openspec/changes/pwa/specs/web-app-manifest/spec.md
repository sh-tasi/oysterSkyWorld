## ADDED Requirements

### Requirement: 應用程式有完整的 Web App Manifest
系統 SHALL 提供 `/manifest.json`，包含應用程式名稱、icon 和顯示模式設定，讓瀏覽器識別此為可安裝的 Web 應用。

#### Scenario: Manifest 可被瀏覽器讀取
- **WHEN** 瀏覽器載入 oysterSkyWorld 網站
- **THEN** `<link rel="manifest">` 正確指向 `/manifest.json`，manifest 包含 `name`、`icons`（至少 192x192）、`display: "standalone"`

### Requirement: iPhone 加入主畫面後以全螢幕模式開啟
系統 SHALL 在 iOS Safari 加入主畫面後，開啟時不顯示瀏覽器 UI（網址列、底部工具列）。

#### Scenario: 加入主畫面並開啟
- **WHEN** iPhone 使用者將 oysterSkyWorld 加入主畫面後點擊圖示開啟
- **THEN** 應用程式以全螢幕 standalone 模式開啟，無 Safari 瀏覽器 UI

#### Scenario: 應用程式圖示顯示正確
- **WHEN** oysterSkyWorld 被加入 iPhone 主畫面
- **THEN** 主畫面顯示自定義圖示（非截圖）和應用程式名稱「oysterSkyWorld」
