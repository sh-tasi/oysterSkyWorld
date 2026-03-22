## Context

參考 Skyscanner（深海軍藍 + 白色系）的佈局邏輯，但建立獨立的視覺識別。核心差異：以石板藍綠（Teal）為主色，更大圓角，航班卡片直接整合「追蹤價格」功能。

## Goals / Non-Goals

**Goals:**
- 定義完整的色彩 token 和 Tailwind custom theme
- 規範各頁面佈局（RWD，桌機優先，手機也要可用）
- 提供元件規範讓各 change 實作時有所依循

**Non-Goals:**
- Storybook 或設計系統文件網站
- 動畫和過場效果（保持簡單）
- 深色模式（MVP 不做）

## Decisions

### 1. 主色系：Teal 而非 Navy

選擇 **Teal（石板藍綠）** 作為主色，有別於 Skyscanner 的深海軍藍。

色票：
```
primary:     #0f766e  (teal-700)
primary-dark: #0d9488  (teal-600，hover 狀態)
surface:     #f8fafc  (slate-50，頁面背景)
header-bg:   #1e293b  (slate-800)
text-primary: #0f172a  (slate-900)
text-muted:  #64748b  (slate-500)
border:      #e2e8f0  (slate-200)
```

### 2. 字型：系統字型

使用系統字型堆疊（`font-sans`），不引入 Google Fonts，減少外部依賴和載入時間。

### 3. Icon：Lucide React

選擇 **Lucide React**，原因：Next.js 友善，tree-shakeable，圖示風格簡潔一致。

常用 icon：`Plane`（logo/航班）、`Bell`（追蹤）、`Search`、`Settings`、`LogIn`

### 4. CSS 框架：Tailwind CSS

使用 **Tailwind CSS v3**，定義 custom theme tokens 對應上述色票。元件用 `className` 組合，不額外引入 component library（保持輕量）。

### 5. 頁面佈局規範

**首頁（搜尋頁）：**
- Header：slate-800 背景，logo 左、登入右
- Hero 區塊：大型搜尋表單置中
- 無側邊欄

**搜尋結果頁：**
- 搜尋列吸頂（sticky）
- 左側篩選欄（寬 280px）+ 右側結果列表
- 航班卡片：白底、`rounded-xl`、`shadow-sm`

**追蹤清單頁：**
- 全寬列表，卡片式每筆追蹤
- 狀態 badge（追蹤中 / 已停用）

**登入 / 註冊頁：**
- 置中卡片，最大寬度 400px
- 簡潔，無多餘裝飾

**設定頁：**
- 左側分類選單 + 右側內容區

### 6. 航班卡片特色設計

相較 Skyscanner，我們的航班卡多一個 **「追蹤此價格」** 按鈕（Bell icon），這是 oysterSkyWorld 的核心功能差異點。

```
[ 航空 logo ] [ 出發 → 抵達 ] [ 時長/轉機 ] [ 票價 ] [ 選擇 → ] [ 🔔 追蹤 ]
```

## Risks / Trade-offs

- **Tailwind purge 設定** → 確保 `content` 路徑包含所有元件檔案，避免 production build 遺漏樣式
- **RWD 複雜度** → 左側篩選欄在手機上改為底部 sheet 或 drawer，MVP 可先用 hidden 處理
