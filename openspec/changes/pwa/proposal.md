## Why

使用者（iPhone 14）希望能像使用 App 一樣使用 oysterSkyWorld，而不是每次都要開瀏覽器輸入網址。透過 PWA 設定，使用者可以將網站加入主畫面，開啟後以全螢幕模式運行，體驗接近原生 App。

## What Changes

- 新增 `manifest.json`，設定應用程式名稱、icon 和顯示模式（standalone）
- 新增 Service Worker，提供基本的快取策略
- 設定 iOS Safari meta tags，支援加入主畫面全螢幕模式
- 使用 `next-pwa` 套件整合 Next.js

## Capabilities

### New Capabilities
- `web-app-manifest`: 設定 PWA 基本 metadata 讓瀏覽器識別此為可安裝應用
- `service-worker`: 快取靜態資源，提供基本離線支援

### Modified Capabilities
（無）

## Impact

- 前端安裝 `next-pwa` 套件
- 前端修改 `next.config.js` 加入 PWA 設定
- 前端新增 `public/manifest.json` 和 icon 圖示
- 前端修改 `app/layout.tsx` 加入 iOS meta tags
