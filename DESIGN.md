# DESIGN.md — 上慶企業社（官網＋菱形網指南母版設計系統）

> Reference baseline: Warm Editorial Lab style inspired by `eth-lab.com` (Ethan Product Lab), adapted for Traditional Chinese (`zh-Hant-TW`) industrial manufacturing editorial publishing.
> Scope: `hongsing-blog` and the future integrated official website (`www.hongsing.com.tw`) + GEO knowledge hub on Cloudflare Pages.

---

## 1. 品牌視覺調性（Overview）

本系統採 **米紙編輯實驗室風（Warm Editorial Lab）**：
- 以溫潤的米紙 `#f7f5f0` 作為全站畫布，卡片與文章區採用象牙白 `#fffefa` 配 1px 暖灰細線 `#dedbd4`，去除厚重暗色塊與炫彩漸層，強調 40 年實體製網廠的沉穩、克制與技術可信度。
- 首頁標題與幾何識別採用 **襯線體（`Georgia` + `Noto Serif TC`）中輕字重（`500`）**，內文、導覽與技術表格採用 **無襯線體（`Noto Sans TC` + `Inter`）**，編號與年份使用等寬體（`JetBrains Mono`）。
- 重要提醒與文章結尾行動呼籲採用 **克制的暖綠邊條筆記框（`#f2f8f4` 底 + 4px `#16834a` 左邊框）**，主強調色使用 **磚紅朱砂（`#a83b28`）**。

---

## 2. 色彩系統（Color Tokens）

| Token | Hex | 用途 |
| --- | --- | --- |
| `--paper` | `#f7f5f0` | 全站預設米紙畫布底色 |
| `--white` | `#fffefa` | 頁首、精選指南卡、目錄卡片、材質卡、表格底色 |
| `--soft` | `#eeebe4` | 次要懸停底色 |
| `--footer-bg` | `#efece4` | 暖燕麥紙頁尾底色 |
| `--ink` | `#242321` | 主標題、內文與主按鈕底色 |
| `--muted` | `#696660` | 副標題、日期、閱讀時間、輔助文字 |
| `--line` | `#dedbd4` | 區塊分隔線與卡片細框線（1px） |
| `--accent` / `--accent-soft` | `#a83b28` / `#f9ebe6` | 磚紅朱砂強調色（H2 左豎條、分類膠囊、當前目錄背景與指示線） |
| `--forest` / `--forest-soft` | `#1f5c44` / `#e8f1ec` | 松林綠強調色（頁首頂端 3px 飾條、LINE CTA 按鈕、H3 標題、表頭與筆記框） |
| `--steel` / `--slate` | `#6b7680` / `#3b5d6e` | 首頁材質卡頂色條（鍍鋅鋼灰／SUS304 青石板） |
| `--status-dot` | `#e24b30` | Hero 工廠接單狀態紅點 |
| `--art-bg` | `#eceee6` | 首頁右側幾何網格藝術盒底色 |

---

## 3. 版面與排版規範

- **中文可讀字級底線**：全站所有可閱讀繁體中文字級維持 `>= 14px`（正文 `19px`、手機正文 `18px`、頁首品牌 `29.6px`／副標 `17.5px`、導覽列 `18px`、文章大標 `36–56px`、左側目錄標題 `20px`／主項 `19px`／子項 `17.5px`、頁尾 `15px`），兼顧現場工程採購與長輩閱讀舒適度。
- **導覽列**：單一 `<nav>` 與 `ResizeObserver` 自適應判定（寬度充足時為極簡文字導覽＋深墨 CTA 按鈕，不足時收合為原生 `popover="auto"` 選單），`[aria-current="page"]` 以磚紅文字加底線雙重標示。
- **首頁節奏**：
  1. `1.35fr 1fr` 兩欄 Hero（左側小紅點眉標＋襯線大標題＋導言＋按鈕；右側 `#eceee6` 幾何網格雙圓環 `S.Q ↗` 視覺盒）。
  2. `01 /` 選購筆記：首篇採雙欄 `.hs-featured`（左 CSS 幾何格線圓環視覺、右文章摘要），其餘文章以 3 欄 `.hs-post-grid` 排列。
  3. `02 /` 四種主力菱形網：4 欄編號細線卡，直連官網各材質產品頁。
  4. 底部綠邊條免費估價筆記框＋清爽米紙 3 欄頁尾（含 `llms.txt` 連結）。
- **文章內頁**：
  - 頂部置中 `max-width: 900px` 文章標頭（`← 返回選購筆記`、分類/日期/作者/閱讀時間、H1、摘要）。
  - 下方雙欄 `210px minmax(0, 820px)`：左側 Sticky `.hs-toc` 目錄由 `h2`/`h3` 自動生成並隨捲動標記 `aria-current="true"`；寬度 `< 980px` 時轉為正文上方目錄盒。
  - 表格外包 `.table-wrapper`（`tabindex="0"`、`role="region"`、`container-type: inline-size`、`tabular-nums`），窄寬度 `< 560px` 自動堆疊為閱讀卡。
