---
name: to-html
description: 將指定的 Markdown、規格書或技術文件轉換為去 AI 味（unslop）、附帶無陰影架構/流程/時間軸 SVG 圖表（diagram-design）且支援亮/暗雙主題即時切換的單頁 HTML。只要使用者要求將文件轉為單頁 HTML、套用亮暗雙主題配色名詞庫、製作可切換深淺色與同步變色 SVG 的技術/維運網頁報告，或明確呼叫 to-html 時即觸發。
---

# to-html

將指定來源文件轉換為結構嚴謹、無 AI 裝飾感（unslop）、含無陰影正交 SVG 圖表（diagram-design）且支援系統／亮色／深色三段切換的單頁 HTML。

## 執行流程（依序檢查，不可跳步）

> **互動原則**：凡是需要使用者決策的步驟，**一律透過選擇題工具（`ask_question`）或編號選項讓使用者點選／選號**，嚴禁丟開放式問句或要求使用者自行打字輸入。

### 1. 驗證來源檔（必要前置條件）
- 確認使用者是否明確指定來源檔案路徑（例如 `.md`、`.txt` 等）。
- **若未指定來源檔或檔案不存在**：
  - 檢查目前工作目錄是否有可轉換的 `.md`／文件檔；若無任何候選檔，或指定路徑不存在，立即明確提示使用者缺少來源檔並**終止任務**（絕不憑空編造內容）。
  - 若使用者未指定但工作目錄內已有 `.md` 檔，可先用選單列出候選檔案及「終止任務」選項供點選；使用者未選取來源檔即終止。

### 2. 選擇圖表引擎並檢查相依技能
**本步驟第一件事：先問使用者流程圖／架構圖要使用哪一種圖表引擎**（用選擇題點選，且必須在檢查或安裝任何相依技能之前詢問；僅當使用者在指令中已明確指定引擎時才可略過詢問）：
  1. `(Recommended) diagram-design`：無陰影正交 SVG，規範嚴格，可用 `verify_geometry.py` 驗證幾何
  2. `archify`：可探索式圖表引擎，支援架構、流程、時序、狀態、ERD 等多種圖型

選定後**只檢查所選的那個引擎**與 `unslop` 是否已安裝（未被選的引擎不檢查、不安裝、不提示）（可查閱可用 skills 清單或 `~/.agents/skills/`、`~/.claude/skills/`）：
- **皆已安裝**：讀取所選引擎與 `unslop` 的 `SKILL.md` 規範並嚴格依循執行。
- **缺少任一或兩者皆無**：
  - 先告知使用者缺少哪個 skill，並**直接列出選項讓使用者點選**：
    1. **不安裝，由 Agent 自行推演設計（建議）** → 立即載入 [references/fallback-design-rules.md](references/fallback-design-rules.md) 繼續執行
    2. **全域安裝缺少的 skill（所有專案可用）** → 執行下列「全域」指令，完成後重新檢查並繼續
    3. **專案安裝缺少的 skill（僅限目前專案）** → 在專案根目錄執行下列「專案」指令，完成後重新檢查並繼續
    4. **暫停任務，我自行安裝** → 提供下列指令後暫停等待
  - 安裝指令（只列出「所選引擎」與 `unslop` 中缺少的那個；`-a '*'` 安裝到所有已支援的 agent）：

    | 範圍 | 缺少的 skill | 指令 |
    |---|---|---|
    | 專案 | `unslop` | `npx skills add https://github.com/heydamir/unslop --skill unslop -y -a '*'` |
    | 專案 | `diagram-design` | `npx skills add https://github.com/cathrynlavery/diagram-design --skill diagram-design -y -a '*'` |
    | 專案 | `archify` | `npx skills add tt-a1i/archify -y -a '*'` |
    | 全域 | `unslop` | `npx skills add https://github.com/heydamir/unslop --skill unslop -y -a '*' -g` |
    | 全域 | `diagram-design` | `npx skills add https://github.com/cathrynlavery/diagram-design --skill diagram-design -y -a '*' -g` |
    | 全域 | `archify` | `npx skills add tt-a1i/archify -y -a '*' -g` |

  - 嚴禁自行搜尋其他來源的同名 skill，必須使用上表的來源。
  - 嚴禁要求使用者打字回覆，必須讓使用者點選或選號。
- **選用 `archify` 時**：
  1. 主頁面內嵌的 SVG 仍須套用本技能第 4 節的圖表規範（無陰影／漸層／發光、顏色一律引用 CSS 變數以便亮暗同步換色）；若 `archify` 預設樣式與此衝突，以本技能規範為準。**配色必須依 [references/archify-theme-map.md](references/archify-theme-map.md) 把 archify 的變數與硬編碼色改為所選主題的 token，不得保留 archify 原生色盤。**對 Modal 內的完整檢視器，需在寫入 `srcdoc` 前注入覆寫樣式。
  2. 同時必須保留 `archify` 的互動檢視能力：將各張由 `archify finalize` 產出的完整原生互動 HTML（含 Live/Still 動態、Semantic Passport 節點檢視、Search/Focus 與縮放平移）內嵌保存於單頁內（例如 `<script type="application/json">` 或 `<template>`，確保單頁可獨立離線開啟），並在圖表容器提供「互動檢視」按鈕（或點擊圖表展開），於點擊時以全螢幕 Modal（`<dialog>` + `<iframe srcdoc>`）開啟完整 Archify 檢視器，且同步外層目前的亮／暗主題。

### 3. 選擇亮／暗雙主題風格
讀取 [references/themes.md](references/themes.md) 取得完整的 30 組「亮／暗雙主題配色名詞庫」：
- **預設風格**：**亮色（暖白紙感）＋ 深色（深石墨）**（第 1 組：通用平衡 Universal Neutral）。
- 若使用者已在指令中明確指定風格名稱、編號或「全部產出」，直接執行；否則**先用 1 題簡潔的 `ask_question` 確認選法**（選項必須互斥且自然，**禁止**把跳號的單一風格與「瀏覽第 1~10 組」混在同一個選單）：
  1. `(Recommended) 使用預設風格：亮色（暖白紙感）＋ 深色（深石墨）`
  2. `依使用場景挑選其他風格`
  3. `全部 30 組配色一次產出`
- 若使用者選擇「依使用場景挑選其他風格」，先選場景分類，再列出該分類下的風格供單選（支持多選時亦可複選）：
  - **技術文件與維運**（第 2、5、6、7、18、24、29、30 組）
  - **長文閱讀與護眼**（第 9、10、11、14、15、16、26 組）
  - **專刊編輯與報告**（第 3、4、19、22、23、27 組）
  - **極簡設計與協作**（第 8、12、13、17、20、21、25、28 組）
- 輸出檔名格式為：`亮色{亮色底中文名詞}|深色{深色底中文名詞}.html`（例如：`亮色暖白紙感|深色深石墨.html`），存放在來源檔同目錄或使用者指定的輸出路徑。

### 4. 版面結構與內容轉換規範
產出的單頁 HTML 必須同時滿足以下四項要求：

1. **雙主題與 SVG 同步切換**
   - 使用 CSS 自訂屬性（`--bg`、`--surface`、`--raised`、`--ink`、`--ink2`、`--muted`、`--soft`、`--accent`、`--accent-ink`、`--accent-tint`、`--link`、`--rule`、`--svg-paper` 等）驅動整頁與所有內嵌 `<svg>`。
   - 預設跟隨系統（`@media (prefers-color-scheme: dark)`），並提供「系統／亮色／深色」三段切換器（狀態保存於 `localStorage`）。
   - 所有文字、次要文字、靜音文字、強調色與連結色在亮／暗兩套底色上皆須通過 WCAG 2.1 **≥ 4.5:1** 對比度（主文字建議 ≥ 7:1）。

2. **自適應寬度與閱讀體驗**
   - 維持適合繁體中文閱讀的寬裕欄寬（桌機內文區約 `880px–920px`，不可過窄）。
   - 表格（`.table-wrap`）與 SVG 圖表容器（`.diagram-figure`）可撐寬至主欄全寬顯示。
   - 行動裝置自動收合為單欄；SVG 外層包覆 `overflow-x: auto` 容器，且 `<svg>` 設定 `min-width` 等於 `viewBox` 寬度，避免縮放擠壓文字或撐破頁面。

3. **資訊結構**
   - 頂部優先放置 **TL;DR 核心結論**（結論導向摘要＋不對稱關鍵指標列，避免 3 張等寬裝飾卡片）。
   - 桌機版左側附固定式簡潔目錄（`240px`），支援捲動高亮當前章節；行動版改為頂部精簡列。
   - 完整保留來源文件所有核心事實、數據、時限、條文出處與待辦清單，不得擅自刪減或捏造數據。

4. **圖表與去 AI 味（所選圖表引擎 `diagram-design`／`archify` ＋ `unslop`）**
   - 將原文中的系統架構、業務流程、合規應變或時程里程碑轉為 1–3 張**無陰影、無漸層、無發光**的內嵌 SVG 圖表。
   - SVG 嚴格遵守 4px 網格、正交圓角連線（`r=8`，箭頭先於節點繪製）、箭頭標籤墊底遮罩（`fill="var(--svg-paper)"`）、繁體中文 ≥ 12px 無襯線字體、每張圖最多 1–2 個強調色焦點。
   - 頁面移除所有 AI 裝飾套路（紫色漸層、發光光暈、漸層文字、卡片陰影、emoji 標籤、全大寫寬字距小標、無意義動畫）。

5. **程式碼區塊語法高亮（若來源含程式碼區塊）**
   - 來源文件含程式碼區塊（如 `csharp`、`ts`、`python`、`bash`、`json`、`sql`、`yaml` 等）時，**必須具備語法高亮**，不可僅以單色純文字 `<pre><code>` 輸出。
   - Token 配色（關鍵字、字串、型別、註解、數字、函式等）**一律引用 CSS 自訂屬性**（如 `--tok-kw`、`--tok-str`、`--tok-type`、`--tok-comment`、`--tok-num`、`--tok-fn`），確保隨亮／暗主題即時切換，且在兩套程式碼底色（`--code-bg`）上皆達 WCAG 2.1 **≥ 4.5:1** 對比度。
   - 須支援**純離線單頁開啟**（於產出時直接標記語法 token `<span>` 或內嵌輕量離線著色邏輯，不得僅依賴外部 CDN 載入高亮腳本）；可於區塊頂欄附註語言名稱與簡潔複製按鈕（無 emoji、無發光）。

### 5. 產出後自我檢核
在交付 HTML 前確認：
- [ ] 副檔名確為 `.html`（未夾帶多餘中括號或符號）。
- [ ] 亮色／深色／系統三段切換可正常運作，且 SVG 背景、框線、文字與箭頭同步換色。
- [ ] 若選用 `diagram-design` 且環境有 `diagram-design/scripts/verify_geometry.py`，執行檢查確認為 `0 finding(s)`。
- [ ] 若選用 `archify`，確認每張圖表皆可點擊展開完整的 Archify 互動檢視器 Modal，且亮／暗主題與外層同步。
- [ ] 若選用 `archify`，切換亮／暗後，頁內 SVG 與 Modal 內檢視器的底色、節點色、箭頭色皆等於所選主題 token，未殘留 archify 原生 slate／emerald／violet 色。
- [ ] 若來源文件含程式碼區塊，確認已具備語法高亮、token 顏色隨亮／暗主題同步切換，且離線開啟可正常顯示。
- [ ] 原文所有核心事實、數字與表格皆完整保留。
