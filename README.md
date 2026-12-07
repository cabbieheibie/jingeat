# JingEat v1.0.0

個人減脂飲食管理 PWA。資料只存在手機本機（IndexedDB），不連網、不呼叫任何 API。

## 檔案
- index.html：整個 App（單檔）
- sw.js：Service Worker（離線）
- manifest.webmanifest、icons/：安裝到主畫面用

## 在電腦上試跑
python3 -m http.server 8123
然後開 http://localhost:8123

## 放到 iPhone
PWA 必須走 https（localhost 除外）。把整個資料夾放到 GitHub Pages 或任何 https 主機，
用 Safari 開啟 → 分享 → 加入主畫面。第一次開啟後即可離線使用。

## 備份
設定 → 匯出備份（JSON）。每 7 天未備份，今日畫面會跳提醒。
