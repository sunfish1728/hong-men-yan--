# CLAUDE.md（專案記憶）

## 專案
- 「8-bit鴻門求生記」：以《鴻門宴》課文出題的 3D 闖關網頁遊戲（手機直式優先，繁體中文）。
- 倉庫：sunfish1728/hong-men-yan--（公開）
- 網址（GitHub Pages 開啟後）：https://sunfish1728.github.io/hong-men-yan--/

## 檔案
- `index.html`：整個遊戲（樣式、題庫、音效、3D 畫面、流程都在這一個檔案）。
- `.nojekyll`：讓 GitHub Pages 原樣發布。
- 外部相依只有 cdnjs 的 three.js r128。

## index.html 內部分段（依序）
1. CSS 與畫面元素
2. 場景資訊 `SCENES` 與題庫 `STAGES`（7 關，改題目改這裡）
3. 音效與背景音樂（Web Audio 即時合成）
4. 3D 畫面 `World3D`
5. 遊戲流程與規則（`ENDING_DANCE_SRC` 是滿血結局圖片）

## 來源
- 2026-12-29 由使用者上傳的單一檔案原樣匯入，程式內註解提到的 game.js / world3d.js 已合併在此檔。

## 開發
- 直接用瀏覽器開 `index.html` 即可測試。
- 工作分支：claude/zen-allen-q5t809；未經使用者同意不推到 main、不開 PR。
- 與使用者用中文溝通，避免艱深術語。
