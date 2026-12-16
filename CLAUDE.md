# 學務處查詢系統入口（sa-hub）— Claude 專案規範

> 這份檔案給 Claude Code 讀，記錄長期規則。操作說明給人看的版本在 `README.md`。
> 標記「待確認」的項目是目前無法從程式或紀錄確定的資訊，不得自行猜測補上。

## 1. 用途與核心功能

光復國小學務處各查詢系統的**手機入口 PWA**，正式網址：https://kfsa00-dot.github.io/sa-hub/

核心功能（都在 `index.html`）：

- `SITES` 陣列 → 依分類分區顯示卡片，點擊開新分頁前往各系統
- 搜尋框即時過濾（比對名稱與分類）
- 「常用」星號，存在 localStorage `sa-hub-favorites`，跨分頁同步
- 安裝到主畫面提示（Android 一鍵安裝、iOS 顯示步驟），關閉記錄在 `sa-hub-install-dismissed`
- 深色模式跟隨系統、離線可開（Service Worker）
- 頁尾「你沒有存取權」提示、推廣用 `qr.png`

## 2. 技術架構

- **純靜態**：原生 HTML / CSS / JavaScript，**無 build tool、無 npm、無框架**；入口本身不載入任何外部 script / css。
- 部署在 GitHub Pages「專案頁」子路徑 `/sa-hub/`，所以**所有路徑一律相對（`./`）**。

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 入口全部 CSS / JS；**唯一要維護的資料是最上方的 `SITES` 陣列** |
| `sw.js` | Service Worker：network-first；只處理入口自己的檔案（`isPortalPath()`）；快取名 `sa-hub-<VERSION>` |
| `manifest.webmanifest` | PWA 設定，`start_url` / `scope` 都是 `./` |
| `icons/`、`qr.png` | 圖示與 QR，由 `tools/make_icons.py`、`tools/make_qr.py` 產生 |
| `tools/check.py` | 部署前檢查（SITES 格式、檔案與圖示、VERSION 規則、執行 SW 測試） |
| `tools/test_sw.js` | Service Worker 行為測試，用 macOS 內建 jsc 執行 |

### 同一個 repo 裡、但**不屬於入口**的子系統

各自有原始專案，改它們之前要先問使用者，入口的維護工作不得順手修改。

| 目錄 | 內容 | 原始專案 / 備註 |
| --- | --- | --- |
| `xt/` | 巡堂觀課系統的主畫面捷徑（跳板頁），自有 SW，快取前綴 `xt-launch-` | 原始碼位置：**待確認** |
| `sport/` | 運動專長檢核的主畫面捷徑，自有 SW，快取前綴 `sport-launch-` | 圖示素材在 `code/運動專長檢核/素材/`；見 `sport/README.md` |
| `venue/` | 體育場地控管「借場地」的主畫面捷徑，自有 SW，快取前綴 `venue-launch-`（2026-12 新增） | 圖示產生程式在 `code/場地控管/借場地入口/make_icon.py`；見 `venue/README.md` |
| `incident/` | 校園事件流程檢核系統（單檔 React，unpkg CDN + SRI），無 SW | 原始開發資料夾 `code/校園事件流程檢核系統/`，改版後複製過來 |

## 3. 指令

| 用途 | 指令 |
| --- | --- |
| 啟動（本機預覽） | `python3 -m http.server 8000`，開 http://localhost:8000/ |
| 啟動（要測 Service Worker 的子路徑行為） | 在暫存資料夾建 `sa-hub` 指向本專案的 symlink，對暫存資料夾跑 `python3 -m http.server`，開 `/sa-hub/` |
| 建置 | 無（純靜態） |
| 測試 | `python3 tools/check.py`（全部通過結束碼 0；SW 測試需要 macOS 的 jsc） |
| 重產圖示 / QR | `python3 tools/make_icons.py`、`python3 tools/make_qr.py`（需 Pillow、segno） |
| 部署 | `git push origin main` → GitHub Pages（Deploy from branch：main / root），約 1～3 分鐘生效 |

部署補充：

- 這台 Mac 的 git 已可直接 push：GitHub 帳號 `kfsa00-dot` 的 fine-grained 權杖存在 macOS 鑰匙圈。權杖到期日：**待確認**。到期時 push 會出現 `Authentication failed`，請使用者重產權杖。
- GitHub 帳號是 **`kfsa00-dot`**，不是 `s9300291-claude`。
- 驗證線上版本時，Pages 的 CDN 有 `max-age=600`，`curl` 要加查詢字串（例如 `?cb=時間戳`）才看得到最新內容。

## 4. 不得破壞的既有功能

1. **相對路徑**：manifest 的 `start_url` / `scope`、SW 註冊 `./sw.js`（scope `./`）、所有 `<link>` 都用 `./`。
2. **`SITES` 的 `id` 不得更改**（是常用星號的識別碼，改了使用者的星號會失效）；新增項目的 `id` 不可重複。
3. 連結一律 `target="_blank" rel="noopener"`，**絕不用 iframe 內嵌**。
4. 可點擊元素最小 48px 高、`env(safe-area-inset-*)`、系統字體含 "PingFang TC" / "Noto Sans TC"、深色模式、按下回饋。
5. **改了 `index.html` 內容就必須把 `sw.js` 的 `VERSION` 加一**（2026-09 事故：沒加版本，手機斷一次網路就卡在舊清單）。`tools/check.py` 會檢查。
6. SW 只能處理 `isPortalPath()` 允許的入口檔案，**不得攔截** `xt/`、`sport/`、`venue/`、`incident/`；activate 只能刪 `sa-hub-` 開頭的快取（2026-10 事故：攔截範圍過大，`/sa-hub/sport` 變錯誤頁）。
7. localStorage key `sa-hub-favorites`、`sa-hub-install-dismissed` 不得改名。
8. 頁尾提示文字「若出現『你沒有存取權』，請在 Google 頁面右上角切換為校內帳號（@kfps.tp.edu.tw）。」保留。
9. 不任意變更介面風格與操作習慣。

## 5. 存取權限、個資、資安、正式環境

- **`main` 就是正式環境**：push 即上線，沒有測試站。所有部署都要經過第 6 節的人工審核。
- 任何檔案都**不得寫入帳號、密碼、金鑰、權杖或學生個資**；`SITES` 只放公開網址。鑰匙圈裡的權杖不得讀出、印出或寫入檔案。
- 各查詢系統的存取權由它們自己的 Google 登入控管；入口不做、也不得嘗試繞過任何存取控制。
- `incident/` 處理霸凌、性平等**敏感案件**，資料只存在使用者瀏覽器。不得加入上傳、遙測或任何把資料送出的程式，不得讀取或索取真實案件資料，測試只用假資料。
- 入口本身不得新增外部 script / css。`incident/` 的 CDN 版本若要更動，必須同時更新 SRI。
- 驗證時若在使用者的 Chrome 註冊了 Service Worker 或建立快取（例如本機子路徑測試），驗完要 unregister、清掉快取。

## 6. 修改規則

### 修改前

1. `git status` 必須乾淨；`git fetch` 確認與 `origin/main` 同步（其他 Claude session 也會推這個 repo，例如新增子系統）。
2. 跑 `python3 tools/check.py` 取得基線，記下原本就失敗的項目。
3. 讀過要改的整個檔案，確認影響範圍（尤其 `sw.js` 會影響所有已安裝的裝置）。

### 修改後

1. `python3 tools/check.py` 必須全部通過；改了 SW 行為要在 `tools/test_sw.js` 補對應測試。
2. 介面變更：用預覽面板看 375px（淺色、深色）與 1024px 寬。
3. SW 變更：預覽面板會封鎖 SW，要在真的 Chrome 用本機 `/sa-hub/` 子路徑驗證，驗完清除。
4. 部署後：繞過 CDN 確認線上 `sw.js` 版本，並在真的 Chrome 確認舊快取被汰換、子系統路徑正常。

### 人工審核（需要使用者明確同意）

- **commit、push、部署**：使用者明確說要部署（例如「部署上線」）才做。
  例外：使用者要求「加入／修改某個查詢系統」時，依過去往例視為同意改完即部署，但仍要先跑 `check.py`。
- 新增、移除 `SITES` 項目，改分類、名稱、備註：照使用者指示；分類歸屬有疑問時可先自行判斷並在回報中說明。
- 修改 `xt/`、`sport/`、`venue/`、`incident/`：先問。
- 刪除檔案、改 GitHub 設定（Pages、權限）、更換權杖：先問。

### 原則

- **最小必要修改**、每項修改要有**可驗證的效益**；找不到可驗證的改善就不改。
- 不做大規模重構、不引入 build tool / 框架 / 外部相依。
- 自主維護請用 `/maintain`（個人 Skill，見 `~/.claude/skills/maintain/SKILL.md`），紀錄寫在本專案的 `OPTIMIZATION_LOG.md`。

## 7. 待確認

- `xt/` 的原始碼位置與負責的專案資料夾
- GitHub 權杖到期日
- 除了 Claude session 之外，是否還有其他人直接修改這個 repo
