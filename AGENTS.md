---
description: 想享能量美學工作坊 (Joy & Enjoy) 官方網站專案架構、data.json 規格與維護原則
---

# 想享能量美學工作坊（Joy & Enjoy）網站專案指南

本專案為「想享能量美學工作坊」官方網站，採用純靜態前端單頁架構（`index.html` + 外掛 `data.json`），部署於 GitHub Pages（`https://github.com/joyenjoy888/joy_enjoy`）。請一律使用**繁體中文**與使用者溝通。

---

## 1. 品牌與固定資訊

- **品牌名稱**：想享能量美學工作坊 Joy & Enjoy
- **實體門市**：高雄市左營區博愛二路646號（漢神巨蛋正對面）
- **營業時間**：週一至週六 11:00–19:30（週日公休，採預約制）
- **7-11 賣貨便**：`https://myship.7-11.com.tw/general/detail/GM2505047454173`
- **SimplyBook 線上預約**：`https://joyenjoy.simplybook.asia/`
- **LINE 官方客服**：`https://page.line.me/368ilvof`

---

## 2. 檔案結構與技術架構

- `index.html`：單頁網站主程式（Tailwind CSS CDN + 原生 JavaScript）。載入時透過 `loadExternalData()` 執行 `fetch('./data.json?v=' + Date.now())` 讀取最新內容，並同步寫入 `localStorage` 作為備援。
- `data.json`：**網站內容的唯一主要資料來源**。日常文字、圖片、活動、產品與課程更新皆優先維護此檔。
- `img/`：商品與課程圖片目錄（命名慣例：`S_*.jpg` 心生／心宇、`T_*.jpg` 天使肌、`H_*.jpg` 黃金梳、`K_*.jpg` 沙龍課程）。
- 根目錄 `Logo_*.jpg`：品牌 Logo 圖片。

> **架構原則**：維持純靜態 HTML + JSON 結構，不引入需建置打包的框架（如 Vite / React build），確保修改完直接推送 GitHub Pages 即可上線。

---

## 3. 開發與維護原則

1. **優先以 `data.json` 驅動內容**
   - 網頁各主要區塊的文案、圖片與連結皆應可透過編輯 `data.json` 維護，避免寫死在 `index.html`。
   - 若未來在 `data.json` 新增區塊或欄位，須同步更新 `index.html` 內的：
     - `DEFAULT_*` 預設值與 `localStorage` 鍵值
     - `loadExternalData()`、`saveAll()`、`exportAllData()`、`importAllData()`、`resetToOfficialDefaults()`
     - 後台 CMS 對應設定面板（確保從後台匯出 `data.json` 不會遺失任何欄位）
2. **`.json` 文字欄位支援 HTML 格式**
   - 標題、內文、活動與商品／課程說明皆支援直接撰寫 HTML（如 `<b>`、`<br>`、`<span class="text-amber-700">`、`<a href="...">`）。
   - 任何會放進 HTML 屬性（例如 `alt="..."`、`title="..."`）的值，必須先經過 `stripHtml()` 處理，避免標籤或引號造成破版。
3. **導覽列與介面規範**
   - **頁首右側按鈕**：僅保留 `[🛒 7-11 賣場]` 與 `[📅 線上預約]`，**不要**在頁首放後台齒輪圖示（後台入口僅保留於頁尾低調的 `⚙️`）。
   - **`{類別查詢}` 篩選列**：僅在「公司產品」與「服務課程」頁面顯示；切換至「形象首頁」與「後台管理」時必須隱藏。
   - **選單高亮同步**：切換頁面時須同時更新桌機版（`.nav-btn`）與行動版（`.mob-nav-btn`）的 `.active` 樣式。
   - **卡片簡潔原則**：商品與課程縮圖卡片上**不顯示** `📷 x張圖` 浮水印標籤；點開卡片後的詳情 Modal 則完整保留多圖輪播功能。

---

## 4. `data.json` 欄位結構速查

- **`homeConfig`**（首頁 Hero 形象區）
  - `badge`：頂部膠囊標籤（支援 HTML，可留空）
  - `title`：主標題（支援 HTML）
  - `desc`：品牌簡介內文（支援 HTML）
  - `heroImage` / `heroImageEnabled`：形象主圖路徑（如 `./img/hero.jpg`）與開關（`"on"` / `"off"` 或 `true` / `false`；留空或設為 `"off"` 即隱藏）
  - `bgImage` / `bgImageEnabled`：首頁背景圖路徑與開關（留空或設為 `"off"` 即使用預設淺米漸層）
- **`bannerConfig`**（首頁「熱門活動與最新消息」雙欄）
  - `card1`、`card2`：各含 `title`、`tag`、`desc`、`img`、`btnText`、`btnLink`
- **`philosophyConfig`**（底部 Philosophy 三欄：天然植萃／經絡調理／實體旗艦）
  - `subtitle`、`heading`
  - `items`（陣列）：每欄含 `icon`、`title`、`desc`、`img`（可留空）、`mapEmbedUrl`（可填入 Google 地圖嵌入網址或 `<iframe>` 片段，優先於 `img` 顯示；兩者皆留空時僅顯示文字卡片）
- **`products`**（四大系列：`hair` 心生護髮、`skin` 心宇蘊膚、`angel` 天使肌、`tools` 筋膜梳理工具）
- **`services`**（沙龍服務課程，含 `price`、`duration`、`images`、`link`）
- **`categoryTags`**（類別篩選標籤清單）

---

## 5. 本機測試與上線流程

- **本機預覽**：請透過本機 HTTP 伺服器（例如 VS Code Live Server）開啟 `index.html`，勿直接雙擊以 `file://` 開啟（瀏覽器會因 CORS 阻擋 `fetch('./data.json')`）。
- **部署上線**：將變更後的 `index.html`、`data.json` 與新增圖檔 commit 並 push 至 GitHub，等待 GitHub Pages 更新完成後以 `Ctrl + F5` 強制重新整理驗證。
