# 邱顯棠｜個人簡歷網站

一頁式個人簡歷網站，使用原生 HTML、CSS 與 JavaScript 製作。部署目標為 GitHub Pages。

## 網站內容

- 個人資訊與個人照片，提供 Instagram、Email、電話聯絡方式
- 技能標籤雲：籃球比賽冠軍與田徑、鋼琴、研究寫作、語言與跨文化、醫務管理
- 經歷時間軸：國中求學起點、高中經歷、大一醫管師證照
- 作品卡片：量子電腦自主學習、日文話劇、遙控小汽車研究、英語話劇；各卡片附簡介與本人角色
- viewport 手機排版、錨點平滑捲動、手機導覽選單、卡片 hover 與進場動畫

## 技術與檔案

- `index.html`：頁面結構與個人內容
- `styles.css`：色彩、排版、卡片與響應式樣式
- `script.js`：手機導覽選單與頁尾年份

網站不需安裝套件。可直接開啟 `index.html` 預覽。

## 技能區 A/B 版本

- **A：進度條版**（`feature/skills-bars`）：用進度條呈現技能熟悉度。因為分數應由本人自評，這個版本清楚標示數值待本人確認，保留為比較版本；PR #8 保持未合併供比較。
- **B：標籤雲版**（`feature/skills-tags`，採用）：直接列出實際經歷和成果作為技能依據，不替本人猜測熟悉度。這個版本已合併到本機 `main`。
- B 版 PR #1 已建立並合併到 GitHub `main`。A 版 PR #8 已建立並保持未合併，符合兩版本各有 PR、採用其中一版的流程。

## Git / GitHub 流程

GitHub 公開 repo 已建立；B 版 PR #1 已合併到 `main`，A 版 PR #8 保持未合併。多筆具意義的 commit 與 `git revert` 練習已推到 GitHub。網站以 GitHub Pages 公開，網址見下方。

## GitHub Pages

GitHub Pages 已設定為 **Deploy from a branch**，來源是 `main` 與 `/(root)`。公開網址：[https://smpss103146-beep.github.io/hsien-tang-portfolio/](https://smpss103146-beep.github.io/hsien-tang-portfolio/)。

## 個人照片

首頁使用本人提供的冬季照片；作品卡片使用自主學習、話劇與遙控車的活動照片。

## 參考資料

- TronClass「個人簡歷網頁設計與 Git / GitHub 實作驗收」作業說明與評分規準
- MDN Web Docs：HTML、CSS Grid、CSS 媒體查詢與 `scroll-behavior`

## 自我檢核

- [x] 個人資訊、個人照片與聯絡方式
- [x] 5 項技能，以標籤雲呈現
- [x] 時間軸涵蓋國中、高中、大一
- [x] 4 張作品卡片，含名稱、簡介與角色
- [x] viewport meta 與 600px 以下手機版排版
- [x] 平滑錨點、hover／過場動畫
- [x] 技能 A/B 兩個本機功能分支
- [x] `git revert` 練習與原因
- [x] B 版已合併到本機 `main`
- [x] GitHub 公開 repo、B 版 PR #1 合併與 A 版 PR #8 未合併紀錄
- [x] A 版 PR #8 保持未合併，並記錄採用 B 版的理由
- [x] GitHub Pages 公開網址
- [x] 已依作業規準更新自我檢核表 DOCX 與 PDF
- [ ] 將檢核表 PDF 上傳 TronClass

## 學習心得

這次我用 HTML、CSS 製作個人簡歷網站，練習整理經歷並調整手機版閱讀。製作時我用 ChatGPT 討論版面和程式；遇到文字或圖片比例不合時，回到瀏覽器檢視再修改，也確認內容符合自己的經歷。Git 部分，我建立進度條與標籤雲兩個分支並各自建立 PR；比較後採用以實際經歷為依據的標籤雲，A 版保留未合併。我也用 git revert 撤回測試註記，理解 commit、分支、PR 和 revert 留下的紀錄。參考 TronClass 作業規準及 MDN Web Docs 的 HTML、CSS 文件。我把四項代表成果整理成作品卡片，並留意手機閱讀版面。

## Revert 練習紀錄

我在這次作業中使用 `git revert` 回復某個 commit，原因是我先新增一行練習用的 README 註記來熟悉 revert，操作完成後再用 revert 撤回，保留完整歷程，也避免暫時註記留在正式說明。我用 `git revert a668c28` 回復該註記，產生 revert commit `8161c09`。
