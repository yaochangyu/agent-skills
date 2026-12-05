# archify 配色對應表

選用 `archify` 時，其圖表預設使用自己的固定色盤（slate／emerald／violet／amber），必須改為跟隨 to-html 所選的亮／暗主題。原因：archify 用另一組 CSS 變數命名，且互動檢視器位於 `<iframe srcdoc>`，外層 `:root` 變數不會繼承進去。

## 1. 變數對應（archify → to-html）

| archify 變數 | to-html token |
|---|---|
| `--bg` | `--bg` |
| `--panel` | `--surface` |
| `--text` | `--ink` |
| `--text-muted` | `--ink2` |
| `--text-faint`、`--text-dim` | `--muted` |
| `--panel-border`、`--lane-stroke`、`--grid` | `--rule` |
| `--lane-fill` | `--raised` |
| `--arrow`、`--edge-label` | `--ink2` |
| `--arrow-emphasis` | `--accent` |
| `--arrow-security`、`--arrow-dashed` | `--accent`（虛線以線型區分，不另增色） |
| `--mask` | `--svg-paper` |
| `--toolbar-bg`、`--toolbar-menu-bg` | `--surface` |
| `--toolbar-border` | `--rule` |
| `--toolbar-text` | `--ink` |
| `--*-fill`（frontend／backend／database／cloud／security／messagebus／external） | 預設 `--raised`；每張圖最多 1–2 個焦點類別改用 `--accent-tint` |
| `--*-stroke`（同上） | 預設 `--ink2`；焦點類別改用 `--accent` |

## 2. 頁面內 SVG
移除 archify 產出中的硬編碼色值，一律改為 `var(--…)`，不得殘留 `#22d3ee`、`#34d399`、`#a78bfa`、`#fbbf24`、`#fb7185` 等原生色。

## 3. Modal 內的完整檢視器
寫入 `srcdoc` 前，在 archify HTML 的 `<head>` 末端注入一段 `<style>`，以**所選配色的實際色值**（非 `var()`，因為 iframe 內讀不到外層變數）覆寫：

```css
:root, [data-theme="dark"]  { --bg: <深色 --bg>; --panel: <深色 --surface>; --text: <深色 --ink>; /* …依上表補齊 */ }
[data-theme="light"]        { --bg: <亮色 --bg>; --panel: <亮色 --surface>; --text: <亮色 --ink>; /* …依上表補齊 */ }
```

## 4. 主題同步
- 開啟 Modal 時，iframe 以目前**生效**主題（`document.documentElement.dataset.theme`）設定 `data-theme`，或在 URL 帶 `?theme=light|dark&embed=1`。
- 使用者在 Modal 開啟期間切換外層主題時，同步更新 iframe 內 `documentElement` 的 `data-theme`。
