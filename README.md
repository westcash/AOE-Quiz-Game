# 世紀帝國2 決定版問答遊戲（GitHub Pages 版）

非官方、非商業粉絲作品。線上排行榜存在外部儲存，透過 HTTPS 連線，
所有打開遊戲連結的玩家共用同一榜，不用註冊。

## 檔案結構

- `index.html`：遊戲本體（題庫、玩法、外部排行榜連線）
- `assets/icons/`：50 個原版文明圖標（PNG）
- `assets/audio/`：50 首原版文明主題音樂片段（MP3）
- `.nojekyll`：讓 GitHub Pages 直接提供靜態檔案，不要刪除

## 上傳到 GitHub Pages（約 5 分鐘，建議用電腦）

1. 解壓縮 ZIP，得到 `index.html`、`assets` 資料夾、`README.md` 與 `.nojekyll`。
2. 到 GitHub 建立一個公開（Public）的新 repository，名稱隨意，例如 `aoe2-quiz`
   （免費帳號的 GitHub Pages 需要公開 repo）。
3. GitHub 網頁版單次最多上傳 100 個檔案，遊戲共 103 個，所以分兩批：
   在 repo 頁面選 Add file → Upload files，第一批只拖 `assets` 資料夾
   （剛好 100 個圖標與音樂檔），按 Commit changes；再選一次
   Add file → Upload files，第二批拖 `index.html`、`README.md` 與
   `.nojekyll`，再按 Commit changes。
   （上傳的是解壓縮後的內容，不要只上傳 ZIP 本身；`.nojekyll` 是
   隱藏檔，找不到可略過，不影響遊戲。也可以用 GitHub Desktop 把整個
   資料夾一次推上去，沒有檔案數限制。）
4. 到 repo 的 Settings → Pages，Build and deployment 選
   Deploy from a branch，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等 1–2 分鐘，網址就是 `https://你的帳號.github.io/aoe2-quiz/`，
   把這個連結分享給朋友即可一起登同一榜。

## 更新遊戲

重新下載 ZIP、覆蓋上傳 `index.html`（與有變動的 assets）即可。
排行榜資料存在外部儲存，不受更新影響。

## 版權聲明

頁尾的 Microsoft 粉絲使用聲明已包含在 `index.html` 中，請保留不要刪除，
並維持非商業使用。
Age of Empires II: Definitive Edition © Microsoft Corporation.
This game was created under Microsoft's "Game Content Usage Rules"
using assets from Age of Empires II: Definitive Edition, and it is not
endorsed by or affiliated with Microsoft.
