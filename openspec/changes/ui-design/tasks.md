## 1. 測試與套件設定

- [ ] 1.1 撰寫 Button 元件的測試（對應 spec: Primary 按鈕顯示正確、disabled 狀態）
- [ ] 1.2 撰寫 Input 元件的測試（對應 spec: focus 狀態、error 狀態）
- [ ] 1.3 安裝 Tailwind CSS（`npm install tailwindcss`）並初始化 `tailwind.config.ts`
- [ ] 1.4 安裝 Lucide React（`npm install lucide-react`）

## 2. Tailwind Theme 設定

- [ ] 2.1 在 `tailwind.config.ts` 定義色彩 token（primary, primary-dark, surface, header-bg, text-primary, text-muted, border）
- [ ] 2.2 確認 `content` 路徑涵蓋所有元件檔案

## 3. 共用元件實作

- [ ] 3.1 實作 `components/ui/Button.tsx`（Primary / Secondary / Ghost 三種 variant）
- [ ] 3.2 確認 Button 測試全部通過
- [ ] 3.3 實作 `components/ui/Input.tsx`（含 label、error message）
- [ ] 3.4 確認 Input 測試全部通過
- [ ] 3.5 實作 `components/layout/Header.tsx`（logo 左、登入/登出右、slate-800 背景）
- [ ] 3.6 實作 `components/ui/FlightCard.tsx`（含追蹤 Bell icon 按鈕）

## 4. 頁面佈局骨架

- [ ] 4.1 更新 `app/layout.tsx` 使用新 Header 和 Teal 主色系
- [ ] 4.2 建立搜尋結果頁的左篩選 + 右列表佈局骨架（`components/layout/SearchLayout.tsx`）
- [ ] 4.3 建立登入/註冊頁的置中卡片佈局骨架（`components/layout/AuthLayout.tsx`）
- [ ] 4.4 確認桌機和手機版 RWD 基本可用
