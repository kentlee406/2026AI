# 加碼講座：把 Claude Code 當龍蝦用

[← 回到目錄](../README.md)
[課程講義](https://liberating-turtle-5a2.notion.site/Claude-Code-38c6a246851880398ad4f5b3da4d005d)

> 📌 本篇為「沒學過前後端、沒用過 Claude」的人整理。不懂的詞請看文末「名詞小字典」。
> ⚠️ 這是**進階加碼課**，建議先看過第一、二場再來讀。

---

## 一句話總結

平常 Claude Code 是「你坐在電腦前、你問它才動」。這堂課教你把它變成 **24 小時待命的私人助理**：
- 在手機用 **Discord / Telegram 傳訊息**就能指揮家裡電腦上的 Claude Code
- 設定 **每天自動排程**（例如每天早上 7 點幫你整理資料）
- 養成一個**有個性、有記憶**的 AI 助理

> 🦞 為什麼叫「龍蝦」？因為市面上有一個很紅的常駐代理人工具叫 **OpenClaw（小龍蝦）**，這堂課是教你用 Claude Code 做出類似的效果。

---

## 1. 先認識「代理人工具」

「代理人（Agent）工具」= **會長時間待在背景、接收指令、自己處理事情的 AI**。

| 工具 | 特色 | 缺點 / 備註 |
|---|---|---|
| **OpenClaw** | 可接 50 多個通訊平台；GitHub 星星數史上最多；Skill 可從社群安裝 | 程式品質被嫌隨便，有安全與穩定問題；前身叫 Clawdbot、Moltbot |
| **Hermes Agent** | Nous Research 出品；會「邊做邊改進自己的 Skill」；偏跑在雲端主機（VPS） | 出來較晚，安全與穩定口碑較好；2026 年 6 月在 OpenRouter 每日用量已超車 OpenClaw |

> **API 計費**：用多少付多少。上面這些工具多用這種方式，**帳單可能哪天爆炸**。

### 為什麼選 Claude Code 當龍蝦？

**優點**
- 💰 **訂閱制**，費用固定，不怕帳單暴增
- 🔒 **安全設定完整**：沙盒、限制存取範圍、Auto Mode
- 🧩 **擴充性強**：Claude Code 能做的它都能做（用 Skill、Agent、MCP、操控電腦與瀏覽器）

**缺點**
- 穩定性不如「專門做代理人」的工具，很多要手動調整
- 維護成本：掛了不會「自己醒來」，要遠端連回去修
- ⚖️ **合法性灰色地帶**：把訂閱制塞進別的工具使用，是走在授權邊緣，供應商隨時可能收回

**為什麼不用 ChatGPT / Gemini 做？** 因為它們還沒有類似 **Channel（頻道）** 的功能。

---

## 2. 通訊工具設定（用手機遙控 Claude）

### 2-1. 運作原理（簡化版）

```
你的手機 (Discord/Telegram)
        ↓ ① 你傳訊息
   通訊平台雲端
        ↑ ② Claude 這端「主動去查」有沒有新訊息（不需要開對外的 port）
   Channel 外掛（本質是一個 MCP）
        ↓ ③ 把訊息推進 Claude
   Claude Code Session → ④ 執行任務（操作檔案、瀏覽器、MCP）
        ↓ ⑤ 呼叫 reply 工具 → ⑥ 結果回傳到你手機
```

重點：
- 你的**電腦必須常駐開機**（可用 `tmux` / `screen` 讓終端機關掉也不中斷）
- Claude 是「主動去問有沒有新訊息」，所以**不用在家裡路由器開洞**，比較安全

### 2-2. 推薦用 Discord（比 Telegram 穩定、不易斷線）

**前置需求：** 安裝 **Bun**（一個執行環境）、更新 Claude Code、有 Discord 帳號。

**八步驟（約 10 分鐘）：**

| 步驟 | 做什麼 |
|---|---|
| 1 | 到 **Discord Developer Portal** → New Application → 建 Bot。**務必打開 `Message Content Intent`**（否則 bot 收到的訊息是空的） |
| 2 | 產生 **Bot Token**（Reset Token → 複製，**只顯示一次**） |
| 3 | OAuth2 → URL Generator → 勾 `bot`，權限勾：檢視頻道、傳訊息、讀歷史訊息、附加檔案、加表情；用產生的網址把 bot 邀進**你的某個伺服器** |
| 4 | 在 Claude 裡執行 `/plugin install discord@claude-plugins-official` 然後 `/reload-plugins` |
| 5 | `/discord:configure <你的token>` |
| 6 | **離開並重開 session**：`claude --channels plugin:discord@claude-plugins-official`（沒加旗標不會連線） |
| 7 | 私訊你的 bot，它回一組 6 字元**配對碼** → 回 Claude 輸入 `/discord:access pair <配對碼>` |
| 8 | **鎖起來**：`/discord:access policy allowlist`（陌生人就收不到配對碼） |

> 🔐 **Token 等同密碼**：千萬不要貼到公開地方或上傳 GitHub。

**Telegram 流程類似：** 用 `@BotFather` 輸入 `/newbot` 建立機器人 → 取得 token → 安裝 `telegram@claude-plugins-official` → 同樣配對與鎖起來。

**出問題先檢查：**

| 症狀 | 檢查 |
|---|---|
| bot 沒回配對碼 | session 是不是用 `--channels` 啟動 |
| bot 有回但內容空白 | Message Content Intent 沒開 |
| 根本無法私訊 bot | 你和 bot 沒共享同一個伺服器 |
| token 設了還是不通 | **要重開 session 才生效** |

### 2-3. 想用 LINE？

LINE 比較困難、不穩定。講師自製了 LINE MCP，但需要：
- **Cloudflare Tunnel**（有一個固定網址託管到 Cloudflare，每年不到 1000 元台幣）
- LINE Business 帳號
- 坑：Tunnel 要常駐、MCP 只能運作在**單一** session（不能設在使用者層級）

### 2-4. 常見問題
- 連不上 → 檢查 MCP 是否啟用 → 請 AI 自我檢查 → **完整關閉再開新 session**
- 遇到「選擇題」（AskUserQuestion）會**中斷**通訊軟體連線，因為手機訊息沒有選擇題介面，會卡在電腦那邊

---

## 3. 授權：既要安全，又不要一直被打擾

兩種做法：

| | 做法 | 缺點 |
|---|---|---|
| **A. 嚴格授權** | 專案權限一個個寫清楚，避免 AI 跑出邊界；額外需求用 Discord/Telegram 授權 | 有時要一直按「同意」；有時按完 AI 忘記回覆 |
| **B. Auto 授權** | 套用 Auto Mode，AI 自己判斷 | AI 可能用到 Plan mode / 選擇題，**手機沒有這功能就卡住**，只能回家處理 |

> 補充：**Auto Mode 無法設定在專案層級，必須設在使用者層級。**

---

## 4. 人格、習慣與記憶

想養一個「有個性、能長期陪伴」的 AI，除了個性還要有**默契**。需要四個東西：

1. **基礎個性設定**：名稱、說話方式、慣用詞
2. **基本規則**：寫在 `CLAUDE.md`
3. **短期記憶**：近期發生的事
4. **長期記憶**：重要的偏好與知識

講師提供初始化 Skill：`Wcc723/claude-claw-init`，會：
- 協助建立初始架構
- 使用 Auto 授權，**避免使用詢問用戶的介面**
- 移除刪除等危險授權（你也可以自己再加回來）
- 引導你設定使用者名稱、個性

> ⚠️ 很難一次就養成理想的 Agent，**需要反覆測試**。

---

## 5. 做事方法（核心觀念）

### 5-1. Claude Code 能做什麼
- 用你的 Skill、Agent
- 直接操控你的電腦（終端機能做的它都能做）
- 操控你的瀏覽器
- 使用你的 MCP（專案內 / 該系統內 / 該 Claude 帳號內）

### 5-2. ⚠️ 三個「千萬不要」

1. **千萬不要相信 AI 一次性產出的結果**（AI 輸出是隨機的）
2. **千萬不要相信 AI 的記憶力**
3. 要確保「**這次 session 關掉重開，下次也能得到相同結果**」

**解法：所有東西都要規格化。**

### 5-3. 標準做法：主 Agent + Agent + Skill

| 角色 | 比喻 | 職責 |
|---|---|---|
| **主 Agent** | 專案經理 | 負責調派任務 |
| **Agent（子代理）** | 負責這個任務的員工 | 專責處理一項工作 |
| **Skill** | 作業細則（SOP） | 這個任務的詳細步驟 |

**實作範例：**
1. 連線你的 MCP 工具（瀏覽器、Notion 等）
2. 處理今天要做的事
3. 把報告回傳並儲存（本地文件或 Notion）
4. 把上述流程轉成 **Skill 和 Agent**

課堂示範：叫 AI 去掃描 Threads（社群貼文），挑 5 則「它覺得有趣」的貼文，連同內文、讚數、有趣的理由，放進 Notion 頁面。

---

## 6. 排程：每天自動做事

- 可以直接用**白話**說：「請幫我安排每天早上七點，做 xxx 事情」
- ⚠️ **每 7 天需要重設一次**（可設定成每週自動重設）
- 建議用**明確的檔案**記錄排程細則（不要只靠 AI 記得）

### 必殺技：Chrome Debug Mode（讓 AI 用你已登入的 Chrome）

原理：用特殊參數啟動 Chrome，開一個「遠端除錯 port 9222」，讓 Playwright 連進來操作。

**Windows PowerShell：**
```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="$env:USERPROFILE\chrome-debug"
```

**Playwright MCP 設定：**
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.75", "--cdp-endpoint", "http://localhost:9222"]
    }
  }
}
```

| 優點 | 缺點 |
|---|---|
| ✅ 沿用既有登入狀態（cookie 都在） | ❌ 環境不乾淨、不可重現 |
| ✅ 真實視窗可肉眼觀察、可手動接手 | ❌ 並行與隔離困難 |
| ✅ 較不易被判定為機器人 | ❌ 每次要手動帶參數啟動 |
| ✅ 人機混合操作 | ❌ **9222 是「無認證」的遠端控制介面** |

> 🚨 **這個手法很危險**：等同把你的整個 Chrome（包含所有登入授權）交給 AI。**切勿在公共或共用電腦上使用。**
> 補充：一個 `user-data-dir` 同時只能被一個 Chrome 程序使用，所以無法讓多個獨立 session 共用同一份登入資料。

---

## 7. 進階範例：CODD（遠端管理介面）

講師自製的網頁管理後台，可以**從網頁遠端管理多個 Claude Code**，包含 Skills、Agents、任務看板（Kanban）、記憶、Session 紀錄。

**必備安全措施（必須多重保護）：**
- **Cloudflare Tunnel**（需要自備網域）
- **Google OAuth**（在 GCP 平台設定「用 Google 登入」）
- **Cloudflare Zero Trust**（在 Cloudflare 做存取管控）

> 🚨 把 Claude 開放到網路上等於讓外人可能操控你的電腦，**一定要多層保護**。

---

## 🎯 新手行動清單（由簡單到困難）

- [ ] 先用**白話排程**：請 Claude Code 安排一個每天固定時間的簡單任務
- [ ] 把「重複性工作」整理成 Skill（參考第二場）
- [ ] 建立 Discord Bot 並完成配對（記得**開 allowlist**）
- [ ] 寫一份 `CLAUDE.md` 設定 AI 的名字與說話風格
- [ ] （進階）再考慮 Chrome Debug Mode、Cloudflare Tunnel 等有風險的做法

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **Agent（代理人）** | 能自己思考、使用工具、完成任務的 AI |
| **常駐** | 一直開著待命，不是用完就關 |
| **Bot** | 機器人帳號，由程式控制 |
| **Token（這裡）** | 機器人的「通行密碼」，等同密碼，不可外流 |
| **配對碼 / allowlist** | 配對碼用來確認「是你本人」；allowlist = 只有名單內的人能指揮 |
| **Channel** | Claude Code 接收外部訊息的功能 |
| **tmux / screen** | 讓終端機程式在背景持續執行的工具 |
| **VPS** | 租來的雲端主機（一台 24 小時開機的電腦） |
| **Cloudflare Tunnel** | 不用開路由器 port，也能把本機服務安全連到網路的通道 |
| **Zero Trust** | 「誰都不預設信任」的存取管控機制 |
| **Port（埠）** | 電腦的「門牌號碼」，例如 9222 |
| **OpenRouter** | 整合多種 AI 模型的服務平台 |
| **Kanban** | 看板，用「待辦／進行中／完成」欄位管理任務 |
