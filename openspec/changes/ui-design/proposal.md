## Why

前端各頁面（搜尋、結果、追蹤、設定、登入）需要統一的視覺語言，避免每個 change 各自為政做出風格不一的介面。參考 Skyscanner 的佈局結構，但建立獨立的品牌識別，避免雷同。

## What Changes

- 定義 oysterSkyWorld 的色彩系統、字型、間距規範
- 定義共用元件風格：按鈕、輸入框、卡片、導覽列
- 定義各主要頁面的佈局結構：首頁搜尋、搜尋結果、追蹤清單、設定、登入/註冊
- 使用 Tailwind CSS 實作，定義 custom theme tokens

## Capabilities

### New Capabilities
- `design-system`: 色彩、字型、間距、元件規範
- `page-layouts`: 各頁面的佈局和互動設計規範

### Modified Capabilities
（無，這是全新的視覺規範）

## Impact

- 所有前端 change（flight-search、auth、price-tracking、notifications、pwa）的 UI 實作都以此為準
- 安裝 Tailwind CSS 和 Lucide React（icon 套件）
- 建立 `tailwind.config.ts` 自訂 theme tokens
