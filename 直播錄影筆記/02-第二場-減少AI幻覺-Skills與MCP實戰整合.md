# 第二場｜減少 AI 幻覺－Skills 與 MCP 實戰整合

[← 回到目錄](../README.md)
[講義連結](https://liberating-turtle-5a2.notion.site/36d6a246851880189778d0880c321399)

> 📌 本篇為「沒學過前後端、沒用過 Claude」的人整理。不懂的詞請看文末「名詞小字典」。

---

## 一句話總結

AI 會「一本正經地亂講」（這叫**幻覺**）。要減少幻覺、讓 AI 真正做事，有兩個關鍵工具：

| 工具 | 解決什麼問題 | 比喻 |
|---|---|---|
| **MCP** | AI 看不到、碰不到外部世界（Notion、GitHub、瀏覽器…） | 給 AI 一組**「插座與工具箱」**，讓它能連接外部服務 |
| **Skill** | AI 每次做事方法不一樣、容易忘 | 給 AI 一本**「SOP 操作手冊」**，照著做、可重複使用 |

> 一句話：**MCP 負責「連接工具」，Skill 負責「保存做事的方法」。**

為什麼這樣能減少幻覺？因為 AI 不再靠「印象」回答，而是：
- 用 MCP **真的去查**最新資料、**真的去操作**網頁並看結果（有證據）
- 用 Skill **照固定步驟**做（不靠臨場發揮）

---

## 1. 先補充：兩個實用小設定

### 1-1. Auto Mode（自動模式）：有邊界的自動化

上一場教過「Default 每次都問你」。**Auto Mode** 是進階版：**AI 自己先判斷這件事安全不安全，安全就自動做，危險才停下來問。**

- 預設信任：目前工作資料夾、目前專案已設定的遠端（remote）
- 會特別小心：
  - 大量刪除、強制上傳（force push）
  - `curl | bash`（下載後直接執行，很危險）
  - 部署到正式環境（production）
  - 寫入不認識的 API / 儲存空間 / 網域
  - 機敏資料外送
- 重點：**它不是看關鍵字，而是判斷「這個行為的意圖是否危險」。**
- 例：叫它改 `settings.json`（這檔案不是它建立的）→ 它沒有調整權限。

**注意事項（不要以為它萬無一失）：**
- 不是絕對安全，**仍可能誤判**
- 高風險動作仍要搭配 `permissions.deny`、沙盒、測試環境、Git diff 與人工檢查

### 1-2. VSCode 終端機破圖

如果在 VSCode 裡看 Claude Code 畫面破碎、亂碼，在 VSCode 設定加這一行（關閉 GPU 加速）就好：

```json
"terminal.integrated.gpuAcceleration": "off"
```

---

## 2. MCP：讓 AI 連接外部工具

### 2-1. MCP 是什麼？

**MCP（Model Context Protocol）** 是一種**標準規格**，讓 AI 可以：
1. **發現**有哪些工具可以用
2. **理解**每個工具需要什麼參數
3. 用**標準格式呼叫**工具

> 🔌 比喻：USB 接口。以前每個設備插頭都不一樣，有了 USB 標準，什麼設備都能接。
> MCP 就是「AI 界的 USB」。
> 例如：你想把專案的 API 文件自動整理到 Notion → 接上 Notion MCP，AI 就能直接寫進去。

### 2-2. 先理解風險

MCP 會**擴大 AI 能操作的範圍**，所以要更注意權限。選擇順序：
1. **官方** MCP
2. **可信任來源**
3. **自己建置或審查程式碼**

> MCP 越靠近你的「本機、瀏覽器、部署環境」，風險越高。

### 2-3. 四大類 MCP

| 類別 | 用途 | 代表 | 情境例子 |
|---|---|---|---|
| **資料類** | 讀寫外部系統資料、AI 長期記憶 | Notion、GitHub、Google Calendar、Supabase、Stripe、Context7 | 查專案資料、寫會議記錄 |
| **工具類** | 操作其他軟體（含網頁） | Figma、Playwright、Chrome DevTools | 畫設計稿、自動操作網頁、檢查畫面 |
| **環境類** | 操作本機與雲端基礎設施，**權限最大** | Vercel、Cloudflare、Firebase、Docker、Terraform | 部署網站、執行系統指令 |
| **通訊類** | 用通訊軟體下指令 / 收結果 | Telegram、Discord、Slack、iMessage | 人在外面用手機遙控 AI |

講師特別提到的幾個好用 MCP：
- **Context7**：即時抓**對應版本的官方套件文件**（避免 AI 用過期的寫法，是減少幻覺的好幫手）
- **GitHub**：管理 repo、Issue、PR
- **Notion**：讀寫頁面與資料庫

### 2-4. 示範：連接 Notion

流程（以 Codex 為例；Claude Code 概念相同）：
1. 在設定檔加入 Notion MCP 網址（`https://mcp.notion.com/mcp`）
2. 登入 Notion 授權
3. 下指令：「透過 Notion MCP 將專案中的 Open API 內容，整理至 Notion Database 中」
4. 結果：AI 自動建出 Todo API 的資料表（欄位含：名稱、方法、路徑、是否需登入、說明…）

---

## 3. 瀏覽器工具：讓 AI 操作與檢查網頁

情境：**網頁出錯時，直接叫 AI 去看 Console（瀏覽器的錯誤紀錄），自己抓出問題。**

### 三套工具怎麼選？

| 工具 | 一句話 | 適合 |
|---|---|---|
| **Claude in Chrome** | 直接操作你**正在用的**真實 Chrome | 一次性操作、後台、Email |
| **Playwright MCP** | 開一個瀏覽器，跑**可重複**的自動流程 | 自動化測試（**新手最推薦入門**） |
| **Chrome DevTools MCP** | 讀取**除錯資訊** | 效能、網路、Console 錯誤分析 |

- Chrome DevTools 的強項：效能追蹤、Lighthouse 評分、找記憶體洩漏、模擬慢網速/不同裝置。
- **風險**：Claude in Chrome 可能碰到**你的真實帳號與資料**。

### Playwright MCP 設定（Claude Code）

```json
{
  "mcpServers": {
    "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] }
  }
}
```

**瀏覽器狀態（Profile）模式：**

| 模式 | 效果 | 適合 |
|---|---|---|
| 預設（Persistent） | 顯示瀏覽器、**保存登入狀態** | 需要常駐登入 Google 等帳號 |
| `--isolated` | 關閉後清除所有資料 | 乾淨的測試、避免污染 |
| `--headless` | 背景執行，**看不到畫面** | 自動化、CI/CD |
| `--user-data-dir <路徑>` | 指定登入資料存放位置 | 區分不同專案 |
| `--extension` | 連接你現有的 Chrome | 操作既有環境（注意權限） |

> 小提醒：Windows 上 Playwright 安裝可能遇到「路徑太長 / 防毒軟體」等問題；Mac / Linux 一行 `npx` 就搞定。

**授權小技巧：** MCP 工具的權限寫法是 `mcp__伺服器名稱__工具名稱`，例如 `mcp__playwright__browser_navigate`，加進 `allow` 就不用每次按「同意」。

---

## 4. Connectors：網頁版聊天也能連工具

情境：**同一件事，你想在網頁版聊天操作，也想在 Claude Code 操作。**

| | 純 MCP（Claude Code） | Claude Connectors（claude.ai） | ChatGPT Apps |
|---|---|---|---|
| 設定方式 | 自己寫設定檔 | **按按鈕授權**（免寫程式） | 按按鈕授權 |
| 適合誰 | 工程師 | 任何使用者 | 任何使用者 |
| 自由度 | 完全自由 | 只能用官方審核過的 | Custom App 可自寫 |
| 彼此關係 | 與聊天介面互不相干 | 與 Claude Code 設定獨立 | — |

> 重點：**網頁版的 Connectors 和 Claude Code 的 MCP 是兩套獨立設定，要各自設定。**

---

## 5. Skills：把「一次成功的做法」變成可重複使用的方法

> 「Skill 的價值，在於把一次成功的操作，整理成下次可重複使用的方法。」

### 5-1. 三種 Skill

| 類型 | 內容 | 例子 |
|---|---|---|
| **偏好型** | 常用 Prompt、設計偏好、文案風格、輸出格式 | 封面設計、社群貼文、個人品牌語氣 |
| **知識型** | 文件、規範、API 串接方式 | LINE Pay、綠界金流、公司 API 規範 |
| **流程型** | 做過一次的工作流程 | 改作業、開頁面、前端驗收、E2E 測試、發版檢查 |

> **Prompt（提示詞）** = 你對 AI 說的話。

### 5-2. Skill 從哪裡來？優先順序

1. Claude 內建的
2. 工具/服務**官方**提供的（可到 claude.com/plugins）
3. 知名、使用者多的（例如 Superpowers）
4. **自己做的**
5. 社群「野生」的（很多不適合個人使用，使用前要審查）

### 5-3. 知名 Skill：Superpowers

把「好工程師會做的事」整理成 AI 會遵守的流程。

| 功能 | 做什麼 |
|---|---|
| **Brainstorming** | 開工前先用「蘇格拉底式提問」釐清需求，避免 AI 亂做 |
| **Write / Execute Plan** | 先寫計畫，再分批執行 |
| **TDD（測試驅動開發）** | 強迫「先寫測試、再寫程式」 |
| **Systematic Debugging** | 先找根本原因，再修 bug |
| **Code Review** | 任務之間加入審查 |
| **Skill Creation** | 把自己的流程變成 Skill |

**講師體感：**
- 小專案 → 會覺得**問題很多、來回很多次、太慢**
- 中大型專案 → **事先釐清細節，之後更順、返工更少**
- 特別適合：需求模糊、多檔案重構、除錯

### 5-4. 自己做一個 Skill：六步驟

1. **實際動手做一次**：叫 AI 執行任務，保留乾淨的執行記錄
2. **列出觸發情境**：請 AI 寫 3～5 句「以後會用到這個 Skill 的話」
3. **用 Plan Mode 設計**：規劃 `description`（說明何時該用）與內容結構
4. **寫出 `SKILL.md` 與相關檔案**（模板、腳本）
5. **退出 session**（關掉對話，避免殘留記憶干擾）
6. **開新 session 跑兩種測試**：
   - 正向測試：該觸發的句子要能觸發
   - **反向測試**：不該觸發的句子**不能**觸發
   - 任何一項失敗 → 回去調整 `description`

可以直接說：`/superpowers:writing-skills 我需要撰寫一個新的 skill`

**課堂練習：** 用 Playwright MCP 測試網站（檢查伺服器 → 註冊 → 登入 → 新增/編輯/刪除 todo → 測試標籤功能），先跑一次，再整理成 Skill。過程中有問題要 AI 向你確認。

### 5-5. 為什麼 Skill 寫好了，丟給別人還是跑不順？

- **模型差異**（不同人用不同模型）
- **思考深度差異**
- **前後文需求略有不同**

→ Skill 要經過反覆測試與調整，不是寫完就一定完美。

---

## 6. 講師分享的資源

- **Skill**：LINE Pay 串接、改作業、漫畫生成（`Wcc723/comic-pipeline-skill`）、社群圖卡生成
- **MCP**：Line Bot MCP（`Wcc723/2026-line-bot-channel-mcp`）
- 相關課前影片：MCP 與 Skill 的教學單元（見課程平台）

---

## 🎯 新手行動清單

- [ ] 在 Claude Code 裡新增一個 MCP（建議從 **Playwright** 或 **Context7** 開始）
- [ ] 用 `/mcp` 檢查是否連線成功
- [ ] 把一個「你常做的重複工作」做一次，再請 AI 整理成 Skill
- [ ] 做完 Skill 後，**開新對話**測試「該觸發」與「不該觸發」各一句
- [ ] 安裝任何 MCP / Skill 前，先確認來源（官方 > 可信 > 自己審查）

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **幻覺（Hallucination）** | AI 編造看似合理、其實錯誤的內容 |
| **MCP** | 讓 AI 連接外部工具的標準規格（AI 界的 USB） |
| **Skill** | 教 AI 做某事的操作手冊（一個 `SKILL.md` 檔） |
| **Connector** | claude.ai 網頁版上「按鈕式」的 MCP |
| **Console** | 瀏覽器的錯誤與訊息紀錄視窗（按 F12 可開） |
| **E2E 測試** | 端到端測試：模擬真人從頭操作到尾 |
| **Headless** | 沒有畫面的背景執行 |
| **OAuth / 授權登入** | 「用 Google 登入」這種不用給密碼的授權機制 |
| **Session** | 一次對話（關掉就是結束，AI 不會記得上次聊什麼） |
| **Plugin** | 擴充包，可能包含 Skill、MCP、指令等 |
| **API** | 程式之間溝通的窗口 |
