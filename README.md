# Darren Yang Resume Website — GitHub Pages Version

這是一個純靜態網站，不需要安裝任何程式。

網站預設為英文，右上角可切換英文、繁體中文與日文。訪客選擇的語言會保留在同一台裝置上。

## 檔案結構

```text
index.html
styles.css
.nojekyll
assets/
  darren-yang.png
  favicon.svg
  meetup-cover.webp
  meetup-organizer.webp
  references/
    darren-yang-recommendation-english.pdf
    darren-yang-recommendation-japanese.pdf
    recommendation-english-preview.jpg
    recommendation-japanese-preview.jpg
```

## 用 GitHub 網頁介面部署

1. 登入 GitHub，建立新的 repository，例如 `darren-yang-resume`。
2. 最簡單的方式是設為 **Public**，然後建立 repository。
3. 解壓縮下載的 ZIP；不要直接上傳 ZIP。
4. 在 repository 選擇 **Add file → Upload files**。
5. 上傳本資料夾內的所有內容。確認 `index.html` 位於 repository 最外層，然後按 **Commit changes**。
6. 進入 **Settings → Pages**。
7. 在 **Build and deployment** 下，把 Source 選為 **Deploy from a branch**。
8. Branch 選擇 **main**，資料夾選擇 **/(root)**，按 **Save**。
9. 等待幾分鐘；同一頁會顯示公開網址。

一般專案網址格式：

```text
https://你的GitHub帳號.github.io/darren-yang-resume/
```

如果 repository 名稱直接使用 `你的GitHub帳號.github.io`，網址會是：

```text
https://你的GitHub帳號.github.io/
```

## 日後修改

- 文字內容：修改 `index.html`
- 顏色與版面：修改 `styles.css`
- 圖片：以同名檔案取代 `assets` 裡的圖片
- 每次在 GitHub 提交修改後，GitHub Pages 會重新發布

## 從舊版更新成三語版

如果只更新三語文字，覆蓋 `index.html` 與 `styles.css` 即可。若加入推薦信區塊，還要將 `assets/references` 資料夾一起上傳。

## 注意

- GitHub Pages 網站會公開在網路上。
- 免費帳號最簡單的做法是使用 Public repository。
- 不要上傳履歷 PDF、電話、地址、生日或任何不想公開的資料。
