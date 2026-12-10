# DESIGN.md — 上慶企業社（官網＋菱形網指南母版設計系統）

> Reference baseline: Adapted from `VoltAgent/awesome-design-md` (`design-md/claude/DESIGN.md`) for Traditional Chinese (`zh-Hant-TW`) industrial manufacturing editorial publishing.
> Scope: `hongsing-blog` and the future integrated official website (`www.hongsing.com.tw`) + GEO knowledge hub on Cloudflare Pages.

---

## 1. 品牌視覺調性（Overview）

本系統採 **溫潤米紙職人編輯風（Warm-Paper Editorial）**：
- 以溫潤的象牙米紙 `#faf9f5` 作為全站畫布，刻意避開冷白與冷灰（一般 AI 模板常見的冷調 SaaS 感），呈現 40 年實體製造廠的沉穩、耐讀與信任感。
- 標題採用 **襯線體（`Noto Serif TC`）中輕字重（`500`）**，內文與介面採用 **人文無襯線體（`Noto Sans TC` + `Inter`）**，規格代碼與年分標籤使用等寬體（`JetBrains Mono`）。
- 全站視覺節奏靠 **「暖米紙 → 燕麥淺紙 → 暖亞麻卡 → 陶土赤褐重點帶 → 深碳墨收尾」** 的色塊交替建立層次，**不使用厚重陰影或炫彩漸層**。

---

## 2. 色彩系統（Color Tokens）

| Token | Hex | 用途 |
| --- | --- | --- |
| `--canvas` | `#faf9f5` | 全站預設象牙米紙底色、極簡頂部導覽列 |
| `--surface-soft` | `#f5f0e8` | 交替章節底色、重點摘錄側欄 |
| `--surface-card` | `#efe9de` | 產品材質卡、標籤膠囊底色、表格表頭 |
| `--surface-cream-strong` | `#e8e0d2` | 強調區塊、Hover 狀態微幅加深 |
| `--surface-dark` | `#181715` | 首頁工廠檔案卡、文章結尾 CTA 卡、全站頁尾 |
| `--surface-dark-elevated` | `#252320` | 深色卡片內的數據子格、深底次要按鈕 |
| `--surface-dark-soft` | `#1f1e1b` | 深色頁尾隔層 |
| `--primary` | `#cc785c` | 陶土赤褐主強調色（主要 LINE CTA 按鈕、全寬呼籲帶、文字連結） |
| `--primary-active` | `#a9583e` | 主強調色 Hover / Pressed |
| `--ink` | `#141413` | 標題與主文字（暖碳墨，非純黑） |
| `--body-strong` | `#252523` | 導言、重點段落 |
| `--body` | `#3d3d3a` | 長文內文標準色 |
| `--muted` | `#6c6a64` | 麵包屑、日期、次要說明 |
| `--muted-soft` | `#8e8b82` | 頁尾與圖說細字 |
| `--on-primary` | `#ffffff` | 陶土赤褐按鈕與呼籲帶上的文字 |
| `--on-dark` | `#faf9f5` | 深碳墨底上的標題與重點文字 |
| `--on-dark-soft` | `#b8b4ac` | 深碳墨底上的說明文字（確保 WCAG AA 對比） |
| `--hairline` | `#e6dfd8` | 淺底 1px 細框線 |
| `--hairline-soft` | `#ebe6df` | 區塊內細分隔線 |
| `--hairline-dark` | `#302e2a` | 深底 1px 細框線 |
| `--accent-teal` | `#5db8a6` | 深色檔案卡內的工廠營運狀態點 |

### 材質色票（僅限 4 大材質識別徽章）
- 鍍鋅菱形網（Galvanized）：`#8d949b` / `#5e666e`
- PVC 包覆菱形網（PVC Coated）：`#2d6a54` / `#1e4d3c`
- 彩色菱形網（Color Coated）：`#cc785c` / `#d49442`
- 白鐵菱形網（SUS304）：`#b8c0c8` / `#78828c`

---

## 3. 字體排版規範（Typography）

- **Display / Headings (`h1`, `h2`, `h3` 卡片標題)**：`"Noto Serif TC", "Songti TC", "PMingLiU", Georgia, serif`
  - 字重固定 `500`（不超過 `600`，避免粗重壓迫感）。
  - 繁體中文標題 **不可套用大幅負字距**（維持 `-0.01em` 至 `0`），確保漢字筆畫清晰。
  - 標題一律搭配 `text-wrap: balance`。
- **Body / UI (`body`, nav, buttons, prose)**：`"Noto Sans TC", "Inter", "Microsoft JhengHei", "PingFang TC", system-ui, sans-serif`
  - 內文行高 `1.75`–`1.85`，最大行寬 `70ch`–`74ch`，搭配 `text-wrap: pretty` 避免行尾單字孤立。
- **Monospace（年分、型號代碼、日期、版權）**：`"JetBrains Mono", ui-monospace, SFMono-Regular, monospace`
- 所有字級採用 `rem` 與有界 `clamp()`（最大值不超過最小值的 2.5 倍），按鈕與卡片使用 `min-block-size` 而非固定 `height`，尊重使用者系統縮放。

---

## 4. 版面節奏與元件規則（Surface Rhythm & Components）

1. **禁止連續兩段使用相同背景色調**：
   - 首頁節奏：`#faf9f5` Hero（左文＋右 `#181715` 工廠檔案卡）→ `#f5f0e8` 最新指南主打區 → `#faf9f5` 四大材質總覽（`#efe9de` 卡片）→ `#cc785c` 免費估價呼籲帶 → `#181715` 深色頁尾。
2. **圓角層級**：按鈕與輸入框 `0.5rem`（8px）、內容卡與表格 `0.75rem`（12px）、Hero 檔案卡 `1rem`（16px）、標籤膠囊 `9999px`。
3. **單卡不留白**：當文章數量 `<= 2` 篇時，改用橫向雙欄「主打指南卡片」（左標題摘要、右重點目錄導覽）；文章數 `> 2` 篇時切換為 3 欄網格。
4. **無障礙與響應式表格**：表格維持語意 `<thead>` / `<tbody>` / `<th>`，外層 `.table-wrapper` 具 `tabindex="0"` 與 `role="region"`，窄寬度（`< 560px`）透過 `@container` 自動堆疊成閱讀卡片。

---

## 5. 未來整合官網延用指南

未來將 `www.hongsing.com.tw` 主站、部落格知識庫、工程實績與圍籬工具整合至 **Cloudflare Pages** 時：
- **產品頁（`/products/`）**：沿用 `#efe9de` 材質卡與暖米紙規格表樣式。
- **工程實績（`/cases/`）**：在 `#f5f0e8` 淺紙底上呈現實景照片與 `#181715` 專案規格卡（群創光電、核三廠、學校、農地）。
- **知識指南（`/guides/`）**：沿用本專案的 `.article-shell` 長文閱讀版型與 `Article` + `FAQPage` JSON-LD。
- **圍籬配置工具（`/tools/`）**：延用相同配色 Tokens（`--canvas`、`--primary`、`--surface-dark`）作為工具外框與報價入口。
