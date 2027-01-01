KnitFlow — 免費 iPhone Row Tracker

檔案：
- index.html：App 本體
- manifest.webmanifest、sw.js：安裝到主畫面與離線快取設定

目前功能：
- 建立多個編織專案
- 貼上 Pattern，按換行拆成 Row
- 每行勾選完成、選取目前行
- Row counter
- 每行獨立 Stitch counter 與目標針數
- 自動儲存在瀏覽器
- JSON 備份與還原

iPhone 使用：
1. 將這些檔案放到支援 HTTPS 的靜態網站空間（例如 GitHub Pages）。
2. 用 iPhone Safari 開啟網站。
3. 點分享 → 加入主畫面。

注意：
- 這是第一版原型，Pattern 拆分是依照換行，不是 AI 語意解析。
- 複雜的 pattern repeat、圖表、PDF 匯入尚未實作。
- 資料存在該網站的 Safari 本機儲存空間；清除網站資料前請先匯出 JSON 備份。
