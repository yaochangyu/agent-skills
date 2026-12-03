# to-html

**繁體中文** | [English](README.md)

將 Markdown、規格書或技術文件轉換為結構嚴謹、無 AI 裝飾感（`unslop`）、內嵌無陰影正交 SVG 圖表（`diagram-design`），且支援**系統／亮色／深色**三段即時切換的單頁 HTML。

## 核心特色

- **亮／暗雙主題與 SVG 同步換色**
  - 透過 CSS 自訂屬性（`--bg`、`--surface`、`--ink`、`--accent`、`--svg-paper` 等）驅動整頁與所有內嵌 `<svg>`。
  - 預設跟隨作業系統色彩偏好（`prefers-color-scheme: dark`），並提供「系統／亮色／深色」三段切換器（狀態保存於 `localStorage`）。
  - 亮／暗兩套底色上的主文、次文、輔助文字、強調色與連結皆符合 WCAG 2.1 **≥ 4.5:1** 對比度（主文字 ≥ 7:1）。
- **內建 30 組亮／暗雙主題配色名詞庫**
  - 涵蓋通用平衡、維運工程、雜誌專刊、長文護眼、極簡設計等風格，支援單選、依場景挑選或一次產出全部 30 組。
- **去 AI 味排版與繁中閱讀體驗**
  - 移除紫色漸層、發光光暈、漸層文字、卡片陰影、emoji 標籤、全大寫寬字距小標與無意義動畫。
  - 桌機版內文欄寬約 `880px–920px`，左側附 `240px` 固定式章節目錄（支援捲動高亮），頂部優先呈現 TL;DR 核心結論與不對稱關鍵指標列；行動版自動收合為單欄。
- **工程化無陰影 SVG 圖表**
  - 將原文中的系統架構、業務流程或時程里程碑轉為 1–3 張內嵌 SVG，嚴格遵守 `4px` 網格、正交圓角折線（`r=8`）、箭頭標籤墊底遮罩與繁體中文 ≥ 12px 無襯線字體。

---

## 目錄結構

```text
to-html/
├── SKILL.md                             # Skill 主定義與執行流程規範
├── README.md                            # 英文說明文件
├── README.zh-TW.md                      # 繁體中文說明文件
├── references/
│   ├── themes.md                        # 30 組亮／暗雙主題配色名詞庫與檔名規則
│   └── fallback-design-rules.md         # 未安裝 diagram-design / unslop 時的缺省設計規範
└── tests/
    ├── aspnet-core-best-practices.md    # Context7 測試素材（ASP.NET Core 最佳實踐）
    └── screenshots/                     # Playwright 亮／暗雙主題與 SVG 截圖
```

---

## 使用方式

### 觸發時機

在支援 Agent Skills 的環境中，當提出以下需求時即會觸發本技能：

- 明確呼叫 `to-html`
- 要求將指定的 `.md`、規格書或技術文件轉換為單頁 HTML
- 要求套用亮／暗雙主題配色名詞庫，或製作可切換深淺色與同步變色 SVG 的技術／維運網頁報告

### 執行流程

1. **驗證來源檔**：確認指定的來源檔案路徑存在（未指定時會列出目前工作目錄中的候選 `.md`／文件檔供選擇；無檔案則終止，不憑空編造內容）。
2. **檢查相依技能**：檢查環境是否已安裝 `diagram-design` 與 `unslop`。
   - 若兩者皆已安裝，直接依循兩者的 `SKILL.md` 執行。
   - 若缺少任一項，會提供選單選擇：**由 Agent 依 `references/fallback-design-rules.md` 自行推演設計（建議）**，或先暫停安裝相依技能。
3. **選擇雙主題風格**：可直接指定風格名稱、編號或「全部產出」，或透過互動選單從預設風格、四大使用場景或全部 30 組中挑選。
4. **轉換為單頁 HTML**：完整保留原文核心事實、數據、時限、條文出處與待辦清單，並產出符合版面與 SVG 規範的 HTML 檔案。
5. **產出後自我檢核**：確認 `.html` 副檔名正確、三段主題切換與 SVG 變色正常、內容完整保留；若環境有 `diagram-design/scripts/verify_geometry.py`，會執行幾何檢查確認為 `0 finding(s)`。

---

## 亮／暗雙主題配色總覽

完整配色表請參閱 [references/themes.md](references/themes.md)。

- **預設風格**：第 1 組 **通用平衡（Universal Neutral）** — 亮色「暖白紙感」＋ 深色「深石墨」
- **場景分類**：
  - **技術文件與維運**：第 2、5、6、7、18、24、29、30 組
  - **長文閱讀與護眼**：第 9、10、11、14、15、16、26 組
  - **專刊編輯與報告**：第 3、4、19、22、23、27 組
  - **極簡設計與協作**：第 8、12、13、17、20、21、25、28 組
- **輸出檔名格式**：`亮色{亮色底中文名詞}|深色{深色底中文名詞}.html`  
  範例：`亮色暖白紙感|深色深石墨.html`

---

## 相依技能與缺省機制

本技能設計上搭配以下兩個技能運作：

- `diagram-design`：SVG 幾何、正交連線與圖層繪製規範
- `unslop`：去 AI 味視覺與排版規範

若使用者的環境未安裝上述技能且選擇不額外安裝，Agent 會自動載入 [references/fallback-design-rules.md](references/fallback-design-rules.md)，依據內建的 `4px` 格線、中性色階、單一強調色、無障礙 SVG 外框與正交連線規則完成推演與產出。

---

## 實測驗證與 30 組風格預覽

### 測試素材與驗證結果

- **測試來源檔**：[tests/aspnet-core-best-practices.md](tests/aspnet-core-best-practices.md)（透過 Context7 查詢 `/dotnet/aspnetcore.docs` 與 `/davidfowl/aspnetcorediagnosticscenarios` 彙整，涵蓋 `IHttpClientFactory`、EF Core I/O、DI 生命週期、Middleware 管線與循序／流程圖）。
- **對比度驗證**：全部 30 組（60 套亮／暗配色）皆通過 WCAG 2.1 對比度檢核（主文字 ≥ 7:1，其餘文字、強調色與連結 ≥ 4.5:1）。
- **SVG 幾何驗證**：執行 `diagram-design/scripts/verify_geometry.py`，結果為 `0 finding(s)`。

### SVG 雙主題同步變色實例（#01 預設風格）

| 圖表類型 | 亮色（暖白紙感） | 深色（深石墨） |
|---|---|---|
| **請求外部資源循序圖** | ![循序圖亮色](tests/screenshots/01-svg-1-light.png) | ![循序圖深色](tests/screenshots/01-svg-1-dark.png) |
| **軟體生命週期與背景任務安全邊界** | ![生命週期亮色](tests/screenshots/01-svg-2-light.png) | ![生命週期深色](tests/screenshots/01-svg-2-dark.png) |
| **Reverse Proxy 後方 Middleware 管線** | ![管線圖亮色](tests/screenshots/01-svg-3-light.png) | ![管線圖深色](tests/screenshots/01-svg-3-dark.png) |

### 全部 30 組亮／暗雙主題頁面截圖

| 編號 | 配色風格 | 亮色主題截圖 | 深色主題截圖 | 對應輸出檔名 |
|---:|:---|:---|:---|:---|
| #01（預設） | **通用平衡**<br><sub>Universal Neutral</sub> | ![暖白紙感](tests/screenshots/01-light.png)<br><sub>亮色：暖白紙感</sub> | ![深石墨](tests/screenshots/01-dark.png)<br><sub>深色：深石墨</sub> | `亮色暖白紙感|深色深石墨.html` |
| #02 | **維運工程**<br><sub>Deep Slate</sub> | ![冷灰霧白](tests/screenshots/02-light.png)<br><sub>亮色：冷灰霧白</sub> | ![深海墨藍](tests/screenshots/02-dark.png)<br><sub>深色：深海墨藍</sub> | `亮色冷灰霧白|深色深海墨藍.html` |
| #03 | **雜誌專刊**<br><sub>Editorial Ivory</sub> | ![象牙白](tests/screenshots/03-light.png)<br><sub>亮色：象牙白</sub> | ![暖炭黑](tests/screenshots/03-dark.png)<br><sub>深色：暖炭黑</sub> | `亮色象牙白|深色暖炭黑.html` |
| #04 | **財經分析**<br><sub>Newsprint</sub> | ![淡報紙粉](tests/screenshots/04-light.png)<br><sub>亮色：淡報紙粉</sub> | ![深炭灰](tests/screenshots/04-dark.png)<br><sub>深色：深炭灰</sub> | `亮色淡報紙粉|深色深炭灰.html` |
| #05 | **現代開發**<br><sub>Obsidian</sub> | ![純淨冷白](tests/screenshots/05-light.png)<br><sub>亮色：純淨冷白</sub> | ![黑曜石](tests/screenshots/05-dark.png)<br><sub>深色：黑曜石</sub> | `亮色純淨冷白|深色黑曜石.html` |
| #06 | **工業藍圖**<br><sub>Industrial</sub> | ![砂岩米灰](tests/screenshots/06-light.png)<br><sub>亮色：砂岩米灰</sub> | ![槍鐵灰](tests/screenshots/06-dark.png)<br><sub>深色：槍鐵灰</sub> | `亮色砂岩米灰|深色槍鐵灰.html` |
| #07 | **終端日誌**<br><sub>Typewriter</sub> | ![打字機米紙](tests/screenshots/07-light.png)<br><sub>亮色：打字機米紙</sub> | ![深黑棕](tests/screenshots/07-dark.png)<br><sub>深色：深黑棕</sub> | `亮色打字機米紙|深色深黑棕.html` |
| #08 | **瑞士建築**<br><sub>Swiss Mono</sub> | ![水泥灰白](tests/screenshots/08-light.png)<br><sub>亮色：水泥灰白</sub> | ![純黑](tests/screenshots/08-dark.png)<br><sub>深色：純黑</sub> | `亮色水泥灰白|深色純黑.html` |
| #09 | **黑板筆記**<br><sub>Sage Chalk</sub> | ![鼠尾草淡灰](tests/screenshots/09-light.png)<br><sub>亮色：鼠尾草淡灰</sub> | ![黑板灰綠](tests/screenshots/09-dark.png)<br><sub>深色：黑板灰綠</sub> | `亮色鼠尾草淡灰|深色黑板灰綠.html` |
| #10 | **經典護眼**<br><sub>Solarized</sub> | ![奶油米黃](tests/screenshots/10-light.png)<br><sub>亮色：奶油米黃</sub> | ![深藍綠](tests/screenshots/10-dark.png)<br><sub>深色：深藍綠</sub> | `亮色奶油米黃|深色深藍綠.html` |
| #11 | **復古書頁**<br><sub>Kindle Sepia</sub> | ![柔黃羊皮紙](tests/screenshots/11-light.png)<br><sub>亮色：柔黃羊皮紙</sub> | ![深烘焙咖啡](tests/screenshots/11-dark.png)<br><sub>深色：深烘焙咖啡</sub> | `亮色柔黃羊皮紙|深色深烘焙咖啡.html` |
| #12 | **北歐雪霧**<br><sub>Nord</sub> | ![雪霧冷白](tests/screenshots/12-light.png)<br><sub>亮色：雪霧冷白</sub> | ![極夜灰藍](tests/screenshots/12-dark.png)<br><sub>深色：極夜灰藍</sub> | `亮色雪霧冷白|深色極夜灰藍.html` |
| #13 | **柔霧拿鐵**<br><sub>Catppuccin</sub> | ![柔霧拿鐵](tests/screenshots/13-light.png)<br><sub>亮色：柔霧拿鐵</sub> | ![柔暮深灰](tests/screenshots/13-dark.png)<br><sub>深色：柔暮深灰</sub> | `亮色柔霧拿鐵|深色柔暮深灰.html` |
| #14 | **日式和紙**<br><sub>Washi</sub> | ![淡灰綠和紙](tests/screenshots/14-light.png)<br><sub>亮色：淡灰綠和紙</sub> | ![墨汁深灰](tests/screenshots/14-dark.png)<br><sub>深色：墨汁深灰</sub> | `亮色淡灰綠和紙|深色墨汁深灰.html` |
| #15 | **復古暖木**<br><sub>Gruvbox</sub> | ![復古米黃](tests/screenshots/15-light.png)<br><sub>亮色：復古米黃</sub> | ![暖深褐灰](tests/screenshots/15-dark.png)<br><sub>深色：暖深褐灰</sub> | `亮色復古米黃|深色暖深褐灰.html` |
| #16 | **森林柔光**<br><sub>Everforest</sub> | ![薄霧暖白](tests/screenshots/16-light.png)<br><sub>亮色：薄霧暖白</sub> | ![深森林灰綠](tests/screenshots/16-dark.png)<br><sub>深色：深森林灰綠</sub> | `亮色薄霧暖白|深色深森林灰綠.html` |
| #17 | **玫瑰松木**<br><sub>Rosé Pine</sub> | ![黎明粉白](tests/screenshots/17-light.png)<br><sub>亮色：黎明粉白</sub> | ![暮夜紫墨](tests/screenshots/17-dark.png)<br><sub>深色：暮夜紫墨</sub> | `亮色黎明粉白|深色暮夜紫墨.html` |
| #18 | **東京夜色**<br><sub>Tokyo Night</sub> | ![晴空灰白](tests/screenshots/18-light.png)<br><sub>亮色：晴空灰白</sub> | ![東京靛夜](tests/screenshots/18-dark.png)<br><sub>深色：東京靛夜</sub> | `亮色晴空灰白|深色東京靛夜.html` |
| #19 | **活版印刷**<br><sub>Classic Print</sub> | ![再生新聞紙](tests/screenshots/19-light.png)<br><sub>亮色：再生新聞紙</sub> | ![松煙墨黑](tests/screenshots/19-dark.png)<br><sub>深色：松煙墨黑</sub> | `亮色再生新聞紙|深色松煙墨黑.html` |
| #20 | **原生極簡**<br><sub>Apple Gray</sub> | ![雪白微灰](tests/screenshots/20-light.png)<br><sub>亮色：雪白微灰</sub> | ![太空深灰](tests/screenshots/20-dark.png)<br><sub>深色：太空深灰</sub> | `亮色雪白微灰|深色太空深灰.html` |
| #21 | **莫蘭迪灰**<br><sub>Morandi Muted</sub> | ![燕麥米灰](tests/screenshots/21-light.png)<br><sub>亮色：燕麥米灰</sub> | ![灰褐炭黑](tests/screenshots/21-dark.png)<br><sub>深色：灰褐炭黑</sub> | `亮色燕麥米灰|深色灰褐炭黑.html` |
| #22 | **無印樸實**<br><sub>MUJI Cotton</sub> | ![無漂白棉紙](tests/screenshots/22-light.png)<br><sub>亮色：無漂白棉紙</sub> | ![深褐鐵灰](tests/screenshots/22-dark.png)<br><sub>深色：深褐鐵灰</sub> | `亮色無漂白棉紙|深色深褐鐵灰.html` |
| #23 | **學院牛津**<br><sub>Oxford Academic</sub> | ![圖書館羊皮](tests/screenshots/23-light.png)<br><sub>亮色：圖書館羊皮</sub> | ![深海軍墨](tests/screenshots/23-dark.png)<br><sub>深色：深海軍墨</sub> | `亮色圖書館羊皮|深色深海軍墨.html` |
| #24 | **工程藍圖**<br><sub>Blueprint Slate</sub> | ![製圖白](tests/screenshots/24-light.png)<br><sub>亮色：製圖白</sub> | ![藍圖深靛](tests/screenshots/24-dark.png)<br><sub>深色：藍圖深靛</sub> | `亮色製圖白|深色藍圖深靛.html` |
| #25 | **極簡筆記**<br><sub>Notion Clean</sub> | ![純淨白紙](tests/screenshots/25-light.png)<br><sub>亮色：純淨白紙</sub> | ![柔碳深灰](tests/screenshots/25-dark.png)<br><sub>深色：柔碳深灰</sub> | `亮色純淨白紙|深色柔碳深灰.html` |
| #26 | **月光柔紫**<br><sub>Alucard / Dracula Soft</sub> | ![柔和粉白](tests/screenshots/26-light.png)<br><sub>亮色：柔和粉白</sub> | ![暮色深紫灰](tests/screenshots/26-dark.png)<br><sub>深色：暮色深紫灰</sub> | `亮色柔和粉白|深色暮色深紫灰.html` |
| #27 | **單色水墨**<br><sub>Monochrome Ink</sub> | ![宣紙白](tests/screenshots/27-light.png)<br><sub>亮色：宣紙白</sub> | ![濃墨黑](tests/screenshots/27-dark.png)<br><sub>深色：濃墨黑</sub> | `亮色宣紙白|深色濃墨黑.html` |
| #28 | **北歐白樺**<br><sub>Scandi Birch</sub> | ![白樺淡木](tests/screenshots/28-light.png)<br><sub>亮色：白樺淡木</sub> | ![燻木深灰](tests/screenshots/28-dark.png)<br><sub>深色：燻木深灰</sub> | `亮色白樺淡木|深色燻木深灰.html` |
| #29 | **經典編譯**<br><sub>Atom One</sub> | ![淺灰畫布](tests/screenshots/29-light.png)<br><sub>亮色：淺灰畫布</sub> | ![深石板灰](tests/screenshots/29-dark.png)<br><sub>深色：深石板灰</sub> | `亮色淺灰畫布|深色深石板灰.html` |
| #30 | **夜航儀表**<br><sub>Cockpit Slate</sub> | ![航空灰白](tests/screenshots/30-light.png)<br><sub>亮色：航空灰白</sub> | ![機艙炭黑](tests/screenshots/30-dark.png)<br><sub>深色：機艙炭黑</sub> | `亮色航空灰白|深色機艙炭黑.html` |
