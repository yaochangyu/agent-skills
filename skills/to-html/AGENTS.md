# AGENTS.md

本文件規範 `to-html` Skill 的維護、配色擴充與測試流程。

## 1. 新增或修改亮／暗雙主題配色

當需要新增或調整配色時，必須同步完成以下步驟：

1. **更新配色名詞庫**：編輯 [references/themes.md](references/themes.md)，依序編號並填寫「配色風格、亮色底名詞、深色底名詞、建議強調色、適用場景與閱讀體感」。
2. **更新情境分類（若有新增編號）**：若新增了主題編號，同步將編號補入 [SKILL.md](SKILL.md) 第 3 節的對應場景分類，並更新總數描述。
3. **驗證對比度（WCAG 2.1）**：所有新增或修改的亮色與深色配色，皆須通過 `bg` 與 `surface` 上的對比度檢查：
   - 主文字 `--ink`：**≥ 7.0:1**
   - 次文字 `--ink2`、輔助文字 `--muted` / `--soft`、強調色 `--accent`、連結 `--link`：**≥ 4.5:1**
   - 強調色上的文字 `--accent-ink` 對 `--accent`：**≥ 4.5:1**

## 2. 測試素材與 HTML 產出

- **測試來源檔**：[tests/aspnet-core-best-practices.md](tests/aspnet-core-best-practices.md)（含循序圖與生命週期／管線流程圖）。修改測試素材時，應維持技術事實有所本（如透過 Context7 查證），不編造內容。
- **暫存產出與命名**：針對全部配色產出單頁 HTML 至系統暫存目錄（如 `/tmp/to-html-test/`），檔名遵守 `亮色{亮色底中文名詞}|深色{深色底中文名詞}.html`；驗證與截圖完成後即可清理，不需將暫時產生的 HTML 留在 `tests/` 資料夾內。
- **相依技能與 SVG 規範**：
  - 環境具備 `diagram-design` 與 `unslop` 時，依循兩者規範產出；否則依 [references/fallback-design-rules.md](references/fallback-design-rules.md) 推演。
  - 若同一 HTML 內含多張 `<svg>`，每張圖使用獨立不重疊的 `viewBox` y 軸區間（如第 2 張 `+1000`、第 3 張 `+2000`），避免幾何檢查跨圖誤判。

## 3. 驗證與完成條件（Completion Criteria）

每次修改配色、HTML 模板或 `SKILL.md` 流程後，必須執行以下檢查並全部通過才算完成：

1. **SVG 幾何檢查**（若環境已安裝 `diagram-design`，使用該環境的 `diagram-design` 目錄，如 `~/.agents/skills/diagram-design/` 或 `~/.claude/skills/diagram-design/`）：
   ```bash
   python3 <diagram-design-dir>/scripts/verify_geometry.py "/tmp/to-html-test/亮色暖白紙感|深色深石墨.html"
   ```
   預期輸出：`0 finding(s)`。
2. **雙主題切換與截圖驗證**：
   - 使用 Playwright 或無頭瀏覽器開啟暫存目錄內的 HTML，分別切換至 `light` 與 `dark` 模式，確認零 `pageerror` 且 SVG 背景、框線、文字與箭頭隨主題同步變色。
   - 將更新後的截圖輸出至 `tests/screenshots/`（格式：`{編號:02d}-light.png`、`{編號:02d}-dark.png`；第 1 組預設風格另含 `01-svg-{1..3}-{light,dark}.png`），完成後清理暫存 HTML。
3. **同步雙語 README**：
   - 更新 [README.md](README.md)（英文）與 [README.zh-TW.md](README.zh-TW.md)（繁體中文）中的主題總數、預覽截圖表格與對應檔名。
   - 確認預覽表格中的截圖路徑皆實際存在且可正常顯示。
