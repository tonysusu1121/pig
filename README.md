# 豬頭記帳 iPhone 版（家人用）

這是乾淨的版本，沒有任何歷史記錄。每支手機的帳各自存在自己的手機裡，不會互相看到，也不用註冊帳號。

## 一、放上網路（只要做一次，用電腦操作）

1. 到 https://github.com 註冊免費帳號。
2. 右上角「＋」› **New repository**，名稱填 `pig`，選 **Public**，按 **Create repository**。
3. 在新的頁面點 **uploading an existing file**，把這個資料夾裡的 5 個檔案拖進去：
   `index.html`、`manifest.webmanifest`、`sw.js`、`icon-180.png`、`icon-512.png`，按 **Commit changes**。
4. 上方 **Settings** › 左邊 **Pages** › Branch 選 `main`、資料夾 `/ (root)` › **Save**。
5. 等 1–2 分鐘，網址會是 `https://你的帳號.github.io/pig/`。

放在網路上的只有 App 本身，沒有任何人的帳。帳都存在各自的手機裡。

## 二、裝到 iPhone（每支手機各做一次）

1. 用 **Safari** 打開上面的網址（一定要用 Safari）。
2. 按下方的「分享」按鈕 › **加入主畫面** › **新增**。
3. 之後都從主畫面的小豬圖示打開，用起來就像一般 App，沒有網路也能記帳。

## 注意

- **請一定從主畫面圖示打開。** 只在 Safari 分頁裡用的話，iPhone 可能會在很久沒打開時清掉資料。
- 刪掉主畫面圖示，或在 iPhone 設定裡清除 Safari 網站資料，帳就會不見。建議每月到「設定 › 匯出備份 CSV」，存到「檔案」或傳給自己。
- 換手機時，舊手機匯出備份，新手機「設定 › 匯入」。
- 類別可以在「設定 › 分類管理」自己改，例如小孩可以把不需要的類別刪掉。

## 之後要更新

把新的檔案再上傳到同一個 GitHub repository 蓋掉舊檔。手機有網路時打開 App，就會自動換成新版，帳不會不見。
