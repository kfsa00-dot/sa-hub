場地借用（體育場地控管系統「借場地」分頁）的主畫面捷徑（跳板頁），做法同 `../sport/`。

- 網址：https://kfsa00-dot.github.io/sa-hub/venue/
- GAS 網頁跑在 Google 的 iframe 裡，直接把系統網址加到主畫面抓不到圖示；從這一頁加到主畫面才有圖示。
- 在瀏覽器開：停在這頁並教人加到主畫面；從主畫面開（standalone）：自動轉到系統。
- 系統網址帶 `?v=borrow`：老師（空況角色）一打開就在「借場地」分頁；管理／編輯者停在即時空況。
- 換系統網址只改 index.html 的 `APP_URL`；改任何檔都要把 sw.js 的 `VERSION` 加一。
- 圖示由 `code/場地控管/借場地入口/make_icon.py` 產生（Pillow 直接畫）：apple-touch-icon 180、icon 192／512 滿版方形，maskable 512 圖案縮 72% 放進安全區。
