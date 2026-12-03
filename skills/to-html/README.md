# to-html

**English** | [繁體中文](README.zh-TW.md)

Convert Markdown documents, specifications, or technical docs into a clean, non-AI-slop (`unslop`) single-page HTML with shadow-free orthogonal SVG diagrams (`diagram-design`) and instant **System / Light / Dark** theme switching.

## Key Features

- **Synchronized Light / Dark Themes & SVG Styling**
  - Uses CSS custom properties (`--bg`, `--surface`, `--ink`, `--accent`, `--svg-paper`, etc.) to drive the entire page and all inline `<svg>` elements.
  - Defaults to the OS color preference (`prefers-color-scheme: dark`) and provides a 3-way switcher (**System / Light / Dark**) persisted in `localStorage`.
  - Primary text, secondary text, muted text, accent colors, and links meet WCAG 2.1 **≥ 4.5:1** contrast on both light and dark surfaces (≥ 7:1 for primary text).
- **30 Built-in Light / Dark Theme Pairs**
  - Covers neutral, operations/engineering, editorial, eye-care long-form, and minimalist palettes. Supports picking a single theme, browsing by use-case category, or generating all 30 variants at once.
- **Anti-Slop Layout & Reading Experience**
  - Eliminates purple gradients, glow effects, gradient text, card shadows, emoji labels, all-caps wide-tracked micro-labels, and gratuitous animations.
  - Desktop content column is `880px–920px` wide with a sticky `240px` left table of contents (scroll-spy highlight), a TL;DR summary with asymmetric key-metric rows at the top, and automatic single-column collapse on mobile.
- **Engineering-Grade Shadow-Free SVG Diagrams**
  - Converts system architectures, workflows, or timelines into 1–3 inline SVGs following a strict `4px` grid, orthogonal rounded routing (`r=8`), masked arrow labels (`fill="var(--svg-paper)"`), and ≥ 12px sans-serif CJK labels.

---

## Directory Structure

```text
to-html/
├── SKILL.md                             # Main skill definition and execution workflow
├── README.md                            # English documentation
├── README.zh-TW.md                      # Traditional Chinese documentation
├── references/
│   ├── themes.md                        # 30 light/dark theme pairs and filename rules
│   └── fallback-design-rules.md         # Fallback design rules when diagram-design / unslop are absent
└── tests/
    ├── aspnet-core-best-practices.md    # Context7 test fixture (ASP.NET Core best practices)
    └── screenshots/                     # Playwright light/dark & SVG screenshots
```

---

## Usage

### Triggers

In an Agent Skills-compatible environment, this skill activates when you:

- Explicitly invoke `to-html`
- Ask to convert a `.md` file, specification, or technical document into a single-page HTML
- Ask to apply the light/dark theme palette library or generate a technical/operations web report with synchronized theme-switching SVGs

### Workflow

1. **Validate Source File**: Verify that the specified source file exists (if omitted, candidate `.md`/doc files in the current working directory are listed for selection; otherwise the task stops without fabricating content).
2. **Check Dependent Skills**: Check whether `diagram-design` and `unslop` are installed.
   - If both are installed, follow both `SKILL.md` specifications.
   - If either is missing, choose via menu whether to **let the Agent derive the design using `references/fallback-design-rules.md` (Recommended)** or pause to install the missing skill(s).
3. **Select Light / Dark Theme Pair**: Specify a theme name, number, or "generate all", or choose via the interactive menu from the default theme, 4 use-case categories, or all 30 pairs.
4. **Convert to Single-Page HTML**: Preserve all core facts, numbers, deadlines, clause citations, and checklists while adhering to layout and SVG rules.
5. **Post-Generation Self-Check**: Verify the `.html` extension, 3-way theme switching and SVG color sync, and content completeness; if `diagram-design/scripts/verify_geometry.py` is available, run it to confirm `0 finding(s)`.

---

## Theme Palette Overview

See [references/themes.md](references/themes.md) for the full 30-pair table.

- **Default Theme**: #1 **Universal Neutral** — Light `暖白紙感 (Warm Paper)` + Dark `深石墨 (Graphite)`
- **Categories**:
  - **Technical Docs & Operations**: #2, #5, #6, #7, #18, #24, #29, #30
  - **Long-Form Reading & Eye Care**: #9, #10, #11, #14, #15, #16, #26
  - **Editorial & Reports**: #3, #4, #19, #22, #23, #27
  - **Minimalist Design & Collaboration**: #8, #12, #13, #17, #20, #21, #25, #28
- **Output Filename Format**: `亮色{LightNameZH}|深色{DarkNameZH}.html`  
  Example: `亮色暖白紙感|深色深石墨.html`

---

## Dependencies & Fallback Mechanism

This skill is designed to work alongside:

- `diagram-design`: SVG geometry, orthogonal routing, and layer ordering rules
- `unslop`: Anti-AI-slop visual and typographic rules

If either skill is not installed and you choose not to install it, the Agent automatically loads [references/fallback-design-rules.md](references/fallback-design-rules.md) and applies the built-in `4px` grid, neutral tonal scales, single accent color, accessible SVG wrapper, and orthogonal routing rules.

---

## Test Results & All 30 Theme Previews

### Test Fixture & Verification

- **Source Fixture**: [tests/aspnet-core-best-practices.md](tests/aspnet-core-best-practices.md) (compiled from Context7 `/dotnet/aspnetcore.docs` and `/davidfowl/aspnetcorediagnosticscenarios`, covering `IHttpClientFactory`, EF Core I/O, DI lifecycles, middleware ordering, sequence diagram, and lifecycle/pipeline flowcharts).
- **Contrast Verification**: All 30 theme pairs (60 palettes) passed WCAG 2.1 checks (≥ 7:1 for primary text; ≥ 4.5:1 for secondary/muted text, accents, and links).
- **SVG Geometry Verification**: `diagram-design/scripts/verify_geometry.py` reported `0 finding(s)`.

### Synchronized SVG Theme Switching (#01 Default Theme)

| Diagram | Light (`暖白紙感`) | Dark (`深石墨`) |
|---|---|---|
| **External Resource Sequence Diagram** | ![Sequence Light](tests/screenshots/01-svg-1-light.png) | ![Sequence Dark](tests/screenshots/01-svg-1-dark.png) |
| **Software Lifecycle & Background Task Boundary** | ![Lifecycle Light](tests/screenshots/01-svg-2-light.png) | ![Lifecycle Dark](tests/screenshots/01-svg-2-dark.png) |
| **Middleware Pipeline Behind Reverse Proxy** | ![Pipeline Light](tests/screenshots/01-svg-3-light.png) | ![Pipeline Dark](tests/screenshots/01-svg-3-dark.png) |

### All 30 Light / Dark Theme Previews

| # | Theme | Light Preview | Dark Preview | Output Filename |
|---:|:---|:---|:---|:---|
| #01 (Default) | **Universal Neutral**<br><sub>通用平衡</sub> | ![暖白紙感](tests/screenshots/01-light.png)<br><sub>Light: 暖白紙感</sub> | ![深石墨](tests/screenshots/01-dark.png)<br><sub>Dark: 深石墨</sub> | `亮色暖白紙感|深色深石墨.html` |
| #02 | **Deep Slate**<br><sub>維運工程</sub> | ![冷灰霧白](tests/screenshots/02-light.png)<br><sub>Light: 冷灰霧白</sub> | ![深海墨藍](tests/screenshots/02-dark.png)<br><sub>Dark: 深海墨藍</sub> | `亮色冷灰霧白|深色深海墨藍.html` |
| #03 | **Editorial Ivory**<br><sub>雜誌專刊</sub> | ![象牙白](tests/screenshots/03-light.png)<br><sub>Light: 象牙白</sub> | ![暖炭黑](tests/screenshots/03-dark.png)<br><sub>Dark: 暖炭黑</sub> | `亮色象牙白|深色暖炭黑.html` |
| #04 | **Newsprint**<br><sub>財經分析</sub> | ![淡報紙粉](tests/screenshots/04-light.png)<br><sub>Light: 淡報紙粉</sub> | ![深炭灰](tests/screenshots/04-dark.png)<br><sub>Dark: 深炭灰</sub> | `亮色淡報紙粉|深色深炭灰.html` |
| #05 | **Obsidian**<br><sub>現代開發</sub> | ![純淨冷白](tests/screenshots/05-light.png)<br><sub>Light: 純淨冷白</sub> | ![黑曜石](tests/screenshots/05-dark.png)<br><sub>Dark: 黑曜石</sub> | `亮色純淨冷白|深色黑曜石.html` |
| #06 | **Industrial**<br><sub>工業藍圖</sub> | ![砂岩米灰](tests/screenshots/06-light.png)<br><sub>Light: 砂岩米灰</sub> | ![槍鐵灰](tests/screenshots/06-dark.png)<br><sub>Dark: 槍鐵灰</sub> | `亮色砂岩米灰|深色槍鐵灰.html` |
| #07 | **Typewriter**<br><sub>終端日誌</sub> | ![打字機米紙](tests/screenshots/07-light.png)<br><sub>Light: 打字機米紙</sub> | ![深黑棕](tests/screenshots/07-dark.png)<br><sub>Dark: 深黑棕</sub> | `亮色打字機米紙|深色深黑棕.html` |
| #08 | **Swiss Mono**<br><sub>瑞士建築</sub> | ![水泥灰白](tests/screenshots/08-light.png)<br><sub>Light: 水泥灰白</sub> | ![純黑](tests/screenshots/08-dark.png)<br><sub>Dark: 純黑</sub> | `亮色水泥灰白|深色純黑.html` |
| #09 | **Sage Chalk**<br><sub>黑板筆記</sub> | ![鼠尾草淡灰](tests/screenshots/09-light.png)<br><sub>Light: 鼠尾草淡灰</sub> | ![黑板灰綠](tests/screenshots/09-dark.png)<br><sub>Dark: 黑板灰綠</sub> | `亮色鼠尾草淡灰|深色黑板灰綠.html` |
| #10 | **Solarized**<br><sub>經典護眼</sub> | ![奶油米黃](tests/screenshots/10-light.png)<br><sub>Light: 奶油米黃</sub> | ![深藍綠](tests/screenshots/10-dark.png)<br><sub>Dark: 深藍綠</sub> | `亮色奶油米黃|深色深藍綠.html` |
| #11 | **Kindle Sepia**<br><sub>復古書頁</sub> | ![柔黃羊皮紙](tests/screenshots/11-light.png)<br><sub>Light: 柔黃羊皮紙</sub> | ![深烘焙咖啡](tests/screenshots/11-dark.png)<br><sub>Dark: 深烘焙咖啡</sub> | `亮色柔黃羊皮紙|深色深烘焙咖啡.html` |
| #12 | **Nord**<br><sub>北歐雪霧</sub> | ![雪霧冷白](tests/screenshots/12-light.png)<br><sub>Light: 雪霧冷白</sub> | ![極夜灰藍](tests/screenshots/12-dark.png)<br><sub>Dark: 極夜灰藍</sub> | `亮色雪霧冷白|深色極夜灰藍.html` |
| #13 | **Catppuccin**<br><sub>柔霧拿鐵</sub> | ![柔霧拿鐵](tests/screenshots/13-light.png)<br><sub>Light: 柔霧拿鐵</sub> | ![柔暮深灰](tests/screenshots/13-dark.png)<br><sub>Dark: 柔暮深灰</sub> | `亮色柔霧拿鐵|深色柔暮深灰.html` |
| #14 | **Washi**<br><sub>日式和紙</sub> | ![淡灰綠和紙](tests/screenshots/14-light.png)<br><sub>Light: 淡灰綠和紙</sub> | ![墨汁深灰](tests/screenshots/14-dark.png)<br><sub>Dark: 墨汁深灰</sub> | `亮色淡灰綠和紙|深色墨汁深灰.html` |
| #15 | **Gruvbox**<br><sub>復古暖木</sub> | ![復古米黃](tests/screenshots/15-light.png)<br><sub>Light: 復古米黃</sub> | ![暖深褐灰](tests/screenshots/15-dark.png)<br><sub>Dark: 暖深褐灰</sub> | `亮色復古米黃|深色暖深褐灰.html` |
| #16 | **Everforest**<br><sub>森林柔光</sub> | ![薄霧暖白](tests/screenshots/16-light.png)<br><sub>Light: 薄霧暖白</sub> | ![深森林灰綠](tests/screenshots/16-dark.png)<br><sub>Dark: 深森林灰綠</sub> | `亮色薄霧暖白|深色深森林灰綠.html` |
| #17 | **Rosé Pine**<br><sub>玫瑰松木</sub> | ![黎明粉白](tests/screenshots/17-light.png)<br><sub>Light: 黎明粉白</sub> | ![暮夜紫墨](tests/screenshots/17-dark.png)<br><sub>Dark: 暮夜紫墨</sub> | `亮色黎明粉白|深色暮夜紫墨.html` |
| #18 | **Tokyo Night**<br><sub>東京夜色</sub> | ![晴空灰白](tests/screenshots/18-light.png)<br><sub>Light: 晴空灰白</sub> | ![東京靛夜](tests/screenshots/18-dark.png)<br><sub>Dark: 東京靛夜</sub> | `亮色晴空灰白|深色東京靛夜.html` |
| #19 | **Classic Print**<br><sub>活版印刷</sub> | ![再生新聞紙](tests/screenshots/19-light.png)<br><sub>Light: 再生新聞紙</sub> | ![松煙墨黑](tests/screenshots/19-dark.png)<br><sub>Dark: 松煙墨黑</sub> | `亮色再生新聞紙|深色松煙墨黑.html` |
| #20 | **Apple Gray**<br><sub>原生極簡</sub> | ![雪白微灰](tests/screenshots/20-light.png)<br><sub>Light: 雪白微灰</sub> | ![太空深灰](tests/screenshots/20-dark.png)<br><sub>Dark: 太空深灰</sub> | `亮色雪白微灰|深色太空深灰.html` |
| #21 | **Morandi Muted**<br><sub>莫蘭迪灰</sub> | ![燕麥米灰](tests/screenshots/21-light.png)<br><sub>Light: 燕麥米灰</sub> | ![灰褐炭黑](tests/screenshots/21-dark.png)<br><sub>Dark: 灰褐炭黑</sub> | `亮色燕麥米灰|深色灰褐炭黑.html` |
| #22 | **MUJI Cotton**<br><sub>無印樸實</sub> | ![無漂白棉紙](tests/screenshots/22-light.png)<br><sub>Light: 無漂白棉紙</sub> | ![深褐鐵灰](tests/screenshots/22-dark.png)<br><sub>Dark: 深褐鐵灰</sub> | `亮色無漂白棉紙|深色深褐鐵灰.html` |
| #23 | **Oxford Academic**<br><sub>學院牛津</sub> | ![圖書館羊皮](tests/screenshots/23-light.png)<br><sub>Light: 圖書館羊皮</sub> | ![深海軍墨](tests/screenshots/23-dark.png)<br><sub>Dark: 深海軍墨</sub> | `亮色圖書館羊皮|深色深海軍墨.html` |
| #24 | **Blueprint Slate**<br><sub>工程藍圖</sub> | ![製圖白](tests/screenshots/24-light.png)<br><sub>Light: 製圖白</sub> | ![藍圖深靛](tests/screenshots/24-dark.png)<br><sub>Dark: 藍圖深靛</sub> | `亮色製圖白|深色藍圖深靛.html` |
| #25 | **Notion Clean**<br><sub>極簡筆記</sub> | ![純淨白紙](tests/screenshots/25-light.png)<br><sub>Light: 純淨白紙</sub> | ![柔碳深灰](tests/screenshots/25-dark.png)<br><sub>Dark: 柔碳深灰</sub> | `亮色純淨白紙|深色柔碳深灰.html` |
| #26 | **Alucard / Dracula Soft**<br><sub>月光柔紫</sub> | ![柔和粉白](tests/screenshots/26-light.png)<br><sub>Light: 柔和粉白</sub> | ![暮色深紫灰](tests/screenshots/26-dark.png)<br><sub>Dark: 暮色深紫灰</sub> | `亮色柔和粉白|深色暮色深紫灰.html` |
| #27 | **Monochrome Ink**<br><sub>單色水墨</sub> | ![宣紙白](tests/screenshots/27-light.png)<br><sub>Light: 宣紙白</sub> | ![濃墨黑](tests/screenshots/27-dark.png)<br><sub>Dark: 濃墨黑</sub> | `亮色宣紙白|深色濃墨黑.html` |
| #28 | **Scandi Birch**<br><sub>北歐白樺</sub> | ![白樺淡木](tests/screenshots/28-light.png)<br><sub>Light: 白樺淡木</sub> | ![燻木深灰](tests/screenshots/28-dark.png)<br><sub>Dark: 燻木深灰</sub> | `亮色白樺淡木|深色燻木深灰.html` |
| #29 | **Atom One**<br><sub>經典編譯</sub> | ![淺灰畫布](tests/screenshots/29-light.png)<br><sub>Light: 淺灰畫布</sub> | ![深石板灰](tests/screenshots/29-dark.png)<br><sub>Dark: 深石板灰</sub> | `亮色淺灰畫布|深色深石板灰.html` |
| #30 | **Cockpit Slate**<br><sub>夜航儀表</sub> | ![航空灰白](tests/screenshots/30-light.png)<br><sub>Light: 航空灰白</sub> | ![機艙炭黑](tests/screenshots/30-dark.png)<br><sub>Dark: 機艙炭黑</sub> | `亮色航空灰白|深色機艙炭黑.html` |
