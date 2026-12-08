# 邱顯棠｜個人簡歷網站

一頁式個人簡歷網站，使用原生 HTML、CSS 與 JavaScript 製作。部署目標為 GitHub Pages。

## 網站內容

- 個人資訊、CSS 插畫式照片示意、Email 聯絡方式
- 技能標籤雲：籃球比賽冠軍與田徑、鋼琴、研究寫作、語言與跨文化、醫務管理
- 經歷時間軸：國中求學起點、高中經歷、大一醫管師證照
- 6 張成果卡片：防火材料小論文甲等、高二籃球比賽冠軍、200 公尺季軍、鋼琴音樂會與英國皇家檢定、日文話劇導演、菲律賓留學與 FLPT 日語檢定
- viewport 手機排版、錨點平滑捲動、手機導覽選單、卡片 hover 與進場動畫

## 技術與檔案

- `index.html`：頁面結構與個人內容
- `styles.css`：色彩、排版、卡片與響應式樣式
- `script.js`：手機導覽選單與頁尾年份

網站不需安裝套件。可直接開啟 `index.html` 預覽。

## 技能區 A/B 版本

- **A：進度條版**（`feature/skills-bars`）：用進度條呈現技能熟悉度。因為分數應由本人自評，這個版本清楚標示數值待本人確認，保留為比較版本。
- **B：標籤雲版**（`feature/skills-tags`，採用）：直接列出實際經歷和成果作為技能依據，不替本人猜測熟悉度。這個版本已合併到本機 `main`。
- B 版 PR #1 已建立並合併到 GitHub `main`。A 版分支已推送，但依本人要求暫不建立 A 版 PR，因此「A/B 各自建立 PR」尚未全部完成。

## Git / GitHub 流程

GitHub 公開 repo 已建立，兩個技能分支都已推送；B 版 PR #1 已合併到 `main`。多筆具意義的 commit 與 `git revert` 練習已推到 GitHub。A 版 PR 目前未建立，因此 A/B PR 規準尚未完全符合。

## GitHub Pages

GitHub Pages 已設定為 **Deploy from a branch**，來源是 `main` 與 `/(root)`。公開網址：[https://smpss103146-beep.github.io/hsien-tang-portfolio/](https://smpss103146-beep.github.io/hsien-tang-portfolio/)。

## 個人照片

目前使用 CSS 製作的插畫示意圖。作業允許使用示意圖；若想換成自己的照片，把圖片放進 repo，並將 `index.html` 的示意區改成 `<img>` 即可。

## 參考資料

- TronClass「個人簡歷網頁設計與 Git / GitHub 實作驗收」作業說明與評分規準
- MDN Web Docs：HTML、CSS Grid、CSS 媒體查詢與 `scroll-behavior`

## 自我檢核

- [x] 個人資訊、照片示意、Email
- [x] 5 項技能，以標籤雲呈現
- [x] 時間軸涵蓋國中、高中、大一
- [x] 6 張成果卡片，含名稱、簡介與角色
- [x] viewport meta 與 600px 以下手機版排版
- [x] 平滑錨點、hover／過場動畫
- [x] 技能 A/B 兩個本機功能分支
- [x] `git revert` 練習與原因
- [x] B 版已合併到本機 `main`
- [x] GitHub 公開 repo、B 版 PR #1 與合併紀錄
- [ ] A 版 PR 記錄（目前依本人要求暫不建立）
- [x] GitHub Pages 公開網址
- [x] 已依公告規準製作替代版檢核表 DOCX 與 PDF（官方附件下載被 Chrome 封鎖；尚未上傳 TronClass）

## 學習心得（草稿，約 200 字）

這次做個人簡歷網站，我把高中做過的防火材料小論文、二百公尺季軍、高二籃球比賽冠軍、日文話劇導演、鋼琴演出和菲律賓留學整理成不同區塊，也補上大學取得的醫管師證照。製作時我用 ChatGPT 協助調整 HTML 和 CSS，但每段經歷和角色都要回頭確認，不能只把看起來完整的文字直接放上去。技能區我做了進度條和標籤雲兩個版本，最後選標籤雲，因為它列的是實際經歷，不用猜自評分數。我也練習用分支保留版本，並用 git revert 撤回練習註記。這次比較清楚 commit、分支和 revert 各自留下的紀錄。我也把高中參加籃球比賽並獲得冠軍的經驗放進網站。接下來會把網站部署到 Pages，再用手機確認版面。

## Revert 練習紀錄

我在這次作業中使用 `git revert` 回復某個 commit，原因是我先新增一行練習用的 README 註記來熟悉 revert，操作完成後再用 revert 撤回，保留完整歷程，也避免暫時註記留在正式說明。我用 `git revert a668c28` 回復該註記，產生 revert commit `8161c09`。
