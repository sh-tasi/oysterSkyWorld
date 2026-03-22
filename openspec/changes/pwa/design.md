## Context

PWA 讓 oysterSkyWorld 可以安裝到 iPhone 14 主畫面。iOS 16.4+ 已支援 Web Push 通知，但 PWA 安裝的核心價值在於全螢幕模式和快速啟動，不依賴推播通知。

## Goals / Non-Goals

**Goals:**
- 可加入 iPhone 主畫面，開啟後全螢幕（無瀏覽器 UI）
- 靜態資源快取，減少載入時間
- 離線時顯示友善提示頁面（非全功能離線模式）

**Non-Goals:**
- Web Push 通知（通知透過 Email/Telegram 處理）
- 完整離線功能（機票搜尋需要網路）
- Android 優化（先以 iPhone 為主）

## Decisions

### 1. PWA 實作方式：next-pwa vs. 手動

選擇 **`next-pwa`** 套件。

理由：自動產生 Service Worker，與 Next.js App Router 整合良好，設定簡單。手動寫 Service Worker 複雜且容易出錯。

### 2. 快取策略：NetworkFirst vs. CacheFirst

靜態資源（JS、CSS、圖片）用 **CacheFirst**，API 請求用 **NetworkFirst**（機票資料必須即時）。

### 3. iOS 全螢幕設定

在 `app/layout.tsx` 加入：
```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
```

Manifest 的 `display: "standalone"` 在 iOS Safari 加入主畫面時生效。

## Risks / Trade-offs

- **iOS Service Worker 限制**（快取上限 50MB）→ 只快取必要靜態資源
- **next-pwa 與 Next.js 版本相容性**→ 安裝前確認版本相容；若有問題，降級使用 `@ducanh2912/next-pwa`
- **開發環境 Service Worker 干擾**→ `next-pwa` 預設在開發環境停用，無問題
