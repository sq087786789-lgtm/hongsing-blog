# AGENTS.md — hongsing-blog

## 專案位置

- 本機共同根目錄：`E:\GPT`
- 本專案：`E:\GPT\hongsing-blog`
- 不要因為對話從 Documents / OneDrive 開始，就另外複製一份。舊的 Documents 路徑可能是 junction，指到同一個 E 槽來源。
- `.backups` / `.archives` 裡的版本不是現行來源，不要拿來當正式版。

## 開始做之前先讀

- `E:\GPT\專案位置總表.md`
- `E:\GPT\AGENTS.md`
- 本專案的 `HANDOFF.md`

## 規則

- 價格必須來自核准的價格表。訂單、庫存、交期、安裝、特殊規格都要人工確認。沒有確認就留 TODO，不要自己編數字，也不要抄同業的價格。
- 禁止把客戶原稿、聯絡資料、憑證、LINE 配對資料、正式價格、私人設定或備份上傳到這個 repo。
- 每個完成的任務都要附交接筆記，讓另一個 AI 可以繼續做。回報結果要分清楚：已驗證的行為、過去的回報、還沒檢查的部分。
- 實際的限制要寫清楚，不要把沒做完的工作說成已經完成。
- 改程式或改設定時，先做小範圍改動，跑一次 `hugo server` / `hugo --minify` 驗證再繼續。

## 技術

- Hugo 0.147.7 extended，GitHub Pages 部署，見 `.github/workflows/hugo.yaml`
- 文章是 Markdown，放在 `content/posts/`
- 版型在 `layouts/`，不要用外部下載的主題，免得之後維護找不到來源
- 正式網域：`blog.hongsing.com.tw`，見 `static/CNAME`
