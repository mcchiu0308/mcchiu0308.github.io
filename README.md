# mcchiu0308.github.io

Personal academic website of Meng-Chun Chiu (邱孟均) — https://mcchiu0308.github.io

## 如何修改內容

所有內容都在 `index.html` 底部的 `<script>` 裡，以清單形式存放：

| 清單 | 內容 |
|---|---|
| `NEWS` | 首頁 News（最新的放最上面） |
| `CATS` | 三個研究主題 |
| `PUBS` | 期刊論文（`c` 是主題分類 `rx` / `pt` / `em`，`first:true` 表示第一作者） |
| `CITES` | 每篇論文的引用數快照（網站上線後會自動從 OpenAlex 更新） |
| `PROCS` | 會議論文（欄位同 `PUBS`，`j` 填會議論文集名稱） |
| `XP` | 進行中的研究計畫 |
| `TEACHING` | 教學（一行一門課：時間、課名與角色、單位） |
| `SERVICE` | 學術服務（審稿期刊、研討會籌辦） |
| `ORALS` / `POSTERS` | 口頭與海報發表（`POSTERS` 不附 PDF；同一研究多場發表放在 `at`；`award` 填獎項，`img` 填照片檔名） |
| `HONORS` | 精選榮譽（`top:true` 會以紅色標示；研討會的發表獎項放在 `ORALS` 的 `award`） |

在 GitHub 上點檔案右上角的鉛筆圖示即可編輯，存檔（Commit changes）後約一分鐘網站就會更新。

Citation metrics are fetched live from OpenAlex (author A5113185835) on page load, with a static snapshot as fallback.
