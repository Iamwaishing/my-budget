# 個人資金預算與記賬（離線 PWA ＋ Google Sheets 自動同步）

支援 iPhone 主畫面全螢幕離線使用、多張信用卡截數／還款日每日現金流推算、滑竿互動模擬，以及私人密碼保護的 Google Sheets 自動同步。

## 檔案結構

- `index.html` — 零外部依賴、支援淺色／深色模式與無網絡啟動的主應用程式
- `manifest.json` — PWA 設定檔（主畫面圖示與全螢幕顯示）
- `sw.js` — Service Worker 離線快取程式（飛行模式都可秒開）
- `apple-touch-icon.png` / `icon-192.png` / `icon-512.png` — iPhone 及 Android App 圖示
- `google-apps-script/Code.gs` — 貼入自己 Google Sheet 的同步後端程式碼

## 私隱說明

本儲存庫**不包含任何個人帳目、Google Sheet 網址或密碼**。你的同步網址與私人密碼只儲存在你個人手機／電腦的瀏覽器本機內，Google Sheet 可維持私人權限（Private）。
