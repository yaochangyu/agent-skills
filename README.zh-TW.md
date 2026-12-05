# agent-skills

**繁體中文** | [English](README.md)

透過 [`npx skills`](https://skills.sh/) 管理的 Agent Skills 倉庫。目前收錄 `to-html`，後續會持續擴充更多技能。

## 收錄技能（Available Skills）

| Skill | 說明 | 文件 |
|---|---|---|
| **to-html** | 將 Markdown、規格書或技術文件轉換為去 AI 味（`unslop`）、附帶無陰影正交 SVG 圖表（`diagram-design`）且支援「系統／亮色／深色」三段即時切換的單頁 HTML，內建 30 組亮／暗雙主題配色。 | [繁體中文](skills/to-html/README.zh-TW.md) \| [English](skills/to-html/README.md) \| [SKILL.md](skills/to-html/SKILL.md) |

---

## 使用 `npx skills` 管理技能

### 安裝

```bash
# 列出此倉庫目前提供的所有技能
npx skills add yaochangyu/agent-skills -l

# 專案安裝（僅限目前專案，安裝至專案內的 skills 目錄）
npx skills add yaochangyu/agent-skills --skill to-html

# 全域安裝（所有專案皆可使用，安裝至使用者層級的 skills 目錄）
npx skills add yaochangyu/agent-skills --skill to-html -g

# 一次安裝此倉庫所有技能（專案／全域）
npx skills add yaochangyu/agent-skills --all
npx skills add yaochangyu/agent-skills --all -g

# 從本機專案目錄安裝（開發／測試用）
npx skills add . --skill to-html        # 專案
npx skills add . --skill to-html -g     # 全域
```

### 查詢、更新與移除

```bash
# 列出已安裝的技能（專案／全域）
npx skills list
npx skills list -g

# 更新已安裝的技能（專案／全域）
npx skills update
npx skills update -g

# 移除指定技能（專案／全域）
npx skills remove to-html
npx skills remove to-html -g
```

---

## Prompt 使用場景範例

安裝完成後，只要在對話中明確呼叫技能名稱或描述對應需求即可觸發：

| 使用場景 | Prompt 範例 |
|---|---|
| **使用預設風格轉換技術文件** | `用 to-html 把 docs/architecture.md 轉成單頁 HTML` |
| **指定特定亮／暗雙主題配色** | `用 to-html 把 spec.md 轉成單頁 HTML，套用第 18 組「東京夜色」配色` |
| **一次產出全部 30 組配色比較** | `用 to-html 將 guide.md 一次產出全部 30 組配色` |
| **製作維運／架構網頁報告** | `把這份 runbook.md 轉成可切換深淺色與同步變色 SVG 圖表的技術網頁報告` |

---

## 倉庫結構

```text
agent-skills/
├── README.md                  # 英文倉庫總覽
├── README.zh-TW.md            # 繁體中文倉庫總覽
└── skills/
    └── to-html/
        ├── SKILL.md           # Skill 主定義與執行流程規範
        ├── AGENTS.md          # 配色擴充、維護與測試流程規範
        ├── README.md          # 英文說明文件與 30 組主題預覽
        ├── README.zh-TW.md    # 繁體中文說明文件與 30 組主題預覽
        ├── references/        # 亮／暗雙主題配色名詞庫與缺省設計規範
        └── tests/             # 測試素材與亮／暗雙主題截圖
```

---

## 維護與測試規範

各技能的擴充、驗證與測試流程定義於各自的 `AGENTS.md`：

- `to-html`：請參閱 [skills/to-html/AGENTS.md](skills/to-html/AGENTS.md)，包含 WCAG 2.1 對比度檢核、SVG 幾何驗證、Playwright 截圖與雙語 README 同步流程。
