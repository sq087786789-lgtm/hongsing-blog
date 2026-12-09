# 上慶企業社 菱形網指南部落格 — hongsing-blog

Hugo 靜態部落格，部署到 GitHub Pages，自訂網域 `blog.hongsing.com.tw`。

本機位置（Windows）：`E:\GPT\hongsing-blog`
正式網址：https://blog.hongsing.com.tw/
主站：https://www.hongsing.com.tw/index.html

## 1. 第一次設定（Windows / PowerShell，只做一次）

```powershell
# 安裝 Hugo extended（需要 winget）
winget install Hugo.Hugo.Extended

# 確認版本，建議 0.147.7 以上
hugo version

# 進專案
cd E:\GPT\hongsing-blog
```

## 2. 本機預覽

```powershell
hugo server -D
# 開瀏覽器到 http://localhost:1313/
```

## 3. 新增一篇文章

```powershell
hugo new posts/檔名.md
# 例如：hugo new posts/diamond-mesh-price.md
```

再用編輯器打開 `content/posts/檔名.md`，照 `archetypes/posts.md` 的格式填：

- `title`：文章標題，要含關鍵字，不要跟主站 title 一樣尾巴帶「首頁」
- `description`：120–150 字，搜尋結果會顯示這段
- `keywords`：3–5 個，用逗號隔開
- `date`：發佈日，`draft: false` 才會正式發佈
- 內文結尾一定要有 FAQ 和 CTA（LINE / 免費估價表單）

寫好後本機先跑 `hugo server -D` 檢查，沒問題再 push。

## 4. 發佈到 GitHub Pages

```powershell
git add .
git commit -m "新增：菱形網指南第一篇"
git push origin main
```

`.github/workflows/hugo.yaml` 會自動用 Hugo 建置並部署到 Pages，約 1–3 分鐘。

第一次還要在 GitHub 做兩件事：

1. Repo → Settings → Pages → Build and deployment → Source 選 **GitHub Actions**
2. 同一頁 Custom domain 輸入 `blog.hongsing.com.tw` → Save → 勾 **Enforce HTTPS**

## 5. DNS 設定（管 hongsing.com.tw 的人做）

先在 GitHub 的 Settings → Pages 加入網域，再去 DNS 加紀錄，順序不要反過來。

| 類型 | 名稱 | 值 |
| --- | --- | --- |
| CNAME | `blog` | `<你的 GitHub 帳號>.github.io` |

例如帳號是 `sq087786789-lgtm`，值就是 `sq087786789-lgtm.github.io`。
DNS 生效最多 24 小時，之後再勾 Enforce HTTPS。

## 6. 寫作規則（一定要遵守）

- 價格只能用核准的價格表，寫之前先問 Raj / 子馨 / 政宇確認。沒有確認的價格區間，留 `<!-- TODO：填入核准價格區間 -->`，不要自己編，也不要直接抄東雲的數字。
- 不要抄東雲或其他同業的文章，用自己的規格、案例和照片寫。
- 不要把客戶原稿、聯絡資料、憑證、LINE 配對資料、正式價格表、私人設定或備份放進這個 repo。
- 每篇文章都要連回主站對應的產品頁和工程實績，不要只連首頁。
- 圖片 alt 不要用檔名，要寫產品名稱，例如 `鍍鋅菱形網-6尺`。

## 7. 已排定的文章

1. `diamond-mesh-guide.md` — 菱形網是什麼？四種材質怎麼挑（已寫骨架）
2. `diamond-mesh-price.md` — 菱形網報價怎麼算（草稿，待填核准價格）
3. `diamond-mesh-specs.md` — 菱形網規格表（草稿，待填規格）

詳細計畫見 `HANDOFF.md`。
