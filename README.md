# 學會學｜我的學習實驗室 · Learning Lab

[繁體中文](#繁體中文) · [English](#english)

**線上版本 · Live site:** https://limerence0527.github.io/learning/

## 繁體中文

ewant《學會學：學習之道》榮譽作業 — 一個把學習科學轉化為可操作工具的互動式網站。

### 專案緣起
本作業從自身準備微積分、普通物理及轉學考的困境出發，結合一段實際完成的 AI 虛擬辦公室建置經驗，反思：為何有時能高度投入、有時卻陷入拖延？如何以學習科學改善，而非只依靠意志力？

本網站結合六個課程主題：
1. 習慣迴路與番茄鐘
2. 專注模式與發散模式
3. 主動回憶與能力錯覺
4. 記憶組塊與交錯練習
5. 間隔複習與睡眠
6. 自我效能與教學相長

### 網站功能
- 番茄鐘：25 分鐘專注、5 分鐘休息；完成專注時間後自動記錄一次學習區段
- 主動回憶卡片：翻卡自測、標記需複習/已掌握，並給出建議複習日期
- 錯題與盲點紀錄：記錄科目、錯誤、原因與下一步，保留在瀏覽器
- 七日學習實驗：可勾選每日完成狀態、追蹤過程而非只看結果
- 學習反思與個人案例：區分**已發生的經驗**與**尚未完成的計畫**

資料只存於使用者裝置的 `localStorage`，不會傳到伺服器，清除瀏覽器資料可能導致紀錄消失。

### 技術
純 HTML / CSS / JavaScript（不使用外部函式庫）；開啟 `index.html` 即可在瀏覽器使用。手機及桌面皆支援。

| 檔案 | 說明 |
|---|---|
| `index.html` | 頁面結構與內容 |
| `styles.css` | 樣式（含手機版與減少動態效果） |
| `app.js` | 互動邏輯與本機儲存 |
| `tests/site.test.mjs` | 網站結構與功能的煙霧測試 |
| `.github/workflows/validate.yml` | 每次推送與 Pull Request 時執行檢查 |

### 本機使用與測試
直接用瀏覽器開啟 `index.html`，或啟動簡易靜態伺服器：

```sh
python3 -m http.server 8000
```

執行檢查（需要 Node.js）：

```sh
node --check app.js
node --test tests/site.test.mjs
```

### 發布到 GitHub Pages
1. 前往儲存庫 **Settings → Pages**。
2. **Build and deployment → Source** 選擇 **Deploy from a branch**。
3. **Branch** 選擇 `main`、`/(root)`，按 **Save**。
4. 發布成功後網址通常是：https://limerence0527.github.io/learning/

> 只有在 GitHub Pages 真正啟用並部署成功後，上述網址才會提供網站。靜態網站不需要環境變數或伺服器。

### 課程來源
- ewant《學會學：學習之道》（Learning How to Learn）
- Barbara Oakley & Terrence Sejnowski，課程中的學習科學相關主題
- 參考同學提供的榮譽作業範例，網站的敘述與實作皆重新撰寫

### 使用與誠信
- 網站中的七日實驗是**執行計畫**，未自稱已全部完成。
- 番茄鐘及卡片統計反映該瀏覽器實際操作，不會預填成果。
- AI 是輔助解釋與檢查的工具，不替代自己的主動回憶及解題。

### 參與貢獻
請見 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 授權
[MIT License](LICENSE)

---

## English

An honors assignment for the ewant course *Learning How to Learn* (《學會學：學習之道》): an interactive website that turns learning science into practical tools.

### Background
The project starts from the author's own struggles while preparing for calculus, general physics and a transfer exam, together with a completed experience of building an AI virtual office. It asks: why can we focus deeply at times and procrastinate at others, and how can learning science help instead of relying on willpower alone?

The site covers six course themes:
1. Habit loops and the Pomodoro technique
2. Focused mode and diffuse mode
3. Active recall and the illusion of competence
4. Chunking and interleaved practice
5. Spaced repetition and sleep
6. Self-efficacy and learning by teaching

### Features
- Pomodoro timer: 25 minutes of focus and 5 minutes of break; each completed focus session is recorded automatically.
- Active recall flashcards: flip to test yourself, mark cards as "review" or "mastered", and get a suggested review date.
- Mistake and blind-spot log: record the subject, the mistake, the cause and the next step, kept in the browser.
- Seven-day learning experiment: tick off each day's completion and track the process rather than only the result.
- Learning reflection and personal cases: separates **experiences that happened** from **plans not yet completed**.

Data is stored only in the user's device `localStorage` and is never sent to a server. Clearing browser data may delete the records.

### Tech
Plain HTML / CSS / JavaScript (no external libraries). Open `index.html` in a browser to use it. Works on mobile and desktop.

| File | Description |
|---|---|
| `index.html` | Page structure and content |
| `styles.css` | Styles (including mobile layout and reduced motion) |
| `app.js` | Interaction logic and local storage |
| `tests/site.test.mjs` | Smoke tests for site structure and features |
| `.github/workflows/validate.yml` | Runs the checks on every push and pull request |

### Local use and tests
Open `index.html` directly in a browser, or start a simple static server:

```sh
python3 -m http.server 8000
```

Run the checks (requires Node.js):

```sh
node --check app.js
node --test tests/site.test.mjs
```

### Deploying to GitHub Pages
1. Go to **Settings → Pages** in the repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Choose `main` and `/(root)`, then click **Save**.
4. Once deployed, the URL is usually https://limerence0527.github.io/learning/

### Course sources
- ewant *Learning How to Learn* (《學會學：學習之道》)
- Barbara Oakley & Terrence Sejnowski, learning science topics covered in the course
- Inspired by an honors assignment example shared by a classmate; the text and implementation were rewritten

### Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).

### License
[MIT License](LICENSE)
