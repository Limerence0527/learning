# 貢獻指南 · Contributing

[繁體中文](#繁體中文) · [English](#english)

## 繁體中文

歡迎提出問題或改善建議。

1. Fork 並 clone 本專案，從 `main` 建立新的分支。
2. 本網站是純 HTML / CSS / JavaScript，不需要安裝套件；直接開啟 `index.html` 即可查看修改結果。
3. 送出 Pull Request 前，請執行：

   ```sh
   node --check app.js
   node --test tests/site.test.mjs
   ```

4. 若新增需要操作的元素，請使用真正的表單控制元件，並維持鍵盤操作與手機版排版。
5. 學習資料只存在瀏覽器的 `localStorage`，請不要加入會把資料傳到伺服器的功能，除非先在 Issue 中討論。
6. 一個 PR 只處理一件事，並說明修改原因與測試方式；修改畫面時建議附上截圖。

## English

Issues and improvement suggestions are welcome.

1. Fork and clone this repository, then create a new branch from `main`.
2. The site is plain HTML / CSS / JavaScript and needs no packages; open `index.html` to see your changes.
3. Before opening a pull request, run:

   ```sh
   node --check app.js
   node --test tests/site.test.mjs
   ```

4. New interactive elements should be real form controls, and keyboard use and the mobile layout should keep working.
5. Learning data is stored only in the browser's `localStorage`; please do not add features that send data to a server without discussing it in an issue first.
6. Keep each PR focused on one change, and explain why it is needed and how it was tested; screenshots are appreciated for UI changes.
