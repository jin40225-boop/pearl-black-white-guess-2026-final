# 黑白猜大賽第二屆活動網站

這是活動當天使用的靜態投影簡報網站。入口頁會導向 `活動當天最終版.html`，正式上線只發布活動當天需要的檔案。

## 線上網址

- GitHub repo: https://github.com/jin40225-boop/pearl-black-white-guess-2026-final
- GitHub Pages: https://jin40225-boop.github.io/pearl-black-white-guess-2026-final/

## 使用方式

- 開啟 `index.html` 進入最終版投影簡報。
- 簡報內可用鍵盤左右鍵切換頁面，數字鍵可跳到指定頁。
- 第 7 頁可同步 Google Sheet 名單，也保留 `sheet-snapshot.csv` 作為網路不穩時的基準名單。
- 第 7 頁按「隨機產生對戰表」後開始操作賽程。

## 主要檔案

- `活動當天最終版.html`：正式投影簡報與互動賽程。
- `deck-stage.js`：簡報舞台與鍵盤控制。
- `assets/black-white-guess-rules.png`：黑白猜規則說明圖。
- `贊助獎品照片/`：本次獎品與贊助頁照片。
- `vendor/`：本機 React/Babel 依賴，避免活動現場被外部 CDN 影響。
- `docs/PROJECT_BASELINE.md`：目前可用狀態與驗收基準。
- `docs/PROGRESS_LOG.md`：修改與部署進度。
