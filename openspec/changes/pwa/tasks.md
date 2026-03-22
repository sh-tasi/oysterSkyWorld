## 1. 套件安裝與設定

- [ ] 1.1 安裝 `next-pwa` 套件（`npm install next-pwa`）
- [ ] 1.2 修改 `next.config.js`，加入 `withPWA` wrapper 和 `dest: 'public'` 設定
- [ ] 1.3 確認 `public/_worker.js` 和 `public/workbox-*.js` 加入 `.gitignore`（由 next-pwa 自動產生）

## 2. Web App Manifest

- [ ] 2.1 建立 `public/manifest.json`（name: "oysterSkyWorld", short_name: "oysterSkyWorld", display: "standalone", background_color, theme_color）
- [ ] 2.2 準備 PWA icon（至少 192x192 和 512x512 PNG），放入 `public/icons/`
- [ ] 2.3 在 `app/layout.tsx` 加入 `<link rel="manifest" href="/manifest.json">`

## 3. iOS Safari 支援

- [ ] 3.1 在 `app/layout.tsx` 加入 `apple-mobile-web-app-capable` meta tag
- [ ] 3.2 加入 `apple-mobile-web-app-status-bar-style` meta tag
- [ ] 3.3 加入 `apple-touch-icon` link tag 指向 icon

## 4. 離線頁面

- [ ] 4.1 建立 `public/offline.html`，顯示離線提示訊息
- [ ] 4.2 在 `next-pwa` 設定中指定 `fallbacks: { document: '/offline.html' }`

## 5. 測試

- [ ] 5.1 在 iPhone 14 Safari 測試「加入主畫面」功能，確認全螢幕模式正常
- [ ] 5.2 使用 Chrome DevTools Lighthouse 確認 PWA 分數通過
