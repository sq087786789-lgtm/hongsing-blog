# HANDOFF — hongsing-blog（給下一個 AI 繼續做）

> 給接手的 AI：這份檔案是唯一正確的現況說明。先讀完它、再讀 `README.md` 和 `AGENTS.md`，不要只看 GitHub repo 就以為骨架已經齊了。
> 最後更新：2026-12-11 16:05（台北時間）
> 業主：Raj，上慶企業社 S.Q Manufacturers Co.（原鴻興製網）
> 目的：做一個自家部落格，搶「菱形網報價」「菱形網規格」「菱形網怎麼挑」這類通用關鍵字，帶來 LINE / 免費估價詢問，並作為未來整合上慶官網與 GEO 知識庫的母版。

## 0. 一句話現況（先看這段）

- 2026-12-10～12-11 已完成改版為 **「米紙編輯實驗室風」（Warm Editorial Lab）**，導入磚紅 `#a83b28` ＋ 松林綠 `#1f5c44` 雙色層次與大字體（正文 `19px`、左側目錄 `19–20px`、頁首 `1.85rem`），並新增正式指南文章 [content/posts/welded-wire-mesh-guide.md](file:///E:/GPT/hongsing-blog/content/posts/welded-wire-mesh-guide.md)（點焊鋼絲網規格、用途與菱形網差異，100% 依據官網 `product-detail-21466.html` 公開資料）及首頁 6 大產品卡（3×2 對稱），本次一併推送至 `origin/main` 同步部署至 **Cloudflare Pages**（`https://hongsing-blog.pages.dev/`）與 **GitHub Pages**（`https://sq087786789-lgtm.github.io/hongsing-blog/`）。
- **2026-12-11 已向中華黃頁確認之合約與網域歸屬事實**：
  1. 本期 2 萬元整包方案剛續約，到期日為 **`2027-10-02`**。
  2. **`hongsing.com.tw` 網域所有權歸中華黃頁**（非上慶企業社名下；未續約後 33 天將釋放）。
  3. 中華黃頁以資安考量拒絕新增指向外部（Cloudflare Pages / GitHub Pages）的 `blog.hongsing.com.tw` CNAME。
- **雙軌策略**：至 `2027-10-02` 前維持舊站 `www.hongsing.com.tw` 接單不中斷，同時另行註冊一個 **100% 歸屬上慶企業社自己名下的新網域**，直接綁定 Cloudflare Pages 養這套部落格與未來官網資產。

## 1. 這個專案是什麼

- Hugo 靜態部落格，部署到 GitHub Pages，自訂網域 `blog.hongsing.com.tw`
- 本機位置（Windows）：`E:\GPT\hongsing-blog`
- 正式網址：https://blog.hongsing.com.tw/
- 主站：https://www.hongsing.com.tw/index.html
- GitHub repo：https://github.com/sq087786789-lgtm/hongsing-blog，公開 repo（GitHub Free 的 Pages 需要公開 repo），主分支 `main`
- 部署：`.github/workflows/hugo.yaml`，push 到 `main` 就自動建置、發佈，約 1–3 分鐘
- 版型：自己寫在 `layouts/`，不要用外部下載的主題
- Hugo 版本：0.147.7 extended

## 2. 公司基本資料（已從官網核對過，2026-12-09）

- 成立：民國 72 年，40 多年，自營兩座工廠
- 產品：鍍鋅菱形網、PVC 菱形網、彩色菱形網、白鐵菱形網，另有點焊鋼絲網、鍍鋅 / 烤漆管、門、圍籬五金與圍籬工程
- 工廠地址：屏東縣內埔鄉豐田村信東路102號
- 電話：08-778-6789 ／ 08-778-1165（Raj 2026-12-09 確認兩支皆保留）；傳真：08-778-9797
- 翁子馨：0968-999-809；廖政宇：0953-356-583
- Email：sq087786789@gmail.com
- LINE ID：SQ0968999809（https://line.me/ti/p/ZBE-XyvgT6）
- 營業時間：週一至週五 08:00–17:00（Raj 2026-12-09 確認並已於官網 Schema 與中華黃頁統一）
- 服務：工廠直營、全台與外島配送、免費諮詢 / 估價 / 丈量，設計＋施工＋批發
- 實績案例（官網列出）：群創光電、台電核三廠、文元國小、成功大學化工所、太陽能光電農地、屏菸1936

## 3. 為什麼要做這個部落格

- 2026-12-09 官網 SEO 稽核發現：官網沒有部落格 / FAQ / 新聞區，通用關鍵字搜尋排前面的是同業東雲的部落格文章。
- 東雲部落格：`blog.tongyun.com.tw`，自家網域下的子網域，文章 2026-10-28 發、2026-11-05 更新，內容有菱形網介紹、四種材質挑選、計價、規格表、FAQ。
- 本部落格要學的是「自家網域＋長篇指南」的作法，不要抄東雲的文章、價格或規格數字，要用上慶自己的規格、案例和照片寫。

## 4. 目前狀態：分清楚已驗證 / 還沒做

### 4.1 已驗證的行為（真的跑過）

- Hugo 0.147.7 extended 在 Linux 測試機可正常建置本骨架：`hugo --minify --baseURL https://blog.hongsing.com.tw/`，產出 6 頁，包含首頁、文章列表、第一篇指南、RSS、CSS、`CNAME`、`robots.txt`、sitemap
- Sitemap 包含 `https://blog.hongsing.com.tw/`、`/posts/`、`/posts/diamond-mesh-guide/`
- 首頁 H1：「40 年菱形網製造廠寫的挑選指南」；第一篇標題 / H1：「菱形網是什麼？鍍鋅、PVC、彩色、白鐵四種材質怎麼挑」
- 第一篇 meta description 和 LINE ID SQ0968999809 已在頁面裡
- `draft: true` 的報價、規格兩篇正確地沒有被建置進公開頁面
- GitHub 帳號確認為 `sq087786789-lgtm`（OAuth `get_me` 回傳 login 相同，repo 擁有者也是它）
- GitHub repo 已建立：2026-12-09 16:11，公開、主分支 `main`，建立時未勾選 README / .gitignore / license，當時是空 repo
- 2026-12-09 16:24 查核當時 repo 共有 10 個提交，確認當時僅 4.2 節 9 個檔案在 repo 中（4.3 節 10 個檔案當時不在 repo）；16:27 由提交 `83c4f39` 先更新一次 HANDOFF.md。
- 2026-12-09 16:40 Windows 本機（`E:\GPT\hongsing-blog`）實測 `hugo v0.171.2`（`hugo --gc --minify --baseURL "https://blog.hongsing.com.tw/"`）建置成功（exit code 0，6 頁 + 3 靜態檔），並通過自動化腳本檢查：`index.html`、`posts/index.html`、`posts/diamond-mesh-guide/index.html`、`sitemap.xml`、`robots.txt`、`CNAME`、`css/style.css` 均齊全；`draft: true` 兩篇（`diamond-mesh-price`、`diamond-mesh-specs`）未建置進公開頁；HTML `<title>` 均不含「首頁」、無 `TODO` 外洩、JSON-LD 可解析、`CNAME` 為 `blog.hongsing.com.tw`。
- 2026-12-09 已完成主站與中華黃頁第一輪更新（範圍 1+2+3）：移除主站 27 頁 `<title>` 尾端「首頁」、修正 16 頁產品 TDK、修正「不繡鋼」錯字、統一 Schema 與黃頁簡介（逾 40 年、HTTPS、LINE ID、雙市話、08:00–17:00）。
- 2026-12-09 已確認 Google Search Console 帳號為 `sq087786789@gmail.com`（已驗證 `https://www.hongsing.com.tw/`）並重新提交主站 `sitemap.xml`。
- 補註：本專案使用 `layouts/` 與 `static/css/style.css` 套用 `modern-web-guidance` 之 `html` 與 `responsive-table` 規範（語意地標、單一 H1、可鍵盤捲動且支援 `@container` 堆疊的表格外框）。

### 4.2 原先已在 GitHub repo 裡的檔案（9 個）

| 檔案 | 提交 SHA（開頭） | 備註 |
| --- | --- | --- |
| `README.md` | `472da9cfe478a2499e6ca28fcaf9086615ecc682` | 3065 bytes，已蓋掉 GitHub 自動建的空 README |
| `.gitignore` | `2b1fa6d6485246b68b87c70ecca17d50668143f2` | 56 bytes |
| `AGENTS.md` | `ca9ad9c4803ab78c0d366c6367adfa9651596f68` | 1464 bytes |
| `HANDOFF.md` | `83c4f39`（於本次隨 10 個缺檔一併更新為最新版） | 已同步 Windows 實測與主站現況 |
| `archetypes/posts.md` | `a16331a5f359712ac7407d7b22fd842c7074396c` | 771 bytes |
| `content/_index.md` | `610a11dbd2edbd01d67c6d64c4de99df269e698b` | 195 bytes |
| `content/posts/_index.md` | `1e50d8a06a69977c17452a01acec4ae450647f66` | 130 bytes |
| `content/posts/diamond-mesh-guide.md` | `bc4b767b2e9b290153957bebd69639b4dfbd7acd` | 3743 bytes，第一篇，`draft: false` |
| `content/posts/diamond-mesh-price.md` | `4b7267b5d514cefe3723b7f4097c4bba2f9da850` | 2005 bytes，第二篇，`draft: true` |

另外還有一個提交 `235ef4e17d6398fd17086fc2c8440e38cccb498f`，訊息是 `Initial commit`，是 GitHub 在第一次推檔案嘗試時自動建的空 `README.md`，已經被上面的 README 提交蓋掉了，不要把它當成骨架。

### 4.3 已補齊並準備／推上 GitHub 的檔案（10 個，2026-12-09）

以下 10 個原缺檔案已於 `E:\GPT\hongsing-blog` 補齊並完成本機建置驗證，隨本次提交一併推至 `main`：

- [x] `content/posts/diamond-mesh-specs.md`（第三篇，`draft: true`，規格表骨架）
- [x] `hugo.toml`（站台設定，`defaultContentLanguage = "zh-hant-tw"`、`baseURL`、聯絡資料）
- [x] `layouts/_default/baseof.html`
- [x] `layouts/_default/list.html`
- [x] `layouts/_default/single.html`
- [x] `layouts/index.html`
- [x] `static/CNAME`（內容 `blog.hongsing.com.tw`）
- [x] `static/css/style.css`
- [x] `static/robots.txt`
- [x] `.github/workflows/hugo.yaml`（GitHub Actions 部署流程，Hugo 0.147.7 extended）

### 4.4 還沒檢查 / 還沒做（不要說成已完成）

- [ ] GitHub Settings → Pages → Source 選 GitHub Actions；Custom domain 填 `blog.hongsing.com.tw`；DNS 生效後勾 Enforce HTTPS
- [ ] DNS 加 CNAME：`blog` → `sq087786789-lgtm.github.io`。先在 GitHub Pages 加入網域，再去 DNS 加紀錄，順序不要反過來。DNS 生效最多 24 小時
- [ ] 上線後實際開 https://blog.hongsing.com.tw/ 檢查首頁、第一篇文章、sitemap、robots.txt 是否正常
- [ ] Google Search Console 新增並提交部落格 sitemap：`https://blog.hongsing.com.tw/sitemap.xml`
- [ ] 主站導覽加「菱形網指南」連結到部落格（主站不在這個 repo，要另外處理）
- [ ] 請子馨／政宇核對第一篇與第三篇的材質規格、鍍鋅量與壽命年數 TODO
- [ ] 取得核准價格區間後，補齊第二篇 `diamond-mesh-price.md` 並改為 `draft: false`

### 4.5 過去的回報（聽來的，沒再驗證一次）

- Raj 說他也用 GitHub Pages 放圍籬調查工具：`sq087786789-lgtm.github.io/shangching-fence-survey/tools.html`
- Raj 說他在中華黃頁有付費網頁、有自己的後台

## 5. 為什麼之前一直失敗（接手的 AI 一定要看，別走同一條路）

2026-12-09 下午，Muse / 小宇試過以下方法，結果如下。**不要直接重試打叉的方法**，除非 Raj 明確說再試一次。

| 方法 | 結果 | 錯誤訊息（原文） |
| --- | --- | --- |
| GitHub App 開新 repo（`create_repository`） | ❌ 失敗 | `403 Resource not accessible by integration` |
| GitHub App 整包推（`push_files`，Git tree API） | ❌ 失敗，試了 3 次都一樣 | `failed to create tree: POST https://api.github.com/repos/sq087786789-lgtm/hongsing-blog/git/trees: 403 Resource not accessible by integration` |
| GitHub App 一個檔案一個檔案推（Contents API，`create_or_update_file`） | ✅ 一般檔案成功，9 個檔案就是這樣上去的 | — |
| GitHub App 推 `.github/workflows/hugo.yaml`（同上，Contents API） | ❌ 失敗 | `failed to create/update file: PUT https://api.github.com/repos/sq087786789-lgtm/hongsing-blog/contents/.github/workflows/hugo.yaml: 403 Resource not accessible by integration` |
| GitHub App 授權範圍改成 All repositories 並按 Save | ❌ 改完再試 `push_files` 還是一樣 403 | 同上。Raj 截圖確認：App 權限是「Read access to metadata」和「Read and write access to code, issues, and pull requests」，Repository access 是 All repositories，**沒有 workflows 權限** |

原因判斷（有證據的部分）：

- 一般檔案能用 Contents API 寫，代表 App 對這個 repo 不是完全沒權限。
- 整包推用的 Git tree API 一直 403，代表那條 API 不給這個 App 用。
- Workflow 檔案一直 403，是 GitHub 的已知限制：GitHub App 用 API 改 `.github/workflows/` 裡的檔案需要 workflows 權限，而且容易被擋。截圖裡的權限清單也沒有 workflows 這一項。
- Raj 在 2026-12-09 16:24 按了拒絕（declined），之後的批次推檔案就停住了。**這是 Raj 的決定，不要繞過它**。要再推任何檔案前，先問 Raj，得到明確同意再動手，一次推一個檔案，不要一次跑 18 個檔案的迴圈（會跳出一堆確認卡，Raj 就是這樣被煩到按拒絕的）。

### 5.1 建議接手 AI 用的方法（照順序試）

1. **最穩：Raj 自己的電腦用 git 推整包。** 把 `hongsing-blog.zip` 解壓到 `E:\GPT\hongsing-blog`，在 PowerShell 跑 `git init`、`git add .`、`git commit`、`git push`。這是用 Raj 本人的 git 帳號，不走 GitHub App，就不會遇到上面的 403。注意：之前給 Raj 的 zip 下載連結到 **2026-12-11 15:59（台北時間）過期**，過期要重新給連結或直接給檔案。
2. **次選：瀏覽器登入 GitHub 網頁手動補。** 用 Raj 的帳號 `sq087786789-lgtm`（他是用 Google 登入 GitHub 的）開 https://github.com/sq087786789-lgtm/hongsing-blog，在網頁上 Add file → Upload files 補缺的檔案，或 Create new file 貼上 `.github/workflows/hugo.yaml` 的內容。網頁是你本人在操作，workflow 檔案通常可以這樣建。
3. **最後才用：Contents API 一個一個推。** 只推一般檔案，不要推 workflow 檔案。先問 Raj，每推一個檔案都要他確認，不要用迴圈一次推一堆。

絕對不要做的事：不要用 `gh auth login`、不要叫 Raj 給你 Personal Access Token、不要把密碼或 token 貼在對話裡、不要把客戶資料或正式價格表放進這個公開 repo。

## 6. 檔案地圖（完整版，19 個檔案）

| 檔案 / 目錄 | 用途 | 狀態 |
| --- | --- | --- |
| `hugo.toml` | 站台設定：baseURL、語言 zh-Hant-TW、公司聯絡資料都在 `[params]` | 已補齊並建置驗證 |
| `content/posts/diamond-mesh-guide.md` | 第一篇，已發佈（`draft: false`），四種材質對照表、怎麼挑、FAQ、CTA，內有 TODO 待核對 | 已有 |
| `content/posts/diamond-mesh-price.md` | 第二篇，草稿（`draft: true`），報價怎麼算，待填核准價格區間 | 已有 |
| `content/posts/diamond-mesh-specs.md` | 第三篇，草稿（`draft: true`），規格表骨架，待填上慶真實規格 | 已補齊並建置驗證 |
| `content/_index.md`、`content/posts/_index.md` | 首頁、文章列表文案 | 已有 |
| `layouts/index.html`、`layouts/_default/single.html`、`layouts/_default/list.html`、`layouts/_default/baseof.html` | 全部版型，含 SEO title / description / canonical / Open Graph / LocalBusiness & Article JSON-LD | 已補齊並建置驗證 |
| `archetypes/posts.md` | 新文章模板：結論、規格表、挑選建議、FAQ、CTA、連回主站 | 已有 |
| `static/CNAME`、`static/robots.txt`、`static/css/style.css` | 自訂網域、robots、樣式 | 已補齊並建置驗證 |
| `.github/workflows/hugo.yaml` | GitHub Actions 部署流程，Hugo 0.147.7 extended | 已補齊並推送 |
| `README.md` | Windows 設定、預覽、發文、發佈、DNS、寫作規則、文章順序 | 已有 |
| `AGENTS.md` | 這個專案的家規（E:\GPT 根目錄、價格規則、禁止上傳的資料） | 已有 |
| `HANDOFF.md` | 本檔案 | 已更新 |

## 7. 開始做之前先讀

1. `E:\GPT\專案位置總表.md`
2. `E:\GPT\AGENTS.md`
3. 本專案的 `HANDOFF.md`（本檔案）、`README.md`、`AGENTS.md`

不要因為對話從 Documents / OneDrive 開始，就另外複製一份專案。舊的 Documents 路徑可能是 junction，指到同一個 E 槽來源。`.backups` / `.archives` 裡的版本不是現行來源，不要拿來當正式版。

## 8. 怎麼跑、怎麼驗證

```powershell
# Windows / PowerShell，只做一次
winget install Hugo.Hugo.Extended
hugo version   # 建議 0.147.7 以上

cd E:\GPT\hongsing-blog

# 本機預覽
hugo server -D
# 開瀏覽器到 http://localhost:1313/

# 正式建置驗證（改版型或設定後一定要跑）
hugo --minify --baseURL https://blog.hongsing.com.tw/
```

改程式或改設定時，先做小範圍改動，跑一次 `hugo server` / `hugo --minify` 驗證再繼續。不要一次改很多再一次驗證。

驗證 GitHub repo 現況（接手時先跑一次，不要猜）：

- 列出提交，確認最新提交 SHA 和檔案清單
- 開 https://github.com/sq087786789-lgtm/hongsing-blog，確認第 6 節的檔案哪些有、哪些沒有
- 補完檔案後，再跑一次 `hugo --minify`，確認沒有缺版型或缺設定

## 9. 發佈流程（檔案齊了之後）

```powershell
git add .
git commit -m "新增：菱形網指南第一篇"
git push origin main
```

第一次還要在 GitHub 做兩件事：

1. Repo → Settings → Pages → Build and deployment → Source 選 **GitHub Actions**
2. 同一頁 Custom domain 輸入 `blog.hongsing.com.tw` → Save → DNS 生效後勾 **Enforce HTTPS**

## 10. 已排定的文章（照順序寫）

1. 菱形網是什麼？鍍鋅、PVC、彩色、白鐵四種材質怎麼挑（`diamond-mesh-guide.md`，已發佈 `draft: false`）
2. 點焊鋼絲網（點焊網）規格尺寸、用途與菱形網差異一次看懂（`welded-wire-mesh-guide.md`，已發佈 `draft: false`）
3. 菱形網報價怎麼算？線徑、孔徑、高度、長度（`diamond-mesh-price.md`，草稿）
4. 菱形網規格表：線徑、孔徑、高度對照（`diamond-mesh-specs.md`，草稿）
5. 農地、果園圍籬用哪種
6. 球場、學校圍籬用哪種

每篇固定格式：結論、規格表、挑選建議、FAQ、CTA（LINE SQ0968999809、免費估價），並連回主站對應產品頁和工程實績，不要只連首頁。

## 11. 規則（一定要遵守）

- 價格必須來自核准的價格表。訂單、庫存、交期、安裝、特殊規格都要人工確認。沒有確認就留 TODO，不要自己編數字，也不要抄同業的價格。
- 不要抄東雲或其他同業的文章，用自己的規格、案例和照片寫。
- 禁止把客戶原稿、聯絡資料、憑證、LINE 配對資料、正式價格、私人設定或備份上傳到這個 repo。這個 repo 是公開的。
- 每個完成的任務都要附交接筆記，讓另一個 AI 可以繼續做。回報結果要分清楚：已驗證的行為、過去的回報、還沒檢查的部分。
- 實際的限制要寫清楚，不要把沒做完的工作說成已經完成。
- 圖片 alt 不要用檔名，要寫產品名稱，例如 `鍍鋅菱形網-6尺`。
- 文章 title 不要跟主站一樣尾巴帶「首頁」；description 寫 120–150 字。

## 12. 網域、合約與待確認事項（接手前先讀）

- **網域與合約已確認事實（2026-12-11 向中華黃頁確認）**：
  - `hongsing.com.tw` 本期約 2 萬元整包方案剛續約，**到期日為 `2027-10-02`**（未續約後 33 天網域將釋放）。
  - **`hongsing.com.tw` 網域所有權歸中華黃頁**（非上慶企業社名下）。
  - **中華黃頁拒絕外部 CNAME**：基於資安考量，不開放將 `blog.hongsing.com.tw` 指向 Cloudflare Pages 或 GitHub Pages 等外部主機。
- **已確認公司資料（2026-12-09）**：營業時間為 `週一至週五 08:00–17:00`；兩支市話 `08-778-6789` 與 `08-778-1165` 皆保留；Google Search Console 帳號為 `sq087786789@gmail.com`（已驗證 `https://www.hongsing.com.tw/`）。
- **待補資料**：
  - 報價區間：報價文章需要核准價格區間，目前沒有。不要用東雲文章裡的 1000–2000 元或每才數字。
  - 規格與壽命年數：第一篇與第三篇裡的材質表、壽命年數有 TODO，要請子馨 / 政宇核對，確認跟主站產品頁一致。

## 13. 官網 SEO 背景（這個 repo 不改官網，但寫文章要知道）

2026-12-09 上午官網稽核發現的問題中，主站與中華黃頁已完成第一輪修正（全站 `<title>` 尾端移除「首頁」、16 頁產品 TDK 更新與補齊 9 頁空白描述、修正「不繡鋼」錯字、更新 Schema 與黃頁簡介/LINE/雙市話/08:00–17:00）。仍有以下主站課題留待主站端評估：

- 產品頁視覺上的 H1 受平台 CSS `.productdetail .h1title{display:none}` 隱藏
- 首頁 12 項服務是燒在圖片裡的文字
- 主站沒有具體公開售價，部分產品頁（如倉庫圍籬）仍較薄
- 22 頁內仍含部分檔名圖片 `alt`（例如 `IMG_5572.JPG`）
- 平台 `robots.txt` 未列 `Sitemap:` 行（後台不開放編輯）

## 14. 下一步建議順序（雙軌策略，給接手的 AI）

1. ~~補齊檔案、改版並新增點焊鋼絲網指南，推上 `origin/main` 同步部署 Cloudflare Pages 與 GitHub Pages~~（2026-12-11 完成推送與實測）
2. 由 Raj 註冊一個 **100% 登記在上慶企業社名下** 的自有新網域，DNS 掛免費 Cloudflare 並直接綁定 Cloudflare Pages（替代被中華黃頁鎖住的 `blog.hongsing.com.tw`）
3. 新網域上線後更新 `hugo.toml` `baseURL`、`robots.txt`、`llms.txt`，並送 Google Search Console 提交新網域 `sitemap.xml`
4. 在舊站 `www.hongsing.com.tw` 產品頁／YouTube／FB／LINE／Google 商家檔案加上新網域指南連結導流，同時維持舊站接單至 `2027-10-02`
5. 請子馨 / 政宇核對第一篇與規格草稿的材質表和壽命年數，把 TODO 清掉
6. 拿到核准價格區間後，補齊報價文從草稿改成發佈，再寫農地與球場篇
7. `2027-08`（到期前 2 個月）依新網域表現決定是否停止中華黃頁 2 萬元方案（屆時切勿等過期 33 天釋放）
