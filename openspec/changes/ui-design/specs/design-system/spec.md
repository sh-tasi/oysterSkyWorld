## ADDED Requirements

### Requirement: Tailwind custom theme 定義色彩 token
專案 SHALL 在 `tailwind.config.ts` 定義自訂色彩 token，所有元件使用 token 而非硬編碼色值。

#### Scenario: 色彩 token 可用
- **WHEN** 開發者在元件中使用 `bg-primary` 或 `text-muted`
- **THEN** Tailwind 正確套用對應的色值，不出現未知 class 警告

### Requirement: 按鈕元件規範一致
系統 SHALL 有統一的按鈕樣式：Primary（Teal 背景）、Secondary（白底 + 邊框）、Ghost（無背景）。

#### Scenario: Primary 按鈕顯示正確
- **WHEN** 渲染 Primary 按鈕（如「搜尋」、「登入」）
- **THEN** 顯示 Teal 背景、白色文字、`rounded-lg`，hover 時背景加深

#### Scenario: 按鈕 disabled 狀態
- **WHEN** 按鈕設為 disabled
- **THEN** 顯示半透明樣式，cursor 為 not-allowed，不可點擊

### Requirement: 輸入框元件規範一致
系統 SHALL 有統一的輸入框樣式，含 label、error 狀態。

#### Scenario: 輸入框 focus 狀態
- **WHEN** 使用者點擊輸入框
- **THEN** 顯示 Teal 色 focus ring，符合無障礙規範

#### Scenario: 輸入框 error 狀態
- **WHEN** 表單驗證失敗
- **THEN** 輸入框邊框變紅色，下方顯示錯誤訊息文字

### Requirement: 航班卡片包含追蹤按鈕
航班卡片 SHALL 包含「追蹤此價格」按鈕（Bell icon），讓使用者直接從搜尋結果設定追蹤。

#### Scenario: 未追蹤狀態
- **WHEN** 使用者瀏覽搜尋結果，且該航線未被追蹤
- **THEN** 卡片右側顯示空心 Bell icon 按鈕，tooltip 顯示「追蹤此價格」

#### Scenario: 已追蹤狀態
- **WHEN** 該航線已在使用者的追蹤清單中
- **THEN** Bell icon 填滿 Teal 色，tooltip 顯示「已追蹤」
