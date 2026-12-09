# HANDOFF — hongsing-blog（給下一個 AI 繼續做）

> 寫給接手的 AI：先讀完這份檔案、再讀 `README.md` 和 `AGENTS.md`，不要只看檔案名稱就動手。
> 日期：2026-12-09（台北時間）
> 業主：Raj，上慶企業社 S.Q Manufacturers Co.（原鴻興製網）
> 目的：做一個自家部落格，搶「菱形網報價」「菱形網規格」「菱形網怎麼挑」這類通用關鍵字，帶來 LINE / 免費估價詢問。

## 1. 這個專案是什麼

- Hugo 靜態部落格，部署到 GitHub Pages，自訂網域 `blog.hongsing.com.tw`
- 本機位置（Windows）：`E:\GPT\hongsing-blog`
- 正式網址：https://blog.hongsing.com.tw/
- 主站：https://www.hongsing.com.tw/index.html
- GitHub repo：https://github.com/sq087786789-lgtm/hongsing-blog，公開 repo（GitHub Free 的 Pages 需要公開 repo），主分支 `main`，2026-12-09 16:11 已建立，當時是空 repo、沒有任何檔案或提交
- 部署：`.github/workflows/hugo.yaml`，push 到 `main` 就自動建置、發佈，約 1–3 分鐘
- 版型：自己寫在 `layouts/`，不要用外部下載的主題
- Hugo 版本：0.147.7 extended

## 2. 公司基本資料（已從官網核對過，2026-12-09）

- 成立：民國 72 年，40 多年，自營兩座工廠
- 產品：鍍鋅菱形網、PVC 菱形網、彩色菱形網、白鐵菱形網，另有點焊鋼絲網、鍍鋅 / 烤漆管、門、圍籬五金與圍籬工程
- 工廠地址：屏東縣內埔鄉豐田村信東路102號
- 電話：08-7781165；傳真：08-7789797
- 翁子馨：0968-999-809；廖政宇：0953-356-583
- Email：sq087786789@gmail.com
- LINE ID：SQ0968999809
- 營業時間：週一至週五 08:30–17:30（來自中華黃頁，官網本身沒寫，尚未由 Raj 確認是否最新）
- 服務：工廠直營、全台與外島配送、免費諮詢 / 估價 / 丈量，設計＋施工＋批發
- 實績案例（官網列出）：群創光電、台電核三廠、文元國小、成功大學化工所、太陽能光電農地、屏菸1936

## 3. 為什麼要做這個部落格

- 2026-12-09 官網 SEO 稽核發現：官網沒有部落格 / FAQ / 新聞區，通用關鍵字搜尋排前面的是同業東雲的部落格文章。
- 東雲部落格：`blog.tongyun.com.tw`，自家網域下的子網域，文章 2026-10-28 發、2026-11-05 更新，內容有菱形網介紹、四種材質挑選、計價、規格表、FAQ。
- 本部落格要學的是「自家網域＋長篇指南」的作法，不要抄東雲的文章、價格或規格數字，要用上慶自己的規格、案例和照片寫。

## 4. 目前狀態：分清楚已驗證 / 還沒做

### 已驗證的行為（真的跑過）

- Hugo 0.147.7 extended 在 Linux 測試機可正常建置本骨架：`hugo --minify --baseURL https://blog.hongsing.com.tw/`，產出 6 頁，包含首頁、文章列表、第一篇指南、RSS、CSS、`CNAME`、`robots.txt`、sitemap
- Sitemap 包含 `https://blog.hongsing.com.tw/`、`/posts/`、`/posts/diamond-mesh-guide/`
- 首頁 H1：「40 年菱形網製造廠寫的挑選指南」；第一篇標題 / H1：「菱形網是什麼？鍍鋅、PVC、彩色、白鐵四種材質怎麼挑」
- 第一篇 meta description 和 LINE ID SQ0968999809 已在頁面裡
- `draft: true` 的報價、規格兩篇正確地沒有被建置進公開頁面
- 骨架檔案齊全：`hugo.toml`、`README.md`、`AGENTS.md`、`archetypes/posts.md`、`layouts/`、`content/`、`static/CNAME`（內容為 `blog.hongsing.com.tw`）、`static/robots.txt`（有 `Sitemap: https://blog.hongsing.com.tw/sitemap.xml`）、`.github/workflows/hugo.yaml`
- GitHub OAuth 授權：2026-12-09 16:00 已成功連線，狀態為 connected / authenticated；帳號確認為 `sq087786789-lgtm`（`get_me` 回傳 login 相同）
- GitHub repo 已建立：2026-12-09 16:11，公開、空 repo、主分支 `main`，建立時未勾選 README / .gitignore / license；用 GitHub 讀取工具查 repo 回傳「Git Repository is empty」，確認當時沒有提交

### 過去的回報（聽來的，沒再驗證一次）

- Raj 說他在 GitHub 有帳號，也用 GitHub Pages 放圍籬調查工具：`sq087786789-lgtm.github.io/shangching-fence-survey/tools.html`
- Raj 說他在中華黃頁有付費網頁、有自己的後台

### 還沒檢查 / 還沒做（不要說成已完成）

- [x] GitHub App 安裝、repo 開放範圍：已確認能用讀取工具存取 `hongsing-blog`（空 repo 回傳 409 empty，不是 404 / 403）
- [x] 在 GitHub 新開公開 repo `hongsing-blog`（2026-12-09 16:11，瀏覽器建立）
- [ ] 把骨架 push 到 GitHub（第一次 push，目標是空 repo 的 `main` 分支）
- [ ] 把檔案放到 `E:\GPT\hongsing-blog`（Raj 的 Windows 本機，尚未做）
- [ ] GitHub Settings → Pages → Source 選 GitHub Actions；Custom domain 填 `blog.hongsing.com.tw`；DNS 生效後勾 Enforce HTTPS
- [ ] DNS 加 CNAME：`blog` → `<GitHub 帳號>.github.io`。先在 GitHub Pages 加入網域，再去 DNS 加紀錄，順序不要反過來。DNS 生效最多 24 小時
- [ ] 上線後實際開 https://blog.hongsing.com.tw/ 檢查首頁、第一篇文章、sitemap、robots.txt 是否正常
- [ ] Google Search Console 提交 sitemap：`https://blog.hongsing.com.tw/sitemap.xml`（Raj 是否有 Search Console 帳號，未知）
- [ ] 主站導覽加「菱形網指南」連結到部落格（主站不在這個 repo，要另外處理）
- [ ] 中華黃頁更新：介紹「20 多年」改成「40 多年」，補 LINE ID，換新照片，確認連回主站（黃頁不在這個 repo）

## 5. 未確認的事項（接手前先問 Raj，不要自己猜）

- GitHub 帳號：已確認為 `sq087786789-lgtm`（2026-12-09，OAuth 帳號與 repo 擁有者一致）。DNS CNAME 目標就是 `sq087786789-lgtm.github.io`。
- `hongsing.com.tw` 的 DNS 是誰在管：Raj 或網站廠商，未知。
- 報價區間：第一篇以外的報價文章需要核准價格區間，目前沒有。不要用東雲文章裡的 1000–2000 元或每才數字。
- 規格與壽命年數：第一篇裡的材質表、壽命年數有 TODO，要請子馨 / 政宇核對，確認跟主站產品頁一致。
- 營業時間：黃頁寫週一至週五 08:30–17:30，尚未由 Raj 確認是否最新。

## 6. 檔案地圖

| 檔案 / 目錄 | 用途 |
| --- | --- |
| `hugo.toml` | 站台設定：baseURL、語言 zh-Hant-TW、公司聯絡資料都在 `[params]` |
| `content/posts/diamond-mesh-guide.md` | 第一篇，已發佈（`draft: false`），四種材質對照表、怎麼挑、FAQ、CTA，內有 TODO 待核對 |
| `content/posts/diamond-mesh-price.md` | 第二篇，草稿（`draft: true`），報價怎麼算，待填核准價格區間 |
| `content/posts/diamond-mesh-specs.md` | 第三篇，草稿（`draft: true`），規格表骨架，待填上慶真實規格 |
| `content/_index.md`、`content/posts/_index.md` | 首頁、文章列表文案 |
| `layouts/index.html`、`layouts/_default/single.html`、`layouts/_default/list.html`、`layouts/_default/baseof.html` | 全部版型，含 SEO title / description / canonical / Open Graph / Organization JSON-LD |
| `archetypes/posts.md` | 新文章模板：結論、規格表、挑選建議、FAQ、CTA、連回主站 |
| `static/CNAME`、`static/robots.txt`、`static/css/style.css` | 自訂網域、robots、樣式 |
| `.github/workflows/hugo.yaml` | GitHub Actions 部署流程，Hugo 0.147.7 extended |
| `README.md` | Windows 設定、預覽、發文、發佈、DNS、寫作規則、文章順序 |
| `AGENTS.md` | 這個專案的家規（E:\GPT 根目錄、價格規則、禁止上傳的資料） |
| `HANDOFF.md` | 本檔案 |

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

## 9. 發佈流程

```powershell
git add .
git commit -m "新增：菱形網指南第一篇"
git push origin main
```

第一次還要在 GitHub 做兩件事：

1. Repo → Settings → Pages → Build and deployment → Source 選 **GitHub Actions**
2. 同一頁 Custom domain 輸入 `blog.hongsing.com.tw` → Save → DNS 生效後勾 **Enforce HTTPS**

## 10. 已排定的文章（照順序寫）

1. 菱形網是什麼？鍍鋅、PVC、彩色、白鐵四種材質怎麼挑（`diamond-mesh-guide.md`，已寫骨架）
2. 菱形網報價怎麼算？線徑、孔徑、高度、長度（`diamond-mesh-price.md`，草稿）
3. 菱形網規格表：線徑、孔徑、高度對照（`diamond-mesh-specs.md`，草稿）
4. 農地、果園圍籬用哪種
5. 球場、學校圍籬用哪種
6. 點焊鋼絲網和菱形網差在哪

每篇固定格式：結論、規格表、挑選建議、FAQ、CTA（LINE SQ0968999809、免費估價），並連回主站對應產品頁和工程實績，不要只連首頁。

## 11. 規則（一定要遵守）

- 價格必須來自核准的價格表。訂單、庫存、交期、安裝、特殊規格都要人工確認。沒有確認就留 TODO，不要自己編數字，也不要抄同業的價格。
- 不要抄東雲或其他同業的文章，用自己的規格、案例和照片寫。
- 禁止把客戶原稿、聯絡資料、憑證、LINE 配對資料、正式價格、私人設定或備份上傳到這個 repo。這個 repo 是公開的。
- 每個完成的任務都要附交接筆記，讓另一個 AI 可以繼續做。回報結果要分清楚：已驗證的行為、過去的回報、還沒檢查的部分。
- 實際的限制要寫清楚，不要把沒做完的工作說成已經完成。
- 圖片 alt 不要用檔名，要寫產品名稱，例如 `鍍鋅菱形網-6尺`。
- 文章 title 不要跟主站一樣尾巴帶「首頁」；description 寫 120–150 字。

## 12. 官網 SEO 背景（這個 repo 不改官網，但寫文章要知道）

2026-12-09 官網稽核發現的問題，留給主站處理，不要在這個部落格 repo 裡修：

- 全站每頁 title 尾巴都帶著「首頁」，產品頁、工程實績、聯絡我們都一樣
- 抽查的鍍鋅菱形網、倉庫圍籬產品頁沒有 H1，只有 H2 產品名
- 首頁 12 項服務是燒在圖片裡的文字，搜尋引擎讀不到
- 官網沒有具體價格、沒有 FAQ、沒有部落格；部分產品頁內容很薄
- 部分圖片 alt 只是檔名，例如 `IMG_5572.JPG`
- 官網沒寫營業時間、統編、認證 / 檢驗證書、隱私 / 條款頁
- `robots.txt` 沒有 `Sitemap:` 那一行

## 13. 下一步建議順序

1. （已完成）開 repo、確認能讀到 `hongsing-blog`
2. push 骨架、設 Pages、加 DNS CNAME、上線驗證
3. 請子馨 / 政宇核對第一篇的材質表和壽命年數，把 TODO 清掉
4. 拿到核准價格區間後，再把第二篇報價文從草稿改成發佈
5. 填好第三篇規格表，再寫第 4–6 篇
6. 每完成一步就更新這份 HANDOFF，把「還沒做」改成「已驗證」，並寫上驗證方法（例如：哪天、用什麼指令、看到什麼畫面）
